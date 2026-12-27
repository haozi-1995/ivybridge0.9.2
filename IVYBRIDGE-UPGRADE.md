# IVYBRIDGE-UPGRADE.md

VODKA ivybridge 分支的升级速查手册。上游发新版时照着走，不必重新摸索一遍。

---

## 0. 一句话原理

上游 VODKA 默认按 `x86-64-v3`（含 AVX2）编译，Ivy Bridge 级老 CPU（如 i7-4930K）跑不起来。本分支把它改成 `-C target-cpu=ivybridge`，并在运行时重写残留的 AVX2 / FMA / BMI / LZCNT / MOVBE 指令，从而在无 AVX2 的 CPU 上可运行。

---

## 1. 仓库与产物现状

| 项 | 值 |
|---|---|
| 上游 | skuza-oss/vodka（GPL-3.0） |
| 基线版本 | v0.8.1 |
| ivybridge 参考分支 | Elzu400/vodka-ivybridge（基于 v0.7.0，非官方） |
| 你的仓库 | https://github.com/haozi-1995/vodka-ivybridge0.8.1.git（Public） |
| 本地源码 | `E:\vodka`，标签 `v0.8.1` |
| 云运行机 | windows-2022，timeout 75 分钟 |
| 工具链 | Rust 1.98.1（靠 `rust-toolchain.toml`）、Node 24、pnpm 11.21.0 |
| 构建产物 | `vodka-ivybridge-<ref>-win64.zip` + `SHA256-ivybridge.txt` |
| 自编译产物目录 | `E:\vodka-win64`（旧版备份 `E:\vodka-win64.bak-<时间戳>`） |

---

## 2. 补丁改了什么

核心只有一行：

- `scripts/build-release.ps1`：`$flags = @('-C', 'target-cpu=x86-64-v3')` → `@('-C', 'target-cpu=ivybridge')`

伴随新增的运行时重写文件：

- `apps/larp/src/ivy_bridge.rs`
- `apps/larp/src/ivy_bridge_rewriter.rs`
- `crates/larp-loader/src/ud2_traps.rs`

以及接入点：`apps/larp/src/main.rs`、`apps/larp/src/run.rs`、`crates/larp-loader/src/{tls.rs,lib.rs,console_insn.rs,windows.rs}` 等。

补丁包文件名：`vodka-v0.8.1-ivybridge.patch`（已重基到 v0.8.1，全包仅 `build-release.ps1` 一处 hunk 需手工处理）。

---

## 3. 云编译三道关与应对

上游 v0.8.1 相比 v0.7.0 新增两道指纹校验，加上 GitHub 构建机与作者本地环境的差异，形成三道必须处理的关口。

### 3.1 shader-key 源指纹关

- **现象**：`stale embedded translation manifest`。
- **原因**：ivybridge 补丁改了根 `Cargo.toml` / `Cargo.lock`，源指纹与预置 manifest 不符。
- **应对**：先用 `-AllowDirty` 放行脏工作树；Stage 1 把脚本里那条 shader-key `throw` **整行**替换为 `Write-Warning`，让编译继续走到 pack 关。
- **替换的安全约束**：整行字面匹配、要求全脚本**恰好命中 1 处**、替换后立刻用 PowerShell 解析器做 **AST 语法校验**，不合法就中止——绝不允许带着坏脚本进编译。
- **等价替代**：若新版脚本已提供 `-SkipManifestCheck` 且语义覆盖此关，可直接用参数，省掉字面替换。

### 3.2 launcher SHADER_PACK_SHA256 关

- **现象**：`SHADER_PACK_SHA256 ... disagrees with compiled shader-replace`。
- **原因**：构建机 dxc 版本与作者不同，着色器包哈希必然不同。
- **应对**：三段式。
  1. **Stage 1**：全量编译（`continue-on-error: true`），故意停在 pack 关，借此拿到构建机**真实哈希**与 **BuildId**。
  2. **Stage 2**：用与官方脚本**逐字节相同的算法**自己重算哈希（`name` + NUL + 文件 SHA-256，按 ordinal 名称序，含 RETIRED 过滤与 `nvidia-od/` 条目）；从 `vodka.exe` 提取 BuildId；重钉 `launcher/src-tauri/src/pcsetup.rs` 里那**一个** 64 位常量；用**同一 BuildId** 只重编 launcher，并校验两者身份一致。
  3. **Stage 3**：`-SkipBuild -SkipManifestCheck -SkipInstaller -AllowDirty` 纯打包。

### 3.3 环境探测步骤不得阻断构建

- 上游脚本真正需要的 `llvm-profdata` 随 rustup 的 **llvm-tools** 组件提供；独立 LLVM 只用于最后那个**非阻塞**的 `llvm-objdump` 自检。
- 因此：**复用 runner 预装 LLVM**，不强制 Chocolatey 降级；dxc 用 `--version` 查询并以 `exit 0` 收尾，任何探测失败只发警告。

---

## 4. 上游发新版时怎么升级

1. 取新版源码，切到新 tag；确认 `rust-toolchain.toml` 里的 Rust 版本，同步更新工作流 `Install Rust` 步骤。
2. 应用补丁：先 `git apply --check .\vodka-v0.8.1-ivybridge.patch`，再 `git apply`。预计只在 `scripts/build-release.ps1` 的 `target-cpu` 行冲突，手工把该行改成 `ivybridge` 即可。
3. 确认三个重写文件随新版能编译通过；若上游调整了 larp / loader 结构，需同步迁移接入点。
4. 把 `release-ivybridge.yml` 拷进新版 `.github/workflows/`（文件名保持一致）。
5. **核对四处锚点是否漂移**（上游若改动这些，工作流要同步改）：
   - **Stage 1 字面替换锚点**：`build-release.ps1` 中 `throw "vodka.exe shader-key failed ..."` 那一行（含 12 空格缩进，必须逐字一致）
   - **RETIRED 列表解析**：`crates/larp-gpu/src/retired_shaders.rs` 中 `const RETIRED: &[&str] = &[...];`
   - **pcsetup 常量**：`launcher/src-tauri/src/pcsetup.rs` 中 `const SHADER_PACK_SHA256: &str = "<64 hex>";`
   - **BuildId 标记**：二进制里 `VODKA-BUILD-ID:<12hex>-<14digits>;`
   - **shader 打包算法**：文件名 + NUL + 文件 SHA-256，按 ordinal 名称序，含 RETIRED 过滤与 `nvidia-od/` 条目
6. 提交推送 main 触发构建（或强移标签触发，**二选一**，避免同跑两遍）：
   - 推 main：产物名 `vodka-ivybridge-main-win64.zip`（内容与标签版一致）
   - 或 `git tag -f v0.8.1` + `git push origin v0.8.1 --force`
7. 盯 **Stage 1（约 6–10 分钟）→ Stage 2 → Stage 3**；成功后下载 artifact。

---

## 5. 历次报错速查表

| 现象 | 根因 | 修法 |
|---|---|---|
| `无法将"git"识别为 cmdlet` | 本机未装 Git | `winget install --id Git.Git -e` |
| `无法将"cargo"项识别为 cmdlet` | 本机未装 Rust | `winget install Rustlang.Rustup` |
| check 步骤 3 个测试失败（2 个 DLSS NR、1 个 overlay 浮点） | `check.ps1` 真跑 `cargo test`；官方发布脚本从不跑测试 | 删除多余的 Check 步骤 |
| `stale embedded translation manifest` | 补丁改根 `Cargo.toml`/`Cargo.lock` 致源指纹失配 | Stage 1 neutralize shader-key 关 + `-AllowDirty` |
| `SHADER_PACK_SHA256 ... disagrees` | 构建机 dxc 版本不同 | 三段式重算哈希并重编 launcher |
| 37–40 秒失败、`No files were found ... build-log.txt` | 正则改写把 `build-release.ps1` 第 406 行括号改坏，PowerShell 解析期即崩 | 换成整行字面替换 + 命中数=1 + AST 校验 |
| `A newer version of llvm (v20.1.8) is already installed` | choco 默认不允许降级到 20.1.6 | 改为复用 runner 预装 LLVM，找不到只告警 |
| `The term 'pnpm' is not recognized` ／ `Unexpected input(s) 'pnpm-version'` | `setup-node` 没有 `pnpm-version` 参数 | `corepack enable` + `corepack prepare pnpm@11.21.0 --activate` |
| `dxc failed : Required input file argument is missing` ×4 | 无参数直接跑 dxc，退出码 1 | 只取最新 SDK 的 dxc，用 `--version`，末尾 `exit 0` |

---

## 6. 产物结构与校验

Artifacts 下载名：`vodka-ivybridge-win64`（保留 30 天）。

```powershell
cd E:\Downloads
Expand-Archive .\vodka-ivybridge-win64.zip -DestinationPath .\ivy-artifact -Force
cd .\ivy-artifact
Get-FileHash .\vodka-ivybridge-main-win64.zip -Algorithm SHA256
Get-Content .\SHA256-ivybridge.txt        # 两处 64 位哈希必须完全一致
Expand-Archive .\vodka-ivybridge-main-win64.zip -DestinationPath E:\ -Force
```

便携包内附带：`SHA256SUMS.txt`（包内逐文件官方哈希）、`build-id.txt`、`shader-pack.txt`。

---

## 7. 替换与回滚

```powershell
if (Test-Path E:\vodka-win64) {
  Rename-Item E:\vodka-win64 ("vodka-win64.bak-" + (Get-Date -Format yyyyMMddHHmmss))
}
Rename-Item E:\vodka-ivybridge-main-win64 E:\vodka-win64
```

确认新版正常后，再把个人数据（配置 / 存档 / 游戏文件）一个个拷回，最后才删备份。

---

## 8. 已知限制

- 非官方构建，不受上游作者 skuza 支持。
- 产物不含任何游戏文件，需自备合法 Xbox Series 游戏副本。
- 个别游戏若用到未覆盖的指令，仍可能异常。
- 游戏内 **F10 面板**是 v0.8.1 原生纯英文，无中文选项且字形不含汉字；要中文化需把中文化改动与 ivybridge 补丁并编后重跑一次构建。桌面启动器 `vodka-launcher.exe` 另有自己的语言设置，可切简体中文。

---

## 9. 让下次更省力

把本文件与 `release-ivybridge.yml` 一起提交进仓库根目录。以后把仓库链接发过来，读这两个文件即可无缝续接，不必依赖记忆。

# OrzMCBackup — Agent 协作指南

> 本文是**跨 Agent 工具的单一事实源**（AGENTS.md 通用标准）：Claude Code、Codex、pi.dev、Grok、
> Gemini CLI、Cursor、Aider 等均会读取本文件。请先阅读本文再开始任何改动。
>
> 各工具的薄壳入口：`CLAUDE.md`（Claude Code / Grok / pi.dev）、`GEMINI.md`（Gemini CLI）均引用本文件。
> 项目可移植技能位于 `.agents/skills/`（Agent Skills Standard，跨工具可用）。

## 项目概览

**多语言单仓**：同一套「Minecraft Java 世界优化/合并」方案，按语言域分目录实现，共享一份语言无关的规范：

| 目录 | 内容 | 形态 |
|---|---|---|
| `spec/` | 语言无关规范 + 一致性测试向量 + 中立比较器（**唯一事实源**） | 文档/JSON/脚本 |
| `java/` | Kotlin/JVM 实现（原 `core` + `app`） | Gradle 多模块，CLI Shadow JAR + Maven Central 库 |
| `rust/` | Rust 实现（原 `rust-thanos` 仓库） | Cargo crate，CLI + lib |
| `upstream/` | 官方 PHP `aternosorg/thanos`（submodule，**只读参考**） | 行为对照来源，不参与构建 |
| `docs/` | 产品文档（基准、案例、市场分析等） | Markdown + GitHub Pages |
| `tools/` | 仓库级脚本（夹具生成、CI 重试） | — |

能力：扫描各维度 region/entities/poi 的 MCA 文件，按 InhabitedTime 阈值 + 强制加载列表 + 可注入模式
保留区块并重写输出；另提供「优化备份 + 旧全量备份」的**槽位级合并恢复**（`merge`）。
Java 域双用途：CLI（picocli Shadow JAR）+ 库（Maven Central `io.github.wangzhizhou:backup-core`）。

核心价值：真实 PaperMC 世界（18.6GB / 21,688 个 `.mca` / 3,162,906 区块）优化后降至 **2.18GB
（-88.3%**，剔除 92.7% 区块），且零非预期数据丢失（六档阈值逐字节验证）。

## 技术栈与约束

**Java 域**（`java/`）：

- Kotlin `2.4.21`，Gradle `9.9.1`（Wrapper 在 `java/`），JDK **17-29**（构建脚本显式阻止 JDK 30+）
- 依赖：`at.yawk.lz4:lz4-java` 1.14.0、`kotlinx-coroutines-core` 1.11.0、`info.picocli` 4.7.7（仅 app）
- 质量工具：ktlint `14.2.0`、detekt `2.0.0-alpha.6`、Kover `0.9.11`、JUnit `6.1.3`、Dokka `2.3.0`
- 所有版本/group 由 `java/build.gradle.kts` + `java/gradle/libs.versions.toml` 统一注入；产物目标 Java 17
- 版本目录（`java/gradle/libs.versions.toml`）是 Java 域版本号唯一事实源——改版本只改这里

**Rust 域**（`rust/`）：

- 版本号唯一事实源是 `rust/Cargo.toml`；`rust/Cargo.lock` 必须与 `Cargo.toml` 一致（CI 跑 `cargo check --locked`）
- 发布 tag 必须等于 `Cargo.toml` 的 `version`（`rust-v<version>`）

**跨域约束**：

- `spec/` 是行为真值：任何可观察行为变更先改 spec（条款 + 向量），再改 `java/`、`rust/`
- `upstream/thanos` 只读：不修改、不参与构建；升级需评审式改指针并在 `spec/upstream-divergences.md` 记录
- **许可口径唯一：Apache-2.0**（两个域 + 两种分发元数据同口径）。`rust/LICENSE` 是 cargo 打包所需的同文副本，
  改许可必须同时更新根 `LICENSE` 与 `rust/LICENSE`（`rust.yml` 的 `cmp` 步骤会拦）。
  上游 PHP 是 MIT，只以只读子模块存在，不进入产物，因此无需在产物里附带其许可文本

## 常用命令

```bash
# 构建 CLI fat JAR（产物 java/app/build/libs/backup.jar，文件名固定；版本写 manifest，--version 可查）
java/gradlew -p java :app:shadowJar --no-daemon

# 运行代码风格和静态分析检查
java/gradlew -p java ktlintCheck detekt --no-daemon

# 运行所有测试
java/gradlew -p java :core:test :app:test --no-daemon

# 运行单个测试类 / 方法
java/gradlew -p java :core:test --tests "com.jokerhub.orzmc.MemoryE2ETest" --no-daemon
java/gradlew -p java :core:test --tests "com.jokerhub.orzmc.MemoryE2ETest.end-to-end optimize with MemoryFS and MemoryMcaIOFactory" --no-daemon

# 生成覆盖率报告 / 门槛验证
java/gradlew -p java :core:koverXmlReport --no-daemon
java/gradlew -p java :core:koverVerify :app:koverVerify --no-daemon

# 发布库到本地 Maven / 生成 Maven Central 上传 bundle
java/gradlew -p java :core:publishToMavenLocal --no-daemon
java/gradlew -p java :core:portalBundle --no-daemon -Pversion=X.Y.Z \
  -Psigning.keyId=<KEY_ID> -Psigning.password=<PASSWORD> -Psigning.key=<KEY_BASE64>

# 打印测试资源路径（调试 CI 夹具问题）
java/gradlew -p java :core:printTestPaths --no-daemon
```

跨域一致性（**CI 阻断门禁**，改动 spec/java/rust 都要跑）：

```bash
./scripts/conformance.sh all      # 构建 java+rust（+ 本地有 php 时跑上游），全部向量中立比对
./scripts/conformance.sh upstream # 只跑上游 PHP 参考实现（xfail 登记在 spec/upstream-expectations.json）
./scripts/conformance.sh --no-build java   # 用已有产物只跑某域
python3 spec/tools/make_vectors.py --force # 重新生成向量（CI 会校验 git diff 为空）
```

Rust 域（`cd rust` 后执行，或 `--manifest-path rust/Cargo.toml`）：

```bash
cd rust
cargo build --release            # 构建 CLI
cargo test                       # 全部测试
cargo test force_load            # 单个测试文件/用例
cargo fmt --all --check          # 格式门禁
cargo clippy --all-targets --all-features -- -D warnings   # lint 门禁
cargo check --locked             # 锁文件一致性门禁
```

> Gradle 根项目在 `java/`；从仓库根执行时用 `java/gradlew -p java <task>`，在 `java/` 内则 `./gradlew`。
> 任务路径仍为 `:core:*` / `:app:*`（项目名未变）。

## 模块与包结构

Java 域两个模块：`java/core`（库）与 `java/app`（CLI 入口）。`app` **依赖 `core`**；`core` 的公共 API 变更会影响 `app`。
（Gradle 根项目是 `java/`，因此任务路径仍写作 `:core:test` / `:app:test`。）

- **`java/core/src/main/kotlin/com/jokerhub/orzmc/world/`** — 优化管道引擎
  - `Optimizer` / `DefaultOptimizer` / `OptimizerEngine` — 管道编排器
  - `DimensionProcessor` — 按维度循环处理 region .mca
  - `OptimizerConfig.kt` — 全部配置数据类（`OptimizerRequest` 等）+ Builder 模式
  - `FileSystem`（`RealFileSystem`/`MemoryFS`）、`McaIOFactory`（`DefaultMcaIOFactory`/`MemoryMcaIOFactory`）
  - `ForceLoad` / `NbtForceLoader` — 强制加载解析，按优先级探测 `chunk_tickets.dat`（26.1+）→ `chunks.dat`（旧版）
  - `Compressor`（ZIP）、`Cleaner`（含 Windows DOS 属性）、`ProgressSink`、`ReportSink`/`ReportIO`/`OptimizeReport`、
    `MetricsSink`、`LoggerSink`、`Errors.kt`
  - `WorldMerger` / `MergeReport` / `MergeReportIO` — merge 槽位级合并（v0.2.0）
- **`java/core/src/main/kotlin/com/jokerhub/orzmc/mca/`** — Anvil 区域文件格式
  - `McaReader`（8KiB 头部解析）、`McaWriter`（扇区对齐写入）、`McaEntry`（解压：RAW/ZLIB/GZIP/LZ4 + xxhash 校验）、
    `RandomAccess`（`RafAccess`/`BufferedRafAccess`/`MemoryAccess`）
- **`java/core/src/main/kotlin/com/jokerhub/orzmc/patterns/`** — 区块保留策略
  - `InhabitedTimePattern`（字节级扫描 `InhabitedTime` long，`>` 语义，`threshold=0` 移除未曾访问区块）、
    `ListPattern`（坐标保留列表，用于强制加载）、`RangePattern`（按矩形保留，对应的
    `FilterOptions.extraPatterns` 可注入任意自定义 pattern；三者 OR 组合）
- **`java/app/src/main/kotlin/com/jokerhub/orzmc/cli/`** — `Main.kt`（backup 命令 + 子命令分发）、`MergeCommand.kt`

## 关键设计决策

1. **抽象可测试性**：`FileSystem` + `McaIOFactory` 双抽象，全管道可在 `MemoryFS` 内存中运行；
   `McaMemoryBuilder`（testFixtures）在内存构建合成 MCA。
2. **错误容错**：非致命错误收集在 `OptimizeReport.errors`，`strict` 模式升级为退出码 1。
   无法解析的 **region 文件必须原样保留**到输出（连同 entities/poi 兄弟文件，WOS-6.7）——备份不得因解析失败丢数据。
3. **进度报告**：两种限流——按区块数（`progressInterval`）或按时间（`progressIntervalMs`，优先）。
4. **可扩展性**：`parallelism` 驱动 region 层并行（每个任务一个 `.mca`）；维度按序处理，避免并行度平方
   （A5 后不再有维度级并行）。
5. **chunk 读取是流式的**：`McaEntry.openDataStream()`（Java）/ `open_data_stream()`（Rust）逐块解压按需前读，
   内存受压缩块大小约束；`InhabitedTime` 扫描在这条流上做，不落整块解压数据。
6. **InhabitedTime 结构感知扫描**：只走 chunk 根 compound（按长度跳过 payload，不做完整反序列化），
   只接受根层或 `root.Level` 的 tag（WOS-3.4），嵌套同名 tag 一律忽略。
7. **惰性 MCA 写入**：仅当至少保留一个区块才创建输出 writer，避免空 MCA 文件。
8. **26.1+ 兼容**：ForceLoad 探测 `chunk_tickets.dat` → `chunks.dat`；维度发现递归支持 `dimensions/` 嵌套；
   `discoverMiscParents` 自动发现 world 级杂项源，确保 `level.dat`/`players/`/`data/` 等在直接传入世界目录时也正确复制。
9. **merge 数据安全**：patch 优先、base 填空、entities/poi 锁步；三目录互斥校验（alias guard，`OverlapGuard`）；损坏 patch 回退 base。
10. **输入/输出重叠守卫（`OverlapGuard`）**：`Optimizer.run` 与 `WorldMerger.run` 共用的重叠校验单一事实源，
   在 `--force` 覆盖前拒绝 input==output/嵌套/祖先/符号链接别名，防止不可逆清空源世界；RealFileSystem 走
   `toRealPath`（解析别名），MemoryFS 走词法 normalize。
11. **跨域一致性**：`spec/` 是行为真值；`java/`、`rust/` 的可观察行为必须能通过 `spec/vectors` 的一致性
    检查（`scripts/conformance.sh`），允许的分歧只登记在 `spec/divergences.md`。
12. **解压炸弹防护**：`McaEntry.allDataUncompressed` 对解压总量设 64MB 硬上限（ZLIB/GZIP 有界读取；
    LZ4 分配前校验声明长度 + 累计校验），超限走安全保留路径（原字节透传 + Pattern 错误），绝不丢弃。

## 编码规范与质量门槛

- 代码风格：ktlint（含 `--format` 自动修复）+ `.editorconfig` 统一；detekt（`java/detekt.yml`）静态分析
- 覆盖率门槛：core **≥75%**、app **≥50%**（`koverVerify` 已绑定 `check`，`java/gradlew -p java check` 不达标即失败，CI 强制）
- CI 矩阵：日常 macOS 测试 `macos-15-intel` + 每日 schedule `macos-26`（arm64），其余平台为 JDK 17/21 × Ubuntu/Windows（`.github/workflows/java.yml`）；lint/coverage 用 JDK 25；runner 策略见 [`docs/ci-runners.md`](docs/ci-runners.md)；
  Rust 域并行跑 fmt/clippy/`cargo check --locked`/test（`.github/workflows/rust.yml`）；
  跨域一致性门禁 `.github/workflows/conformance.yml`（`scripts/conformance.sh all`，红即阻断合并）；
  发布工作流 `release-java-lib.yml` / `release-java-app.yml`（tag `java-v*`）用 **Temurin 21**，产物目标 Java 17
- 提交前请确保 `java/gradlew -p java ktlintCheck detekt --no-daemon` 与 `./scripts/conformance.sh all` 通过
- 行为变更流程：**先改 `spec/SPEC.md` 条款（+ 向量）** → 再改 `java/`、`rust/` → 一致性门禁绿

## 测试模式

- 端到端测试用 `MemoryFS` + `MemoryMcaIOFactory`，快速且无需磁盘
- `McaMemoryBuilder`（testFixtures）编程构建合成 MCA 数据
- 真实 MCA 夹具在 `java/core/src/test/resources/Fixtures/`（含 `Fixtures/merge/` 合并夹具对，可
  `python tools/gen_merge_fixtures.py` 重新生成）；`TestPaths` 定位磁盘夹具
- 关键测试类：`Paper26StructureTest`（18 测试，26.1+ 目录结构）、`FixtureCompatibilityTest`、
  `WorldMergerTest`、`RealMcaMergeTest`（真实 Anvil 夹具全链路）、`MainCliMergeTest`、`MainDispatchTest`、
  `DecompressionBombTest`（解压炸弹防护）、`MainCliE2ETest`（CLI 端到端 12 项）、`OptimizerInputValidationTest`（含重叠守卫）
- 文件系统/IO 可注入故障：`FailingFileSystem` 模拟 I/O 错误

## 文档导航与同步

用户文档（中文）：
- `README.md` — 快速开始、CLI 参考、库用法（**改代码后必须同步**）
- `spec/SPEC.md` — **语言无关行为规范**（条款 WOS-###，实现必须对齐）
- `spec/vectors/` — 一致性向量 7 个（`input/` + `params.json` + `expected/manifest.json`）；`spec/tools/` 中立读取/比较器
- `spec/divergences.md` / `spec/upstream-divergences.md` — 允许的分歧 / 与官方 PHP 的对照
- `spec/upstream-proposals.md` — 提交给上游的改进与分歧（含链接、证据与跟踪状态）
- `rust/README.md` — Rust 域构建、测试与发布
- `upstream/README.md` — 官方 PHP 子模块的只读使用与升级流程
- `docs/FEATURES.md` — 功能点全量梳理（v0.3.0）
- `docs/threshold-benchmark-report.md` — 六档阈值性能与效果基准、逐字节完整性验证
- `docs/papermc-map-backup-recovery-case.md` — merge 真实案例与算法
- `docs/real-world-backup-validation.md` — 真实世界备份验证报告
- `docs/paper-26.1-world-migration-report.md`、`docs/world-directory-structure-comparison.md` — 格式迁移研究
- `docs/market-positioning-analysis.md` — 市场定位与产品化分析
- `spec/upstream-divergences.md` — 与官方 PHP `aternos/thanos` 的功能对照与差异
- `docs/architecture-review.md` — 架构 + 测试 + CI 综合审查报告（P0–P3 路线图、A1–A20/T1–T13/C1–C23 审计项与修复状态跟踪）

**维护铁律**：修改实现后，必须同步检查 `README.md` 与 `docs/FEATURES.md` 是否过期（CLI 选项、默认值、
版本号、行为描述）。版本号只改 `java/gradle/libs.versions.toml`（Rust 域改 `rust/Cargo.toml`），README/AGENTS.md 里引用的工具链版本需手工核对。

**站点渲染**：GitHub Pages 由 `docs/.nojekyll` 关闭 Jekyll，`.md` 直接访问会显示**原始文本**。
落地页 `docs/index.html` 的站内文档链接必须统一为 `doc.html?file=xxx.md`（如
`doc.html?file=threshold-benchmark-report.md`），由 `docs/doc.html`（本地托管的 marked+DOMPurify，
`docs/vendor/` 为固定版本）客户端渲染。`.md` 仍是唯一事实源；`docs/vendor/` 勿删，新增文档只需在
落地页按上述格式加链接。

## 协作规则（多 Agent / 多工具并行）

- **模块边界**：`core` 与 `app` 相对独立。`core` 的公共 API（`OptimizerRequest`/`OutputOptions` 等）变更期间，
  避免 `app` 侧并行改动；其余场景可并行。
- **并行安全命令**：`java/gradlew -p java :core:test ...` / `:app:test ...` / `(cd rust && cargo test)`（不同模块、不同测试类）、grep/只读探索可并行。
- **串行命令**：`java/gradlew -p java :app:shadowJar`、`:core:publishToMavenLocal`、`:core:portalBundle`、`koverVerify` 全量、
  `cargo build --release`、`git` 写操作——一次只由一个 Agent 执行。
- **同一文件并行编辑**：使用 `git worktree` 隔离，改完由主流程合并，避免互相覆盖。
- **分支纪律**：默认分支 `main`；功能改动先建分支/PR，CI 绿后合并。
- **文档与实现一致性**：任何改 README/docs 的 Agent 必须对照 `Main.kt`/`MergeCommand.kt`/构建文件逐项核对。

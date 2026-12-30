# CI macOS Runner 策略（OrzMCBackup）

> **状态**：现行｜**最后更新**：2026-12-30
> 适用范围：`.github/workflows/java.yml`、`.github/workflows/rust.yml`、`.github/workflows/release-rust.yml`。

- **日常 PR / push 的 macOS 测试固定 `macos-15-intel`**（标准 Intel 池，独立于紧缺 arm64 池，
  避开 `macos-26-intel` 已知偶发挂死 `actions/runner-images#15596`）。
- **`java.yml`**：required check `macos-tests (17)` 名称不变；日常用 `macos-15-intel`，
  每日 22:17 UTC `schedule` 只在 `macos-26`（arm64）重跑 `macos-tests`（其余平台 job 在
  schedule 上跳过，避免重复占资源）。
- **`rust.yml`**：日常 macOS 用 `macos-15-intel`；每日 22:23 UTC `schedule` 在
  `macos-26`（arm64）完整重跑。
- **`release-rust.yml`**：macOS 构建固定主架构稳定标签 `macos-26`（arm64 原生 + x86_64
  交叉编译）；`workflow_dispatch` 新增 `macos_runner` 覆盖输入（默认 `macos-26`，可切 `macos-15`）。
- 依据：`actions/runner-images#15291`、`actions/runner#4833`；`macos-15` 系列
  **2027-08-02 开始弃用、2027-11-29 停止支持**（`#15456`），届时评估切回 `macos-26-intel`。
- 所有标签显式写版本，不再使用 `macos-latest`。**回退**：把 `java.yml` / `rust.yml` 的
  macOS `runs-on`/矩阵表达式改回 `macos-latest` 或 `macos-15-intel` 并移除 `schedule`；
  `release-rust.yml` 用 `macos_runner=macos-15` 或改回默认即可。

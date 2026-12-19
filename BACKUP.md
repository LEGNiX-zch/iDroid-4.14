# 备份（backup-2026-12-19）

iDroid 在这台 Redmi 21091116AC（MT6833P，Mali-G57 MC2，Android 13，内核 4.14.186）上的整套备份，
在 [release backup-2026-12-19](https://github.com/LEGNiX-zch/iDroid-4.14/releases/tag/backup-2026-12-19)：

| 文件 | 内容 |
| --- | --- |
| `iDroid-v010-panvk.apk` | v0.10 + 4.14 补丁 + PanVK + 官方 Metal 组件，versionCode 430，可覆盖安装 |
| `iDroid-v0.7-compat.apk` | 最早的可用放行版 |
| `iDroid-v0.7-rollback-427.apk` | 回滚版（versionCode 427） |
| `PPSSPP-iOS-v2.0.1.ipa` / `Delta_1_6.ipa` | 两个开源模拟器 |
| `idroid-logs-20261218.zip` | 日志（gpu-host.log 里能看到 PanVK 被接受） |
| `iDroid-docs-backup.zip` | 进度备忘、周记、兼容性检测 |
| `README-beifen.md` | 恢复步骤与已知限制 |

本仓库还保留：`kernel/vm.cpp`（4.14 的 MAP_FIXED_NOREPLACE 回退）、`vm-414.patch`、
`PR.md`（给上游的描述）、`.github/workflows/build-apk.yml`（GitHub Actions 构建，手动触发，输入 v0.10）。

注意：iDroid 已从手机上卸载，iOS 固件（约 11 GB）随之丢失；重新安装后需再次下载。
App Store 的“无法连接”是上游已知问题（#210），Safari 在 v0.10 + PanVK 下已能正常显示。

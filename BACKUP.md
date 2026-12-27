# 备份与安装包

## 当前版：v0.12 兼容版

[release v0.12-4.14](https://github.com/LEGNiX-zch/iDroid-4.14/releases/tag/v0.12-4.14)：

| 文件 | 内容 |
| --- | --- |
| `iDroid-v0.12-compat.apk` | 官方 v0.12.0 + 4.14 补丁的 ikernel，versionCode 1499，同证书签的自编包 |
| `ikernel-v0.12.0-4.14` | 该 APK 里换进去的 ikernel（arm64，静态） |

同一份 APK 也放在私有仓库 `backup` 的
[release `idroid-v0.12-2026-12-26`](https://github.com/LEGNiX-zch/backup/releases/tag/idroid-v0.12-2026-12-26)。

## 旧版备份

[release backup-2026-12-19](https://github.com/LEGNiX-zch/iDroid-4.14/releases/tag/backup-2026-12-19)：

| 文件 | 内容 |
| --- | --- |
| `iDroid-v010-panvk.apk` | v0.10 + 4.14 补丁 + PanVK + 官方 Metal 组件，versionCode 430 |
| `iDroid-v0.7-compat.apk` | 最早的可用放行版 |
| `iDroid-v0.7-rollback-427.apk` | 回滚版（versionCode 427） |
| `PPSSPP-iOS-v2.0.1.ipa` / `Delta_1_6.ipa` | 两个开源模拟器 |
| `idroid-logs-20261218.zip` | 日志（gpu-host.log 里能看到 PanVK 被接受） |
| `iDroid-docs-backup.zip` | 进度备忘、周记、兼容性检测 |
| `README-beifen.md` | 恢复步骤与已知限制 |

## 说明

- 底层改动见 `kernel/vm.cpp` / `vm-414.patch`；`PR.md` 是给上游的描述。
- 构建：`.github/workflows/build-apk.yml`，手动触发，默认 `v0.12.0`，只编 ikernel。
- 装好后首次启动要下载约 10.8 GB 固件。
- App Store 的“无法连接”是上游已知问题（#210）；Sileo/插件在上游仍是实验功能。
- 如果卸载，固件也会一起删掉，重新安装需要重新下载。

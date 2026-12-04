# ShizukuRunner

一个体积很小的 Android 工具：借助 [Shizuku](https://github.com/RikkaApps/Shizuku)，在手机上直接以 `shell`（Shizuku 以 root 启动时则是 `root`）权限运行命令，不用连电脑。可以把常用命令存成列表，点一下就执行。

<!-- TODO: 放几张截图，例如：
<p align="center">
  <img src="docs/screenshot_main.png" width="240" />
  <img src="docs/screenshot_exec.png" width="240" />
</p>
-->

## 功能

- **命令收藏**：默认 10 个槽位，每个槽位保存一条命令（标题 + 内容）
  - 点击槽位：编辑
  - 长按槽位：把命令复制到剪贴板
  - 点击槽位右侧的运行按钮：执行
- **一次性运行**：单击主界面标题上的猫猫图标，切换到"输入即执行"模式，再点一次切回列表
- **执行结果**：实时显示标准输出与错误输出（错误为红色），结束后显示返回值和执行用时
- **Shizuku 状态**：标题处的两个按钮分别显示 Shizuku 是否运行、本应用是否已获授权，点击任意一个即可刷新
- **设置**（长按猫猫图标打开使用帮助，再点"设置"）
  - 不在最近任务中显示（默认开启）
  - 开启 50 格命令栏（重启应用后生效）
- **完全离线**：不申请任何网络权限，不收集数据；命令保存在应用私有存储中

## 环境要求

- Android 6.0（API 23）及以上
- 设备上已安装并**启动** [Shizuku](https://shizuku.rikka.app/)（无线调试、ADB 或 root 方式均可），并在本应用首次打开时授予权限

## 使用方法

1. 启动 Shizuku
2. 打开本应用，按提示授予 Shizuku 权限（标题处显示"已运行 / 已授权"即就绪）
3. 点击一个空槽位的"+"，填写命令标题和内容（例如 `ls -l`），点"完成"
4. 点击该槽位的运行按钮，查看输出；在结果窗口按回车可关闭
5. 想临时跑一条命令：单击猫猫图标，在底部输入框输入后点击执行按钮（或按回车）

> 如果 Shizuku 由 root 启动，命令同样以 root 权限执行，请谨慎操作。

## 已知问题

- **"将 root 权限降至 shell"选项目前不会真正生效。** 该选项依赖一个名为 `libchid.so` 的原生程序，但本仓库没有包含它；缺少时命令会回退为按 Shizuku 的原权限直接执行（root 启动的 Shizuku 下仍是 root），而界面仍会显示"已将 root 降权至 shell"的提示。
- 输出区域累计超过约 2000 个字符后会停止继续显示，较长的输出会被截断。

## 从源码构建

环境：JDK 11，Android SDK（compileSdk 32）。

```bash
git clone https://github.com/<你的用户名>/<仓库名>.git
cd <仓库名>
./gradlew assembleDebug
```

APK 输出在 `app/build/outputs/apk/debug/`。

也可以直接用仓库自带的 GitHub Actions：进入 **Actions → Build ShizukuRunner APK → Run workflow**（推送到 `main` 分支时也会自动触发），构建完成后在运行记录的 Artifacts 中下载 `ShizukuRunner-debug-apk`。

> 构建产物是 debug 签名。若手机上已安装由其他密钥签名的同包名版本，需要先卸载旧版才能安装。发布 release 版本请使用你自己的签名密钥，且不要把密钥提交到仓库。

| 项目 | 值 |
| --- | --- |
| 包名 | `com.shizuku.uninstaller` |
| minSdk / targetSdk / compileSdk | 23 / 32 / 32 |
| Android Gradle Plugin | 7.0.4（Gradle 7.0.2） |
| 依赖 | `dev.rikka.shizuku:api` / `provider` 12.2.0 |

## 免责声明

本应用会以 `shell` 或 `root` 权限执行你输入的任意命令。错误的命令可能导致数据丢失或系统异常，请在理解命令作用后再运行，使用风险自负。

## 贡献

欢迎提交 Issue 和 Pull Request。


<!-- TODO: 添加 LICENSE 文件并修改下面一行。若你不是原作者，请先确认原项目的许可或获得作者同意。 -->

## 致谢

<!-- 如果你就是原作者，请删除第一条 -->
- 原项目 [WuDi-ZhanShen/ShizukuRunner](https://github.com/WuDi-ZhanShen/ShizukuRunner)
- [Shizuku](https://github.com/RikkaApps/Shizuku) 与 [Shizuku-API](https://github.com/RikkaApps/Shizuku-API) — RikkaApps

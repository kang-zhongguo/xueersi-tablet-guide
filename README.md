# 学而思学习机（TAL 学习平板）生态适配指南

> 记录学而思学习机平板（TALIH-PD3P，联发科 MT8786，Android 13 定制 ROM）的破解/适配过程。
> 仅用于个人设备的个人研究学习，请遵守当地法律法规，风险自负。

## 设备信息

- 型号：TALIH-PD3P（学而思学习机）
- SoC：MediaTek MT8786（支持 MTK BROM 模式）
- 系统：Android 13，TAL 深度定制 ROM（`com.tal.pad.launcher`）

## TAL ROM 的限制清单

| 限制 | 表现 | 绕过 |
|---|---|---|
| `adb install` 被拒 | `INSTALL_FAILED_TAL_RESTRICTED` | Shizuku + InstallerX（见下） |
| 系统设置部分入口被劫持 | 应用详情跳转到 `XpadAppMetaDetailActivity` | `adb shell am start` 直接拉起 |
| GBoard 中文输入法污染输入 | `input text` 的 `.` 变 `。` | `adb shell ime set com.android.inputmethod.latin/.LatinIME` |
| HOME 角色被 TAL 桌面抢回 | 按 HOME 回到学而思桌面 | `cmd role add-role-holder --user 0 android.app.role.HOME <pkg>`（会被抢回，临时用） |
| 快捷方式 API 无效 | TAL 桌面不响应标准快捷方式 | 用第三方桌面（Apex）或 GBox 直启 Activity |

## 安装任意 APK：Shizuku + InstallerX

1. 平板装 Shizuku（moe.shizuku.privileged.api），`adb shell sh /storage/emulated/0/Android/data/moe.shizuku.privileged.api/start.sh` 启动（或无线调试方式）。
2. 装 InstallerX Revived（`com.rosan.installer.x.revived`），授权走 Shizuku。
3. `adb push xxx.apk /sdcard/Download/`，用 InstallerX 打开安装。
4. 原理：InstallerX 借用系统白名单安装器身份 `com.tal.pad.znxxservice` 调用 `pm install`，绕过 TAL 的安装来源白名单校验。

## GBox 虚拟环境（装 Google 生态）

GBox 内置预设包（`assets/preset_apps/`）：Google Play 商店、microG GMS、MGC、helper，按需自动安装。

- **免补丁直接拉起虚拟应用**（不经过 GBox 主页，绕过图标权限拦截）：
  ```bash
  adb shell am start -n com.gbox.android/.activities.ShortcutLaunchAppActivity --es package_name com.android.vending
  adb shell am start -n com.gbox.android/.activities.ShortcutLaunchAppActivity --es package_name com.android.chrome
  ```
- 桌面快捷方式：用「创建快捷方式」类应用指向 `com.gbox.android/.activities.ShortcutLaunchAppActivity` + Extra `package_name=<目标包名>`，在 Apex 桌面上生成真图标。
- ⚠️ **不要用 adb restore 恢复 GBox 数据到改签名版本**：Android 框架恢复时校验签名（`Restore manifest signatures do not match`），必然拒收。
- ⚠️ GBox 虚拟环境没有 Android Keystore，依赖 Keystore 的功能（Chrome 的 Google 登录设备验证等）会失败。
- GBox 修改版（权限绕过 + 主页 Play 条目强制显示）见私有仓库 `gbox-enhanced`。

## microG 配置（原生环境 Google 服务）

- 包名：`app.revanced.android.gms`（microG RE）
- 需开启：设备注册、云消息传递、设备认证（SafetyNet/DroidGuard，部分应用仍可能不通过）
- 推荐给 microG 和相关应用放开后台限制：
  ```bash
  adb shell cmd deviceidle whitelist +<pkg>
  adb shell appops set <pkg> RUN_IN_BACKGROUND allow
  adb shell appops set <pkg> RUN_ANY_IN_BACKGROUND allow
  ```

## MTK Root（待更新）

- 工具：[mtkclient](https://github.com/bkerler/mtkclient)（BROM 漏洞利用，无需 BL 解锁）
- 计划：`mtk rl` 全盘备份 → `mtk da vbmeta 3` + 修补 boot → 不清数据 root
- 进度：见仓库后续更新

## 常用命令速查

```bash
# 查当前前台应用
adb shell "dumpsys activity activities | grep topResumed"

# UI 状态导出（自动化好用）
adb shell uiautomator dump /data/local/tmp/ui.xml && adb pull /data/local/tmp/ui.xml

# 恢复 AOSP 英文输入法（防中文标点污染）
adb shell ime set com.android.inputmethod.latin/.LatinIME

# 切默认桌面
adb shell cmd role add-role-holder --user 0 android.app.role.HOME com.tal.pad.launcher
```

## 免责声明

本文档仅记录个人设备的使用经验，不含任何专有固件/应用分发。所有操作请自行承担风险。

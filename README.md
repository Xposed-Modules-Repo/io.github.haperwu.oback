# OBack

**ColorOS 手势条「mBack」增强** —— 轻触返回、双击 / 按压 / 长按回桌面，四类动作均可自定义（含自定义 Shell 命令）。
基于 **Xposed API 102（libxposed）**，**仅面向 ColorOS**。

OBack 接管 ColorOS 系统 UI 里的手势条（导航条手柄），把原本只有「点手柄 = 返回、从底部上滑 = 回桌面」
的交互扩展成可配置的四类动作，行为接近魅族 mBack。

| 项目 | 内容 |
|------|------|
| 应用 ID | `io.github.haperwu.oback` |
| 版本 | 1.4.0（versionCode 5） |
| 最低框架 | LSPosed 2.x，需支持 **Xposed API 102** |
| 最低系统 | Android 8.0（minSdk 26） |
| 适用 ROM | **ColorOS**（非 ColorOS 自动跳过 Hook，空操作不崩溃） |
| 权限 | Root（LSPosed 本身需要） |
| 源码 | <https://github.com/HaperWu/oback> |
| 许可 | MIT |

---

## 1. 功能

在手势条上：

| 手势 | 默认动作 | 说明 |
|------|----------|------|
| 轻触（单击）手势条 | **返回** | 与原生一致 |
| 双击手势条 | **回桌面** | 双击判定窗口内第二次点按触发 |
| 按压手势条（短按保持后松开） | **回桌面** | 按压判定时长可配 |
| 长按手势条 | **回桌面** | 到达系统长按阈值即触发 |

所有动作都可在设置页里改（含「不执行」与「自定义 Shell」），另有：

- **总开关** —— 关闭后完全不接管手势，系统行为与原生一致；
- **震动反馈** —— 动作触发时给触感反馈；
- **防误触** —— 多点触控 / 通知栏展开 / 左右边缘侧滑时取消手势；
- **避免触摸穿透** —— 点按手势条不再穿透到下层应用（ColorOS 手势模式下原生会穿透）；
- **手势条触摸光晕** —— 按住手势条时显示一圈白色光晕；
- **自定义 Shell 动作** —— 轻触 / 双击 / 按压 / 长按均可绑定一条 shell 命令，在 SystemUI 进程内执行（1.4.0 新增）；
- **隐藏桌面图标** —— 把 OBack 自己的图标从桌面与应用抽屉里隐藏，模块照常工作，不再需要 launcher 作用域（1.4.0 新增）；
- **调试日志** —— 输出 `OBack` TAG 详细日志。

---

## 2. 安装

1. **下载安装**：从本仓库 [Releases](https://github.com/Xposed-Modules-Repo/io.github.haperwu.oback/releases) 下载
   `oback-1.7.3-release.apk`，安装到手机。

   ```bash
   adb install -r oback-1.7.3-release.apk
   ```

   > 1.3.0 起使用正式自签证书（证书 SHA-256 `a155e336e9987120dfc0302a487e33fe7a5e0e23de8eb65bfefe2beb2b23a390`），
   > 1.3.0 → 1.4.0 签名一致，可直接覆盖升级。

2. **LSPosed 中启用**：打开 LSPosed 管理器 →「模块」→ 勾选 **OBack** → 进入作用域设置：

   | 作用域 | 是否需要 | 原因 |
   |--------|----------|------|
   | **系统 UI `com.android.systemui`** | ✅ 必需 | 全部手势逻辑都在系统 UI 进程内 |
   | **系统框架 `system`** | ✅ 建议 | Android 17(SDK 37) 起系统会吞掉带 `FLAG_FALLBACK` 的 BACK 事件，需要装 QuickBack 绕过，「轻触返回」才生效 |
   | **系统内核 `android`** | 🟡 可选 | 与「系统框架」等价，勾哪个都行 |

   > 想省事可以只勾「系统 UI」；若机型是 Android 17+ 且「轻触返回」无效，请补勾「系统框架」。

3. **重启作用域进程**（任选其一）：

   ```bash
   adb shell su -c "killall com.android.systemui"   # 重启系统 UI（约 12 秒恢复，比重启整机快）
   adb shell su -c "killall com.android.launcher"   # 需要时重启桌面
   # 或直接重启整机：adb reboot
   ```

4. **打开设置页**：

   ```bash
   adb shell am start -n io.github.haperwu.oback/.ui.ConfigActivity
   ```

   （或在 LSPosed 模块列表里点「打开」。）

---

## 3. 确认生效

```bash
adb logcat -s OBack
```

正常会看到：

```
I OBack: OBack loaded: framework=LSPosed version=2.2.1 api=102 process=com.android.systemui
I OBack: ColorOS SystemUI detected, installing OBack hooks
I OBack: hook ok: mback.handle.handleValidTouchEvent
I OBack: hook ok: mback.window.dispatchTouchEvent
I OBack: hook ok: mback.nav.setWindowVisible
```

手势触发时：

```
D OBack: down source=HANDLE handle=OplusNavigationHandle
I OBack: up source=HANDLE duration=0 gestureDown=... cancelled=false long=false
I OBack: action=BACK kind=0                       # 单击 → 返回
I OBack: key injected: 4                           # KEYCODE_BACK
I OBack: classify duration=250 pressThreshold=200 longPressTimeout=400
I OBack: action=HOME kind=2                       # 按压 250ms → 回桌面
I OBack: double tap                                # 双击
```

真机复现（屏幕 1080x2376，手柄约在 x≈540, y≈2340）：

```bash
adb shell input tap 540 2340                                        # 轻触 → 返回
adb shell input tap 540 2340 && adb shell input tap 540 2340        # 双击 → 回桌面
adb shell input swipe 540 2340 540 2340 250                         # 按压 250ms → 回桌面
adb shell input swipe 540 2340 540 2340 900                         # 长按 900ms → 回桌面
```

---

## 4. 配置项

设置页（`io.github.haperwu.oback/.ui.ConfigActivity`）→ 存储于设备保护存储的 `SharedPreferences("settings")`，
由被 Hook 的进程（SystemUI）通过**三条通道**读取：libxposed `getRemotePreferences("oback_settings")`、
`content://io.github.haperwu.oback.settings` Provider、广播 `io.github.haperwu.oback.action.CONFIG_CHANGED`（任一可用即可，改配置即时生效）。

| 配置 key | 界面名称 | 默认值 | 说明 |
|----------|----------|--------|------|
| `mback_enabled` | 启用 mBack | `true` | 总开关；关闭后完全恢复原生行为 |
| `mback_action_tap` | 轻触手势条 | `1` 返回 | 0 不执行 / 1 返回 / 2 回桌面 / 3 最近任务 |
| `mback_action_double_tap` | 双击手势条 | `2` 回桌面 | 双击动作 |
| `mback_action_press` | 按压手势条 | `2` 回桌面 | 按压（保持后松开）动作 |
| `mback_action_long_press` | 长按手势条 | `2` 回桌面 | 长按（到阈值即触发）动作 |
| `mback_double_tap_interval_ms` | 双击判定窗口 | `250` ms | 100~600，步进 50；调小更灵敏但更易误判 |
| `mback_press_threshold_ms` | 按压判定时长 | `200` ms | 80~500，步进 20；小于该时长的点按算「轻触」 |
| `mback_band_padding_dp` | 命中区域容差 | `8` dp | 0~24，步进 2；手势条左右额外容差 |
| `mback_vibrate` | 震动反馈 | `true` | 动作触发时给触感反馈 |
| `mback_anti_misfire` | 防误触 | `true` | 严格命中区域，多点触控等场景取消手势 |
| `mback_prevent_touch_through` | 避免触摸穿透 | `true` | 点按手势条不再穿透到下层界面 |
| `mback_ripple_enabled` | 手势条触摸反馈 | `true` | 按住手势条时显示白色光晕 |
| `mback_cmd_tap` | 轻触 → 自定义命令 | 空 | 动作选 **自定义 Shell** 时执行的命令 |
| `mback_cmd_double_tap` | 双击 → 自定义命令 | 空 | 同上（双击） |
| `mback_cmd_press` | 按压 → 自定义命令 | 空 | 同上（按压） |
| `mback_cmd_long_press` | 长按 → 自定义命令 | 空 | 同上（长按） |
| `mback_hide_icon_enabled` | 隐藏 OBack 桌面图标 | `false` | 从桌面与应用抽屉隐藏 OBack 图标（模块照常工作） |
| `mback_log` | 调试日志 | `false` | 输出 `OBack` TAG 详细日志 |
| `oback_theme_style` | 设计风格 | `0` | `0` = Material 3，`1` = Miuix（设置页外观，可即时切换） |

> 单击与双击共用一次点按：默认先等 `mback_double_tap_interval_ms` 确认没有第二下，再执行单击动作；
> 把双击动作设为「不执行」时，单击立即生效（无延迟）。

### 设置页双主题

设置页提供 **Material 3**（`androidx.compose.material3` 1.5.0）与 **Miuix**（`top.yukonga.miuix.kmp` 0.9.5-rc01）
两套设计语言，在「外观 → 设计风格」里一键切换，界面即时重绘、**无需重启**。主题只影响设置页外观，与手势行为无关。

---

## 5. 已知限制

1. **仅 ColorOS**：依赖 `com.oplus.systemui.navigationbar.gesture.sidegesture.*` 等 ColorOS 专有类；
   原生 AOSP / HyperOS / One UI 等不会安装任何 Hook。
2. **不支持平板任务栏**（coloros-mod 里的平板任务栏 mBack 未移植）。
3. **Android 16(SDK 36)** 没有 `com.android.server.wm.QuickBackInputPolicy`，QuickBack 绕过会自动跳过
   （日志：`quickback bypass skipped: sdk=36 < 37`），「轻触返回」在 Android 16 上不受影响。
4. **coloros-mod 的多任务接管逻辑**未移植，改用注入 `KEYCODE_HOME` / `KEYCODE_BACK` 实现导航。
5. **单击动作有 0~600ms 延迟**（默认 250ms），因为要等双击窗口。
6. 快速连续拖动手势条（>20dp 位移）会被识别为「取消」。

---

## 6. 风险说明

- 本模块**注入系统 UI 进程**并劫持手势条事件，属于高敏感度修改；错误的 Hook 可能导致系统 UI 卡顿、
  无法解锁甚至开机循环。所有 Hook 都包在 `try/catch` 中并使用 `ExceptionMode.PROTECTIVE`，异常时自动放行原方法。
- 建议在 LSPosed 里**先只勾系统 UI** 测试，确认稳定后再加系统框架作用域。
- 出现异常时：关闭模块总开关 → 重启 `com.android.systemui` → 如仍异常，禁用 LSPosed 模块并重启。
- **不要与 coloros-mod 的 mBack 功能同时启用**，否则会出现两次动作冲突。
- 升级 ColorOS 大版本后厂商类/方法可能改名，模块会记录「hook 失败」日志并保持空操作，届时需更新适配。

---

## 7. 更新记录

### 1.4.0（versionCode 5）
- **自定义 Shell 动作**：轻触 / 双击 / 按压 / 长按都可绑定一条 shell 命令，命令在 SystemUI 进程里执行
  （`mback_cmd_tap` / `mback_cmd_double_tap` / `mback_cmd_press` / `mback_cmd_long_press`）。
- **隐藏 OBack 自己的桌面图标**：从桌面与应用抽屉里隐藏 OBack 图标，模块照常工作，不再需要 launcher 作用域
  （`mback_hide_icon_enabled`）。
- 主题切换行按新设计稿重做（Material 3 / Miuix 双主题即时切换）。

### 1.3.0（versionCode 4）
- 新增「手势条触摸反馈」：按住手势条时在条上显示一圈白色光晕（`mback_ripple_enabled`）。

## 8. 源码

完整源码、Hook 点分析与逐条排查记录：

<https://github.com/HaperWu/oback>

- 模块入口：`app/src/main/java/io/github/haperwu/oback/OBackModule.kt`
- 模块元信息：`app/src/main/resources/META-INF/xposed/module.prop`（`minApiVersion=102` / `targetApiVersion=102`）
- 作用域默认值：`app/src/main/resources/META-INF/xposed/scope.list`
- 设计风格双主题引擎：`app/src/main/java/io/github/haperwu/oback/ui/`（`md3/` 与 `miuix/` 两套同构界面）

## 9. License

MIT。本工程为独立实现，未复制其它项目源码。

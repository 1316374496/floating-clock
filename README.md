# 悬浮秒级时钟（小米 / 红米可用）

一个只做一件事的安卓小工具：**在屏幕最上层显示 时:分:秒，可以拖动，不拦截下层 App 的点击**（拖动区域除外）。用于抢券时看准整点秒数。

- 精确到秒（每 100 毫秒刷新一次显示）
- 可拖动到任意位置
- 点右上角 `×` 关闭，通知栏也能点回来关闭
- 无任何第三方依赖，不联网、不上传数据

> 按你的选择，本版本只有悬浮秒级时钟；没有倒计时、自动点击、锁屏显示功能。

---

## 一、浏览器在线打包 APK（无需安装开发环境）

原理：把源码传到 GitHub，由 GitHub Actions 在云端免费编译，你在网页上下载 APK。

### 第 1 步：建一个仓库

1. 打开 <https://github.com/new>，登录你的 GitHub 账号（没有就先注册，免费）。
2. `Repository name` 填：`floating-clock`
3. 勾选 **Public**（公开仓库的 Actions 免费）。
4. **不要**勾选 `Add a README file` 等任何初始化选项。
5. 点 **Create repository**。

### 第 2 步：上传源码

1. 把 `FloatingClock.zip` 解压，得到一个 `FloatingClock` 文件夹。
2. 在刚建好的仓库页面点 **Add file → Upload files**。
3. 把 `FloatingClock` 文件夹里的**全部内容**（`.github` 文件夹、`app` 文件夹、`build.gradle`、`settings.gradle`、`gradle.properties`、`README.md` 等）拖进上传区域。
   - ⚠️ 注意：拖进去后，网页上应该能看到 `.github/workflows/build-apk.yml` 和 `app/src/main/...` 这样的路径。**如果多了一层 `FloatingClock/` 目录，请点进去把它里面的内容移到根目录**，否则编译会找不到文件。
4. 页面底部点 **Commit changes**。

### 第 3 步：云端编译

1. 点仓库顶部的 **Actions** 标签。
2. 左侧选 **Build APK**，右侧点 **Run workflow** → 再点绿色的 **Run workflow** 按钮。
3. 等 3～8 分钟（首次会慢一些），刷新页面，直到这次运行显示绿色对勾 ✅。
   - 如果显示红色 ❌，点进去看日志，绝大多数情况是第 2 步的文件夹层级不对。

### 第 4 步：下载 APK

1. 点进这次绿色的运行记录。
2. 页面底部 **Artifacts** 区域，点 **floating-clock-apk** 下载 zip。
3. 解压 zip，得到 `app-debug.apk`。

### 第 5 步：装到小米手机

1. 把 `app-debug.apk` 通过微信文件传输助手、QQ 或数据线传到手机。
2. 在手机「文件管理」里点开它安装。
3. 如果提示「纯净模式 / 风险应用」，选 **仍要安装**，并允许「安装未知应用」权限。
4. 如果提示「应用未安装」，先卸载手机上同名的旧版本再装。

---

## 二、首次使用设置（关键，关系到会不会被系统杀掉）

1. 打开 App，点 **第 1 步：开启悬浮窗权限**，在系统设置里找到「悬浮秒级时钟」，打开 **显示在其他应用上层**。
2. 返回 App，点 **打开应用详情**：
   - **自启动**：允许
   - **省电策略**：无限制
3. 返回 App，点 **第 2 步：启动悬浮时钟**。App 会自动退出，屏幕上出现时钟。
4. 在「最近任务」界面把本 App 卡片**下拉锁定**，防止被一键清理。
5. 时钟可拖动；点右上角 `×` 关闭；通知栏点「悬浮时钟运行中」可回到设置页。

### 小米 / HyperOS 常见设置路径（版本不同名称略有差异）

- 悬浮窗权限：设置 → 应用设置 → 应用管理 → 悬浮秒级时钟 → 权限 → 显示在其他应用上层
- 自启动：设置 → 应用设置 → 授权管理 → 自启动管理
- 省电：设置 → 省电与电池 → 应用智能省电 → 悬浮秒级时钟 → 无限制
- 若弹出「后台弹出界面」「关联启动」等提示，全部允许

---

## 三、常见问题

| 问题 | 处理 |
| --- | --- |
| 编译失败红色 ❌ | 检查上传后的目录层级，必须有 `.github/workflows/build-apk.yml` 和 `app/build.gradle`；点开 Actions 日志看具体报错 |
| 手机上没看到时钟 | 确认已给「显示在其他应用上层」权限；确认点了「第 2 步：启动悬浮时钟」 |
| 用一会儿时钟消失 | 自启动打开、省电策略改无限制、最近任务锁定；部分系统升级后需重新授权 |
| 时间不准 | 手机开启「使用网络提供的时间」并同步一次 |
| 锁屏时看不到 | 此版本未做锁屏显示（按你的需求只做了悬浮窗） |
| 想改用本地打包 | 装 Android Studio，打开本工程，点 Build → Build APK(s)，产物在 `app/build/outputs/apk/debug/` |

---

## 四、工程结构

```
FloatingClock/
├── .github/workflows/build-apk.yml   # 云端自动编译配置
├── app/src/main/java/.../MainActivity.java          # 权限引导与启动
├── app/src/main/java/.../FloatingClockService.java  # 悬浮窗与秒级刷新
├── app/src/main/res/layout/                         # 界面布局
├── app/build.gradle
├── build.gradle
└── settings.gradle
```

包名：`com.example.floatclock`，最低支持 Android 8.0（API 26）。

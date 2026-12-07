# 末日余烬 · 安卓单机版工程

这是一个完整的 Android 工程：游戏页面打包在 APK 内部，**不联网、不需要浏览器、点开图标直接玩**。

- 入口：`app/src/main/assets/index.html`（就是完整的游戏）
- 外壳：`MainActivity.java`，用系统 WebView 全屏加载本地页面
- **没有申请 INTERNET 权限**，因此完全离线
- 横屏、沉浸式全屏、屏幕常亮
- 应用名「末日余烬」，图标已内置

> 说明：Android 上的独立游戏几乎都用系统 WebView 作为渲染层（它不是“浏览器 App”，而是系统运行时，类似游戏引擎）。用户看到的是一个独立图标，打开后没有地址栏、没有标签页。

---

## 方式一：用 Android Studio 打包（推荐）

1. 安装 Android Studio（自带 JDK 17 和 Android SDK）；
2. 打开 Android Studio → **Open**，选择本文件夹 `mobile-android`；
3. 等 Gradle 同步完成（第一次会下载依赖，需要联网）；
4. 菜单 **Build → Build Bundle(s) / APK(s) → Build APK(s)**；
5. 完成后点提示里的 **locate**，APK 在：
   `app/build/outputs/apk/debug/app-debug.apk`
6. 把这个 APK 发到手机安装即可（首次安装需允许“安装未知来源应用”）。

## 方式二：用 GitHub Actions 云端打包（没有 Android Studio 也行）

1. 注册 GitHub，新建一个仓库；
2. 把本文件夹里的所有文件上传到仓库（包括 `.github/workflows/build-apk.yml`）；
3. 打开仓库的 **Actions** 标签，等待 “Build APK” 跑完；
4. 在运行记录底部下载 **zombie-survival-apk**，解压得到 `app-debug.apk`。

工作流会自动安装 JDK 17、Android SDK 34 和 Gradle，无需本地环境。

---

## 想改东西

- **更新游戏内容**：替换 `app/src/main/assets/index.html`；
- **改应用名**：`app/src/main/res/values/strings.xml`；
- **改图标**：替换 `app/src/main/res/mipmap-*/ic_launcher.png`；
- **改横竖屏**：`AndroidManifest.xml` 里的 `android:screenOrientation`（横屏 `sensorLandscape`，竖屏 `sensorPortrait`）；
- **改包名**：`app/build.gradle` 的 `applicationId` 和 `namespace`，以及 Java 包路径。

## 注意

- 这是 debug 签名的 APK，可以直接安装，但不适合上架应用商店；上架需要正式签名和备案/资质。
- 部分手机的“纯净模式/安全检测”会拦截非应用商店安装，选择“继续安装”即可。
- 如果手机系统 WebView 版本过旧（Android 5 以下），可能无法运行。

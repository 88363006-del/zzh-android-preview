# 中臻汇·资产服务 — 安卓 APK 封装与预览说明

## 为什么需要 WebView 封装？
微信小程序原生代码（`.wxml` / `.wxss` / `wx.*` API）依赖微信客户端运行，不能直接变成安卓原生程序。本工程已将最新版 **中臻汇·资产服务** 小程序（红白主题、5 栏底部导航、珠海六大区域筛选、4 套参考标的与尽调摘要、税费按揭测算、预约看样、信息发布、登录/游客体验）完整同步为离线单页 `app/src/main/assets/index.html`，并封装为标准 **Android Studio WebView 壳工程**。

---

## 方式一：一键生成 `.apk` 安装包（推荐在 Android Studio 中打包）
1. 在 Mac 上安装并打开 **Android Studio**（自带 JDK 17 与 Android SDK）。
2. 选择 **Open**，打开本目录：
   `/Users/quhuiyan/Desktop/zhong/android-preview-app`
3. 等待顶部 Gradle 同步完成后，点击菜单栏：
   **Build → Build Bundle(s) / APK(s) → Build APK(s)**
4. 生成的 APK 位于：
   `app/build/outputs/apk/debug/app-debug.apk`
   将该文件传到安卓手机安装即可离线预览（无需连电脑、无网络报错）。

---

## 方式二：无需安装 Android Studio，立刻在安卓手机全屏预览
如果你暂时不想装 Android Studio，可以直接用 Mac 自带的 Python 3 在同一 Wi-Fi 下启动预览服务：
```bash
cd /Users/quhuiyan/Desktop/zhong/android-preview-app/app/src/main/assets
python3 -m http.server 8088
```
然后用安卓手机浏览器访问 `http://你的Mac局域网IP:8088`（在手机浏览器菜单中点击 **「添加到主屏幕」**，即可像原生 App 一样全屏打开）。

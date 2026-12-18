# 小娱 C5 (Xiaoyu XY-C5) OpenWrt 25.12.6 自动构建仓库

本仓库通过 GitHub Actions 基于官方 **OpenWrt 25.12.6 ImageBuilder** 自动云端生成适配 **小娱 C5 (`ramips/mt7621`)** 的固件，内置 **SSR Plus+** 与 **UPX 压缩版 Xray 核心**。

## 固件特性与参数
* **适用机型**：小娱 C5 (`xiaoyu_xy-c5`，32MB 闪存版)
* **系统版本**：OpenWrt 25.12.6 (`.apk` 包管理体系)
* **内置组件**：
  * `luci` + 中文界面 (`luci-i18n-base-zh-cn`)
  * `luci-app-ssr-plus` + 中文界面 + `lua-neturl`
  * 官方最新版 `mips32le` 架构 Xray 核心（已使用 `upx --best --lzma` 压缩至 ~6.5MB 以适配 32MB 闪存）
  * `dnsmasq-full`（已替换原版 `dnsmasq`）+ `ca-bundle`

## 固件下载与使用步骤

### 1. 下载固件
无需每次重新编译，直接前往本仓库右侧的 **[Releases](../../releases)** 页面，下载最新的 `openwrt-25.12.6-ramips-mt7621-xiaoyu_xy-c5-squashfs-sysupgrade.bin`。

### 2. 手动触发更新构建（可选）
如需拉取最新的 SSR Plus+ 或 Xray 核心重新打包：
1. 点击仓库顶部的 **Actions** 选项卡。
2. 在左侧选择 **Build OpenWrt 25.12.6 for Xiaoyu XY-C5**。
3. 点击右侧 **Run workflow** 运行，等待约 3~5 分钟后，新固件会自动发布到 **Releases** 页面。

### 3. 刷机与初始化设置
* **后台地址**：默认 IP 为 `192.168.1.1`，默认无登录密码。
* **刷入建议**：在路由器的 **系统 -> 备份/升级** 中上传 `.bin` 固件时，建议**取消勾选“保留配置”**进行全新升级。
* **DNS 防污染设置**：由于上游仓库缺少 `mipsel_24kc` 架构的 `dns2tcp.apk`，刷入后请进入 **服务 -> ShadowSocksR Plus+**，将 **DNS 解析方式** 设置为 **“使用本机端口为 5335 的 DNS 服务”** 或 **“直接通过代理服务器解析”**（直接调用内置 Xray DNS，无需 `dns2tcp`）。

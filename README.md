# lukewrt-builder

基于 **OpenWrt 官方原版 ImageBuilder** 的 x86/64（Generic / Legacy BIOS / SquashFS）自动化固件组装仓库。

- **100% 官方同源底座**：不混搭第三方魔改滚动源，内核 `vermagic` 与官方源完全一致，官方 `kmod-*` 完全兼容；
- **自定义系统分区容量**：每次触发构建时可自由填写 `rootfs_size_mb`（如 `1024` / `2048` / `4096` MB）；
- **安全与精简**：仅保留 OpenSSH（移除 Dropbear）、全由 Nginx 托管 LuCI + WebDAV（移除 uHTTPd）、仅保留官方原生主题；
- **内置组件**：AdGuard Home、Tailscale、Rootless Podman（自动拉取官方 GitHub Release 的 `luci-app-podman` + 中文包）、Samba4 + Avahi、SQM CAKE、Cloudflare DDNS、ACME、UPnP、nlbwmon、collectd、`owut` / `luci-app-attendedsysupgrade`；
- **零隐私信息**：仓库仅含构建脚本和公开软件包清单，不含任何域名、IP、账号密码或令牌。

## 使用方法

1. 打开仓库顶部 **Actions → Build Official OpenWrt x86/64 Firmware → Run workflow**；
2. 按需填写参数：
   - `openwrt_version`：默认 `latest`（自动获取官方最新稳定版），也可指定版本号如 `25.12.7`；
   - `rootfs_size_mb`：默认 `2048`（MB），可按需填写 `1024`、`2048`、`4096` 等；
   - `include_podman_ui`：默认开启，自动从 `Zerogiven-OpenWRT-Packages/luci-app-podman` 最新 Release 拉取 `.apk`；
   - `extra_packages`：可选临时追加包名（空格分隔，`-包名` 表示排除）；
   - `publish_release`：默认开启，构建完成后自动发布到仓库 **Releases** 页面；
3. 等待约 **2 分钟**，从 **Releases** 或本次运行的 **Artifacts** 下载 `*-generic-squashfs-combined.img.gz` 与 `SHA256SUMS.txt`；
4. 校验 SHA-256 无误后，在 LuCI「系统 → 备份与升级」勾选**「保留配置」**刷入即可。

## 自定义选包

直接编辑 [packages.txt](packages.txt) 后再运行 workflow 即可。

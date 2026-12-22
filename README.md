# ImmortalWrt 云编译（多型号可选）

GitHub Actions 编译仓库：官方 ImageBuilder 拼固件，SDK 只编官方源没有的
`luci-app-socat`。Run workflow 时在 device 下拉里选型号，
每个型号的配置在 `devices/<型号>.env`。
当前型号：CMCC RAX3000M（128M NAND 普通版，profile `cmcc_rax3000m`，
mediatek/filogic）。

## 用法

1. 在 GitHub 新建一个仓库（公共/私有都行，公共的 Actions 免费不限分钟、
   机器 4 核更快；本模板不含任何账号密码），把本目录所有文件推上去
   （含隐藏目录 `.github/`）。
2. `thirdparty.txt` 是第三方插件清单（官方源没有、要用 SDK 编的包，
   目前只有 luci-app-socat，锁定 v20250726）。
3. 仓库页面 Actions → Build ImmortalWrt → Run workflow，
   device 选型号，版本默认 24.10.7，需要时改版本号；
   勾选 make_release 可同时发 Release。
4. 编完在该次运行页面底部 Artifacts 下载
   `immortalwrt-<版本>-<型号>`，里面是 sysupgrade 固件、manifest 和 sha256。

## 加新型号

1. 查该型号的 profile 和 target：路由器上 `ubus call system board`
   看 board_name（逗号换下划线就是 profile），或看官方下载页目录。
2. 新建 `devices/<型号>.env`，照 `devices/cmcc_rax3000m.env` 改
   TARGET / PROFILE；插件清单不同就复制一份 `packages-<型号>.txt`
   并把 PACKAGES_FILE 指过去；不需要第三方包的把 THIRDPARTY 改 0。
3. 在 `.github/workflows/build.yml` 的 device options 里加一行型号名。
4. 推送后 Run workflow 下拉里就能选。注意小闪存型号插件别塞太满，
   先看产物大小再刷。

## 改插件

改对应型号的 packages 文件，一行一个包名。官方源有的包直接写名字就行；
官方源没有的包在 `thirdparty.txt` 里加一行（包名、源码仓库、分支、
Makefile 子目录、官方源依赖），工作流会自动用 SDK 编，不用改工作流。

## 预置文件（可选）

把要预置进固件的文件按路由器上的路径放进 `files/`，
例如 `files/etc/uci-defaults/99-custom`。**宽带账号、WiFi 密码、节点订阅
不要放进仓库**，要用就放 GitHub Secrets 在工作流里注入。

## 刷机前检查

- 这是 NAND 版固件，ubi 分区 114MB，先看 sysupgrade.itb 大小是否正常。
- 第一次云编译的固件，先把产物里的 `.manifest` 和当前路由器
  `opkg list-installed` 对一遍，确认包没少（尤其中文语言包，
  如缺失就在 packages.txt 里补 `luci-i18n-*-zh-cn`）。
- 刷机保留配置升级即可；出问题用 U-Boot / initramfs recovery 救砖。

# ImmortalWrt RAX3000M 云编译

CMCC RAX3000M（128M NAND 普通版，profile `cmcc_rax3000m`，mediatek/filogic）
的 GitHub Actions 编译仓库：官方 ImageBuilder 拼固件，SDK 只编官方源没有的
`luci-app-socat`。

## 用法

1. 在 GitHub 新建一个仓库（公共/私有都行，公共的 Actions 免费不限分钟、
   机器 4 核更快；本模板不含任何账号密码），把本目录所有文件推上去
   （含隐藏目录 `.github/`）。
2. `config.env` 已填好 socat 源码（chenmozhijin/luci-app-socat，
   锁定 v20250726，与当前路由器版本一致），不用改。
3. 仓库页面 Actions → Build ImmortalWrt RAX3000M → Run workflow，
   版本默认 24.10.7，需要时改版本号；勾选 make_release 可同时发 Release。
4. 编完在该次运行页面底部 Artifacts 下载
   `immortalwrt-<版本>-rax3000m`，里面是 sysupgrade.itb、manifest 和 sha256。

## 改插件

改 `packages.txt`，一行一个包名。官方源有的包直接写名字就行；
官方源没有的包要先在工作流里加 SDK 编译步骤（参考 socat 那段）。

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

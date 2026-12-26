# 红米 AX6000 配置转译报告

## 最简流程（纯 LuCI 界面，无需命令行）

`ax6000-25.12-luci-restore.tar.gz` 是按 `sysupgrade -r` 格式打包的恢复备份（新固件中 `sysupgrade -r` 直接执行 `tar -C / -xzf`，无平台特殊解包逻辑），可直接导入：

1. LuCI「系统 → 备份/升级（Backup / Restart）→ 刷写新固件」：上传 `xiaomi_redmi-router-ax6000-mtkuboot-squashfs-sysupgrade.bin`，**不要勾选「保留配置」**。
2. 进入新固件后，在同一页面「恢复备份」上传 `ax6000-25.12-luci-restore.tar.gz`，然后重启。
3. 手动设置 Wi‑Fi（原备份无 `/etc/config/wireless`）。

命令行方式（`migrate.sh` / `optional-restore.sh`）仅作为等效备选；第三方应用配置未包含在该导入包内。

**来源**：`backup-ImmortalWrt-2026-12-27.tar.gz`（hanwckf/immortalwrt-mt798x 21.02，非 stock 110m 布局）
**目标**：`chasey-dev/immortalwrt-mt798x-rebase` 25.12，`xiaomi_redmi-router-ax6000-mtkuboot`（110m 单 UBI 布局，DSA）
**说明**：本报告不含密码/密钥明文；这些值原样保留在 `translated/` 与 `optional/` 内，请按私密文件处理。

## 一、核心转译对照

| UCI 文件 | 处理方式 | 关键映射 |
|---|---|---|
| `network` | 语义转译 | `br-lan` 端口 `eth0` → `lan2 lan3 lan4`；`wan` 设备 `eth1` → DSA `wan`；`switch`/`switch_vlan` 两段删除；`eth0`/`eth1` 的 macaddr 分别迁到 `br-lan`/`wan`；保留 LAN `192.168.2.1/24`、`ip6assign 60`、ULA 前缀、PPPoE 账号密码与 `ipv6 auto`、`wan6` dhcpv6 参数 |
| `system` | 局部转译 | `led_wan` 的 `dev 'eth1'` → `'wan'`；删除 hanwckf 专有的 `imm_init` 段；保留主机名、时区 `CST-8`/`Asia/Shanghai`、NTP（阿里云/国授时/USTC/CN Pool）、日志与 `zram_comp_algo` |
| `firewall` | 原样保留 | firewall4 与 firewall3 共享 UCI 配置格式；无 iptables 自定义规则；`include` 段落中 zerotier/ua2f/openclash 在新包未安装时为空操作 |
| `dhcp` | 原样保留 | dnsmasq/odhcpd 参数、LAN DHCP 池、ra/dhcpv6 hybrid 等 |
| `dropbear` | 原样保留 | 端口 22、仅 `lan` 监听、允许密码与 root 登录（**建议升级后改密钥登录并关闭密码登录**） |
| `turboacc` | 删旧段 | 删除 hanwckf 的 `global`/`set` 段；保留 `config` 段 `tcpcca=cubic`、`fullcone=0`、`fastpath=disabled`（当前未启用 HNAT 加速） |
| `eqos` / `mtkhqos` / `upnpd` | 原样保留 | 目标 defconfig 包含 `luci-app-eqos-mtk`、`mtkhqos_util`、`miniupnpd`；`eqos` 当前 disabled、`mtkhqos` hnat=1/hqos=0 |

## 二、明确丢弃（不迁移）

- `uhttpd`：旧版含 `lua_prefix '/cgi-bin/luci=/usr/lib/lua/luci/sgi/uhttpd.lua'`，25.12 的 LuCI 已切换 ucode，且旧 uhttpd 存在 GHSA-788h-w5m4-j5xv（CVSS 9.8 RCE）；使用新固件默认配置。
- `ubootenv`：旧布局 `/dev/mtd2` 与 offset 仅适用于旧分区表。
- `luci`、`rpcd`、`ucitrack`、`fstab`：由新固件默认值生成，避免覆盖主题/会话/UBUS 路径。
- `etc/hosts`、`etc/crontabs/root`：与默认一致或为空。

## 三、可选配置（`optional/`，仅在安装对应包后恢复）

`openclash`、`zerotier`、`ua2f`、`vlmcsd`、`etherwake`、`nlbwmon`、`collectd`、`luci_statistics`、`autoreboot`、`arpbind`、`uugamebooster`、`sqm`（`eth1`→`wan`）、`dnsmasq.conf`（含 `srv-host=_vlmcs._tcp`）、`/etc/dropbear/*` 主机密钥，以及 `/etc/config/zero/*`、`/etc/openclash/*` 数据目录。这些包**均不在** rebase 25.12 的 `defconfig/mt7986-ax6000.config` 中；`optional-restore.sh` 会先检查 `opkg list-installed` 再决定是否恢复。

⚠️ **敏感数据警告**：`optional/` 含 ZeroTier 身份私钥、OpenClash 节点配置、SSH 主机密钥；`translated/network` 含 PPPoE 凭据。请勿公开分享这些文件。

## 四、刷机与恢复步骤

1. 编译/获取 `xiaomi_redmi-router-ax6000-mtkuboot` 的 `sysupgrade.bin`，保持当前 110m U-Boot 不动。
2. 刷机：`sysupgrade -F -n <sysupgrade.bin>`（`-F` 绕过板名差异，`-n` 不保留旧配置）。
3. 首次登录后把 `translated/`、`migrate.sh` 拷到路由器（如 `/tmp/migration`），执行 `sh /tmp/migration/migrate.sh /tmp/migration/translated`。
4. 确认 LAN IP 为 `192.168.2.1`、PPPoE 正常拨号、LAN/WAN 网口与机身丝印一致。
5. **手动配置 Wi-Fi**：备份包里没有 `/etc/config/wireless`；新固件 `mtwifi-cfg-ucode` 会生成默认无线配置，需自行设置 SSID/密码。
6. 如需恢复可选应用：先安装对应 opkg 包，再运行 `sh /tmp/migration/optional-restore.sh /tmp/migration/optional`；注意 OpenClash/ZeroTier 等第三方包是否已有 25.12 兼容版本需自行确认。

## 五、需要人工确认 / 风险项

- **网口物理顺序**：旧 `switch0` 为 `1:lan:4 2:lan:3 3:lan:2 4:wan 6u@eth0 5u@eth1`；新 DTS 为 `lan2 lan3 lan4` + `wan`。映射 `br-lan = lan2 lan3 lan4` 基于 `02_network` 的 `ucidef_set_interfaces_lan_wan "lan2 lan3 lan4" wan`，但具体丝印对应关系请实机验证。
- **MAC 覆盖**：新固件 `02_network` 会从 `Bdata` 读取 `ethaddr_wan` 作为 WAN MAC；转译保留了你手写的 `br-lan`/`wan` MAC，若与 Bdata 冲突或造成异常，删除 `config device 'br_lan'` / `'wan_dev'` 中的 `option macaddr` 即可恢复自动读取。
- **IPv6**：`lan` 的 `ip6assign 60` 与 ULA 前缀保留；PPPoE 的 `ipv6 auto` 在 25.12 下行为需实机确认。
- **未实机验证**：以上基于源码规则与配置语义比对，未上机测试；刷机前请保留原备份并准备恢复手段。

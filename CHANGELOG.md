# 更新日志（CHANGELOG）

记录 `wii-me/ImmortalWrt-RAX3000M`（CMCC RAX3000M / ImmortalWrt 25.12 开源定制固件）的每次公开云编译版本、上游源码变化与内置插件版本。

---

## 2026-12-14 — `25.12-20261214_2209-r0-419ca3e`（`mt_wifi` 驱动安全加固专题更新）

- **Release Tag**：`25.12-20261214_2209-r0-419ca3e`
- **构建产物**：`immortalwrt-25.12-cmcc_rax3000m-20261214_2209-sysupgrade.itb`
- **镜像体积**：`43.25 MiB`（`45,351,186` 字节）
- **SHA256**：`980c58a302c9b723b32e9d4a4a579e7043a9f43c64a0495593f46bfde6ef416c`
- **上游基准**：`chasey-dev/immortalwrt-mt798x-rebase` `25.12` @ `419ca3e`（较上一版 `974dbf4` 新增 27 个提交）
- **CI 构建**：Workflow Run `#49292107782`（4 核公开构建机耗时 `1h8m23s`）

### 为什么值得更新
本次上游新增的 27 个提交全部针对 CMCC RAX3000M 直接使用的闭源/半开源无线驱动 `mt_wifi`（`patches-7673`）。无线驱动直接暴露在空口报文处理链路中，这批补丁集中修复了可预测随机数密钥派生、RX 分片内存生命周期、EAPOL-Key/PMF/SAE/OWE 认证状态机绕过及 WNM/GAS/FT/RRM 管理帧缓冲区越界与整数溢出等高危漏洞；此外本次构建同步将内置 `Tailscale` 升级至 `1.106.4-r1`。

### 上游核心改动与安全 / 驱动亮点
- **密钥随机数与握手认证加固**（`58cfdc1`、`8711c67`、`19afd59`、`8dc4706`、`eafa853`、`82b8e79`、`a700ba1`、`86f0c4d`、`7b96cef`、`419ca3e`）：
  - `GenRandom()` 与大整数生成弃用基于开机时间/MAC 的弱 LFSR/全零密钥 PRF，改用内核加密级 RNG（`get_random_u8()` / `get_random_bytes()`）。
  - 发送 EAPOL-Key M1 前校验 PMK、校验 EAPOL-Key 角色与认证请求、关联被拒时保留已有站密钥、完善 OWE/SAE 状态与空闲实例回收及 comeback token 表索引 `0` 处理。
- **RX 分片、PMF 与空口报文隔离修复**（`eb2f108`、`71e34b7`、`edc3c93`、`36ccf43`、`10ec381`、`b011f5a`）：
  - 修复 RX 数据分片重组（`de_fragment_data_pkt()`）在交付完成前访问已替换分片元数据及首片长度校验遗漏问题。
  - 对齐 PMF 与 AP 动作帧分类并增加 `APMsgTypeSubst()` 长度边界检查；校验 4 地址节点代理学习、为组播帧遵循客户端隔离、未完成端口授权前推迟 IAPP 更新。
- **管理帧与事件缓冲区边界检查**（`365ea7f`、`62a83e8`、`8ec6d67`、`57ad747`、`b4b0bfe`、`0f16b2c`、`c6be5ce`、`8e65c9c`、`b5bea88`、`e020748`）：
  - 修复 WNM/GAS 事件构造时 16 位长度溢出导致的分配不足，以及 FT 事件、RSN 元素拷贝、BSS 索引、MBO、信道切换子元素、GAS/RRM 请求与 WNM 动作长度校验问题。

### 核心组件版本
- **Kernel**：`6.12.118`（`6.12.118~8aad948093492676013215f35e0514c9-r1`，启用原生 BTF）
- **Wi-Fi 驱动**：`kmod-mt_wifi` `6.12.118.7.6.7.3-r1` + `mtwifi-cfg-ucode` `3-r2` + `wireless-tools` `29-r6`
- **默认主题**：`luci-theme-proton2025` `1.4.6-r1`（保留 `luci-theme-bootstrap` 兜底）
- **Honk**：`honk` `0.1.0_beta7-r1` + `luci-app-honk` `26.329.50963~2feceac` + `luci-lib-daeuniverse` `26.329.50963~2feceac` + `vmlinux-btf-builtin` `1-r1`
- **Tailscale**：`tailscale` `1.106.4-r1` + `luci-app-tailscale-community` `26.341.31759~4b4ebd8`

---

## 2026-12-08 — `25.12-20261208_2215-r0-974dbf4`（`mtwifi-cfg-ucode` 安全修复与快速重载）

- **Release Tag**：`25.12-20261208_2215-r0-974dbf4`
- **构建产物**：`immortalwrt-25.12-cmcc_rax3000m-20261208_2215-sysupgrade.itb`
- **镜像体积**：`43.00 MiB`（`45,089,042` 字节）
- **SHA256**：`02b30b230b1b2e0bd7067025fdc6ddfe44b63ec309c9ea847d12e0df544da0c7`
- **上游基准**：`chasey-dev/immortalwrt-mt798x-rebase` `25.12` @ `974dbf4`（较上一版 `573c5cd` 新增 5 个提交）
- **CI 构建**：Workflow Run `#48065573342`（4 核公开构建机耗时 `1h14m56s`）

### 为什么值得更新
本次上游 5 个提交全部聚焦于 MT7981 / `mt_wifi` 核心无线配置组件 `mtwifi-cfg-ucode`（版本由 `3-r1` 升至 `3-r2`），直接修复了系统日志明文打印无线密钥、`iwpriv` 经由 Shell 拼接传参导致特殊字符异常与缺少 `wireless-tools` 依赖的问题，并新增无线常规配置及 AP MAC 过滤规则的热重载支持，直接提升 CMCC RAX3000M 无线配置安全性与日常调参体验。

### 上游核心改动与安全 / 驱动亮点
- **无线凭据脱敏与安全传参**（`877a208`、`1b8b56e`）：
  - 移除 `mtwifi.sh`、`config.uc`、`driver.uc` 启动与异常路径中打印完整配置与 `WPAPSK` 密钥的调试日志，`iwpriv` 日志仅保留接口与设置项名称。
  - 改用数组参数直接调用 `iwpriv`（`system(["iwpriv", ifname, "set", ...])`），避免 Shell 解析空格与元字符并正确返回失败状态，同时补全 `+wireless-tools`（`29-r6`）包依赖。
- **DAT 写入异常保护与热重载增强**（`f64679c`、`936d690`、`974dbf4`）：
  - `setup()` 在 DAT 写入或提交失败时跳过驱动重载，避免使用旧配置文件重启 `mt_wifi` 导致双频/DBDC 接口异常。
  - 新增 `quick_settings.uc` 热重载机制，支持在无需重载整套 `mt_wifi` 驱动的情况下通过 `iwpriv` 动态生效部分无线参数及 AP MAC 过滤策略（`macfilter` / `maclist`）。

### 核心组件版本
- **Kernel**：`6.12.118`（`6.12.118~8aad948093492676013215f35e0514c9-r1`，启用原生 BTF）
- **Wi-Fi 驱动**：`kmod-mt_wifi` `6.12.118.7.6.7.3-r1` + `mtwifi-cfg-ucode` `3-r2` + `wireless-tools` `29-r6`
- **默认主题**：`luci-theme-proton2025` `1.4.6-r1`（保留 `luci-theme-bootstrap` 兜底）
- **Honk**：`honk` `0.1.0_beta7-r1` + `luci-app-honk` `26.329.50963~2feceac` + `luci-lib-daeuniverse` `26.329.50963~2feceac` + `vmlinux-btf-builtin` `1-r1`
- **Tailscale**：`tailscale` `1.104.1-r1` + `luci-app-tailscale-community` `26.341.31759~4b4ebd8`

---

## 2026-12-07 — `25.12-20261207_0116-r0-573c5cd`（首个公开版）

- **Release Tag**：`25.12-20261207_0116-r0-573c5cd`
- **构建产物**：`immortalwrt-25.12-cmcc_rax3000m-20261207_0116-sysupgrade.itb`
- **镜像体积**：`43.00 MiB`（`45,089,042` 字节）
- **SHA256**：`038a2615625074aa92633b02bf8bf2c95e0b04991f158e806e0f7b1ca768cf23`
- **上游基准**：`chasey-dev/immortalwrt-mt798x-rebase` `25.12` @ `573c5cd`
- **CI 构建**：Workflow Run `#47669595225`（4 核公开构建机冷编耗时 `1h23m28s`，已写入 `1.8 GB` `ccache` 与 Go 编译缓存）

### 上游安全与驱动亮点
- **Dnsmasq 安全加固**（`dnsmasq-full` `2.93-r4`）：合入 15 个上游安全补丁（含 `CVE-2026-93006` ~ `93009`、`CVE-2026-93011`、`CNVD-C-2026-590208`）。
- **Linux 内核与 MT7981 / Filogic 驱动**：内核 `6.12.118`（原生 BTF），同步 `mtk-openwrt-feeds`（2026-12-04）针对 `mtk_hnat` 硬件加速与 `mtk_eth_soc` 以太网驱动改进。

### 核心组件版本
- **Kernel**：`6.12.118`（`6.12.118~8aad948093492676013215f35e0514c9-r1`）
- **Wi-Fi 驱动**：`kmod-mt_wifi` `6.12.118.7.6.7.3-r1`
- **默认主题**：`luci-theme-proton2025` `1.4.6-r1`（保留 `luci-theme-bootstrap` 兜底）
- **Honk**：`honk` `0.1.0_beta7-r1` + `luci-app-honk` `26.329.50963~2feceac` + `luci-lib-daeuniverse` `26.329.50963~2feceac` + `vmlinux-btf-builtin` `1-r1`
- **Tailscale**：`tailscale` `1.104.1-r1` + `luci-app-tailscale-community` `26.328.11195~289da3f`

### 定制与开箱默认设置
- **精简移除**：`KSMBD/wsdd2`、`UPnP`、`EQoS`、`luci-theme-aurora`、遗留 `homeproxy` 脚本。
- **内置优化**：`IPv6 三模开关`、TurboACC（默认 `fastpath='disabled'` + `tcpcca='bbr'`）、USB 挂载套件、`@daeuniverse` 软件源与公钥、修复 `distfeeds.list` 失效源。
- **出厂默认**：后台 `192.168.2.1` / 空密码，Wi-Fi `ImmortalWrt-2.4G` / `ImmortalWrt-5G`（无密码，`CN`）。

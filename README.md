# NETGEAR MR 系列定制 OpenWrt 与救砖｜Root、Wi-Fi 增强、5CC 载波聚合

[中文说明](#中文说明) · [English](#english) · [实机图片 / Gallery](#gallery)

**MR7400 · MR7450 · MR7500 · MR6500 · MR6550 · MR6110**

## 中文说明

### 定制 OpenWrt 与 9008 救砖

- 设备自带屏幕可直接操作 OpenWrt，查看载波聚合、切换锁定频段或选择 OpenClash 节点。系统已开启 ADB 和 Root 权限。
- 🔴 固件经过两个多月的调试，主要问题已基本修复，重点改善了切换锁定频段时的稳定性。
- MR7400、MR6500、MR6550 若开机进入 9008 模式，可使用随固件免费附送的救砖刷机软件自行恢复。

### Wi-Fi 与 OpenClash

| Wi-Fi 频段 | 信道带宽 | 链路速率 |
| --- | --- | --- |
| 5 GHz | 160 MHz | 2880 Mbps |
| 6 GHz | 320 MHz | 5760 Mbps |

底层配置在恢复出厂设置后仍然保留。系统集成定制 OpenClash VPN 上网插件，已进行网络优化并支持 IPv6。

### 5CC 载波聚合与基带功能

定制固件开启 5CC 载波聚合和 PC1.5 基带功率 Mod，支持锁频、锁小区和改C。

**PC1.5 发射功率**　开启后，设备会向基站申请 PC1.5 功率等级。所在国家的网络和当前基站都支持时，设备才能使用该等级。按本固件的适配说明，在中国网络上只能使用 26 dBm，29 dBm 的请求会被拒绝。此时开启 PC1.5 无法提高发射功率，还可能影响连接表现。

🔴 组合标记中，A 表示单载波，C/B 表示双载波，D 表示三载波，E 表示四载波。

**中国移动 / 中国广电**

```text
n41+n28
n41C
n41D
n41C+n28
```

**中国联通 / 中国电信**

```text
n78D
n78C+n1
n1+n78
n28+n78
n78C
```

**俄罗斯 4G LTE**　新增俄罗斯 4G 全频段的 5CC 载波聚合支持。 MR6110 在 YOTA 网络上的配置见[图 8](#russia-lte-5cc)。

**NSA**

```text
b3-n41+n28
b1-n78c
b3-n78c
b7+b3c+n78
```

<details>
<summary>新增组合 1（8 项）</summary>

```text
n1A-n3A
n1A-n28A
n1A-n78A
n1A-n78C
n1A-n28A-n78A
n1A-n28A-n78C
n1A-n3A-n7A-n78A
n1A-n28A-n78A-n78A
```

</details>

<details>
<summary>新增组合 2（6 项）</summary>

```text
n3A-n28A
n3A-n78A
n3A-n78C
n3A-n28A-n78A
n3A-n28A-n78C
n3A-n7A-n28A-n78A
```

</details>

<details>
<summary>新增组合 3（9 项）</summary>

```text
n28A-n78A
n28A-n78C
n28A-n78A-n78A
n41A-n78A
n8A-n41A
n5A-n78A
n66A-n78A
n40A-n78A
n40A-n78A-n78A
```

</details>

<details>
<summary>新增组合 4（9 项）</summary>

```text
B3A-B1A
B3C-B1A
B3A-B3A-B1A
B3A-B3A-B1A-B1A
B3C-B1A-B1A
B1C
B3C
B1A-B1A
B3A-B3A
```

</details>

<details>
<summary>新增组合 5（7 项）</summary>

```text
B8A-B3A-B1A
B5A-B3A-B1A
B28A-B3A-B1A
B28A-B3C-B1A
B28A-B8A-B3A-B1A
B20A-B3A-B1A
B20A-B3C-B1A
```

</details>

<details>
<summary>新增组合 6（9 项）</summary>

```text
B7A-B3A-B1A
B7C-B3C-B1A
B38C
B38A-B3A-B1A
B38A-B3C-B1A
B40C
B40A-B3A-B1A
B40C-B3A-B1A
B40A-B8A-B3A-B1A
```

</details>

<details>
<summary>新增组合 7（29 项）</summary>

```text
B41C
B41D
B41E
B41A-B41A
B41A-B41A-B41A
B41C-B41A
B41C-B41A-B41A
B41C-B41C
B41D-B41A
B41D-B41C
B41A-B1A
B41A-B3A
B41A-B3A-B1A
B41A-B3C
B41A-B8A
B41A-B20A
B41A-B28A
B41A-B28A-B3A
B41A-B8A-B3A-B1A
B41C-B1A
B41C-B3A
B41C-B3A-B1A
B41C-B3C
B41C-B8A
B41C-B28A
B41D-B1A
B41D-B3A
B41D-B3A-B1A
B41D-B8A
```

</details>

<details>
<summary>新增组合 8（12 项）</summary>

```text
B40D
B40E
B40A-B40A
B40C-B40A
B40C-B40C
B40A-B3C
B40C-B3C
B40C-B3C-B1A
B40D-B3A
B40D-B28A
B40D-B28A-B3A
B40E-B3A
```

</details>

<details>
<summary>新增组合 9（13 项）</summary>

```text
B28C
B38A-B28A-B3A
B38A-B28A-B3C
B38A-B8A-B3C
B38A-B8A-B3C-B1A
B5B
B5A-B5A
B5A-B3C
B5A-B3C-B1A
B5A-B3A-B3A-B1A
B7B
B7C-B3A-B3A-B1A
B8A-B3A-B3A-B1A
```

</details>

### 定制与刷机服务

- 🔴 **MR6 系列仅支持寄刷。** MR6500、MR6550、MR6110 需寄送设备，不单独提供固件。
- 🔴 **MR7400 和 MR7500 开启 n79 频段**仅支持寄刷，价格为每台人民币 3000 元。
- 其他支持远程刷机的机型可远程办理。有网络锁的设备需要寄刷。
- **固件买断价为人民币 299 元**，包含售后支持和后续版本更新。固件为虚拟商品，交付后不接受任何理由的退款。如遇固件问题，请通过下方邮箱反馈，我会协助修复。固件仅向付费用户提供。
- 🔴 可免费为不同国家和运营商定制载波聚合组合，需要你配合开发和测试。如果当地网络无法聚合，请提供国家、运营商及所需频段组合，我会新增适配。
- OTA 升级可能还原定制配置，交付时会关闭 OTA 升级功能。
- 联系邮箱 [ling3101885821@gmail.com](mailto:ling3101885821@gmail.com)

## English

**NETGEAR MR Series Custom OpenWrt and Recovery | Root, Enhanced Wi-Fi and 5CC Carrier Aggregation**

### Custom OpenWrt and 9008 recovery

- Use the built-in screen to view carrier aggregation, change the band lock or select an OpenClash node. ADB and root access are enabled.
- 🔴 The firmware was refined over more than two months. Most known issues have been fixed, with particular attention to stability when switching locked bands.
- If an MR7400, MR6500 or MR6550 boots into 9008 mode, you can recover it yourself using the recovery flashing software included with the firmware at no extra charge.

### Wi-Fi and OpenClash

| Wi-Fi band | Channel width | Link rate |
| --- | --- | --- |
| 5 GHz | 160 MHz | 2880 Mbps |
| 6 GHz | 320 MHz | 5760 Mbps |

The low-level settings survive a factory reset. The firmware includes a custom OpenClash VPN plugin with network optimizations and IPv6 support.

### 5CC carrier aggregation and modem features

The firmware enables 5CC carrier aggregation and a PC1.5 modem power mod. It supports band locking, cell locking and the “改C” feature.

**PC1.5 transmit power.** When enabled, the modem requests power class 1.5 from the base station. Both the network in the country of use and the serving base station must support that class. According to the compatibility notes for this firmware, networks in China allow 26 dBm and reject the 29 dBm request. In that case, enabling PC1.5 offers no power gain and may degrade the connection.

🔴 In the combinations below, A denotes one carrier, C/B two, D three and E four.

**China Mobile / China Broadnet**

```text
n41+n28
n41C
n41D
n41C+n28
```

**China Unicom / China Telecom**

```text
n78D
n78C+n1
n1+n78
n28+n78
n78C
```

**Russia (4G LTE).** The firmware now supports five-carrier aggregation (5CC) across Russian LTE bands. See [Figure 8](#russia-lte-5cc) for the MR6110 configuration on YOTA.

**NSA**

```text
b3-n41+n28
b1-n78c
b3-n78c
b7+b3c+n78
```

<details>
<summary>Additional combinations · Group 1（8 entries）</summary>

```text
n1A-n3A
n1A-n28A
n1A-n78A
n1A-n78C
n1A-n28A-n78A
n1A-n28A-n78C
n1A-n3A-n7A-n78A
n1A-n28A-n78A-n78A
```

</details>

<details>
<summary>Additional combinations · Group 2（6 entries）</summary>

```text
n3A-n28A
n3A-n78A
n3A-n78C
n3A-n28A-n78A
n3A-n28A-n78C
n3A-n7A-n28A-n78A
```

</details>

<details>
<summary>Additional combinations · Group 3（9 entries）</summary>

```text
n28A-n78A
n28A-n78C
n28A-n78A-n78A
n41A-n78A
n8A-n41A
n5A-n78A
n66A-n78A
n40A-n78A
n40A-n78A-n78A
```

</details>

<details>
<summary>Additional combinations · Group 4（9 entries）</summary>

```text
B3A-B1A
B3C-B1A
B3A-B3A-B1A
B3A-B3A-B1A-B1A
B3C-B1A-B1A
B1C
B3C
B1A-B1A
B3A-B3A
```

</details>

<details>
<summary>Additional combinations · Group 5（7 entries）</summary>

```text
B8A-B3A-B1A
B5A-B3A-B1A
B28A-B3A-B1A
B28A-B3C-B1A
B28A-B8A-B3A-B1A
B20A-B3A-B1A
B20A-B3C-B1A
```

</details>

<details>
<summary>Additional combinations · Group 6（9 entries）</summary>

```text
B7A-B3A-B1A
B7C-B3C-B1A
B38C
B38A-B3A-B1A
B38A-B3C-B1A
B40C
B40A-B3A-B1A
B40C-B3A-B1A
B40A-B8A-B3A-B1A
```

</details>

<details>
<summary>Additional combinations · Group 7（29 entries）</summary>

```text
B41C
B41D
B41E
B41A-B41A
B41A-B41A-B41A
B41C-B41A
B41C-B41A-B41A
B41C-B41C
B41D-B41A
B41D-B41C
B41A-B1A
B41A-B3A
B41A-B3A-B1A
B41A-B3C
B41A-B8A
B41A-B20A
B41A-B28A
B41A-B28A-B3A
B41A-B8A-B3A-B1A
B41C-B1A
B41C-B3A
B41C-B3A-B1A
B41C-B3C
B41C-B8A
B41C-B28A
B41D-B1A
B41D-B3A
B41D-B3A-B1A
B41D-B8A
```

</details>

<details>
<summary>Additional combinations · Group 8（12 entries）</summary>

```text
B40D
B40E
B40A-B40A
B40C-B40A
B40C-B40C
B40A-B3C
B40C-B3C
B40C-B3C-B1A
B40D-B3A
B40D-B28A
B40D-B28A-B3A
B40E-B3A
```

</details>

<details>
<summary>Additional combinations · Group 9（13 entries）</summary>

```text
B28C
B38A-B28A-B3A
B38A-B28A-B3C
B38A-B8A-B3C
B38A-B8A-B3C-B1A
B5B
B5A-B5A
B5A-B3C
B5A-B3C-B1A
B5A-B3A-B3A-B1A
B7B
B7C-B3A-B3A-B1A
B8A-B3A-B3A-B1A
```

</details>

### Customization and flashing services

- 🔴 **The MR6 series is mail-in only.** For the MR6500, MR6550 and MR6110, send in the device for flashing. Standalone firmware is unavailable for these models.
- 🔴 **Enabling band n79 on an MR7400 or MR7500** is a mail-in service priced at CNY 3,000 per device.
- Remote flashing is available for other eligible models. Carrier-locked devices require mail-in service.
- **Standalone firmware costs CNY 299** and includes after-sales support and future updates. All digital firmware sales are final upon delivery. If you encounter a firmware bug, email me so I can help fix it. Firmware is available to paying customers only.
- 🔴 Custom carrier aggregation combinations are available at no extra charge with your help testing them. If aggregation does not work on your network, send me your country, operator and required band combination so I can add support.
- Over-the-air (OTA) updates can revert these settings, so OTA updates are disabled before delivery.
- Email [ling3101885821@gmail.com](mailto:ling3101885821@gmail.com)

<a id="gallery"></a>

## MR 系列实机图片 / MR Series Gallery

**MR7400 自带屏幕上的 OpenWrt 主菜单**  
OpenWrt home screen on the MR7400

![MR7400 自带屏幕上的 OpenWrt 主菜单 / OpenWrt home screen on the MR7400](images/device-home.jpg)

**在设备屏幕上选择 OpenClash 节点并查看延迟**  
OpenClash node selection and latency on the device

![在设备屏幕上选择 OpenClash 节点并查看延迟 / OpenClash node selection and latency on the device](images/device-openclash.jpg)

**状态总览显示 n78+n78 聚合和 160 MHz Wi-Fi 带宽**  
Status overview showing n78+n78 aggregation and 160 MHz Wi-Fi

![状态总览显示 n78+n78 聚合和 160 MHz Wi-Fi 带宽 / Status overview showing n78+n78 aggregation and 160 MHz Wi-Fi](images/status.jpg)

**OpenClash 运行状态与代理模式**  
OpenClash status and proxy modes

![OpenClash 运行状态与代理模式 / OpenClash status and proxy modes](images/openclash.png)

**两路 n78 下行载波各配置 100 MHz，合计 200 MHz**  
Two n78 downlink carriers configured at 100 MHz each, 200 MHz in total

![两路 n78 下行载波各配置 100 MHz，合计 200 MHz / Two n78 downlink carriers configured at 100 MHz each, 200 MHz in total](images/aggregation.jpg)

**LTE、5G NSA 和 5G SA 频段锁定界面**  
Band selection for LTE, 5G NSA and 5G SA

![LTE、5G NSA 和 5G SA 频段锁定界面 / Band selection for LTE, 5G NSA and 5G SA](images/band-lock.jpg)

**PC1.5 发射功率设置，界面显示等级标称功率 29 dBm**  
PC1.5 transmit power settings showing a nominal class rating of 29 dBm

![PC1.5 发射功率设置，界面显示等级标称功率 29 dBm / PC1.5 transmit power settings showing a nominal class rating of 29 dBm](images/power-class.jpg)

<a id="russia-lte-5cc"></a>

### 图 8 / Figure 8 · MR6110 · YOTA · 4G LTE 5CC

截图显示 MR6110 已连接俄罗斯 YOTA 网络。配置的五个载波为 `B7+B7+B3+B1+B3`，总配置带宽为 85 MHz。截图时有 1 个载波处于活动状态。

The MR6110 is connected to YOTA in Russia. The five configured carriers are `B7+B7+B3+B1+B3`, with a total configured bandwidth of 85 MHz. One carrier was active when the screenshot was taken.

![MR6110 俄罗斯 YOTA 4G 五载波配置 / MR6110 five-carrier LTE configuration on YOTA in Russia](images/mr6110-yota-lte-5cc.jpg)

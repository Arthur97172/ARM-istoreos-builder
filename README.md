<div align="center">
  <img src="./files/screenshot/istoreos.png" style="max-width: 100%; height: auto;" />
  <h1>基于iStoreOS Imagebuilder与Armbian ophub打包工具</h1>
  <h1>ARM构架的iStoreOS固件</h1>
  
  <img src="https://img.shields.io/github/downloads/Arthur97172/iStoreOS-ARM/total.svg?style=for-the-badge&color=32C955"/>
  <img src="https://img.shields.io/github/stars/Arthur97172/iStoreOS-ARM.svg?style=for-the-badge&color=orange"/>
  <img src="https://img.shields.io/github/forks/Arthur97172/iStoreOS-ARM.svg?style=for-the-badge&color=ff69b4"/>
  <img src="https://img.shields.io/github/license/Arthur97172/iStoreOS-ARM.svg?style=for-the-badge&color=blueviolet"/>

  [![](https://img.shields.io/badge/-目录:-696969.svg)](#readme)
  [![](https://img.shields.io/badge/-项目介绍-FFFFFF.svg)](#-项目介绍-)
  [![](https://img.shields.io/badge/-第三方插件-FFFFFF.svg)](#-第三方插件-)
  [![](https://img.shields.io/badge/-支持设备-FFFFFF.svg)](#-支持设备-)
  [![](https://img.shields.io/badge/-项目截图-FFFFFF.svg)](#-项目截图-)
  [![](https://img.shields.io/badge/-Thanks-FFFFFF.svg)](#-Thanks-)
  [![](https://img.shields.io/badge/-免责声明-FFFFFF.svg)](#-免责声明-)
</div>

------

## 🤔 项目介绍 [![](https://img.shields.io/badge/-项目介绍-FFFFFF.svg)](#-项目介绍-)
**目标是提供一个纯净的iStoreOS系统，支持24.10.x和25.12.x版本编译，并可选择是否包含Docker。** 

***编译快速，基本上15分钟就可以完成编译工作。***

## 🚀 快速上手步骤

### 1. 开启 Fork 仓库的 Actions 权限
默认情况下，Fork 后的仓库 GitHub Actions 会处于禁用状态：
1. 打开你 Fork 后的 GitHub 仓库页面。
2. 点击顶部导航栏的 **Actions** 标签页。
3. 点击绿色按钮 **"I understand my workflows, go ahead and enable them"** 启用工作流。

### 2. 运行 Step 1（基础rootfs固件编译）
> ⚠️ **重要提示**：必须等待 **Step 1** 完全运行成功后，才能开始 Step 2！

1. 在左侧工作流列表中选择 **Step 1**（例如：`Step1_Build-Rootfs-iStoreOS 24.10.x`）。
2. 点击右上角的 **Run workflow** 下拉菜单。
3. 在参数配置中，**选中/勾选编译 Docker 或非 Docker 固件**的选项。
4. 点击 **Run workflow** 开始运行。
5. 等待任务完成（图标变为绿色的 `✔`）。

### 3. 运行 Step 2（设备固件编译）
1. 当 **Step 1** 顺利跑完并生成产物（Artifacts）后，在左侧选择 **Step 2**（例如：`Step2_Build-iStoreOS-ARM-24.10.x`）。
2. 点击 **Run workflow** 下拉菜单。
3. （可选）根据需求选择对应的分支或配置参数。
4. 点击 **Run workflow** 触发编译。
5. 等待 Step 2 运行完毕，即可在 Actions 页面底部的 **Artifacts** 区域或 **Releases** 页面下载编译好的最终固件。

## 😅 第三方插件 [![](https://img.shields.io/badge/-第三方插件-FFFFFF.svg)](#-第三方插件-)
<div align="left">

| 插件                     | 状态 | 插件                     | 状态  | 插件                    | 状态   |
|:------------------------:|:----:|:------------------------:|:-----:|:------------------------:|:------:|
| Amlogic          | ✅   | Argon        | ✅    | Bandix-plus    |  ✅     |
| Clashoo              |  ✅   | Daede                    |  ✅     | Lucky                | ✅      |
| MosDNS              |  ✅   | Adguardhome                  |  ✅     | Nikki            | ✅       |
| Openclash              |  ✅   | Partexp                    |  ✅     | Poweroff           | ✅       |
| Rtp2httpd              |  ✅   | Tailscale                    |  ✅      | Tasks           | ✅        |
| Passwall              |  ✅   | Smartnetpilot                    |  ✅      | Substore            | ✅       |
| Online-upgrade             |  ✅   | Meshassistant                    |  ✅      | Fileassistant            | ✅       |
| Corestatus            |  ✅   | FCC            |  ✅      | N/A            |  ⏳     |

✅ 支持 - ⏳ 计划中 - ⭕ 不支持

#### 用户可根据自己的实际需要对第三方插件的安装配置文件进行调节 ####
24.10.x版本 /shell/custom-packages.sh
25.12.x版本 /shell/apk-custom-packages.sh

</div>

## 😊 支持设备 [![](https://img.shields.io/badge/-支持设备-FFFFFF.svg)](#-支持设备-)
| 芯片     | 设备 |
|----------|------|
| a311d    | Khadas-VIM3, WXY-OES |
| s922x    | Beelink-GT-King, Beelink-GT-King-Pro, Ugoos-AM6-Plus, ODROID-N2, X88-King, Ali-CT2000, WXY-OES-Plus |
| s905x4    | X96-Max-Plus-Ultra |
| s905x3   | X96-Max+, HK1-Box, Vontar-X3, H96-Max-X3, Ugoos-X3, TX3(QZ), TX3(BZ), X96-Air, X96-Max+_A100, A95X-F3-Air, Tencent-Aurora-3Pro(s905x3-b), X96-Max+Q1, X96-Max+100W, X96-Max+_2101, Infinity-B32, Whale, X88-Pro-X3, X99-Max-Plus, Transpeed-X3-Plus, TOX1, Khadas-VIM3L, YZD-S18 |
| s905x2   | X96Max-4G, X96Max-2G, MECOOL-KM3-4G, Tanix-Tx5-Max, A95X-F2, HG680-FJ, ZTE-B860H-V5, ZTE-W103D, FPT-T550 |
| s905l4   | ZTE-W152D |
| s905l3a  | E900V22C/D, CM311-1a-YST, M401A, M411A, UNT403A, UNT413A, ZTE-B863AV3.2-M, CM311-1a-CH, IP112H, B863AV3.1-M2 |
| s905l3b  | CM201-1, CM211-1, CM311-1, E900V21D, E900V22D, E900V21E, E900V22E, M302A/M304A, Hisense-IP103H, TY1608, TY1608, MGV2000, B860AV-2.1M, UNT403A, RG020ET-CA, M411A, TY1612 |
| s905l3   | CM211-1, CM311-1, HG680-LC, M401A, UNT400G1, UNT400G, UNT402A, ZXV10-BV310, M411A, ZXV10-B860AV3.2-M, ZXV10-B860AV2.1-U, E900V22D-2, CM201-1-6-YS, IP108H, M301A, B860AV2.1-A |
| s912     | Tanix-TX8-Max, Tanix-TX9-Pro(3G), Tanix-TX9-Pro(2G), Tanix-TX92, Nexbox-A1, Nexbox-A95X-A2, A95X, H96-Pro-Plus, VORKE-Z6-Plus, Mecool-M8S-PRO-L, Vontar-X92, T95Z-Plus, Octopus-Planet, Phicomm-T1, TX3-Mini, OneCloudPro-V1.1_V1.2 |
| s905d    | MECOOL-KI-Pro, Phicomm-N1, SML-5442TW |
| s905x    | HG680P, B860H, TBee-Box, T95, TX9, XiaoMI-3S, X96, Nexbox-a95x, BTV9, BTV-10(BX) |
| s905mb   | S65 |
| s905l    | UNT402A, M201-S, MiBox-4, MiBox-4C, MG101, E900V21C, IP108H-53u1m, Tencent-Aurora-1s, B860AV2.1, B860AV2.1U, HM201, XiaoMI-4C |
| s905l2   | MGV2000, MGV2000-K, MGV3000, Wojia-TV-IPBS9505, M301A, E900v21E, e900v21d, CM201-1, IP108H, MGV2000-CW |
| s905lb   | Q96-mini, BesTV-R3300L, SumaVision-Q7, MG101, s65, IPBS9505 |
| s905w(2)   | X96-Mini, TX3-Mini, W95, X96W/FunTV, MXQ-Pro-4K, MeCool-m8s-pro-W, X98mini |
| s905     | Beelink-Mini-MX-2G, Sunvell-T95M, MXQ-Pro+4K, SumaVision-Q5 |
| rk3588(s)| Radxa-Rock5B, Radxa-Rock5C, Orange-Pi-5-Plus, Beelink-IPC-R, HLink-H88K, HLink-H88K-V3, NanoPC-T6, Smart-Am60, DC-A588, Orangepi-5B, CM3588-NAS, Rock-5-ITX, LZ-D3588, Boca-tcn100, Firefly-ITX-3588J, Indiedroid-Nova, LubanCat-4, Orange-Pi-5-Pro, Seewo-SV50, EasePi-R2, BDY-G98, Youyeetoo-YY3588, Youyeetoo-R1-V3, ELFboard-elf2, ALIENTEK-QuarkPi-CA2, LubanCat-5, LCKFB-Taishan-Pi-4M |
| rk3576   | NanoPi-m5, LCKFB-Taishan-Pi-3M, reComputer-rk3576-Devkit, LubanCat-3 |
| rk3399   | EAIDK-610, King3399, TN3399, Kylin3399, ZCube1-Max, CRRC, SMART-AM40, SW799, ZYSJ, DG-3399, DLFR100, Emb3531, Leez-p710, tvi3315a, xiaobao, Fine3399, Firefly-RK3399, LX-R3S, Hugsun-x99, Tb-ls3399, Hisense-hs530r, Tpm312, ZK-rk39a, YSKJ, Fmx1-Pro, Fmx1-Pro-B, Sv-33a6x, Sv-33a6x(VPU), AIO-3399B, AIO-3399C, AIO-3399C(AI), TaraM, NanoPC-T4, Firefly-Core-3399-JD4, GEA-6319, NanoPi-SOM-RK3399, SZ3390, H339PC, K4(LZK4), TPS781, AI3399-C, HD9901 |
| rk3568   | FastRhino-R66S, FastRhino-R68S, Radxa-E25, NanoPi-R5S, NanoPi-R5C, HLink-H66K, HLink-H68K, HLink-H69K, Seewo-sv21, Mrkaio-m68s, Swan1-w28, Ruisen-box, DG-TN3568, Alark35-3500, MMBox-Anas3035, Wocyber-A3, Photonicat, NSY-G16-Plus, NSY-G68-Plus, BDY-G18-Pro, Gzpeite-P01, LZ-D3568, LZ-K3568, BDKJ-One, Station-P2, Lyt-t68m, LubanCat-2, Rock-3A, Rock-3B, EasePi-A2, Roceos-K40Pro, DG-Nas-Lite, Houzzkit-F1, Youyeetoo-YY3568, DC_A568, Z93A |
| rk3566   | Panther-X2, JP-TvBox, LCKFB-Taishan-Pi, WXY-OEC-turbo-4g, Station-M2, Orange-Pi-3B, X88Pro20, LubanCat-1, Rock-3C, Inspur-MD1000, KICKPI-K11C-V12, Torder-R10D, H96-tvbox, CX3566-Z |
| rk3528   | HLink-H28K, Radxa-E20C, H96-Max-M2, HK1-Rbox-K8S, HT2, CD1000, P51(X88-Pro-13), XingYiCloud, P52(VNPT-MyTV-Net-1) |
| rk3328   | BeikeYun, Chainedbox-L1-Pro, Station-M1, Bqeel-MVR9, Renegade/Firefly |
| rk3318   | RX3318-Box |
| h618     | OrangePi-Zero3, H618-DevBoard(PCDN), Vontar-h618, BT-100M, BT-1000M, PaiNet-P3, PaiNet-P5, X98H, X98H-100MiB, AI-Douhe, CJDS, YDZY-box |
| h6       | Vplus, Tanix-TX6, TX6-H, T95-max, TQC-A01 |


## 🤗 项目截图 [![](https://img.shields.io/badge/-项目截图-FFFFFF.svg)](#-项目截图-)
![screenshots](./files/screenshot/02.jpg)
![screenshots](./files/screenshot/03.jpg)
![screenshots](./files/screenshot/01.jpg)
![screenshots](./files/screenshot/04.jpg)

## 🌟 Star戳一戳，好运加满！😆
> **"点过 `Star` 的朋友，颜值与智慧双双在线！✨"**
> 
> **"您的每一个⭐️，都是开源土壤里的一缕阳光，让灵感发芽，让创造生长~"**

## 🎉 Thanks [![](https://img.shields.io/badge/-Thanks-FFFFFF.svg)](#-Thanks-)
- [istoreos](https://github.com/istoreos/istoreos)
- [amlogic-s9xxx-openwrt](https://github.com/ophub/amlogic-s9xxx-openwrt)
- [iStoreOS-Native](https://github.com/Kwonelee/iStoreOS-Native)

## 🙏 免责声明 [![](https://img.shields.io/badge/-免责声明-FFFFFF.svg)](#-免责声明-)
- 📚 本固件仅供学习研究，严禁用于任何商业用途
- 🤝 使用本固件产生的所有后果均由使用者自行承担
- ⚠️ 固件仍可能存在缺陷，开发者不提供任何形式的技术支持
- 📜 请严格遵守国家网络安全法律法规，合法使用
- 此固件基于 **官方镜像文件构建，但不保证完全无BUG**

<a href="#readme">
<img src="https://img.shields.io/badge/-返回顶部-FFFFFF.svg" title="返回顶部" align="right"/>
</a>

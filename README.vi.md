<div align="center">
    <img alt="Armbian" src="https://github.com/user-attachments/assets/74e55052-031b-48f8-9aca-e5f1dd9e256a" />
</div>

# Armbian

[English Instructions](README.md) | [中文说明](README.cn.md) | [日本語説明](README.ja.md)

Armbian là một bản phân phối Linux nhẹ được xây dựng riêng cho chip ARM, dựa trên Debian/Ubuntu. Hệ thống Armbian gọn gàng, sạch sẽ và tương thích 100% với Debian/Ubuntu, có đầy đủ chức năng cùng hệ sinh thái phần mềm phong phú của chúng. Hệ thống chạy an toàn và ổn định trên thẻ TF/SD/USB và eMMC của thiết bị. Dự án này giữ nguyên tính toàn vẹn của hệ thống Armbian chính thức, đồng thời mở rộng hỗ trợ cho các thiết bị chưa được hỗ trợ chính thức như TV box, và bổ sung một bộ lệnh quản lý tiện lợi. Giờ đây bạn có thể thay hệ điều hành Android TV trên TV box bằng Armbian, biến nó thành một máy chủ mạnh mẽ.

Dự án này dựa vào rất nhiều [người đóng góp](CONTRIBUTORS.md) để xây dựng hệ thống Armbian cho các thiết bị `Amlogic`, `Rockchip` và `Allwinner`. Dự án hỗ trợ ghi vào eMMC, cập nhật kernel và nhiều tính năng khác. Để biết cách sử dụng chi tiết, vui lòng tham khảo [📚Tài liệu hướng dẫn sử dụng Armbian](./documents). Bạn có thể tải hệ thống Armbian mới nhất tại [⬇️Releases](https://github.com/ophub/amlogic-s9xxx-armbian/releases). Rất hoan nghênh bạn `Fork` và tùy biến theo ý mình. Nếu dự án hữu ích với bạn, hãy bấm nút `⭐Star` ở góc trên bên phải để ủng hộ.

## Thông tin mặc định của hệ thống Armbian

| Tên hệ thống | Tên đăng nhập mặc định | Mật khẩu mặc định | Cổng SSH | Địa chỉ IP |
| --- | --- | --- | --- | --- |
| 🐧 [Armbian.OS](https://github.com/ophub/amlogic-s9xxx-armbian/releases) | root | 1234 | 22 | Lấy từ router |
| 🐋 [Armbian.Docker](https://hub.docker.com/u/ophub) | root | 1234 | 22 | IP MacVLAN tĩnh |

## Các thiết bị được hỗ trợ

⬆️ Các model của mỗi nền tảng (Amlogic/Rockchip/Allwinner) được xếp theo hiệu năng SoC từ cao xuống thấp.

| SoC | [Thiết bị](https://github.com/ophub/amlogic-s9xxx-armbian/releases) | [Kernel](https://github.com/ophub/kernel) |
| --- | --- | --- |
| a311d | [Khadas-VIM3](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/99), [WXY-OES](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2666) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s922x | [Beelink-GT-King](https://github.com/ophub/amlogic-s9xxx-armbian/issues/370), [Beelink-GT-King-Pro](https://github.com/ophub/amlogic-s9xxx-armbian/issues/707), [Ugoos-AM6-Plus](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/464), [ODROID-N2](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/201), [X88-King](https://github.com/ophub/amlogic-s9xxx-armbian/issues/988), [Ali-CT2000](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1150), [WXY-OES-Plus](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3029) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905x4 | [X96-Max-Plus-Ultra](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3776) | [s905x4](https://github.com/ophub/kernel/releases/tag/kernel_s905x4) |
| s905x3 | [X96-Max+](https://github.com/ophub/amlogic-s9xxx-armbian/issues/351), [HK1-Box](https://github.com/ophub/amlogic-s9xxx-armbian/issues/414), [Vontar-X3](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1006), [H96-Max-X3](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1250), [Ugoos-X3](https://github.com/ophub/amlogic-s9xxx-armbian/issues/782), [TX3(QZ)](https://github.com/ophub/amlogic-s9xxx-armbian/issues/644), [TX3(BZ)](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1077), [X96-Air](https://github.com/ophub/amlogic-s9xxx-armbian/issues/366), [X96-Max+_A100](https://github.com/ophub/amlogic-s9xxx-armbian/issues/779), [A95X-F3-Air](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2282), [Tencent-Aurora-3Pro(s905x3-b)](https://github.com/ophub/amlogic-s9xxx-armbian/issues/506), [X96-Max+Q1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/788), [X96-Max+100W](https://github.com/ophub/amlogic-s9xxx-armbian/issues/909), [X96-Max+_2101](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1086), [Infinity-B32](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1181), [Whale](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1166), [X88-Pro-X3](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1621), [X99-Max-Plus](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1621), [Transpeed-X3-Plus](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1621), [TOX1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3441), [Khadas-VIM3L](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3482), [YZD-S18](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3759) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905x2 | [X96Max-4G](https://github.com/ophub/amlogic-s9xxx-armbian/issues/453), [X96Max-2G](https://github.com/ophub/amlogic-s9xxx-armbian/issues/95), [MECOOL-KM3-4G](https://github.com/ophub/amlogic-s9xxx-armbian/issues/79), [Tanix-Tx5-Max](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/351), [A95X-F2](https://github.com/ophub/amlogic-s9xxx-armbian/issues/851), [HG680-FJ](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3089), [ZTE-B860H-V5](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3565), [ZTE-W103D](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3659), [FPT-T550](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3813) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905l4 | [ZTE-W152D](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3796) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905l3a | [E900V22C/D](https://github.com/Calmact/e900v22c), [CM311-1a-YST](https://github.com/ophub/amlogic-s9xxx-armbian/issues/517), [M401A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/732), [M411A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/517), [UNT403A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/970), [UNT413A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/970), [ZTE-B863AV3.2-M](https://github.com/ophub/amlogic-s9xxx-armbian/issues/741), [CM311-1a-CH](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1508), [IP112H](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1520), [B863AV3.1-M2](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2292) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905l3b | [CM201-1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2209), [CM211-1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1180), [CM311-1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1268), [E900V21D](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2447), [E900V22D](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1256), [E900V21E](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1514), [E900V22E](https://github.com/ophub/amlogic-s9xxx-armbian/issues/939), [M302A/M304A](https://github.com/ophub/amlogic-s9xxx-armbian/pull/615), [Hisense-IP103H](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1154), [TY1608](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1332), [TY1608](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1568), [MGV2000](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1613), [B860AV-2.1M](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1598), [UNT403A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1712), [RG020ET-CA](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1860), [M411A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3272) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905l3 | [CM211-1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1318), [CM311-1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/763), [HG680-LC](https://github.com/ophub/amlogic-s9xxx-armbian/issues/978), [M401A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/921#issuecomment-1453143251), [UNT400G1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1277), [UNT400G](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2625), [UNT402A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1481), [ZXV10-BV310](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1512), [M411A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1817), [ZXV10-B860AV3.2-M](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2012), [ZXV10-B860AV2.1-U](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2273), [E900V22D-2](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2058), [CM201-1-6-YS](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2539), [IP108H](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2539), [M301A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3055), [B860AV2.1-A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3484) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s912 | [Tanix-TX8-Max](https://github.com/ophub/amlogic-s9xxx-armbian/issues/500), [Tanix-TX9-Pro(3G)](https://github.com/ophub/amlogic-s9xxx-armbian/issues/315), [Tanix-TX9-Pro(2G)](https://github.com/ophub/amlogic-s9xxx-armbian/issues/740), [Tanix-TX92](https://github.com/ophub/amlogic-s9xxx-armbian/issues/72#issuecomment-1012790770), [Tanix-TX9S](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3282), [Nexbox-A1](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/260), [Nexbox-A95X-A2](https://www.cafago.com/en/p-v2979eu-2g.html),  [A95X](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/260), [H96-Pro-Plus](https://github.com/ophub/amlogic-s9xxx-armbian/issues/72#issuecomment-1013071513), [VORKE-Z6-Plus](https://github.com/ophub/amlogic-s9xxx-armbian/issues/72), [Mecool-M8S-PRO-L](https://github.com/ophub/amlogic-s9xxx-armbian/issues/158), [Vontar-X92](https://github.com/ophub/amlogic-s9xxx-armbian/issues/525), [T95Z-Plus](https://github.com/ophub/amlogic-s9xxx-armbian/issues/668), [Octopus-Planet](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1020), [Phicomm-T1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/522), [TX3-Mini](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1882), [OneCloudPro-V1.1_V1.2](https://github.com/ophub/amlogic-s9xxx-armbian/pull/2241) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905d | [MECOOL-KI-Pro](https://github.com/ophub/amlogic-s9xxx-armbian/issues/59), [Phicomm-N1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/925), [SML-5442TW](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/451) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905x | [HG680P](https://github.com/ophub/amlogic-s9xxx-armbian/issues/262), [B860H](https://github.com/ophub/amlogic-s9xxx-armbian/issues/60), [TBee-Box](https://github.com/ophub/amlogic-s9xxx-armbian/issues/98), [T95](https://github.com/ophub/amlogic-s9xxx-armbian/issues/285), [TX9](https://github.com/ophub/amlogic-s9xxx-armbian/issues/645), [XiaoMI-3S](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1405), [X96](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1480), [Nexbox-a95x](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1714), [BTV-9](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3256), [BTV-10(BX)](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3676) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905mb | [S65](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1644) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905l | [UNT402A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1481), [M201-S](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/444), [MiBox-4](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2101), [MiBox-4C](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1826), [MG101](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1912), [E900V21C](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2341), [IP108H-53u1m](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2357), [Tencent-Aurora-1s](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2465), [B860AV2.1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2491), [B860AV2.1U](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2499), [HM201](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2585), [XiaoMI-4C](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3520) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905l2 | [MGV2000](https://github.com/ophub/amlogic-s9xxx-armbian/issues/648), [MGV2000-K](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1839), [MGV3000](https://github.com/ophub/amlogic-s9xxx-armbian/issues/921), [Wojia-TV-IPBS9505](https://github.com/ophub/amlogic-s9xxx-armbian/issues/648), [M301A](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/405), [E900v21E](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1278), [e900v21d](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2127), [CM201-1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2188), [IP108H](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2598), [MGV2000-CW](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2616) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905lb | [Q96-mini](https://github.com/ophub/amlogic-s9xxx-armbian/issues/734), [BesTV-R3300L](https://github.com/ophub/amlogic-s9xxx-armbian/pull/993), [SumaVision-Q7](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1190), [MG101](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1570), [s65](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2128), [IPBS9505](https://github.com/ophub/amlogic-s9xxx-armbian/pull/993#issuecomment-2276804591) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905w | [X96-Mini](https://github.com/ophub/amlogic-s9xxx-armbian/issues/621), [TX3-Mini](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1062), [W95](https://github.com/ophub/amlogic-s9xxx-armbian/issues/570), [X96W/FunTV](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1044), [MXQ-Pro-4K](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1140), [MeCool-m8s-pro-W](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3245) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| s905 | [Beelink-Mini-MX-2G](https://github.com/ophub/amlogic-s9xxx-armbian/issues/127), [Sunvell-T95M](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/337), [MXQ-Pro+4K](https://github.com/ophub/amlogic-s9xxx-armbian/issues/715), [SumaVision-Q5](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1175) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| rk3588(s) | [Radxa-Rock5B](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1240), [Radxa-Rock5C](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2324), [Orange-Pi-5-Plus](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2400), [Orange-Pi-5-Pro](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3518), [Orange-Pi-5-Ultra](https://github.com/ophub/fnnas/pull/589), [Beelink-IPC-R](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/415), [HLink-H88K](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1726), [HLink-H88K-V3](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1726), [NanoPC-T6](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2453), [Smart-Am60](https://github.com/ophub/amlogic-s9xxx-armbian/pull/2817), [DC-A588](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2988), [Orangepi-5B](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3052), [CM3588-NAS](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3306), [Rock-5-ITX](https://github.com/ophub/fnnas/issues/355), [LZ-D3588](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3328), [Boca-tcn100](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3437), [Boca-tcn200](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3461), [Firefly-ITX-3588J](https://github.com/ophub/fnnas/issues/194), [Indiedroid-Nova](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3499), [LubanCat-4](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3507), [Seewo-SV50](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3517), [EasePi-R2](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3525), [BDY-G98](https://github.com/ophub/fnnas/issues/606), [Youyeetoo-YY3588](https://github.com/ophub/fnnas/issues/633), [Youyeetoo-R1-V3](https://github.com/ophub/fnnas/issues/633), [ELFboard-elf2](https://github.com/ophub/fnnas/issues/634), [ALIENTEK-QuarkPi-CA2](https://github.com/ophub/fnnas/issues/489), [LubanCat-5](https://github.com/ophub/fnnas/issues/676) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable)<br />[rk3588](https://github.com/ophub/kernel/releases/tag/kernel_rk3588) |
| rk3576 | [NanoPi-m5](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3207), [LCKFB-Taishan-Pi-3M](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3470), [reComputer-rk3576-Devkit](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3588), [LubanCat-3](https://github.com/ophub/fnnas/issues/573) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable)<br />[rk35xx](https://github.com/ophub/kernel/releases/tag/kernel_rk35xx) |
| rk3399 | [EAIDK-610](https://github.com/ophub/amlogic-s9xxx-armbian/pull/991), [King3399](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1080), [TN3399](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1094), [Kylin3399](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1132), [ZCube1-Max](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1247), [CRRC](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1280), [SMART-AM40](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1317), [SW799](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1326), [ZYSJ](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1380), [DG-3399](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1492), [DLFR100](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1522), [Emb3531](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1549), [Leez-p710](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1609), [tvi3315a](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1687), [xiaobao](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1698), [Fine3399](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1790), [Firefly-RK3399](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/491), [LX-R3S](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2026), [Hugsun-x99](https://github.com/ophub/amlogic-s9xxx-armbian/pull/2050), [Tb-ls3399](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2146), [Hisense-hs530r](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/572), [Tpm312](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2403), [ZK-rk39a](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2446), [YSKJ](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2673), [Fmx1-Pro](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2691), [Fmx1-Pro-B](https://github.com/ophub/fnnas/issues/250), [Sv-33a6x](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/748), [Sv-33a6x(VPU)](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3372), [AIO-3399B](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3185), [AIO-3399C](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3339), [AIO-3399C(AI)](https://github.com/ophub/fnnas/issues/108), [TaraM](https://github.com/ophub/u-boot/pull/28), [NanoPC-T4](https://github.com/ophub/u-boot/pull/30), [Firefly-Core-3399-JD4](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3354), [GEA-6319](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3383), [NanoPi-SOM-RK3399](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3573), [SZ3390](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3644), [H339PC](https://github.com/ophub/fnnas/issues/647), [K4(LZK4)](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3722), [TPS781](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3725), [AI3399-C](https://github.com/ophub/fnnas/pull/694), [HD9901](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3777) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable)<br />[rk35xx](https://github.com/ophub/kernel/releases/tag/kernel_rk35xx) |
| rk3568 | [FastRhino-R66S](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1061), [FastRhino-R68S](https://github.com/ophub/amlogic-s9xxx-armbian/issues/774), [Radxa-E25](https://wiki.radxa.com/Rock3/CM/CM3I/E25), [NanoPi-R5S](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1217), [NanoPi-R5C](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1217), [HLink-H66K](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1726), [HLink-H68K](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1726), [HLink-H69K](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1726), [Seewo-sv21](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2017), [Mrkaio-m68s](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2155), [Swan1-w28](https://github.com/ophub/amlogic-s9xxx-armbian/pull/2407), [Ruisen-box](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2508), [DG-TN3568](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2661), [Alark35-3500](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2911), [MMBox-Anas3035](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2995), [Wocyber-A3](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2978), [Photonicat](https://github.com/ophub/amlogic-s9xxx-openwrt/pull/827), [NSY-G16-Plus](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/845), [NSY-G68-Plus](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/845), [BDY-G18-Pro](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/847), [Gzpeite-P01](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3221), [LZ-D3568](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3387), [LZ-K3568](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3304), [BDKJ-One](https://github.com/ophub/u-boot/pull/29), [Station-P2](https://github.com/ophub/fnnas/pull/350), [Lyt-t68m](https://github.com/ophub/fnnas/issues/435), [LubanCat-2](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3488), [Rock-3A](https://github.com/ophub/fnnas/pull/689), [Rock-3B](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3518), [EasePi-A2](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3525), [Roceos-K40Pro](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3530), [DG-Nas-Lite](https://github.com/ophub/fnnas/issues/8), [Houzzkit-F1](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3625), [Youyeetoo-YY3568](https://github.com/ophub/fnnas/issues/633), [DC_A568](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3407), [Z93A](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3762) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable)<br />[rk35xx](https://github.com/ophub/kernel/releases/tag/kernel_rk35xx) |
| rk3566 | [Panther-X2](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1319), [JP-TvBox](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1867), [LCKFB-Taishan-Pi](https://github.com/ophub/amlogic-s9xxx-armbian/pull/2538), [WXY-OEC-turbo-4g](https://github.com/ophub/amlogic-s9xxx-armbian/pull/2736), [Station-M2](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/744), [Orange-Pi-3B](https://github.com/ophub/fnnas/issues/261), [X88Pro20](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3443), [LubanCat-1](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3488), [Rock-3C](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3521), [Inspur-MD1000](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3503), [KICKPI-K11C-V12](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3716), [Torder-R10D](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3743), [H96-tvbox](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/975), [CX3566-Z](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3802) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable)<br />[rk35xx](https://github.com/ophub/kernel/releases/tag/kernel_rk35xx) |
| rk3528 | [HLink-H28K](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1726), [Radxa-E20C](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2324), [H96-Max-M2](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2404), [HK1-Rbox-K8S](https://github.com/ophub/fnnas/issues/464), [HT2](https://github.com/ophub/fnnas/issues/464), [CD1000](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3302), [P51(X88-Pro-13)](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3597), [XingYiCloud](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/958), [P52(VNPT-MyTV-Net-1)](https://github.com/ophub/amlogic-s9xxx-armbian/pull/3723) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable)<br />[rk35xx](https://github.com/ophub/kernel/releases/tag/kernel_rk35xx) |
| rk3328 | [BeikeYun](https://github.com/ophub/amlogic-s9xxx-armbian/issues/852), [Chainedbox-L1-Pro](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1680), [Station-M1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1313), [Bqeel-MVR9](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1313), [Renegade/Firefly](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1861) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable)<br />[rk35xx](https://github.com/ophub/kernel/releases/tag/kernel_rk35xx) |
| rk3318 | [RX3318-Box](https://github.com/ophub/amlogic-s9xxx-armbian/pull/2129) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| h618 | [OrangePi-Zero3](https://github.com/ophub/fnnas/issues/158), [H618-DevBoard(PCDN)](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3479), [Vontar-h618](https://github.com/ophub/fnnas/issues/525), [BT-100M](https://github.com/ophub/fnnas/issues/525), [BT-1000M](https://github.com/ophub/fnnas/issues/525), [PaiNet-P3](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3485), [PaiNet-P5](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3577), [X98H](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3434), [X98H-100MiB](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3717), [AI-Douhe](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3556), [CJDS](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3652), [YDZY-box](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3786) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| h6 | [Vplus](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1100), [Tanix-TX6](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3534), [TX6-H](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3528), [T95-max](https://github.com/ophub/fnnas/issues/546), [TQC-A01](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1638) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |

> [!TIP]
> Hiện tại, [box s905](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1173) chỉ có thể sử dụng với `TF/SD/USB`; các model box khác đều hỗ trợ ghi vào `EMMC`. Để biết thêm thông tin, hãy xem [✅ Danh sách thiết bị được hỗ trợ](build-armbian/armbian-files/common-files/etc/model_database.conf). Để thêm hỗ trợ cho thiết bị mới, xem Mục 12.15 của tài liệu: [✳️Thêm thiết bị mới được hỗ trợ](documents/README.md#1215-how-to-add-new-supported-devices). Vui lòng đọc [📚Tài liệu hướng dẫn sử dụng Armbian](./documents) trước khi dùng, vì tài liệu có sẵn giải pháp cho các sự cố thường gặp.

## Hướng dẫn cài đặt và nâng cấp Armbian

Hãy chọn hệ thống Armbian phù hợp với model thiết bị của bạn. Tham khảo tài liệu tương ứng để biết hướng dẫn sử dụng riêng cho từng thiết bị.

- ### Cài đặt Armbian vào EMMC
1. Với các thiết bị nền tảng `Rockchip`, tham khảo [Chương 8](documents#8-installing-armbian-to-emmc) của tài liệu.
2. Với các thiết bị nền tảng `Amlogic` và `Allwinner`, dùng các công cụ như [Rufus](https://rufus.ie/) hoặc [balenaEtcher](https://www.balena.io/etcher/) để ghi hệ thống vào USB, sau đó cắm USB vào thiết bị. Đăng nhập vào hệ thống Armbian (người dùng mặc định: root, mật khẩu mặc định: 1234) và nhập lệnh:
```shell
armbian-install
```

| Tham số (tùy chọn) | Mặc định | Giá trị | Mô tả |
| --- | --- | --- | --- |
| -m | no | yes/no | Sử dụng u-boot mainline |
| -a | yes | yes/no | Sử dụng công cụ điều chỉnh phân vùng [ampart](https://github.com/7Ji/ampart) |
| -l | no | yes/no | Hiển thị danh sách thiết bị đầy đủ |

Ví dụ: `armbian-install -m yes -a no`

- ### Cập nhật kernel Armbian
Đăng nhập vào hệ thống Armbian và nhập lệnh:

```shell
# Chạy với quyền root (sudo -i)
# Nếu không chỉ định tham số, hệ thống sẽ cập nhật lên phiên bản mới nhất.
armbian-update
```

| Tham số (tùy chọn) | Mặc định | Giá trị | Mô tả |
| --- | --- | --- | --- |
| -r | ophub/kernel | `<owner>/<repo>` | Đặt repository trên github.com dùng để tải kernel |
| -u | Tự động | stable/flippy/beta/rk3588/rk35xx | Đặt [hậu tố tag](https://github.com/ophub/kernel/releases) của kernel |
| -k | Phiên bản mới nhất | Phiên bản kernel | Đặt [phiên bản kernel](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| -b | yes | yes/no | Tự động sao lưu kernel đang dùng khi cập nhật |
| -d | deb | tar/deb | Đặt định dạng gói kernel ưu tiên. Nếu không có sẵn, script sẽ tự động thử định dạng còn lại. Khuyến nghị dùng định dạng `deb` khi biên dịch driver tùy chỉnh. |
| -m | no | yes/no | Sử dụng u-boot mainline |
| -s | none | none/DiskName | [SOS] Khôi phục kernel hệ thống trên eMMC/NVMe/sdX hoặc các ổ đĩa khác |
| -h | none | none | Xem thông tin trợ giúp |

Ví dụ: `armbian-update -k 5.15 -u stable -d deb`

Khi chỉ định phiên bản kernel bằng tham số `-k`, bạn có thể nhập số phiên bản chính xác (ví dụ: `armbian-update -k 5.15.50`) hoặc chỉ nhập dòng kernel (ví dụ: `armbian-update -k 5.15`). Khi chỉ định dòng kernel, hệ thống sẽ tự động dùng phiên bản mới nhất trong dòng đó.

Trong quá trình cập nhật kernel, kernel đang chạy sẽ được tự động sao lưu vào thư mục `/ddbr/backup`, giữ lại 3 phiên bản gần nhất. Nếu kernel mới cài đặt không ổn định, bạn có thể khôi phục kernel sao lưu bất cứ lúc nào. Nếu việc cập nhật kernel khiến hệ thống không thể khởi động, hãy dùng `armbian-update -s` để khôi phục kernel hệ thống. Xem thêm chi tiết tại [Tài liệu trợ giúp](documents#10-updating-armbian-kernel).

- ### Thay đổi nguồn phần mềm của Armbian
Đăng nhập vào hệ thống Armbian và nhập lệnh:

```shell
armbian-apt
```

Chọn nguồn phần mềm phù hợp với quốc gia hoặc khu vực của bạn có thể cải thiện đáng kể tốc độ tải. Xem thêm chi tiết tại [Tài liệu trợ giúp](documents#11-installing-common-software).

- ### Cài đặt phần mềm thông dụng
Đăng nhập vào hệ thống Armbian và nhập lệnh:

```shell
armbian-software
```

Lệnh `armbian-software -u` cập nhật danh sách trung tâm phần mềm trên máy. Dựa trên phản hồi của người dùng tại [Issues](https://github.com/ophub/amlogic-s9xxx-armbian/issues), các [phần mềm](build-armbian/armbian-files/common-files/usr/share/ophub/armbian-software/software-list.conf) thông dụng đã dần được tích hợp với tính năng cài đặt/cập nhật/gỡ cài đặt chỉ bằng một cú nhấp. Bao gồm `Docker image`, `phần mềm desktop`, `dịch vụ ứng dụng`, v.v. Xem [hướng dẫn chi tiết](documents/armbian_software.md).

- ### Thay đổi cấu hình Armbian
Đăng nhập vào hệ thống Armbian và nhập lệnh:

```shell
armbian-config
```

- ### Tạo Swap cho Armbian
Nếu bạn thấy bộ nhớ của thiết bị không đủ khi chạy các ứng dụng tốn nhiều bộ nhớ như `Docker`, bạn có thể tạo phân vùng bộ nhớ ảo `swap` để dùng một phần dung lượng ổ đĩa làm bộ nhớ bổ sung. Đơn vị của tham số là `GB`, giá trị mặc định là `1`.

Đăng nhập vào hệ thống Armbian và nhập lệnh:

```shell
armbian-swap 1
```

- ### Điều khiển màn hình LED
Đăng nhập vào hệ thống Armbian và nhập lệnh:

```shell
armbian-openvfd
```

Gỡ lỗi theo [Hướng dẫn điều khiển hiển thị màn hình LED](documents/led_screen_display_control.md).

- ### Sao lưu/Khôi phục hệ thống gốc trên EMMC
Hỗ trợ sao lưu và khôi phục phân vùng `EMMC` của thiết bị thông qua `TF/SD/USB`. Trước khi cài Armbian lên thiết bị mới, khuyến nghị sao lưu hệ thống Android TV gốc để có thể khôi phục khi cần.

Khởi động hệ thống Armbian từ `TF/SD/USB` và nhập lệnh:

```shell
armbian-ddbr
```

Tại màn hình nhắc, nhập `b` để sao lưu hệ thống, hoặc `r` để khôi phục.

> [!IMPORTANT]
> Ngoài ra, hệ thống Android cũng có thể được flash trực tiếp vào eMMC qua cáp USB. Các image hệ thống Android có sẵn trong [Tools](https://github.com/ophub/kernel/releases/tag/tools).

- ### Biên dịch kernel trong Armbian
Để biết hướng dẫn biên dịch kernel, xem tài liệu [Compile Kernel](compile-kernel). Đăng nhập vào hệ thống Armbian và nhập lệnh:

```shell
armbian-kernel -u
armbian-kernel -k 6.6.12
```

- ### Hướng dẫn sử dụng khác
Để cập nhật tất cả script dịch vụ trong hệ thống lên phiên bản mới nhất, đăng nhập vào hệ thống Armbian và nhập lệnh:

```shell
armbian-sync
```

Để xem các sự cố thường gặp khi sử dụng Armbian và cách giải quyết, xem [documents](documents).

## Đóng gói cục bộ

1. Clone repository về máy: `git clone --depth 1 https://github.com/ophub/amlogic-s9xxx-armbian.git`
2. Cài đặt các gói phần mềm cần thiết (lấy Ubuntu 24.04 làm ví dụ)
Vào thư mục gốc `~/amlogic-s9xxx-armbian`, sau đó chạy lệnh cài đặt:

```shell
sudo apt-get update -y
sudo apt-get full-upgrade -y
# Với Ubuntu-24.04
sudo apt-get install -y $(cat compile-kernel/tools/script/ubuntu2404-build-armbian-depends)
```

3. Vào thư mục gốc `~/amlogic-s9xxx-armbian`, tạo thư mục `build/output/images`, rồi tải file image Armbian (ví dụ: `Armbian_21.11.0-trunk_Odroidn2_current_5.15.50.img`) lên thư mục `~/amlogic-s9xxx-armbian/build/output/images`. Hãy giữ nguyên số phiên bản phát hành (ví dụ: `21.11.0`) và số phiên bản kernel (ví dụ: `5.15.50`) trong tên file gốc, vì chúng sẽ được dùng để đặt tên cho hệ thống Armbian được đóng gói lại.
4. Vào thư mục gốc `~/amlogic-s9xxx-armbian` và chạy `sudo ./rebuild -b s905x3 -k 6.6.12` để tạo image Armbian cho board được chỉ định. File đầu ra được lưu trong thư mục `build/output/images`.
- ### Mô tả tham số đóng gói cục bộ
| Tham số | Ý nghĩa | Mô tả |
| --- | --- | --- |
| -b | Board | Chỉ định tên mã thiết bị đích (mặc định là `all`). Bạn có thể chỉ định một thiết bị (ví dụ: `-b s905x3`) hoặc nối nhiều tên mã bằng dấu gạch dưới để biên dịch cùng lúc (ví dụ: `-b s905x3_s905d`). Tham số này cũng hỗ trợ các từ khóa đặc biệt để biên dịch hàng loạt: `all` biên dịch mọi thiết bị trong cơ sở dữ liệu, `first50` biên dịch 50 thiết bị đầu tiên, `range50_100` biên dịch các thiết bị từ thứ 51 đến thứ 100 (tương tự với `range100_150`), và `last20` biên dịch 20 thiết bị cuối cùng. Ngoài ra, bạn có thể biên dịch theo nền tảng phần cứng (`amlogic`, `rockchip`, `allwinner`) để build toàn bộ image của nền tảng đó, ví dụ: `-b amlogic`. Thêm số vào sau tên nền tảng cho phép bạn biên dịch một phạm vi cụ thể trong danh sách hỗ trợ của nền tảng đó; ví dụ: `-b amlogic50` build 50 thiết bị đầu tiên của nền tảng Amlogic, và `-b amlogic50_100` build các thiết bị từ thứ 51 đến thứ 100. Để xem danh sách đầy đủ tên mã thiết bị được hỗ trợ, vui lòng tham khảo các mục cấu hình `BOARD` trong [model_database.conf](build-armbian/armbian-files/common-files/etc/model_database.conf). Mặc định: `all` |
| -r | KernelRepo | Chỉ định `<owner>/<repo>` của repository kernel trên github.com. Mặc định: `ophub/kernel` |
| -u | kernelUsage | Đặt `hậu tố tag` của kernel sử dụng, như [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable), [flippy](https://github.com/ophub/kernel/releases/tag/kernel_flippy), [beta](https://github.com/ophub/kernel/releases/tag/kernel_beta). Mặc định: `stable` |
| -k | Kernel | Chỉ định [phiên bản kernel](https://github.com/ophub/kernel/releases/tag/kernel_stable), ví dụ `-k 6.6.12`. Nối nhiều kernel bằng `_`, ví dụ `-k 6.6.12_5.15.50`. Phiên bản kernel được chỉ định tự do bằng tham số `-k` chỉ có hiệu lực với kernel dùng `stable/flippy/beta`. Các dòng kernel khác như [rk3588](https://github.com/ophub/kernel/releases/tag/kernel_rk3588) / [rk35xx](https://github.com/ophub/kernel/releases/tag/kernel_rk35xx) chỉ có thể dùng các kernel cụ thể. |
| -a | AutoKernel | Đặt có tự động dùng kernel mới nhất trong cùng dòng hay không. Khi là `true`, hệ thống sẽ kiểm tra repository kernel để tìm phiên bản mới hơn trong dòng được chỉ định bởi `-k` (ví dụ: 6.6.12), và nếu có sẽ tự động dùng phiên bản mới nhất. Khi là `false`, sẽ dùng đúng phiên bản được chỉ định. Mặc định: `true` |
| -t | RootfsType | Đặt loại hệ thống tệp của phân vùng ROOTFS. Tùy chọn: `ext4` hoặc `btrfs`. Ví dụ: `-t btrfs`. Mặc định: `ext4` |
| -s | Size | Đặt kích thước phân vùng của image. Để chỉ đặt phân vùng ROOTFS, chỉ định một giá trị (ví dụ: `-s 2560`). Để đặt cả BOOTFS và ROOTFS, nối chúng bằng `/` (ví dụ: `-s 512/2560`). Mặc định: `512/3000` |
| -n | BuilderName | Đặt chữ ký người build hệ thống Armbian. Không chứa dấu cách. Mặc định: không có |

- `sudo ./rebuild`: Dùng cấu hình mặc định để đóng gói tất cả các model thiết bị.
- `sudo ./rebuild -b s905x3 -k 6.6.12`: Khuyến nghị. Build với cấu hình mặc định cho kernel được chỉ định.
- `sudo ./rebuild -b s905x3 -k 6.1.y`: Build với cấu hình mặc định, dùng kernel mới nhất trong dòng 6.1.y.
- `sudo ./rebuild -b s905x3_s905d -k 6.6.12_5.15.50`: Build với cấu hình mặc định cho nhiều kernel cùng lúc. Dùng `_` để nối nhiều kernel.
- `sudo ./rebuild -b s905x3 -k 6.6.12 -s 2560`: Build một kernel và một model với cấu hình mặc định; kích thước phân vùng ROOTFS đặt là 2560 MiB.
- `sudo ./rebuild -b s905x3_s905d`: Build tất cả kernel cho nhiều model với cấu hình mặc định. Dùng `_` để nối nhiều model.
- `sudo ./rebuild -k 6.6.12_5.15.50`: Build tất cả model với cấu hình mặc định và nhiều kernel được chỉ định. Dùng `_` để nối các kernel.
- `sudo ./rebuild -k 6.6.12_5.15.50 -a true`: Giống như trên, kèm tự động nâng cấp lên kernel mới nhất trong từng dòng.
- `sudo ./rebuild -t btrfs -s 2560 -k 6.6.12`: Build tất cả model với hệ thống tệp btrfs, ROOTFS 2560 MiB và kernel 6.6.12.
## Sử dụng GitHub Actions để biên dịch

1. Các file cấu hình workflow nằm trong thư mục [.github/workflows/](.github/workflows/).
2. Build mới: Trên trang [Actions](https://github.com/ophub/amlogic-s9xxx-armbian/actions), chọn ***`Build Armbian server image`*** để dùng workflow [build-armbian-arm64-server-image.yml](.github/workflows/build-armbian-arm64-server-image.yml). Bạn có thể chọn dòng Ubuntu (ví dụ: `resolute`) hoặc dòng Debian (ví dụ: `trixie`). Nhấp ***`Run workflow`*** để bắt đầu build.
3. Build lại: Nếu [Releases](https://github.com/ophub/amlogic-s9xxx-armbian/releases) đã có sẵn các file `Armbian_.*-trunk_.*.img.gz` đã biên dịch và bạn chỉ cần đóng gói lại cho các board khác, hãy bỏ qua bước biên dịch từ mã nguồn và dùng [build-armbian-using-releases-files.yml](.github/workflows/build-armbian-using-releases-files.yml) để build lần hai.
4. Để dùng các hệ thống Armbian khác (ví dụ: image [odroidn2](https://armbian.tnahosting.net/dl/odroidn2/archive/) từ trang tải chính thức [armbian.tnahosting.net](https://armbian.tnahosting.net/dl/)), chỉ cần tham chiếu script của repository này trong file workflow [build-armbian-using-official-image.yml](.github/workflows/build-armbian-using-official-image.yml) để tái cấu trúc Armbian nhằm hỗ trợ các thiết bị khác. Ví dụ:
```yaml
- name: Build Armbian
  uses: ophub/amlogic-s9xxx-armbian@main
  with:
    build_target: armbian
    armbian_path: build/output/images/*.img
    armbian_board: s905d_s905x3_s922x_s905x
    armbian_kernel: 6.12.y_6.18.y
```

- ### Mô tả tham số đầu vào của GitHub Actions
Các tham số này tương ứng với các tùy chọn lệnh đóng gói cục bộ đã mô tả ở trên.

| Tham số | Mặc định | Mô tả |
| --- | --- | --- |
| armbian_path | None | Đặt đường dẫn của file Armbian gốc. Hỗ trợ đường dẫn file trong workflow (ví dụ: `build/output/images/*.img`) và URL tải qua mạng (ví dụ: `https://dl.armbian.com/*/Armbian_*.img.xz`). |
| armbian_board | all | Đặt `board` cần đóng gói cho box, tham khảo `-b` |
| kernel_repo | ophub/kernel | Chỉ định `<owner>/<repo>` của repository kernel trên github.com, tham khảo `-r` |
| kernel_usage | stable | Đặt `hậu tố tag` của kernel sử dụng. Tham khảo `-u` |
| armbian_kernel | 6.12.y_6.18.y | Đặt [phiên bản](https://github.com/ophub/kernel/releases/tag/kernel_stable) kernel, tham khảo `-k` |
| auto_kernel | true | Đặt có tự động dùng phiên bản kernel mới nhất trong cùng dòng hay không, tham khảo `-a` |
| armbian_fstype | ext4 | Đặt loại hệ thống tệp của phân vùng ROOTFS, tham khảo `-t` |
| armbian_size | 512/3000 | Đặt kích thước các phân vùng BOOTFS và ROOTFS của hệ thống, tham khảo `-s` |
| armbian_files | false | Thêm các file Armbian tùy chỉnh. Khi được đặt, tất cả file trong thư mục này sẽ được sao chép vào [common-files](build-armbian/armbian-files/common-files). Cấu trúc thư mục phải phản chiếu thư mục gốc của Armbian để đảm bảo file được ghi đè đúng chỗ (ví dụ: các file cấu hình mặc định nên đặt trong `etc/default/`). |
| builder_name | None | Đặt chữ ký người build hệ thống Armbian, tham khảo `-n` |

- ### Mô tả biến đầu ra của GitHub Actions
Việc tải lên `Releases` yêu cầu `quyền đọc và ghi của Workflow` cho repository. Xem [hướng dẫn sử dụng](documents/README.md#2-set-up-private-variable-github_token) để biết chi tiết.

| Tham số | Mặc định | Mô tả |
| --- | --- | --- |
| ${{ env.PACKAGED_OUTPUTPATH }} | out | Đường dẫn đầu ra của các file hệ thống Armbian |
| ${{ env.PACKAGED_OUTPUTDATE }} | 04.13.1058 | Ngày đóng gói (tháng.ngày.giờphút) |
| ${{ env.PACKAGED_STATUS }} | success | Trạng thái đóng gói: success / failure |

## Build Docker image của Armbian

Để tạo [Docker](https://hub.docker.com/u/ophub) image cho hệ thống Armbian, tham khảo script build [armbian_docker](./compile-kernel/tools/script/docker).

## Biên dịch kernel bằng GitHub Actions

Để biết hướng dẫn biên dịch kernel, xem [compile-kernel](compile-kernel).

```yaml
- name: Compile the kernel
  uses: ophub/amlogic-s9xxx-armbian@main
  with:
    build_target: kernel
    kernel_version: 6.12.y_6.18.y
    kernel_auto: true
    kernel_sign: -yourname
```

## Những người đóng góp cho Armbian

Trước hết, xin cảm ơn [150balbes](https://github.com/150balbes) vì những đóng góp xuất sắc và nền tảng vững chắc đã đặt ra để chạy Armbian trên các TV box Amlogic. Hệ thống [Armbian](https://github.com/armbian/build) được biên dịch ở đây sử dụng mã nguồn chính thức mới nhất để build theo thời gian thực. Cách tiếp cận phát triển được lấy cảm hứng từ các bài hướng dẫn của những tác giả như [ebkso](https://www.kflyo.com/howto-compile-armbian-for-n1-box). Cảm ơn sự cống hiến và chia sẻ của mọi người, giúp Armbian chạy được trên ngày càng nhiều thiết bị.

[u-boot](https://github.com/ophub/u-boot), [kernel](https://github.com/ophub/kernel) và các tài nguyên khác được dùng trong hệ thống này chủ yếu có nguồn từ dự án [unifreq/openwrt_packit](https://github.com/unifreq/openwrt_packit). Một số file do người dùng đóng góp thông qua [Pull Request](https://github.com/ophub/amlogic-s9xxx-armbian/pulls) và [Issues](https://github.com/ophub/amlogic-s9xxx-armbian/issues) trong các dự án như [amlogic-s9xxx-openwrt](https://github.com/ophub/amlogic-s9xxx-openwrt), [amlogic-s9xxx-armbian](https://github.com/ophub/amlogic-s9xxx-armbian), [luci-app-amlogic](https://github.com/ophub/luci-app-amlogic), [u-boot](https://github.com/ophub/u-boot) và [kernel](https://github.com/ophub/kernel). Để ghi nhận những người tiên phong và những người đóng góp này, mọi đóng góp kể từ khi repository được tạo (`2021-09-19`) đều được ghi lại trong [CONTRIBUTORS.md](https://github.com/ophub/amlogic-s9xxx-armbian/blob/main/CONTRIBUTORS.md). Một lần nữa xin cảm ơn mọi người đã thổi luồng sinh khí và mục đích mới cho những thiết bị này.

## Các bản phân phối khác

- Dự án [amlogic-s9xxx-openwrt](https://github.com/ophub/amlogic-s9xxx-openwrt) cung cấp hệ thống `OpenWrt` cho TV box, cũng áp dụng được cho các thiết bị được Armbian hỗ trợ.
- Dự án [fnnas](https://github.com/ophub/fnnas) cung cấp hệ thống `FnNAS` cho TV box, cũng áp dụng được cho các thiết bị được Armbian hỗ trợ.
- [unifreq](https://github.com/unifreq/openwrt_packit) đã tạo các hệ thống `OpenWrt` cho rất nhiều thiết bị Amlogic, Rockchip và Allwinner, là dự án chuẩn mực trong cộng đồng. Rất khuyến khích tham khảo.
- [Scirese](https://github.com/Scirese/alarm) đã thử nghiệm việc build, cài đặt và sử dụng các hệ thống `Arch Linux ARM` / `Manjaro` trên Android TV box. Xem repository của anh ấy để biết chi tiết.
- [7Ji](https://7ji.github.io/) đã đăng các bài viết về kỹ thuật đảo ngược và phát triển cho nền tảng Amlogic, bao gồm các chủ đề như cài đặt ArchLinux ARM và phân tích cơ chế khởi động của Amlogic. Dự án [ampart](https://github.com/7Ji/ampart) của anh ấy cung cấp công cụ phân vùng để đọc và chỉnh sửa bảng phân vùng eMMC và phân vùng DTB của Amlogic, cho phép tận dụng 100% dung lượng eMMC. Dự án [amlogic-s9xxx-archlinuxarm](https://github.com/7Ji/amlogic-s9xxx-archlinuxarm) cung cấp hướng dẫn build và sử dụng `Arch Linux ARM`. Dự án [YAopenvfD](https://github.com/7Ji/YAopenvfD) đưa ra một bản triển khai thay thế cho openvfd daemon.
- [13584452567](https://github.com/13584452567) là người tiên phong hỗ trợ thiết bị `Rockchip` trong repository này. Nhờ những đóng góp của anh ấy, hỗ trợ đã được mở rộng cho nhiều thiết bị `Rockchip` như [EAIDK-610](https://github.com/ophub/amlogic-s9xxx-armbian/pull/991), [King3399](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1080), [TN3399](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1094), [Kylin3399](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1132), [ZCube1-Max](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1247), [tvi3315a](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1687), [xiaobao](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1698), và nhiều thiết bị khác. Anh cũng duy trì các [kernel](https://github.com/13584452567/linux-6.6.y) chuyên biệt cho các thiết bị `Allwinner` như [TQC-A01](https://github.com/ophub/amlogic-s9xxx-armbian/pull/1638), đồng thời hỗ trợ kỹ thuật và đưa ra nhiều giải pháp trong [Discussions](https://github.com/ophub/amlogic-s9xxx-armbian/discussions/1634) và [Issues](https://github.com/ophub/amlogic-s9xxx-armbian/issues), đóng góp đáng kể cho cộng đồng.
- [cooip-jm](https://github.com/cooip-jm) chia sẻ nhiều hướng dẫn về Armbian, LXC, Docker, AdGuard và các ứng dụng khác trong [wiki](https://github.com/cooip-jm/About-openwrt/wiki) của anh ấy. Rất đáng đọc.
- [weixr18](https://github.com/weixr18) đã chia sẻ một skill bring-up/porting Linux cho các board Rockchip trong dự án mã nguồn mở [rk-linux-bringup-skill](https://github.com/weixr18/rk-linux-bringup-skill). Với skill này, một AI agent có thể trở thành đối tác phát triển của bạn, hướng dẫn bạn từng bước chuyển một board cũ chỉ chạy firmware gốc sang Armbian hoặc Linux mainline.
## Liên kết

- [armbian](https://github.com/armbian/build)
- [unifreq](https://github.com/unifreq)
- [kernel.org](https://kernel.org)
## Giấy phép

amlogic-s9xxx-armbian © OPHUB được cấp phép theo [GPL-2.0](LICENSE)

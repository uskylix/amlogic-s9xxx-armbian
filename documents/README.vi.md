# Hướng dẫn biên dịch và sử dụng Armbian

[English Instructions](README.md) | [中文说明](README.cn.md) | [日本語説明](README.ja.md) | [Tiếng Việt](README.vi.md)

GitHub Actions là dịch vụ CI/CD của Microsoft, cung cấp môi trường máy chủ ảo hiệu năng cao để biên dịch, kiểm thử, đóng gói và triển khai dự án. Kho công khai có thể sử dụng miễn phí, không giới hạn thời gian; mỗi lượt chạy tối đa 6 giờ, đủ cho việc biên dịch Armbian (thường hoàn tất trong khoảng 3 giờ). Dự án được chia sẻ nhằm mục đích trao đổi kỹ thuật và kinh nghiệm. Không thực hiện tấn công mạng gây hại hoặc sử dụng GitHub Actions sai mục đích.

# Mục lục

- [Hướng dẫn biên dịch và sử dụng Armbian](#hướng-dẫn-biên-dịch-và-sử-dụng-armbian)
- [Mục lục](#mục-lục)
  - [1. Đăng ký tài khoản GitHub](#1-đăng-ký-tài-khoản-github)
  - [2. Thiết lập biến bí mật GITHUB\_TOKEN](#2-thiết-lập-biến-bí-mật-github_token)
  - [3. Fork kho lưu trữ và thiết lập quyền Workflow](#3-fork-kho-lưu-trữ-và-thiết-lập-quyền-workflow)
  - [4. Hướng dẫn tùy chỉnh các tệp hệ thống Armbian](#4-hướng-dẫn-tùy-chỉnh-các-tệp-hệ-thống-armbian)
  - [5. Biên dịch hệ thống](#5-biên-dịch-hệ-thống)
    - [5.1 Biên dịch thủ công](#51-biên-dịch-thủ-công)
    - [5.2 Biên dịch theo lịch](#52-biên-dịch-theo-lịch)
    - [5.3 Tùy chỉnh cấu hình hệ thống mặc định](#53-tùy-chỉnh-cấu-hình-hệ-thống-mặc-định)
    - [5.4 Mở rộng dung lượng biên dịch GitHub Actions bằng Logical Volume](#54-mở-rộng-dung-lượng-biên-dịch-github-actions-bằng-logical-volume)
    - [5.5 Tạo image Armbian Docker](#55-tạo-image-armbian-docker)
  - [6. Lưu hệ thống](#6-lưu-hệ-thống)
  - [7. Tải hệ thống](#7-tải-hệ-thống)
  - [8. Cài Armbian vào EMMC](#8-cài-armbian-vào-emmc)
    - [8.1 Cách cài đặt cho dòng Amlogic](#81-cách-cài-đặt-cho-dòng-amlogic)
    - [8.2 Cách cài đặt cho dòng Rockchip](#82-cách-cài-đặt-cho-dòng-rockchip)
      - [8.2.1 Cách cài đặt cho Radxa-Rock5B](#821-cách-cài-đặt-cho-radxa-rock5b)
        - [8.2.1.1 Cài hệ thống vào MicroSD](#8211-cài-hệ-thống-vào-microsd)
        - [8.2.1.2 Cài hệ thống vào eMMC](#8212-cài-hệ-thống-vào-emmc)
        - [8.2.1.3 Cài hệ thống lên NVMe](#8213-cài-hệ-thống-lên-nvme)
      - [8.2.2 Cách cài đặt cho FastRhino R66S](#822-cách-cài-đặt-cho-fastrhino-r66s)
      - [8.2.3 Cách cài đặt cho FastRhino R68S](#823-cách-cài-đặt-cho-fastrhino-r68s)
      - [8.2.4 Cách cài đặt cho Beikeyun](#824-cách-cài-đặt-cho-beikeyun)
      - [8.2.5 Cách cài đặt cho Chainedbox-L1-Pro](#825-cách-cài-đặt-cho-chainedbox-l1-pro)
      - [8.2.6 Cách cài đặt cho lckfb-tspi](#826-cách-cài-đặt-cho-lckfb-tspi)
    - [8.3 Cách cài đặt cho dòng Allwinner](#83-cách-cài-đặt-cho-dòng-allwinner)
    - [8.4 Cách cài Armbian phiên bản Docker](#84-cách-cài-armbian-phiên-bản-docker)
      - [8.4.1 Cài môi trường chạy Docker](#841-cài-môi-trường-chạy-docker)
      - [8.4.2 Cấu hình mạng macvlan](#842-cấu-hình-mạng-macvlan)
      - [8.4.3 Chạy container Armbian Docker](#843-chạy-container-armbian-docker)
  - [9. Biên dịch kernel Armbian](#9-biên-dịch-kernel-armbian)
    - [9.1 Cách thêm bản vá kernel tùy chỉnh](#91-cách-thêm-bản-vá-kernel-tùy-chỉnh)
    - [9.2 Cách tạo bản vá kernel](#92-cách-tạo-bản-vá-kernel)
    - [9.3 Cách tùy chỉnh biên dịch module trình điều khiển](#93-cách-tùy-chỉnh-biên-dịch-module-trình-điều-khiển)
  - [10. Cập nhật kernel Armbian](#10-cập-nhật-kernel-armbian)
  - [11. Cài đặt phần mềm thông dụng](#11-cài-đặt-phần-mềm-thông-dụng)
  - [12. Câu hỏi thường gặp](#12-câu-hỏi-thường-gặp)
    - [12.1 Bảng đối chiếu dtb và u-boot cho từng thiết bị](#121-bảng-đối-chiếu-dtb-và-u-boot-cho-từng-thiết-bị)
    - [12.2 Hướng dẫn điều khiển màn hình LED](#122-hướng-dẫn-điều-khiển-màn-hình-led)
    - [12.3 Cách khôi phục hệ thống Android TV gốc](#123-cách-khôi-phục-hệ-thống-android-tv-gốc)
      - [12.3.1 Sao lưu và khôi phục bằng Armbian-ddbr](#1231-sao-lưu-và-khôi-phục-bằng-armbian-ddbr)
      - [12.3.2 Khôi phục bằng công cụ nạp firmware Amlogic](#1232-khôi-phục-bằng-công-cụ-nạp-firmware-amlogic)
    - [12.4 Thiết lập box khởi động từ USB/TF/SD](#124-thiết-lập-box-khởi-động-từ-usbtfsd)
      - [12.4.1 Cài đặt Armbian lần đầu](#1241-cài-đặt-armbian-lần-đầu)
      - [12.4.2 Cài đặt lại hệ thống Armbian](#1242-cài-đặt-lại-hệ-thống-armbian)
    - [12.5 Tắt bộ thu hồng ngoại](#125-tắt-bộ-thu-hồng-ngoại)
    - [12.6 Chọn tệp khởi động](#126-chọn-tệp-khởi-động)
    - [12.7 Cấu hình mạng](#127-cấu-hình-mạng)
      - [12.7.1 Cấu hình mạng bằng Interfaces](#1271-cấu-hình-mạng-bằng-interfaces)
        - [12.7.1.1 Nhận địa chỉ IP qua DHCP](#12711-nhận-địa-chỉ-ip-qua-dhcp)
        - [12.7.1.2 Cấu hình thủ công địa chỉ IP tĩnh](#12712-cấu-hình-thủ-công-địa-chỉ-ip-tĩnh)
        - [12.7.1.3 Tạo mạng liên kết bằng OpenWrt trong Docker](#12713-tạo-mạng-liên-kết-bằng-openwrt-trong-docker)
      - [12.7.2 Quản lý mạng bằng NetworkManager](#1272-quản-lý-mạng-bằng-networkmanager)
        - [12.7.2.1 Tạo kết nối mạng mới](#12721-tạo-kết-nối-mạng-mới)
          - [12.7.2.1.1 Lấy tên giao diện mạng](#127211-lấy-tên-giao-diện-mạng)
          - [12.7.2.1.2 Lấy tên kết nối mạng hiện có](#127212-lấy-tên-kết-nối-mạng-hiện-có)
          - [12.7.2.1.3 Tạo kết nối mạng có dây](#127213-tạo-kết-nối-mạng-có-dây)
          - [12.7.2.1.4 Tạo kết nối mạng không dây](#127214-tạo-kết-nối-mạng-không-dây)
        - [12.7.2.2 Sửa SSID WiFi hoặc mật khẩu của kết nối không dây](#12722-sửa-ssid-wifi-hoặc-mật-khẩu-của-kết-nối-không-dây)
        - [12.7.2.3 Thay đổi phương thức cấp địa chỉ mạng](#12723-thay-đổi-phương-thức-cấp-địa-chỉ-mạng)
          - [12.7.2.3.1 Địa chỉ IP tĩnh - IPv4](#127231-địa-chỉ-ip-tĩnh---ipv4)
          - [12.7.2.3.2 DHCP nhận địa chỉ IP động - IPv4 / IPv6](#127232-dhcp-nhận-địa-chỉ-ip-động---ipv4-ipv6)
        - [12.7.2.4 Thay đổi địa chỉ MAC của kết nối mạng](#12724-thay-đổi-địa-chỉ-mac-của-kết-nối-mạng)
          - [12.7.2.4.1 Cách 1: Dùng lệnh nmcli để đổi địa chỉ MAC](#127241-cách-1-dùng-lệnh-nmcli-để-đổi-địa-chỉ-mac)
          - [12.7.2.4.2 Cách 2: Sửa địa chỉ MAC qua tệp cấu hình](#127242-cách-2-sửa-địa-chỉ-mac-qua-tệp-cấu-hình)
        - [12.7.2.5 Cách tắt IPv6](#12725-cách-tắt-ipv6)
      - [12.7.3 Cách bật kết nối không dây](#1273-cách-bật-kết-nối-không-dây)
      - [12.7.4 Cách bật Bluetooth](#1274-cách-bật-bluetooth)
    - [12.8 Cách thêm tác vụ khởi động](#128-cách-thêm-tác-vụ-khởi-động)
    - [12.9 Cách cập nhật tập lệnh dịch vụ hệ thống](#129-cách-cập-nhật-tập-lệnh-dịch-vụ-hệ-thống)
    - [12.10 Cách lấy thông tin phân vùng Android trên eMMC](#1210-cách-lấy-thông-tin-phân-vùng-android-trên-emmc)
      - [12.10.1 Lấy thông tin phân vùng](#12101-lấy-thông-tin-phân-vùng)
      - [12.10.2 Chia sẻ thông tin phân vùng](#12102-chia-sẻ-thông-tin-phân-vùng)
      - [12.10.3 Diễn giải thông tin phân vùng](#12103-diễn-giải-thông-tin-phân-vùng)
      - [12.10.4 Cài đặt lên eMMC](#12104-cài-đặt-lên-emmc)
    - [12.11 Cách biên dịch tệp u-boot](#1211-cách-biên-dịch-tệp-u-boot)
      - [12.11.1 Biên dịch u-boot cho thiết bị Amlogic](#12111-biên-dịch-u-boot-cho-thiết-bị-amlogic)
        - [12.11.1.1 Trích xuất tệp bootloader và dtb](#121111-trích-xuất-tệp-bootloader-và-dtb)
        - [12.11.1.2 Tạo tệp acs.bin](#121112-tạo-tệp-acsbin)
        - [12.11.1.3 Biên dịch tệp u-boot](#121113-biên-dịch-tệp-u-boot)
      - [12.11.2 Biên dịch u-boot cho thiết bị Rockchip](#12112-biên-dịch-u-boot-cho-thiết-bị-rockchip)
        - [12.11.2.1 Dùng tập lệnh biên dịch u-boot của Radxa](#121121-dùng-tập-lệnh-biên-dịch-u-boot-của-radxa)
        - [12.11.2.2 Dùng tập lệnh biên dịch u-boot của cm9vdA](#121122-dùng-tập-lệnh-biên-dịch-u-boot-của-cm9vda)
    - [12.12 Lỗi nhận diện dung lượng bộ nhớ](#1212-lỗi-nhận-diện-dung-lượng-bộ-nhớ)
    - [12.13 Cách dịch ngược tệp dtb](#1213-cách-dịch-ngược-tệp-dtb)
      - [12.13.1 Dịch ngược trực tiếp tệp dtb](#12131-dịch-ngược-trực-tiếp-tệp-dtb)
      - [12.13.2 Xuất DTS đầy đủ từ thiết bị đang chạy (khuyến nghị)](#12132-xuất-dts-đầy-đủ-từ-thiết-bị-đang-chạy-khuyến-nghị)
    - [12.14 Cách sửa thiết lập cmdline](#1214-cách-sửa-thiết-lập-cmdline)
    - [12.15 Cách thêm thiết bị được hỗ trợ](#1215-cách-thêm-thiết-bị-được-hỗ-trợ)
      - [12.15.1 Thêm tệp cấu hình thiết bị](#12151-thêm-tệp-cấu-hình-thiết-bị)
      - [12.15.2 Thêm tệp hệ thống](#12152-thêm-tệp-hệ-thống)
      - [12.15.3 Thêm tệp u-boot](#12153-thêm-tệp-u-boot)
        - [12.15.3.1 Kiểm tra sơ đồ phân vùng](#121531-kiểm-tra-sơ-đồ-phân-vùng)
        - [12.15.3.2 Sao lưu các phân vùng quan trọng](#121532-sao-lưu-các-phân-vùng-quan-trọng)
        - [12.15.3.3 Thêm tệp ghi phân vùng đặc biệt](#121533-thêm-tệp-ghi-phân-vùng-đặc-biệt)
      - [12.15.4 Thêm tệp điều khiển quy trình](#12154-thêm-tệp-điều-khiển-quy-trình)
    - [12.16 Khắc phục lỗi khởi động hoặc lỗi I/O khi ghi eMMC do tần số DTB](#1216-khắc-phục-lỗi-khởi-động-hoặc-lỗi-io-khi-ghi-emmc-do-tần-số-dtb)
    - [12.17 Khắc phục lỗi mất âm thanh ở phiên bản Bullseye](#1217-khắc-phục-lỗi-mất-âm-thanh-ở-phiên-bản-bullseye)
    - [12.18 Cách biên dịch tệp boot.scr](#1218-cách-biên-dịch-tệp-bootscr)
    - [12.19 Cách bật Remote Desktop và đổi cổng mặc định](#1219-cách-bật-remote-desktop-và-đổi-cổng-mặc-định)
    - [12.20 Hướng dẫn tối ưu điều khiển tắc nghẽn TCP](#1220-hướng-dẫn-tối-ưu-điều-khiển-tắc-nghẽn-tcp)
    - [12.21 Cách khắc phục lỗi phát hiện HDMI EDID](#1221-cách-khắc-phục-lỗi-phát-hiện-hdmi-edid)

## 1. Đăng ký tài khoản GitHub

Bạn cần có tài khoản để tùy chỉnh hệ thống. Truy cập github.com, nhấn `Sign up` ở góc trên bên phải và làm theo hướng dẫn để hoàn tất đăng ký.

## 2. Thiết lập biến bí mật GITHUB_TOKEN

Theo [tài liệu GitHub](https://docs.github.com/en/actions/security-guides/automatic-token-authentication), GitHub tự động tạo một secret `GITHUB_TOKEN` riêng khi bắt đầu mỗi workflow job để sử dụng trong workflow. Có thể dùng `${{ secrets.GITHUB_TOKEN }}` để xác thực trong job đó.

Khi dùng Actions để tạo image [Armbian Docker](../.github/workflows/build-armbian-arm64-docker-image.yml) và đẩy lên Docker Hub, cần thiết lập hai secret: `DOCKERHUB_USERNAME` và `DOCKERHUB_PASSWORD`. Trên trang kho lưu trữ, nhấn `Settings` ở góc trên bên phải, sau đó vào `Settings` > `Secrets and variables` > `Actions` > `Repository secrets` > `New repository secret` và thêm:

- Tên secret `DOCKERHUB_USERNAME`: tên người dùng đăng nhập Docker Hub.
- Tên secret `DOCKERHUB_PASSWORD`: mật khẩu đăng nhập Docker Hub.

## 3. Fork kho lưu trữ và thiết lập quyền Workflow

Truy cập https://github.com/ophub/amlogic-s9xxx-armbian, nhấn `Fork` ở góc trên bên phải để sao chép kho lưu trữ vào tài khoản của bạn. Sau khi fork xong, mở bản sao đó, vào `Settings` > `Actions` > `General` > `Workflow permissions` trong thanh điều hướng bên trái rồi lưu thiết lập. Minh họa:

<div style="width:100%;margin-top:40px;margin:5px;">
<img src=https://user-images.githubusercontent.com/68696949/167585338-841d3b05-8d98-4d73-ba72-475aad4a95a9.png width="300" />
</div>

## 4. Hướng dẫn tùy chỉnh các tệp hệ thống Armbian

Quy trình biên dịch hệ thống được cấu hình trong tệp [.github/workflows/build-armbian-arm64-server-image.yml](../.github/workflows/build-armbian-arm64-server-image.yml). Các tệp `.yml` khác trong thư mục workflows phụ trách những chức năng bổ sung. Hệ thống được biên dịch từ mã nguồn Armbian chính thức hiện hành. Tham khảo tài liệu chính thức để biết chi tiết các tham số.

```yaml
- name: Compile Armbian [ ${{ inputs.set_release }} ]
  id: compile
  if: ${{ steps.down.outputs.status }} == 'success' && !cancelled()
  run: |
    # Mô tả phương thức và tham số biên dịch: https://docs.armbian.com/Developer-Guide_Build-Options
    cd build/
        ./compile.sh RELEASE=${{ inputs.set_release }} BOARD=odroidn2 BRANCH=current BUILD_MINIMAL=no \
                      BUILD_ONLY=default HOST=armbian BUILD_DESKTOP=no EXPERT=yes KERNEL_CONFIGURE=no \
                      COMPRESS_OUTPUTIMAGE="sha" SHARE_LOG=yes
    echo "status=success" >> ${GITHUB_OUTPUT}
```

Khi biên dịch Armbian bằng `ophub`, tham số `armbian_files` cho phép thêm hoặc ghi đè các tệp tùy chỉnh trong thư mục [common-files](https://github.com/ophub/amlogic-s9xxx-armbian/tree/main/build-armbian/armbian-files/common-files). Cấu trúc thư mục phải khớp với hệ thống tệp gốc của Armbian để các tệp được chép vào đúng vị trí trong image (ví dụ: tệp cấu hình mặc định nên đặt trong thư mục con `etc/default/`). Ví dụ:

```yaml
- name: Rebuild Armbian
  uses: ophub/amlogic-s9xxx-armbian@main
  with:
    build_target: armbian
    armbian_path: build/output/images/*.img.gz
    armbian_files: files
    ...
```

## 5. Biên dịch hệ thống

Có thể biên dịch hệ thống thủ công, theo lịch hoặc khi xảy ra sự kiện cụ thể. Các mục dưới đây mô tả từng phương thức.

### 5.1 Biên dịch thủ công

Trong thanh điều hướng của kho lưu trữ, nhấn `Actions`, chọn `Build Armbian` > `Run workflow` > `Run workflow` để bắt đầu biên dịch. Quá trình thường mất khoảng 3 giờ và hoàn tất khi tất cả các bước kết thúc. Minh họa:

<div style="width:100%;margin-top:40px;margin:5px;">
<img src=https://user-images.githubusercontent.com/68696949/163203938-e7762b09-e6b8-4cf5-b1f1-9c67c1a29953.png width="300" />
<img src=https://user-images.githubusercontent.com/68696949/163204044-9c7a7429-47ee-4fce-b7dd-e217bebf6133.png width="300" />
<img src=https://user-images.githubusercontent.com/68696949/163204127-6b16b558-7e78-4c22-a28a-7b37b5a34fa3.png width="300" />
</div>

### 5.2 Biên dịch theo lịch

Trong tệp [.github/workflows/build-armbian-arm64-server-image.yml](../.github/workflows/build-armbian-arm64-server-image.yml), dùng Cron để thiết lập lịch biên dịch. Năm trường lần lượt là phút (0–59) / giờ (0–23) / ngày trong tháng (1–31) / tháng (1–12) / ngày trong tuần (0–6, Chủ Nhật–Thứ Bảy). Điều chỉnh giá trị theo nhu cầu. Múi giờ mặc định là UTC, hãy quy đổi sang múi giờ địa phương.

```yaml
schedule:
  - cron: '0 17 * * *'
```

### 5.3 Tùy chỉnh cấu hình hệ thống mặc định

Thông tin cấu hình hệ thống mặc định được lưu trong tệp [model_database.conf](../build-armbian/armbian-files/common-files/etc/model_database.conf); tên `BOARD` trong tệp phải là duy nhất.

Thiết bị có `BUILD` đặt là `yes` sẽ được đưa vào bản build mặc định và có thể sử dụng ngay. Thiết bị đặt là `no` sẽ không được đóng gói theo mặc định. Để dùng thiết bị chưa được đóng gói, tải hệ thống Armbian có cùng `FAMILY`, ghi vào `USB`, mở phân vùng khởi động USB trên máy tính rồi sửa `FDT dtb name` trong `/boot/uEnv.txt` cho khớp với thiết bị.

Khi biên dịch cục bộ, dùng tham số `-b`; với GitHub Actions, dùng tham số `armbian_board`. `-b all` đóng gói mọi thiết bị có `BUILD` đặt là `yes`. Nếu chỉ định rõ `BOARD`, thiết bị đó vẫn được đóng gói bất kể giá trị `BUILD`. Ví dụ: `-b r68s_s905x3-tx3_s905l3a-cm311`.

### 5.4 Mở rộng dung lượng biên dịch GitHub Actions bằng Logical Volume

GitHub Actions mặc định cung cấp 84 GB dung lượng biên dịch; sau khi trừ hệ điều hành và các gói cần thiết, còn khoảng 50 GB. Dung lượng này có thể không đủ khi biên dịch toàn bộ image. Có thể dùng logical volume để mở rộng lên khoảng 110 GB. Tham khảo tệp [.github/workflows/build-armbian-arm64-server-image.yml](../.github/workflows/build-armbian-arm64-server-image.yml), dùng các lệnh sau để tạo logical volume rồi chỉ định đường dẫn đó khi biên dịch.

```yaml
- name: Create simulated physical disk
  run: |
    mnt_size=$(expr $(df -h /mnt | tail -1 | awk '{print $4}' | sed 's/[[:alpha:]]//g' | sed 's/\..*//') - 1)
    root_size=$(expr $(df -h / | tail -1 | awk '{print $4}' | sed 's/[[:alpha:]]//g' | sed 's/\..*//') - 4)
    sudo truncate -s "${mnt_size}"G /mnt/mnt.img
    sudo truncate -s "${root_size}"G /root.img
    sudo losetup /dev/loop6 /mnt/mnt.img
    sudo losetup /dev/loop7 /root.img
    sudo pvcreate /dev/loop6
    sudo pvcreate /dev/loop7
    sudo vgcreate github /dev/loop6 /dev/loop7
    sudo lvcreate -n runner -l 100%FREE github
    sudo mkfs.xfs /dev/github/runner
    sudo mkdir -p /builder
    sudo mount /dev/github/runner /builder
    sudo chown -R runner:runner /builder
    df -Th
```

### 5.5 Tạo image Armbian Docker

Để tạo image Armbian [Docker](https://hub.docker.com/u/ophub), tham khảo tập lệnh build [armbian_docker](../compile-kernel/tools/script/docker).

## 6. Lưu hệ thống

Cấu hình lưu hệ thống cũng nằm trong tệp [.github/workflows/build-armbian-arm64-server-image.yml](../.github/workflows/build-armbian-arm64-server-image.yml). Tập lệnh sẽ tự động tải hệ thống đã biên dịch lên GitHub Releases.

```yaml
- name: Upload Armbian image to Release
  uses: ophub/upload-to-release@main
  if: ${{ env.PACKAGED_STATUS }} == 'success' && !cancelled()
  with:
    tag: Armbian_${{ env.ARMBIAN_RELEASE }}_${{ env.PACKAGED_OUTPUTDATE }}
    artifacts: ${{ env.PACKAGED_OUTPUTPATH }}/*
    allow_updates: true
    gh_token: ${{ secrets.GITHUB_TOKEN }}
    body: |
      These are the Armbian OS image
      * OS information
      Default username: root
      Default password: 1234
      Install command: armbian-install
      Update command: armbian-update
```

## 7. Tải hệ thống

Mở mục Releases trên trang chủ kho lưu trữ và chọn image hệ thống phù hợp với model thiết bị. Minh họa:

<div style="width:100%;margin-top:40px;margin:5px;">
<img src=https://user-images.githubusercontent.com/68696949/163204798-0d98524c-73df-4876-8912-fcae2845fbba.png width="300" />
<img src=https://user-images.githubusercontent.com/68696949/163204879-4898babf-fa00-4e63-89ea-235129e2ce1d.png width="300" />
</div>

## 8. Cài Armbian vào EMMC

Phương thức cài đặt khác nhau giữa các nền tảng Amlogic, Rockchip và Allwinner. Thiết bị cũng có tùy chọn lưu trữ khác nhau: một số dùng thẻ microSD ngoài, một số có eMMC, một số hỗ trợ NVMe hoặc thiết bị lưu trữ khác. Hướng dẫn cho từng nền tảng được trình bày riêng bên dưới. Trước tiên, tải image Armbian phù hợp với thiết bị từ [Releases](https://github.com/ophub/amlogic-s9xxx-armbian/releases) và giải nén thành định dạng `.img`, sau đó làm theo phương thức tương ứng.

Sau khi cài đặt, kết nối thiết bị với `router` và chờ khoảng `2 phút` để khởi động. Tìm địa chỉ `IP` của thiết bị (được hiển thị là Armbian) trong trang quản trị router rồi kết nối qua `SSH`. Tên người dùng mặc định là `root`, mật khẩu mặc định là `1234` và cổng mặc định là `22`.

<div style="width:100%;margin-top:40px;margin:5px;">
<img src=https://user-images.githubusercontent.com/68696949/202972715-addcd695-970a-43d6-8a34-24a9c4bc80a2.png width="600" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202972773-fc9e9ef9-69a7-4279-8329-6fad1cf2f5b9.png width="600" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202972818-b72e18cd-17d1-4f9f-a0fa-b6c22eef041d.png width="600" />
</div>

### 8.1 Cách cài đặt cho dòng Amlogic

Đăng nhập vào Armbian (người dùng mặc định: root, mật khẩu mặc định: 1234), sau đó nhập lệnh:

```shell
armbian-install
```

| Tham số tùy chọn | Mặc định | Tùy chọn | Mô tả |
| --- | --- | --- | --- |
| -m | no | yes/no | Use mainline u-boot |
| -a | yes | yes/no | Use [ampart](https://github.com/7Ji/ampart) partition adjustment tool |
| -l | no | yes/no | Display the entire device list |

Ví dụ: `armbian-install -m yes -a no`

### 8.2 Cách cài đặt cho dòng Rockchip

Cách cài đặt tùy theo thiết bị; từng phương thức được mô tả riêng bên dưới.

#### 8.2.1 Cách cài đặt cho Radxa-Rock5B

Radxa-Rock5B hỗ trợ nhiều thiết bị lưu trữ (microSD/eMMC/NVMe), mỗi loại có cách cài đặt khác nhau. Tải các tệp [rk3588_spl_loader_v1.08.111.bin và spi_image.img](https://github.com/ophub/u-boot/tree/main/u-boot/rockchip/rock5b), công cụ và trình điều khiển [RKDevTool](https://github.com/ophub/kernel/releases/download/tools/Radxa_rock5b_RKDevTool_Release_v2.96__DriverAssitant_v5.1.1.tar.gz). Tải [Rufus](https://rufus.ie/) hoặc [balenaEtcher](https://www.balena.io/etcher/) để ghi image vào ổ đĩa.

##### 8.2.1.1 Cài hệ thống vào MicroSD

Dùng Rufus, balenaEtcher hoặc công cụ tương tự để ghi image Armbian vào thẻ microSD, sau đó lắp thẻ vào thiết bị.

<div style="width:100%;margin-top:40px;margin:5px;">
<img src=https://user-images.githubusercontent.com/68696949/202972996-300f223b-f6f6-48af-86ca-bdc842e5017d.png width="600" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202973216-85b1a21b-0763-4a36-8c57-84490e071fdd.png width="600" />
</div>

##### 8.2.1.2 Cài hệ thống vào eMMC

- Cài qua thẻ microSD: Ghi image Armbian vào thẻ microSD và khởi động thiết bị từ thẻ. Chép tệp `armbian.img` vào thẻ rồi dùng `dd` để ghi vào eMMC:

```Shell
dd if=armbian.img  of=/dev/mmcblk1  bs=1M status=progress
```

- Cài qua đầu đọc USB-to-eMMC: Kết nối module eMMC với máy tính, dùng Rufus hoặc balenaEtcher để ghi image Armbian vào eMMC, sau đó lắp module vào thiết bị.
- Cài bằng chế độ Maskrom: Tắt bo mạch. Nhấn giữ nút màu vàng, sau đó nối cáp USB-A sang Type-C giữa cổng Type-C của ROCK 5B và máy tính. Thả nút vàng và xác nhận thiết bị MASKROM đã được nhận diện. Nhấp chuột phải vào vùng trống trong danh sách và nạp tệp cấu hình `rock-5b-emmc.cfg` (tệp cấu hình và RKDevTool nằm cùng thư mục). Chọn `rk3588_spl_loader_v1.08.111.bin` và `Armbian.img` như hình bên dưới rồi bắt đầu ghi.

<div style="width:100%;margin-top:40px;margin:5px;">
<img src=https://user-images.githubusercontent.com/68696949/202954823-3d3b1509-eedc-4192-91eb-017269c7f896.png width="200" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202954901-c829d74d-c75a-4fd3-9bd0-aa3cdf2b77b4.png width="600" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202954956-6646b7cf-6354-4dc8-b076-c3323cb89a43.png width="200" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202954998-c08514e2-8760-4c0f-b5f7-0d30be635aa5.png width="600" />
</div>

##### 8.2.1.3 Cài hệ thống lên NVMe

ROCK-5B có bộ nhớ flash SPI trên bo mạch chủ. Cài bootloader vào flash SPI này giúp hỗ trợ các phương tiện khởi động khác (như SATA, USB3 hoặc NVMe) mà chế độ SoC maskrom không hỗ trợ trực tiếp. Muốn dùng NVMe, trước tiên cần ghi tệp SPI theo cách sau:

Tắt bo mạch và tháo tất cả thiết bị có thể khởi động (thẻ MicroSD, module eMMC, v.v.). Nhấn giữ nút màu vàng rồi nối cáp USB-A sang Type-C giữa ROCK-5B và máy tính. Thả nút vàng, xác nhận thiết bị MASKROM đã được nhận diện. Nhấp chuột phải trong danh sách để nạp tệp cấu hình từ thư mục tài nguyên (tệp cấu hình và RKDevTool nằm cùng thư mục), chọn `rk3588_spl_loader_v1.08.111.bin` và `spi_image.img` theo hình bên dưới, rồi nhấn ghi:

<div style="width:100%;margin-top:40px;margin:5px;">
<img src=https://user-images.githubusercontent.com/68696949/202954823-3d3b1509-eedc-4192-91eb-017269c7f896.png width="200" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202961420-8316c96c-2796-43ed-b5ed-2fa5bfa1ddff.png width="600" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202954956-6646b7cf-6354-4dc8-b076-c3323cb89a43.png width="200" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202961447-49c0941a-e233-4b2a-b96b-b47636ce3cf2.png width="600" />
</div>

- Cài qua đầu đọc thẻ: Lắp SSD M.2 NVMe vào đầu đọc M.2 NVMe-to-USB 3.0 rồi kết nối với máy tính. Dùng Rufus hoặc balenaEtcher để ghi image Armbian vào ổ NVMe, sau đó lắp ổ vào thiết bị.
- Cài qua thẻ microSD: Ghi image Armbian vào thẻ microSD và khởi động thiết bị từ thẻ. Chép tệp `armbian.img` vào thẻ rồi dùng `dd` để ghi vào NVMe:

```Shell
dd if=armbian.img  of=/dev/nvme0n1  bs=1M status=progress
```

#### 8.2.2 Cách cài đặt cho FastRhino R66S

Dùng Rufus hoặc balenaEtcher để ghi image Armbian vào thẻ microSD, sau đó lắp thẻ vào thiết bị.

#### 8.2.3 Cách cài đặt cho FastRhino R68S

- Tải công cụ và trình điều khiển [RKDevTool](https://github.com/ophub/kernel/releases/download/tools/FastRhino_r68s_RKDevTool_Release_v2.86___DriverAssitant_v5.1.1.tar.gz). Giải nén, cài trình điều khiển DriverAssistant rồi mở RKDevTool.
- Khi R68S đã tắt nguồn, nối cáp USB hai đầu đực, nhấn giữ nút Recovery rồi cắm nguồn 12V. Sau hai giây, thả nút Recovery; công cụ nạp firmware sẽ `nhận diện thiết bị LOADER`.
- Nhấp chuột phải vào vùng trống trong giao diện RKDevTool để thêm mục.
- Đặt địa chỉ `0x00000000`, tên `armbian` và đường dẫn đến tệp hệ thống `armbian.img`.
- Chọn mục armbian, `bỏ chọn tất cả các mục còn lại`, rồi nhấn `execute` để ghi.
- Lưu ý: nếu eMMC đang có hệ thống khác, hãy xóa hệ thống đó trong Advanced Features trước khi ghi Armbian. Nếu không xóa được, trước tiên nạp lại bootloader `MiniLoaderAll.bin`, sau đó vào chế độ `MASKROM` để ghi Armbian. Thiết lập cho MiniLoaderAll.bin: địa chỉ `0xCCCCCCCC`, tên `Loader`, đường dẫn đến tệp `MiniLoaderAll.bin` trong thư mục Image của RKDevTool.

<div style="width:100%;margin-top:40px;margin:5px;">
<img src=https://user-images.githubusercontent.com/68696949/202970301-d798677b-e875-4971-ac8f-ee58b2a1e686.png width="200" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202970405-cb68cb78-cd0f-43ee-b807-5e594ab73099.png width="600" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202970488-5f18c574-c11f-486f-8fe8-002f3ba2f3f4.png width="600" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202970577-87549acf-b98b-441f-bb31-e4fd6608108d.png width="600" />
</div>

#### 8.2.4 Cách cài đặt cho Beikeyun

Phương pháp này dựa trên hướng dẫn của [milton](https://www.cnblogs.com/milton/p/15391525.html). Cần vào chế độ Maskrom để nạp firmware. Ngắt mọi kết nối, nối tắt hai điểm CLK và GND (dùng chân TTL GND hoặc điểm GND gần nút nhỏ), sau đó kết nối USB với máy tính. Thiết bị MASKROM sẽ được nhận diện. Vị trí nối tắt được minh họa bên dưới:

<div style="width:100%;margin-top:40px;margin:5px;">
<img src=https://user-images.githubusercontent.com/68696949/202977817-fb12d291-47e2-47e4-88c3-e21f9ae57922.png width="600" /><br />
<img src=https://user-images.githubusercontent.com/68696949/202977900-50b4770d-8444-42a0-8478-3234043455bd.png width="600" />
</div>

Mở RKDevTool, nhấp chuột phải để thêm mục:

- Địa chỉ `0xCCCCCCCC`, tên `Boot`, đường dẫn chọn tệp `rk3328_loader_v1.14.249.bin` tại [đây](https://github.com/ophub/u-boot/tree/main/u-boot/rockchip/beikeyun).
- Địa chỉ `0x00000000`, tên `system`, đường dẫn chọn image `Armbian.img` cần nạp.
- Đánh dấu `Force Write by Address`, nhấn `Execute` rồi chờ quá trình hoàn tất trong bảng tải xuống bên phải.

#### 8.2.5 Cách cài đặt cho Chainedbox-L1-Pro

Phương pháp này dựa trên hướng dẫn của [cc747](https://post.smzdm.com/p/a4wkdo7l/). Tắt Chainedbox-L1-Pro và rút tất cả dây cáp. Nối cáp USB hai đầu đực giữa cổng USB 2.0 của thiết bị và máy tính. Dùng kẹp giấy nhấn giữ nút Reset, sau đó cắm nguồn. Khi dòng `discovered a LOADER device` xuất hiện ở cuối RKDevTool, thả kẹp giấy. Chuyển sang `Advanced Features`, nhấn `Enter Maskrom` cho đến khi thấy `Found a MASKROM device`, rồi nhấp chuột phải để thêm mục.

- Địa chỉ `0xCCCCCCCC`, tên `Boot`, đường dẫn chọn tệp `rk3328_loader_v1.14.249.bin` tại [đây](https://github.com/ophub/u-boot/tree/main/u-boot/rockchip/chainedbox).
- Địa chỉ `0x00000000`, tên `system`, đường dẫn chọn image `Armbian.img` cần nạp.
- Đánh dấu `Force Write by Address`, nhấn `Execute` rồi chờ quá trình hoàn tất trong bảng tải xuống bên phải.

<div style="width:100%;margin-top:40px;margin:5px;">
<img src=https://github.com/ophub/amlogic-s9xxx-armbian/assets/68696949/a6d2d8c0-35c5-44ba-be35-fd2e2758729b width="600" /><br />
<img src=https://github.com/ophub/amlogic-s9xxx-armbian/assets/68696949/13aab016-1b93-4ff1-b1ef-c202bd357068 width="600" />
</div>

#### 8.2.6 Cách cài đặt cho lckfb-tspi
- Tải công cụ và trình điều khiển [RKDevTool](https://github.com/ophub/kernel/releases/download/tools/FastRhino_r68s_RKDevTool_Release_v2.86___DriverAssitant_v5.1.1.tar.gz). Giải nén, cài DriverAssistant rồi mở RKDevTool. (Lưu ý: dùng phiên bản 2.86 thay vì 2.92 vì bản 2.92 bị treo khi nạp firmware.)
- Khi tspi đã tắt nguồn, nhấn giữ nút Recovery rồi cắm cáp dữ liệu Type-C. Khi RKDevTool hiển thị `A LOADER device was found`, thả nút Recovery. Nhấp chuột phải để thêm mục.
- Đặt địa chỉ `0x00000000`, tên `system`, đường dẫn đến image `Armbian.img` cần nạp.
- Nhấn `Execute` và chờ quá trình hoàn tất.

### 8.3 Cách cài đặt cho dòng Allwinner

Đăng nhập vào Armbian (người dùng mặc định: root, mật khẩu mặc định: 1234), sau đó nhập lệnh:

```shell
armbian-install
```

### 8.4 Cách cài Armbian phiên bản Docker

Có thể chạy image Armbian phiên bản Docker trên hệ thống Ubuntu/Debian/Armbian. Các image được lưu trên [Docker Hub](https://hub.docker.com/r/ophub) và có thể tải về để sử dụng trực tiếp.

Có bốn image Armbian Docker dùng các phiên bản nền khác nhau: `armbian-trixie`, `armbian-bookworm`, `armbian-noble` và `armbian-resolute`. Mỗi phiên bản có bản dựng `arm64` và `amd64` để lựa chọn phù hợp với nhu cầu.

Trong đó, `armbian-trixie` dựa trên Debian 13, `armbian-bookworm` dựa trên Debian 12, `armbian-noble` dựa trên Ubuntu 24.04 và `armbian-resolute` dựa trên Ubuntu 26.04.

Bản `arm64` phù hợp với thiết bị dùng nền tảng Amlogic/Rockchip/Allwinner; bản `amd64` phù hợp với máy tính và máy chủ kiến trúc x86_64.

#### 8.4.1 Cài môi trường chạy Docker

```shell
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
sudo newgrp docker
```

#### 8.4.2 Cấu hình mạng macvlan

```shell
# Kiểm tra các mạng Docker hiện có có bao gồm mạng macvlan hay không
docker network ls

# Nếu chưa có mạng macvlan, hãy tạo mới
# Điều chỉnh subnet, gateway và tên giao diện theo cấu hình mạng thực tế
docker network create -d macvlan \
    --subnet=10.1.1.0/24 \
    --gateway=10.1.1.1 \
    -o parent=eth0 \
    macvlan
```

#### 8.4.3 Chạy container Armbian Docker

Ví dụ dưới đây dùng image `armbian-resolute:arm64` để minh họa cách chạy container Armbian.

```shell
# Chạy container Armbian ở chế độ nền
# Thay đổi tên container, địa chỉ IP, phiên bản image... cho phù hợp với môi trường của bạn
docker run -itd --name=armbian-resolute \
    --privileged \
    --network macvlan \
    --ip 10.1.1.15 \
    --hostname=armbian-resolute \
    -e TZ=Asia/Shanghai \
    --restart unless-stopped \
    ophub/armbian-resolute:arm64

# Xem nhật ký container Armbian
docker logs -f armbian-resolute

# Truy cập vào container Armbian
docker exec -it armbian-resolute bash

# Thoát khỏi container Armbian
exit

# Dừng và xóa container Armbian
docker rm -f armbian-resolute
```

## 9. Biên dịch kernel Armbian

Có thể biên dịch kernel trên Ubuntu, Debian và Armbian, cục bộ hoặc bằng GitHub Actions. Xem chi tiết trong [Hướng dẫn biên dịch kernel](../compile-kernel).

### 9.1 Cách thêm bản vá kernel tùy chỉnh

Nếu thư mục bản vá kernel [tools/patch](../compile-kernel/tools/patch) có thư mục bản vá chung (`common-kernel-patches`) hoặc thư mục trùng với tên kho mã nguồn kernel (ví dụ [linux-5.15.y](https://github.com/unifreq/linux-5.15.y)), hãy dùng `-p true` để tự động áp dụng bản vá. Quy ước đặt tên thư mục:

```shell
~/amlogic-s9xxx-armbian
    └── compile-kernel
        └── tools
            └── patch
                ├── common-kernel-patches  # Tên thư mục cố định: chứa bản vá kernel dùng chung cho mọi phiên bản
                ├── linux-5.15.y           # Đặt theo tên kho mã nguồn kernel: chứa bản vá riêng
                ├── linux-6.1.y
                ├── linux-5.10.y-rk35xx
                └── more kernel directory...
```

- Khi biên dịch kernel cục bộ, tự tạo thư mục tương ứng rồi thêm các bản vá tùy chỉnh vào đó.
- Khi biên dịch trên GitHub Actions, dùng tham số `kernel_patch` để chỉ định thư mục bản vá trong kho lưu trữ. Ví dụ cách sử dụng trong [compile-beta-kernel.yml](https://github.com/ophub/kernel/blob/main/.github/workflows/compile-beta-kernel.yml) của kho [kernel](https://github.com/ophub/kernel):

```yaml
- name: Compile the kernel
  uses: ophub/amlogic-s9xxx-armbian@main
  with:
    build_target: kernel
    kernel_version: 5.15.1_6.1.1
    kernel_auto: true
    kernel_patch: kernel-patch/beta
    auto_patch: true
```

Khi chỉ định bản vá kernel tùy chỉnh bằng `kernel_patch`, hãy tuân theo quy ước đặt tên thư mục ở trên.

### 9.2 Cách tạo bản vá kernel

- Lấy từ các kho như [Armbian](https://github.com/armbian/build) và [OpenWrt](https://github.com/openwrt/openwrt), ví dụ [armbian/patch/kernel](https://github.com/armbian/build/tree/main/patch/kernel/archive), [openwrt/rockchip/patches-6.1](https://github.com/openwrt/openwrt/tree/main/target/linux/rockchip/patches-6.1), [lede/rockchip/patches-5.15](https://github.com/coolsnowwolf/lede/tree/master/target/linux/rockchip/patches-5.15), v.v. Bản vá từ các kho kernel chính tuyến này thường có thể dùng trực tiếp.
- Lấy từ URL commit GitHub: thêm `.patch` vào cuối URL commit để tạo tệp bản vá tương ứng.

Trước khi thêm bản vá kernel tùy chỉnh, hãy so sánh với kho mã nguồn kernel upstream [unifreq/linux-k.x.y](https://github.com/unifreq) để xác nhận bản vá chưa được áp dụng và tránh xung đột. Khuyến khích gửi các bản vá kernel đã kiểm thử đến những kho kernel do unifreq duy trì. Đóng góp của bạn giúp Armbian và OpenWrt ổn định, đầy đủ chức năng hơn cho mọi người.

### 9.3 Cách tùy chỉnh biên dịch module trình điều khiển

Một số trình điều khiển chưa có trong kernel Linux chính tuyến nhưng có thể biên dịch thành module tùy chỉnh. Chỉ các trình điều khiển tương thích với kernel chính tuyến mới có thể biên dịch; trình điều khiển dành riêng cho Android thường không được hỗ trợ. Xem hướng dẫn [Cách biên dịch module trình điều khiển rtl8189fs](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3193).

Ví dụ:

```shell
# Bước 1: Cập nhật lên kernel mới nhất
# Các phiên bản cũ có thể thiếu header; cần cập nhật kernel lên phiên bản mới nhất.
# Yêu cầu tối thiểu cho từng nhánh: 5.10.222, 5.15.163, 6.1.100, 6.6.41, 6.12, 6.18.
armbian-sync
armbian-update -k 6.1

# Bước 2: Cài công cụ biên dịch
mkdir -p /usr/local/toolchain
cd /usr/local/toolchain
# Tải công cụ biên dịch
wget https://github.com/ophub/kernel/releases/download/toolchain/arm-gnu-toolchain-15.3.rel1-aarch64-aarch64-none-linux-gnu.tar.xz
# Giải nén
tar -Jxf arm-gnu-toolchain-15.3.rel1-aarch64-aarch64-none-linux-gnu.tar.xz
# Cài thêm các phụ thuộc biên dịch (tùy chọn; có thể cài thủ công thành phần còn thiếu dựa trên thông báo lỗi).
armbian-kernel -u

# Bước 3: Tải và biên dịch trình điều khiển
# Tải mã nguồn trình điều khiển
cd ~/
git clone https://github.com/jwrdegoede/rtl8189ES_linux
cd rtl8189ES_linux
# Thiết lập môi trường biên dịch
gun_file="arm-gnu-toolchain-15.3.rel1-aarch64-aarch64-none-linux-gnu.tar.xz"
toolchain_path="/usr/local/toolchain"
toolchain_name="gcc"
export CROSS_COMPILE="${toolchain_path}/${gun_file//.tar.xz/}/bin/aarch64-none-linux-gnu-"
export CC="${CROSS_COMPILE}gcc"
export LD="${CROSS_COMPILE}ld.bfd"
export ARCH="arm64"
export KSRC=/usr/lib/modules/$(uname -r)/build
# Đặt biến M theo đường dẫn thực tế của mã nguồn
export M="/root/rtl8189ES_linux"
# Biên dịch trình điều khiển
make

# Bước 4: Cài trình điều khiển
sudo cp -f 8189es.ko /lib/modules/$(uname -r)/kernel/drivers/net/wireless/
# Cập nhật phụ thuộc module
sudo depmod -a
# Nạp module trình điều khiển
sudo modprobe 8189es
# Kiểm tra trình điều khiển đã được nạp thành công chưa
lsmod | grep 8189es
# Kết quả cần hiển thị trình điều khiển đã được nạp thành công
8189es               1843200  0
cfg80211              917504  2 8189es,brcmfmac
```

Minh họa như sau:

<div style="width:100%;margin-top:40px;margin:5px;">
<img width="700" alt="image" src="https://github.com/user-attachments/assets/1a89cbe6-df38-4862-8d11-9d977e0f4191">
</div>

<div style="width:100%;margin-top:40px;margin:5px;">
<img width="700" alt="image" src="https://github.com/user-attachments/assets/1a1d0bb9-44d4-4de5-9907-47e5f20747a7">
</div>

<div style="width:100%;margin-top:40px;margin:5px;">
<img width="700" alt="image" src="https://github.com/user-attachments/assets/d1bd2eff-4c57-4e91-a870-08b0f8b1fe16">
</div>

## 10. Cập nhật kernel Armbian

Đăng nhập vào hệ thống Armbian rồi nhập lệnh:

```shell
# Chạy với quyền root (sudo -i)
# Nếu không chỉ định tham số, hệ thống sẽ cập nhật lên phiên bản mới nhất.
armbian-update
```

| Tham số tùy chọn | Giá trị mặc định | Tùy chọn | Mô tả |
| --- | --- | --- | --- |
| -r | ophub/kernel | `<owner>/<repo>` | Chỉ định kho trên github.com dùng để tải kernel |
| -u | Tự động | stable/flippy/beta/rk3588/rk35xx | Đặt [hậu tố tag](https://github.com/ophub/kernel/releases) của kernel |
| -k | Phiên bản mới nhất | Phiên bản kernel | Đặt [phiên bản kernel](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| -b | yes | yes/no | Tự động sao lưu kernel hiện đang dùng khi cập nhật |
| -d | deb | tar/deb | Đặt định dạng gói kernel ưu tiên. Nếu không có, tập lệnh sẽ tự thử định dạng còn lại. Khuyến nghị dùng `deb` khi biên dịch trình điều khiển tùy chỉnh. |
| -m | no | yes/no | Dùng u-boot mainline |
| -s | none | none/DiskName | [SOS] Khôi phục kernel hệ thống trên eMMC/NVMe/sdX hoặc ổ đĩa khác |
| -h | none | none | Xem thông tin trợ giúp |

Ví dụ: `armbian-update -k 5.15 -u stable -d deb`

Tham số `-k` chấp nhận phiên bản chính xác (ví dụ `armbian-update -k 5.15.50`) hoặc nhánh phiên bản (ví dụ `armbian-update -k 5.15`); khi chỉ định nhánh, hệ thống tự chọn phiên bản mới nhất trong nhánh đó.

Trong quá trình cập nhật, kernel hiện tại được tự động sao lưu vào `/ddbr/backup` và giữ lại ba phiên bản gần nhất. Nếu kernel mới cài không ổn định, có thể khôi phục kernel đã sao lưu bất cứ lúc nào:
```shell
# Vào thư mục kernel đã sao lưu, ví dụ 6.6.12
cd /ddbr/backup/6.6.12
# Chạy lệnh cập nhật kernel để tự cài kernel trong thư mục hiện tại
armbian-update
```

[SOS]: Nếu cập nhật chưa hoàn tất hoặc gặp sự cố khiến hệ thống không thể khởi động từ eMMC/NVMe/sdX, hãy khởi động Armbian từ ổ khác (ví dụ USB) với bất kỳ phiên bản kernel nào, rồi chạy `armbian-update -s` để khôi phục kernel trên eMMC/NVMe/sdX. Nếu không chỉ định tên ổ đĩa, kernel sẽ được khôi phục từ USB sang eMMC/NVMe/sdX theo mặc định. Với hệ thống có nhiều ổ, hãy chỉ rõ ổ đích. Ví dụ:

```shell
# Khôi phục kernel trên eMMC
armbian-update -s mmcblk1
# Khôi phục kernel trên NVMe
armbian-update -s nvme0n1
# Khôi phục kernel trên thiết bị lưu trữ tháo rời
armbian-update -s sda
# Có thể viết tắt tên ổ như mmcblk1/nvme0n1/sda hoặc dùng tên đầy đủ, ví dụ /dev/sda
armbian-update -s /dev/sda
# Nếu thiết bị chỉ có một bộ nhớ trong (eMMC/NVMe/sdX), có thể bỏ qua tham số tên ổ
armbian-update -s
```

Nếu sự cố mạng khiến không thể tải từ github.com, hãy tải thủ công các tệp kernel, chép vào một thư mục trên hệ thống Armbian, chuyển đến thư mục đó và chạy `armbian-update` để cài cục bộ. Khi phát hiện đủ bộ tệp trong thư mục hiện tại, hệ thống sẽ ưu tiên dùng các tệp cục bộ. Kernel có định dạng `tar` và `deb`; mỗi định dạng cần 4 tệp:

- Bốn tệp cần có khi cập nhật định dạng `tar`: `header-xxx.tar.gz`, `boot-xxx.tar.gz`, `dtb-xxx.tar.gz` và `modules-xxx.tar.gz`.
- Bốn tệp cần có khi cập nhật định dạng `deb`: `linux-image-xxx.deb`, `linux-dtb-xxx.deb`, `linux-headers-xxx.deb` và `linux-libc-dev-xxx.deb`.
- Các tệp kernel bổ sung là tùy chọn và không ảnh hưởng quá trình cập nhật vì hệ thống tự nhận diện chính xác các tệp cần dùng. Có thể cài bất kỳ phiên bản kernel được hỗ trợ nào, ví dụ chuyển từ 6.6.12 sang 5.15.50.

Các tùy chọn tùy chỉnh đặt bằng `-r`/`-u`/`-b`/`-d` có thể lưu cố định trong `/etc/ophub-release` để không phải nhập lại mỗi lần. Các thiết lập tương ứng:

```shell
# Gán giá trị cho các tham số tùy chỉnh
-r  :  KERNEL_REPO='ophub/kernel'
-u  :  KERNEL_TAGS='stable'
-b  :  KERNEL_BACKUP='yes'
-d  :  DOWNLOAD_TYPE='deb'
```

## 11. Cài đặt phần mềm thông dụng

Đăng nhập vào hệ thống Armbian rồi nhập lệnh:

```shell
armbian-software
```

Dùng `armbian-software -u` để cập nhật danh sách Trung tâm phần mềm trên máy. Dựa trên phản hồi cộng đồng trong [Issues](https://github.com/ophub/amlogic-s9xxx-armbian/issues), các [phần mềm](../build-armbian/armbian-files/common-files/usr/share/ophub/armbian-software/software-list.conf) thường dùng được tích hợp dần để cài đặt, cập nhật và gỡ bỏ chỉ bằng một lần chọn. Danh sách gồm `Docker image`, `phần mềm desktop`, `dịch vụ ứng dụng`, v.v. Xem thêm [hướng dẫn](armbian_software.md).

Dùng `armbian-apt` để chọn máy nhân bản phần mềm phù hợp với khu vực, giúp tăng tốc độ tải. Ví dụ, chọn nguồn `mirrors.tuna.tsinghua.edu.cn` tại Trung Quốc:

```shell
armbian-apt

[ STEPS ] Welcome to the APT Mirror Source Switching Tool.
[ INFO ] Please select a [ bookworm ] mirror site.
  ┌──────┬───────────────────┬─────────────────────────────────┐
  │  ID  │  Country/Region   │  Mirror Site                    │
  ├──────┼───────────────────┼─────────────────────────────────┤
  │   0  │  -                │  Restore default source         │
  ├──────┼───────────────────┼─────────────────────────────────┤
  │   1  │  China            │  mirrors.tuna.tsinghua.edu.cn   │
  │   2  │  China            │  mirrors.bfsu.edu.cn            │
  │   3  │  China            │  mirrors.aliyun.com             │
  │   4  │  China            │  mirrors.huaweicloud.com        │
  │   5  │  Taiwan, China    │  mirror.twds.com.tw             │
  ├──────┼───────────────────┼─────────────────────────────────┤
  │   6  │  Russia           │  mirror.yandex.ru               │
  │   7  │  South Korea      │  ftp.kaist.ac.kr                │
  │   8  │  South Korea      │  ftp.lanet.kr,ftp.kaist.ac.kr   │
  │   9  │  Singapore        │  mirror.sg.gs                   │
  │  10  │  Australia        │  mirror.aarnet.edu.au           │
  ├──────┼───────────────────┼─────────────────────────────────┤
  │  11  │  United States    │  mirrors.ocf.berkeley.edu       │
  │  12  │  United States    │  files.openstack.org/mirror     │
  │  13  │  United States    │  steadfastnet.com,leaseweb.net  │
  │  14  │  Canada           │  mirror.csclub.uwaterloo.ca     │
  │  15  │  Canada           │  mirror.servercodes.com         │
  ├──────┼───────────────────┼─────────────────────────────────┤
  │  16  │  Denmark          │  ftp.openbsd.dk/mirrors         │
  │  17  │  Denmark          │  mirrors.dotsrc.org             │
  │  18  │  Germany          │  mirror.dogado.de               │
  │  19  │  Germany          │  ftp.de.debian.org,ftp.fau.de   │
  │  20  │  United Kingdom   │  mirror.yuki.net.uk             │
  └──────┴───────────────────┴─────────────────────────────────┘
[ OPTIONS ] Please Input ID: 1
[ INFO ] Selected mirror source ID: [ 1 ]
[ STEPS ] Changing APT mirror source to: [ mirrors.tuna.tsinghua.edu.cn ]
[ INFO ] System release: [ bookworm ]
[ SUCCESS ] APT mirror source changed successfully.
```

Chọn ID `0` để khôi phục nguồn mặc định từ các tệp sao lưu; chạy `armbian-apt -h` để xem trợ giúp. Tệp chỉ được sửa sau khi nhập ID hợp lệ, vì vậy thoát khỏi lời nhắc sẽ không làm thay đổi nguồn phần mềm.

## 12. Câu hỏi thường gặp

Phần này tổng hợp các vấn đề thường gặp khi sử dụng Armbian.

### 12.1 Bảng đối chiếu dtb và u-boot cho từng thiết bị

Danh sách TV box được hỗ trợ nằm trong tệp cấu hình [/etc/model_database.conf](../build-armbian/armbian-files/common-files/etc/model_database.conf) của hệ thống `Armbian`.

### 12.2 Hướng dẫn điều khiển màn hình LED

Xem [hướng dẫn điều khiển](led_screen_display_control.md).

### 12.3 Cách khôi phục hệ thống Android TV gốc

Sao lưu và khôi phục hệ thống Android TV bằng `armbian-ddbr`.

Ngoài ra, có thể nạp hệ thống Android vào eMMC qua cáp USB. Image hệ thống Android có trong mục [Tools](https://github.com/ophub/kernel/releases/tag/tools).

#### 12.3.1 Sao lưu và khôi phục bằng Armbian-ddbr

Trước khi cài Armbian lên thiết bị mới, hãy sao lưu hệ thống Android TV gốc để có thể khôi phục khi cần. Khởi động Armbian từ `TF/SD/USB`, chạy `armbian-ddbr` rồi nhập `b` khi được hỏi để tạo bản sao lưu. Tệp được lưu tại `/ddbr/BACKUP-arm-64-emmc.img.gz` — hãy tải về và cất giữ an toàn. Để khôi phục, chép tệp sao lưu vào đúng đường dẫn đó trên thiết bị `TF/SD/USB`, chạy `armbian-ddbr` rồi nhập `r` khi được hỏi.

#### 12.3.2 Khôi phục bằng công cụ nạp firmware Amlogic

- Nếu thiết bị vẫn khởi động được từ USB sau khi cắm lại nguồn, chỉ cần cài đặt lại. Có thể thử lại vài lần nếu cần.

- Nếu màn hình vẫn đen và thiết bị không thể khởi động từ USB, cần khôi phục bằng cách nối tắt. Trước tiên khôi phục Android gốc, sau đó cài lại Armbian. Tải và cài công cụ khôi phục [amlogic_usb_burning_tool](https://github.com/ophub/kernel/releases/tag/tools). Chuẩn bị [cáp USB hai đầu đực](https://user-images.githubusercontent.com/68696949/159267576-74ad69a5-b6fc-489d-b1a6-0f8f8ff28634.png) và một [kẹp giấy](https://user-images.githubusercontent.com/68696949/159267790-38cf4681-6827-4cb6-86b2-19c7f1943342.png).

- Lấy x96max+ làm ví dụ: xác định [điểm nối tắt](https://user-images.githubusercontent.com/68696949/110590933-67785300-81b3-11eb-9860-986ef35dca7d.jpg) trên bo mạch chủ và tải [gói hệ thống Android TV](https://github.com/ophub/kernel/releases/tag/tools). Image Android TV và sơ đồ điểm nối tắt của các thiết bị phổ biến khác cũng [có tại đây](https://github.com/ophub/kernel/releases/tag/tools).

```shell
Các bước thực hiện:

1. Mở USB Burning Tool:
   [ File → Import image ]: X96Max_Plus2_20191213-1457_ATV9_davietPDA_v1.5.img
   [ Select ]：Erase Flash
   [ Select ]：Erase bootloader
   Nhấn nút [ Start ]
2. Dùng [ kẹp giấy ] nối tắt [ hai điểm nối tắt ] trên bo mạch chủ của box,
   đồng thời dùng [ cáp dữ liệu USB hai đầu đực ] kết nối [ box ] với [ máy tính ].
3. Khi thấy [ thanh tiến trình bắt đầu chạy ], bỏ kẹp giấy để ngừng nối tắt.
4. Khi thấy [ thanh tiến trình đạt 100% ], quá trình nạp hoàn tất và box đã được khôi phục về hệ thống Android TV.
   Nhấn nút [ Stop ], rút [ cáp dữ liệu USB hai đầu đực ] nối giữa [ box ] và [ máy tính ].
5. Nếu bất kỳ bước nào ở trên thất bại, hãy thử lại cho đến khi thành công.
   Nếu thanh tiến trình không chạy, có thể thử cắm nguồn. Thông thường không cần cấp nguồn riêng khi nạp; nguồn từ cáp USB hai đầu đực là đủ.
```

Sau khi khôi phục cài đặt gốc, làm theo các bước cài Armbian lần đầu.

### 12.4 Thiết lập box khởi động từ USB/TF/SD

Tùy tình huống, chọn cách cài mới hoặc cài đặt lại bên dưới.

#### 12.4.1 Cài đặt Armbian lần đầu

- Cắm thiết bị USB/TF/SD đã cài hệ thống vào box.
- Bật chế độ nhà phát triển: `Settings` → `About device` → `Version number` (ví dụ X96max plus...), nhấn nhanh vào số phiên bản 5 lần cho đến khi hiện `You are now a developer`.
- Bật gỡ lỗi USB: `System` → `Advanced options` → `Developer options` → bật `USB debugging` và gỡ lỗi `ADB`.
- Cài ADB: tải [adb](https://github.com/ophub/kernel/releases/tag/tools) và giải nén. Chép `adb.exe`, `AdbWinApi.dll` và `AdbWinUsbApi.dll` vào `c:\windows\system32` và `c:\windows\syswow64`. Kiểm tra bằng cách chạy `adb --version` trong Command Prompt.
- Mở Command Prompt và chạy `adb connect 192.168.1.137` (thay bằng IP của thiết bị, xem trong trang quản trị router). Nếu kết nối thành công, sẽ hiện `connected to 192.168.1.137:5555`.
- Chạy `adb shell reboot update` — thiết bị sẽ khởi động từ USB/TF/SD vừa cắm. Truy cập hệ thống bằng IP trên trình duyệt hoặc qua SSH.

#### 12.4.2 Cài đặt lại hệ thống Armbian

- Thông thường, chỉ cần cắm USB có Armbian; thiết bị sẽ ưu tiên khởi động USB trước eMMC.
- Nếu thiết bị không khởi động từ USB, đổi tên `boot.scr` trong thư mục `/boot` của eMMC (ví dụ thành `boot.scr.bak`), sau đó cắm USB và khởi động lại.

### 12.5 Tắt bộ thu hồng ngoại

Hỗ trợ bộ thu hồng ngoại được bật theo mặc định. Nếu dùng thiết bị làm máy chủ, hãy tắt module kernel IR để tránh tắt máy ngoài ý muốn. Để tắt hoàn toàn IR, thêm dòng sau:

```shell
blacklist meson_ir
```

vào `/etc/modprobe.d/blacklist.conf`, sau đó khởi động lại.

### 12.6 Chọn tệp khởi động

- Trong các thiết bị đã biết, chỉ `T95(s905x)` / `T95Z-Plus(s912)` / `BesTV-R3300L(s905l-b)` và một số model khác cần tệp `/bootfs/extlinux/extlinux.conf`; tệp này đã có sẵn trong hệ thống. Nếu thiết bị khác cần dùng, ghi hệ thống vào USB, mở phân vùng `boot` rồi đổi tên `/boot/extlinux/extlinux.conf.bak` bằng cách bỏ phần mở rộng `.bak`. Khi cài vào eMMC, `armbian-install` sẽ tự phát hiện và tạo `extlinux.conf` nếu cần.

- Các thiết bị còn lại chỉ khởi động bằng `/boot/uEnv.txt` — không sửa tệp `extlinux.conf.bak`.

### 12.7 Cấu hình mạng

#### 12.7.1 Cấu hình mạng bằng Interfaces

Nội dung mặc định của tệp cấu hình mạng `/etc/network/interfaces` như sau:

```shell
source /etc/network/interfaces.d/*
# Mạng được quản lý bởi NetworkManager
auto lo
iface lo inet loopback
```

##### 12.7.1.1 Nhận địa chỉ IP qua DHCP

```shell
source /etc/network/interfaces.d/*

auto eth0
iface eth0 inet dhcp
```

##### 12.7.1.2 Cấu hình thủ công địa chỉ IP tĩnh

Điều chỉnh IP, gateway và DNS cho phù hợp với cấu hình mạng của bạn.

```shell
source /etc/network/interfaces.d/*

auto eth0
allow-hotplug eth0
iface eth0 inet static
hwaddress ether 12:34:56:78:9A:DA
address 192.168.1.100
netmask 255.255.255.0
gateway 192.168.1.1
dns-nameservers 192.168.1.1
```

##### 12.7.1.3 Tạo mạng liên kết bằng OpenWrt trong Docker

Thay đổi địa chỉ MAC khi cần.

```shell
source /etc/network/interfaces.d/*

allow-hotplug eth0
no-auto-down eth0
auto eth0
iface eth0 inet manual

auto macvlan
iface macvlan inet dhcp
        pre-up ip link add macvlan link eth0 type macvlan mode bridge
        post-down ip link del macvlan link eth0 type macvlan mode bridge

auto lo
iface lo inet loopback
```

#### 12.7.2 Quản lý mạng bằng NetworkManager

##### 12.7.2.1 Tạo kết nối mạng mới

Các bước chuẩn bị để tạo hoặc sửa kết nối mạng.

###### 12.7.2.1.1 Lấy tên giao diện mạng

Kiểm tra các giao diện mạng hiện có.

```shell
nmcli device | grep -E "^[e].*|^[w].*|^[D].*|^[T].*" | awk '{printf "%-19s%-19s\n",$1,$2}'
```

Cột `DEVICE` hiển thị tên giao diện mạng, còn cột `TYPE` hiển thị loại giao diện.

`eth0` là giao diện Ethernet thứ nhất, `eth1` là giao diện thứ hai, v.v. Giao diện không dây cũng được đặt tên theo quy tắc tương tự.

```shell
DEVICE             TYPE
eth0               ethernet
eth1               ethernet
eth2               ethernet
eth3               ethernet
wlan0              wifi
wlan1              wifi
```

###### 12.7.2.1.2 Lấy tên kết nối mạng hiện có

Liệt kê các kết nối mạng hiện có trên thiết bị, bao gồm cả kết nối đang hoạt động và không hoạt động. Khi tạo kết nối mới, tránh dùng lại tên đã có.

```shell
nmcli connection show | grep -E ".*|^[N].*" | awk '{printf "%-19s%-19s\n", $1,$3}'
```

Cột `NAME` hiển thị tên kết nối mạng hiện có, còn cột `TYPE` hiển thị loại giao diện mạng.

`ethernet` = có dây, `wifi` = không dây, `bridge` = cầu nối

```shell
NAME               TYPE
cnc                ethernet
lan                ethernet
lte                ethernet
tel                ethernet
docker0            bridge
titanium           wifi
cpe                wifi
```

###### 12.7.2.1.3 Tạo kết nối mạng có dây

Tạo kết nối mạng mới trên giao diện `eth0` và kích hoạt ngay (`IP động` - `IPv4 / IPv6`).

```shell
# Đặt biến môi trường
MYCON=ether1                  # Tên kết nối mạng mới
MYETH=eth0                    # Tên giao diện mạng = eth0 / eth1 / eth2 / eth3
IPV6AGM=stable-privacy        # Chế độ tạo địa chỉ IPv6 = stable-privacy / eui64

# Thêm kết nối Ethernet
nmcli connection add \
con-name $MYCON \
type ethernet \
ifname $MYETH \
autoconnect yes \
ipv6.addr-gen-mode $IPV6AGM
nmcli connection up $MYCON
ip -c -br address
```

Tạo kết nối mạng mới trên giao diện `eth0` và kích hoạt ngay (`IP tĩnh` - `IPv4`).

```shell
# Đặt biến môi trường
MYCON=ether1                  # Tên kết nối mạng
MYETH=eth0                    # Tên giao diện mạng = eth0 / eth1 / eth2 / eth3
IP=192.168.67.167/24          # Địa chỉ IP máy chủ; 24 tương ứng subnet mask 255.255.255.0
GW=192.168.67.1               # Gateway
DNS=119.29.29.29,223.5.5.5    # Địa chỉ máy chủ DNS

# Thay đổi kết nối
nmcli connection add \
con-name $MYCON \
type ethernet \
ifname $MYETH \
autoconnect yes \
ipv4.method manual \
ipv4.addresses $IP \
ipv4.gateway $GW \
ipv4.dns $DNS
nmcli connection up $MYCON
ip -c -br address
```

###### 12.7.2.1.4 Tạo kết nối mạng không dây

Tạo kết nối mạng trên giao diện `wlan0` và kích hoạt ngay (`IP động` - `IPv4 / IPv6`).

```shell
# Đặt biến môi trường
MYCON=ssid                    # Tên kết nối mới; nên dùng SSID WiFi làm tên kết nối
MYSSID=ssid                   # SSID WiFi, phân biệt chữ hoa/chữ thường
MYPSWD=passwd                 # Mật khẩu WiFi
MYWSKM=wpa-psk                # Chế độ bảo mật: WPA/WPA2 = wpa-psk hoặc WPA3 = sae (kiểm tra kiểu mã hóa trên router/AP)
MYWLAN=wlan0                  # Tên giao diện mạng = wlan0 / wlan1
IPV6AGM=stable-privacy        # Chế độ tạo địa chỉ IPv6 = stable-privacy / eui64

# Thêm kết nối WiFi
nmcli connection add \
con-name $MYCON \
type wifi \
ifname $MYWLAN \
autoconnect yes \
ipv6.addr-gen-mode $IPV6AGM \
wifi.ssid $MYSSID \
wifi-sec.key-mgmt $MYWSKM \
wifi-sec.psk $MYPSWD
nmcli connection up $MYCON
ip -c -br address
```

##### 12.7.2.2 Sửa SSID WiFi hoặc mật khẩu của kết nối không dây

Cập nhật `SSID WiFi hoặc mật khẩu` của kết nối không dây `ssid` và áp dụng ngay.

```shell
# Đặt biến môi trường
MYCON=ssid                    # Tên kết nối không dây
MYSSID=ssid                   # SSID WiFi, phân biệt chữ hoa/chữ thường
MYPSWD=passwd                 # Mật khẩu WiFi
MYWSKM=wpa-psk                # Chế độ bảo mật: WPA/WPA2 = wpa-psk hoặc WPA3 = sae

# Cập nhật kết nối WiFi
nmcli connection modify $MYCON \
wifi.ssid $MYSSID \
wifi-sec.key-mgmt $MYWSKM \
wifi-sec.psk $MYPSWD
nmcli connection up $MYCON
ip -c -br address
```

##### 12.7.2.3 Thay đổi phương thức cấp địa chỉ mạng

###### 12.7.2.3.1 Địa chỉ IP tĩnh - IPv4

Đổi phương thức cấp IP của kết nối mạng `ether1` thành `IP tĩnh` và áp dụng ngay.

*Áp dụng cho cả kết nối có dây và không dây*

```shell
# Đặt biến môi trường
MYCON=ether1                  # Tên kết nối mạng
IP=192.168.67.167/24          # Địa chỉ IP máy chủ; 24 tương ứng subnet mask 255.255.255.0
GW=192.168.67.1               # Gateway
DNS=119.29.29.29,223.5.5.5    # Địa chỉ máy chủ DNS

# Thay đổi kết nối
nmcli connection modify $MYCON \
ipv4.method manual \
ipv4.addresses $IP \
ipv4.gateway $GW \
ipv4.dns $DNS
nmcli connection up $MYCON
ip -c -br address
```

###### 12.7.2.3.2 DHCP nhận địa chỉ IP động - IPv4 / IPv6

Đổi phương thức cấp IP của kết nối mạng `ether1` thành `DHCP` và áp dụng ngay.

*Áp dụng cho cả kết nối có dây và không dây*

```shell
# Đặt biến môi trường
MYCON=ether1                  # Tên kết nối mạng

# Thay đổi kết nối
nmcli connection modify $MYCON \
ipv4.method auto \
ipv6.method auto
nmcli connection up $MYCON
ip -c -br address
```

##### 12.7.2.4 Thay đổi địa chỉ MAC của kết nối mạng

Thay đổi địa chỉ MAC của kết nối mạng để khắc phục xung đột địa chỉ MAC.

###### 12.7.2.4.1 Cách 1: Dùng lệnh `nmcli` để đổi địa chỉ MAC

```shell
# Dùng lệnh `nmcli connection show` để xem tên giao diện mạng
nmcli connection show
# Kết quả trả về có tên kết nối mạng, ví dụ 'Wired connection 1'
NAME                UUID                                  TYPE      DEVICE
Wired connection 1  24d63dc7-c46f-3bf1-912f-1c33eb94338b  ethernet  eth0
lo                  35ca24e5-bdc0-4658-8ac8-435ee22e07f3  loopback  lo
Wired connection 2  59660b21-b460-30e0-8cb3-89b886556955  ethernet  --

# Đặt biến môi trường
MYCON='Wired connection 1'    # Tên kết nối mạng, chọn đúng loại giao diện
MYTYPE='802-3-ethernet'       # Loại giao diện = mạng có dây / mạng không dây
                              #              = 802-3-ethernet / 802-11-wireless
MYMAC='12:34:56:78:9A:BC'     # Đặt địa chỉ MAC mới

# Thay đổi kết nối
nmcli connection modify "${MYCON}" ${MYTYPE}.cloned-mac-address ${MYMAC}
nmcli connection up "${MYCON}"
ip -c a show "${MYCON}"
```

* Một số thay đổi tham số mạng có thể khiến kết nối tạm thời ngắt rồi kết nối lại.
* Tùy môi trường phần cứng và phần mềm, thay đổi cần `1–15` giây để có hiệu lực. Nếu quá thời gian này vẫn chưa áp dụng, hãy kiểm tra cấu hình phần cứng và phần mềm.

###### 12.7.2.4.2 Cách 2: Sửa địa chỉ MAC qua tệp cấu hình

Tạo tệp cấu hình ghi đè địa chỉ MAC.

```shell
sudo mkdir -p /etc/systemd/network/
sudo nano /etc/systemd/network/10-mac-override.link
```

Thêm nội dung sau:

```shell
[Match]
# Chỉ định tên giao diện mạng cần đổi địa chỉ MAC
OriginalName=eth0

[Link]
# Đặt địa chỉ MAC hợp lệ
MACAddress=02:55:66:77:88:99
```

Thay đổi có hiệu lực sau khi khởi động lại.

##### 12.7.2.5 Cách tắt IPv6

Dùng `nmcli` để tắt `IPv6` từ dòng lệnh. Tham khảo [disable-ipv6](https://access.redhat.com/documentation/zh-cn/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/using-networkmanager-to-disable-ipv6-for-a-specific-connection_configuring-and-managing-networking).

Bước 1: Xem danh sách kết nối mạng:

```shell
NAME                 UUID                                   TYPE       DEVICE
Wired connection 1   8a7e0151-9c66-4e6f-89ee-65bb2d64d366   ethernet   eth0
...
```

Bước 2: Đặt tham số ipv6.method của kết nối thành disabled:

```shell
nmcli connection modify "Wired connection 1" ipv6.method "disabled"
```

Bước 3: Kết nối lại mạng:

```shell
nmcli connection up "Wired connection 1"
```

Bước 4: Kiểm tra trạng thái kết nối. Nếu không có mục inet6, IPv6 đã được tắt:

```shell
ip address show eth0
```

Bước 5: Xác nhận `/proc/sys/net/ipv6/conf/eth0/disable_ipv6` có giá trị `1`:

```shell
# Đọc /proc/sys/net/ipv6/conf/eth0/disable_ipv6
1
```

Hoặc tắt IPv6 trên toàn hệ thống bằng cách thêm các dòng sau vào `/etc/sysctl.conf`:

```shell
# Tắt IPv6 theo mặc định
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```

#### 12.7.3 Cách bật kết nối không dây

Một số thiết bị hỗ trợ kết nối không dây. Hướng dẫn sử dụng chế độ AP không dây xem [tại đây](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3610#issuecomment-5161303377). Chi tiết cấu hình dịch vụ DHCP cho chế độ này xem [tại đây](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3610#issuecomment-5162533992). Để dùng chế độ máy khách không dây, làm theo hướng dẫn sau:

```shell
# Cài công cụ quản lý
sudo apt-get install network-manager

# Kiểm tra thiết bị mạng
sudo nmcli dev

# Bật kết nối không dây
sudo nmcli r wifi on

# Quét mạng không dây
sudo nmcli dev wifi

# Kết nối mạng không dây
sudo nmcli dev wifi connect "wifi name" password "wifi password"

# Hiển thị danh sách kết nối mạng đã lưu
sudo nmcli connection show

# Ngắt kết nối
sudo nmcli connection down "wifi name"

# Xóa kết nối và hủy tự động kết nối
sudo nmcli connection delete "wifi name"
```

<div style="width:100%;margin-top:40px;margin:5px;">
<img width="800" alt="image" src="https://user-images.githubusercontent.com/68696949/230541872-565a655e-2781-4170-8898-0ae096725506.png">
</div>

#### 12.7.4 Cách bật Bluetooth

Một số thiết bị hỗ trợ Bluetooth. Bật Bluetooth như sau:

```shell
# Cài hỗ trợ Bluetooth
armbian-config >> Network >> BT: Install Bluetooth support

# Khởi động lại hệ thống
reboot
```

Sau khi khởi động lại, kiểm tra trình điều khiển Bluetooth có hoạt động hay không. Trong môi trường desktop, có thể kết nối thiết bị Bluetooth qua menu. Ngoài ra, có thể cấu hình bằng terminal.

```shell
dmesg | grep Bluetooth
```

<div style="width:100%;margin-top:40px;margin:5px;">
<img width="600" alt="image" src="https://user-images.githubusercontent.com/68696949/230545883-755a137d-f574-4b32-a26b-bea9cfbf6384.png">
</div>

<div style="width:100%;margin-top:40px;margin:5px;">
<img width="600" alt="image" src="https://user-images.githubusercontent.com/68696949/230544120-5a63dcd4-9716-40d2-ba59-c27f7b9937f8.png">
</div>

```shell
# Kết nối thiết bị Bluetooth
armbian-config >> Network >> BT: Discover and connect Bluetooth devices
```

Cũng có thể quản lý Bluetooth bằng lệnh terminal:

```shell
# Kiểm tra trạng thái dịch vụ Bluetooth
sudo systemctl status bluetooth

# Nếu dịch vụ chưa chạy, hãy bật và khởi động trước
sudo systemctl enable bluetooth
sudo systemctl start bluetooth

# Quét thiết bị Bluetooth ở gần
bluetoothctl scan on

# Bật chế độ hiển thị Bluetooth
bluetoothctl discoverable on

# Ghép đôi với địa chỉ MAC Bluetooth
bluetoothctl pair 12:34:56:78:90:AB

# Kiểm tra các thiết bị Bluetooth đã ghép đôi
bluetoothctl paired-devices

# Kết nối với thiết bị Bluetooth
bluetoothctl connect 12:34:56:78:90:AB

# Đánh dấu tin cậy để lần sau kết nối dễ dàng
bluetoothctl trust 12:34:56:78:90:AB

# Ngắt kết nối thiết bị Bluetooth
bluetoothctl disconnect 12:34:56:78:90:AB

# Hủy ghép đôi thiết bị Bluetooth
bluetoothctl remove 12:34:56:78:90:AB

# Chặn thiết bị đã kết nối
bluetoothctl block 12:34:56:78:90:AB
```

### 12.8 Cách thêm tác vụ khởi động

Hệ thống có sẵn tập lệnh chạy tác vụ khi khởi động. Trên Armbian, tệp nằm tại [/etc/custom_service/start_service.sh](../build-armbian/armbian-files/common-files/etc/custom_service/start_service.sh). Thêm tác vụ khởi động tùy chỉnh vào tập lệnh này khi cần.

### 12.9 Cách cập nhật tập lệnh dịch vụ hệ thống

Chạy `armbian-sync` để cập nhật toàn bộ tập lệnh dịch vụ cục bộ lên phiên bản mới nhất.

Nếu `armbian-sync` gặp lỗi, phiên bản đã cài có thể đã cũ. Hãy cập nhật thủ công:

```shell
wget https://raw.githubusercontent.com/ophub/amlogic-s9xxx-armbian/main/build-armbian/armbian-files/common-files/usr/sbin/armbian-sync -O /usr/sbin/armbian-sync

chmod +x /usr/sbin/armbian-sync

armbian-sync
```

### 12.10 Cách lấy thông tin phân vùng Android trên eMMC

Trước khi ghi Armbian vào eMMC, hãy kiểm tra bảng phân vùng Android của thiết bị để bảo đảm dữ liệu được ghi vào vùng an toàn. Làm hỏng bảng phân vùng có thể khiến hệ thống không khởi động được. Ghi vào vùng không an toàn có thể gây lỗi khởi động hoặc lỗi như minh họa bên dưới:

<div style="width:100%;margin-top:40px;margin:5px;">
<img width="800" alt="image" src="https://user-images.githubusercontent.com/68696949/187075834-4ac40263-52ae-4538-a4b1-d6f0d5b9c856.png">
</div>

#### 12.10.1 Lấy thông tin phân vùng

Với các phiên bản Armbian từ kho lưu trữ này phát hành sau tháng 11 năm 2022, chạy lệnh sau để tạo URL chứa đầy đủ thông tin phân vùng (thiết bị không cần kết nối Internet):

```shell
ampart /dev/mmcblk2 --mode webreport 2>/dev/null
```

*Chế độ webreport được giới thiệu trong ampart v1.2 (phát hành ngày 03-02-2023). Nếu lệnh trên không trả về kết quả, có thể bạn đang dùng phiên bản cũ hơn. Hãy dùng lệnh thay thế sau:*

```shell
echo "https://7ji.github.io/ampart-web-reporter/?dsnapshot=$(ampart /dev/mmcblk2 --mode dsnapshot 2>/dev/null | head -n 1)&esnapshot=$(ampart /dev/mmcblk2 --mode esnapshot 2>/dev/null | head -n 1)"
```

URL được tạo sẽ có dạng tương tự như sau:

```shell
https://7ji.github.io/ampart-web-reporter/?esnapshot=bootloader:0:4194304:0%20reserved:37748736:67108864:0%20cache:113246208:754974720:2%20env:876609536:8388608:0%20logo:893386752:33554432:1%20recovery:935329792:33554432:1%20rsv:977272832:8388608:1%20tee:994050048:8388608:1%20crypt:1010827264:33554432:1%20misc:1052770304:33554432:1%20instaboot:1094713344:536870912:1%20boot:1639972864:33554432:1%20system:1681915904:1073741824:1%20params:2764046336:67108864:2%20bootfiles:2839543808:754974720:2%20data:3602907136:4131389440:4&dsnapshot=logo::33554432:1%20recovery::33554432:1%20rsv::8388608:1%20tee::8388608:1%20crypt::33554432:1%20misc::33554432:1%20instaboot::536870912:1%20boot::33554432:1%20system::1073741824:1%20cache::536870912:2%20params::67108864:2%20data::-1:4
```

Mở URL này bằng trình duyệt để xem thông tin phân vùng DTB và eMMC:

<div style="width:100%;margin-top:40px;margin:5px;">
<img width="800" alt="image" src="https://user-images.githubusercontent.com/24390674/216287642-e1b7be27-4d2c-4ac3-9fcc-15e06aebb97e.png">
<img width="800" alt="image" src="https://user-images.githubusercontent.com/24390674/216287654-d1929e21-d2b3-4fb6-bcf0-c454c88e21b9.png">
</div>

#### 12.10.2 Chia sẻ thông tin phân vùng

Khi chia sẻ thông tin phân vùng (ví dụ: báo cáo thiết bị mới hoặc cần trợ giúp), hãy chia sẻ URL thay vì ảnh chụp màn hình. Nếu liên kết quá dài, hãy dùng dịch vụ rút gọn URL.

- Thông tin phân vùng trên trang web được tạo động mỗi lần truy cập, vì vậy chú thích và định dạng bảng có thể thay đổi theo thời gian.
- Ngoài ra, không thể dễ dàng sao chép các tham số phân vùng từ ảnh chụp màn hình để phân tích.

Bố cục bảng trên trang web được thiết kế để dễ dàng sao chép vào Excel hoặc LibreOffice Calc, không cần sắp xếp tham số thủ công.

#### 12.10.3 Diễn giải thông tin phân vùng

Bảng DTB ghi lại bố cục phân vùng mong muốn được định nghĩa trong DTB Android. Bố cục này thường kết thúc bằng phân vùng `data` chiếm phần dung lượng còn lại, do đó các thiết bị cùng hệ thống (và kiểu máy) có bố cục DTB giống nhau. Bố cục phân vùng thực tế có thể khác do dung lượng eMMC khác nhau, nhưng luôn được suy ra từ bố cục DTB (nghĩa là có thể xác định bố cục eMMC khi biết bố cục DTB và chính xác dung lượng eMMC. *Bạn có nhận ra ví dụ phân vùng DTB và eMMC ở trên là của hai thiết bị khác nhau không?*).

Bảng eMMC hiển thị bố cục phân vùng thực tế trên thiết bị. Mỗi hàng là một vùng lưu trữ — phân vùng hoặc khoảng trống giữa các phân vùng (Amlogic dành ít nhất 8 MB giữa các phân vùng; khoảng này ban đầu dành cho mục đích khác nhưng hiện vẫn không được dùng, kể cả trên S905X4 mới nhất, dẫn đến lãng phí dung lượng). Hàng phân vùng hiển thị màu đen cùng giá trị offset và mask. Hàng khoảng trống hiển thị màu xám, không có giá trị offset hoặc mask và được đánh dấu `gap`.

Cột cuối cùng cho biết mức độ an toàn khi ghi: màu xanh/`yes` = có thể ghi, màu đỏ/`no` = không thể ghi, màu vàng kèm nhãn = chỉ có thể ghi có điều kiện hoặc một phần.

Lấy bảng trên làm ví dụ: vùng `0+4M` (`0M~4M`) của phân vùng `bootloader` không thể ghi; khoảng trống `32M` (`4M~36M`) phía sau có thể ghi; phân vùng `reserved` `36M+64M` (`36M~100M`) không thể ghi; và vùng từ đó đến khoảng trống trước `env` (`100M~836M`) có thể ghi hoàn toàn. Từ 1 MB sau `env` (`837M đến hết`), vùng này có thể ghi nếu không cần logo khởi động Android. Các vùng có thể ghi trên eMMC là:

- 4M~36M
- 100M~836M
- 837M~end

Nếu cần logo khởi động Android, phân vùng `logo` 852M + 32M (`852M~884M`) cũng không thể ghi, khi đó các vùng có thể ghi còn:

- 4M~36M
- 100M~836M
- 837M~852M
- 884M~end

#### 12.10.4 Cài đặt lên eMMC

Nếu thiết bị gặp lỗi khi chạy `armbian-install` với tham số `-a` (dùng [ampart](https://github.com/7Ji/ampart) để điều chỉnh bố cục phân vùng eMMC) ở giá trị `yes` (mặc định), thì box không thể dùng bố cục tối ưu (tức là chỉnh thông tin phân vùng DTB chỉ còn `data`, tạo thông tin phân vùng eMMC từ đó rồi dịch chuyển các phân vùng còn lại lên trước. Nhờ vậy có thể sử dụng dung lượng từ 117 MB trở đi). Bạn cần sửa thông tin phân vùng tương ứng trong [armbian-install](../build-armbian/armbian-files/platform-files/amlogic/rootfs/usr/sbin/armbian-install).

Trong tệp này, có ba tham số chính khai báo bố cục phân vùng: `BLANK1`, `BOOT`, `BLANK2`. `BLANK1` là dung lượng không thể sử dụng tính từ đầu eMMC; `BOOT` là dung lượng phân vùng được tạo sau `BLANK1` để lưu kernel, DTB, v.v., nên có kích thước tối thiểu 256 MB; `BLANK2` là dung lượng không thể sử dụng sau `BOOT`. Phần dung lượng tiếp theo được dùng để tạo phân vùng `ROOT`, lưu toàn bộ dữ liệu ngoài điểm gắn `/boot` của hệ thống. Cả ba giá trị phải là số nguyên, đơn vị MiB (1 MiB = 1024 KiB = 1024^2 byte).

Trong trường hợp ở đoạn trên không cần phân vùng `logo`, ta muốn tận dụng toàn bộ dung lượng có thể dùng. Tuy nhiên, vùng `4M~36M` quá nhỏ để làm `BOOT`, nên chỉ có thể tính vào `BLANK1` không sử dụng. Vùng `100M~836M` đủ lớn để làm `BOOT`, vì vậy có thể cấp toàn bộ 736 MB cho `BOOT`. Tiếp theo là vùng không thể dùng `836M~837M`, được tính vào `BLANK2`. Do đó, các tham số cần đặt như sau (phần dưới chỉ lấy `s905x3` làm ví dụ; nếu SoC của bạn khác, hãy sửa các khối mã tương ứng khác):

```shell
# Đặt kích thước phân vùng (đơn vị: MiB)
elif [[ "${AMLOGIC_SOC}" == "s905x3" ]]; then
    BLANK1="100"
    BOOT="736"
    BLANK2="1"
```

### 12.11 Cách biên dịch tệp u-boot

Tệp u-boot là thành phần thiết yếu để khởi động hệ thống. Cách lấy mã nguồn và quy trình biên dịch có đôi chút khác nhau giữa các nền tảng Amlogic, Allwinner và Rockchip.

#### 12.11.1 Biên dịch u-boot cho thiết bị Amlogic

Do phần lớn nhà sản xuất thiết bị Amlogic không công khai mã nguồn, cần trích xuất các tệp liên quan đến u-boot từ thiết bị trước khi biên dịch. Phương pháp dưới đây dựa trên hướng dẫn do [unifreq](https://github.com/unifreq) chia sẻ.

##### 12.11.1.1 Trích xuất tệp bootloader và dtb

Để trích xuất, cần phần mềm HxD. Tải từ [trang chính thức](https://mh-nexus.de/en/downloads.php?product=HxD20) hoặc [liên kết dự phòng](https://github.com/ophub/kernel/releases/download/tools/HxDSetup.2.5.0.0.zip).

Chạy các lệnh sau trong cửa sổ `cmd` để trích xuất các tệp liên quan và tải chúng về máy tính.

```shell
# Dùng công cụ adb để truy cập box
adb connect 192.168.1.111
adb shell

# Lệnh xuất bootloader
dd if=/dev/block/bootloader of=/data/local/bootloader.bin

# Lệnh xuất dtb
cat /dev/dtb >/data/local/mybox.dtb

# Lệnh xuất gpio
cat /sys/kernel/debug/gpio >/data/local/mybox_gpio.txt

# Tải các tệp bootloader, dtb và gpio vào thư mục mybox ở ổ C trên máy tính
adb pull /data/local/bootloader.bin C:\mybox
adb pull /data/local/mybox.dtb C:\mybox
adb pull /data/local/mybox_gpio.txt C:\mybox
```

##### 12.11.1.2 Tạo tệp acs.bin

Thành phần quan trọng nhất của u-boot mainline là `acs.bin`, dùng để khởi tạo bộ nhớ. U-boot gốc của nhà máy nằm ở đầu hệ thống, tại vị trí 4 MB. Dùng tệp `bootloader.bin` vừa lấy được để trích xuất tệp `acs.bin`.

Mở HxD và tệp `bootloader.bin` đã xuất, chọn `Right click - Select range`, đặt vị trí bắt đầu là `F200`, độ dài `1000`, chọn `hexadecimal`.

<img width="400" alt="image" src="https://user-images.githubusercontent.com/68696949/187056711-1b58ce71-2a7d-4e9b-a976-e5f278edaa53.png">

Sao chép vùng đã chọn, tạo tệp mới, dán ở chế độ chèn, bỏ qua cảnh báo rồi lưu thành tệp acs.bin.

<div style="width:100%;margin-top:40px;margin:5px;">
<img width="600" alt="image" src="https://user-images.githubusercontent.com/68696949/187056725-0a0e60af-6a21-4a6b-a2d5-f3d46b438a6a.png">
<img width="600" alt="image" src="https://user-images.githubusercontent.com/68696949/187056827-8419c738-3428-473e-9a95-ab7270170d98.png">
<img width="600" alt="image" src="https://user-images.githubusercontent.com/68696949/187056852-9f62f16a-f7f1-4c34-a2c2-78358d198f9a.png">
</div>

Nếu bootloader bị khóa, mã ở vùng này sẽ bị xáo trộn và không dùng được. Thông thường, vùng này có nhiều số `0` như hình trên, chuỗi `cfg` xuất hiện liên tiếp vài lần và ở giữa có các từ liên quan đến `ddr`. Có thể sử dụng mã bình thường này.

##### 12.11.1.3 Biên dịch tệp u-boot

Để biên dịch u-boot, cần lấy mã nguồn từ https://github.com/unifreq/amlogic-boot-fip và https://github.com/unifreq/u-boot nhằm biên dịch hai tệp u-boot cho thiết bị.

Trong mã nguồn amlogic-boot-fip, chỉ có tệp acs.bin thay đổi theo kiểu thiết bị; các tệp còn lại dùng chung.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/68696949/187057209-c4716384-46ef-4922-9710-8da7ae6db1e4.png">

Xem hướng dẫn biên dịch theo từng thiết bị tại https://github.com/unifreq/u-boot/tree/master/doc/board/amlogic.

Biên dịch u-boot theo phương pháp của [unifreq](https://github.com/unifreq) cần tệp acs.bin, dts và config của thiết bị. Không thể chuyển trực tiếp dts xuất từ Android sang định dạng Armbian, vì vậy cần tự viết tệp dts tương ứng. Dựa trên khác biệt phần cứng cụ thể của thiết bị (công tắc, đèn LED, điều khiển nguồn, thẻ TF, module WiFi SDIO, v.v.), hãy chỉnh sửa và tạo tệp [dts](https://github.com/unifreq/linux-5.15.y/tree/main/arch/arm64/boot/dts/amlogic) dựa trên các tệp tương tự trong kho mã nguồn kernel.

Ví dụ biên dịch u-boot cho X96Max Plus:

```shell
~/make-uboot
    ├── amlogic-boot-fip
    │   ├── x96max-plus                                     # Tự tạo thư mục
    │   │   ├── asc.bin                                     # Tệp nguồn tự tạo
    │   │   └── other-copy-files...                         # Sao chép tệp từ thư mục khác
    │   │
    │   ├── other-source-directories...
    │   └── other-source-files...
    │
    └── u-boot
        ├── configs
        │   └── x96max-plus_defconfig                       # Tệp nguồn tự tạo
        ├── arch
        │   └── arm
        │       └── dts
        │           ├── meson-sm1-x96-max-plus-u-boot.dtsi  # Tệp nguồn tự tạo
        │           ├── meson-sm1-x96-max-plus.dts          # Tệp nguồn tự tạo
        │           └── Makefile                            # Chỉnh sửa
        ├── fip
        │   ├── u-boot.bin                                  # Tệp được tạo
        │   └── u-boot.bin.sd.bin                           # Tệp được tạo
        ├── u-boot.bin                                      # Tệp được tạo
        │
        ├── other-source-directories...
        └── other-source-files...
```

- Download the [amlogic-boot-fip](https://github.com/unifreq/amlogic-boot-fip) source code. In the root directory, create a [x96max-plus](https://github.com/unifreq/amlogic-boot-fip/tree/master/x96max-plus) directory. Other than the `asc.bin` file that you created, all other files can be copied from other directories.
- Download the [u-boot](https://github.com/unifreq/u-boot) source code. Create a corresponding [x96max-plus_defconfig](https://github.com/unifreq/u-boot/blob/master/configs/x96max-plus_defconfig) file and put it into the [configs](https://github.com/unifreq/u-boot/tree/master/configs) directory. Create the corresponding [meson-sm1-x96-max-plus-u-boot.dtsi](https://github.com/unifreq/u-boot/blob/master/arch/arm/dts/meson-sm1-x96-max-plus-u-boot.dtsi) and [meson-sm1-x96-max-plus.dts](https://github.com/unifreq/u-boot/blob/master/arch/arm/dts/meson-sm1-x96-max-plus.dts) files and put them in the [arch/arm/dts](https://github.com/unifreq/u-boot/tree/master/arch/arm/dts) directory, then edit the [Makefile](https://github.com/unifreq/u-boot/blob/master/arch/arm/dts/Makefile) in this directory to add the `meson-sm1-x96-max-plus.dtb` file index.
- In the root directory of the u-boot source code, follow the steps in the document https://github.com/unifreq/u-boot/blob/master/doc/board/amlogic/x96max-plus.rst.

Two types of files are generated: the `u-boot.bin` in the u-boot root directory is an incomplete u-boot for the `/boot` directory (corresponds to the [overload](https://github.com/ophub/u-boot/tree/main/u-boot/amlogic/overload) directory); the `u-boot.bin` and `u-boot.bin.sd.bin` in the `fip` directory are complete u-boot files for `/usr/lib/u-boot/` (corresponds to the [bootloader](https://github.com/ophub/u-boot/tree/main/u-boot/amlogic/bootloader) directory). The two complete versions differ by 512 bytes — the larger one has 512 bytes of zeros prepended.

<div style="width:100%;margin-top:40px;margin:5px;">
<img width="400" alt="image" src="https://user-images.githubusercontent.com/68696949/189039426-c127631f-77ca-4fcb-9fb6-4220045d712b.png">
<img width="400" alt="image" src="https://user-images.githubusercontent.com/68696949/189029320-e43a4cc9-b4b5-4de4-92fe-b17bd29020d0.png">
</div>

💡 Lưu ý: Trước khi ghi thử vào eMMC, hãy xem mục 12.3 về cách khôi phục. Đảm bảo bạn biết vị trí chập mạch, có tệp hệ thống Android gốc định dạng .img và đã kiểm tra quy trình nạp bằng cách chập mạch. Hãy nắm rõ mọi cách khôi phục trước khi tiếp tục.

#### 12.11.2 Biên dịch u-boot cho thiết bị Rockchip

Do phần lớn nhà sản xuất thiết bị Rockchip đã công khai mã nguồn u-boot, có thể lấy mã nguồn liên quan trực tiếp từ kho lưu trữ của họ. Ngoài ra, một số cộng tác viên mã nguồn mở đã chia sẻ tập lệnh biên dịch u-boot dễ sử dụng. Dưới đây là một số ví dụ về các phương pháp biên dịch khác nhau.

##### 12.11.2.1 Dùng tập lệnh biên dịch u-boot của Radxa

Lấy việc biên dịch [Rock5B(rk3588)](https://wiki.radxa.com/Rock5/guide/build-u-boot-on-5b) làm ví dụ.

```shell
# 01. Cài các phụ thuộc cần thiết để biên dịch
sudo apt-get update
sudo apt-get install -y git device-tree-compiler libncurses5 libncurses5-dev build-essential libssl-dev mtools bc python dosfstools flex bison

# 02. Tạo thư mục làm việc và lấy mã nguồn từ các kho Git của Radxa
mkdir ~/rk3588-sdk && cd ~/rk3588-sdk
git clone -b stable-5.10-rock5 https://github.com/radxa/u-boot.git
git clone -b master https://github.com/radxa/rkbin.git
git clone -b debian https://github.com/radxa/build.git

# Giải thích mã nguồn:
# ~/rk3588-sdk/build/: Tập lệnh hỗ trợ và tệp cấu hình của Radxa để biên dịch U-Boot, kernel Linux và rootfs.
# ~/rk3588-sdk/rkbin/: Các tệp nhị phân Rockchip dựng sẵn, gồm bộ nạp giai đoạn một và ATF (Arm Trustzone Firmware)
# ~/rk3588-sdk/u-boot/: Bộ nạp khởi động giai đoạn hai dùng để khởi động hệ điều hành (ví dụ Linux hoặc Android)

# 03. Biên dịch u-boot (cho ROCK 5B)
cd ~/rk3588-sdk
./build/mk-uboot.sh rk3588-rock-5b

# 04. Sau khi biên dịch thành công, thư mục ~/rk3588-sdk/out/u-boot sẽ có các tệp sau
~/rk3588-sdk/out/u-boot
├── idbloader.img
├── rk3588_spl_loader_v1.08.111.bin
├── spi
│   └── spi_image.img
└── u-boot.itb
```

Bằng cách thêm tùy chọn vào `board_configs.sh` và `mk-uboot.sh` trong mã nguồn [radxa/build](https://github.com/radxa/build), bạn cũng có thể biên dịch tệp u-boot cho thiết bị khác. Ví dụ, xem hướng dẫn biên dịch thiết bị [Beelink-IPC-R(rk3588)](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/415#issuecomment-1508234307).

##### 12.11.2.2 Dùng tập lệnh biên dịch u-boot của cm9vdA

cm9vdA cung cấp tập lệnh và hướng dẫn biên dịch u-boot cùng kernel trong dự án mã nguồn mở [cm9vdA/build-linux](https://github.com/cm9vdA/build-linux). Dưới đây là các quy trình biên dịch đã được ghi lại cho một số thiết bị Rockchip:

- Biên dịch u-boot cho thiết bị Lenovo-Leez-P710 (rk3399): [Liên kết](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1609#issuecomment-1681494735)
- Biên dịch u-boot cho thiết bị DLFR100 (rk3399): [Liên kết](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1522#issuecomment-1622919423)
- Biên dịch u-boot cho thiết bị ZYSJ (rk3399): [Liên kết](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1380#issuecomment-1539325464)

### 12.12 Lỗi nhận diện dung lượng bộ nhớ

Nếu dung lượng bộ nhớ được nhận diện không chính xác (nhận 4 GB thành 1–2 GB là bất thường; 3,7 GB là bình thường), hãy thử sao chép thủ công tệp `/boot/UBOOT_OVERLOAD` (lưu ý: phải "sao chép", không phải "đổi tên" — đổi tên sẽ khiến hệ thống không khởi động được sau khi cài đặt và cập nhật). Khi chạy từ `USB`, lưu tệp thành `/boot/u-boot.ext`; khi chạy từ `eMMC`, lưu thành `/boot/u-boot.emmc`.

Không sao chép thủ công tệp u-boot cho mục đích khác. Tệp u-boot không phù hợp sẽ gây lỗi khởi động và nhiều vấn đề khác.

### 12.13 Cách dịch ngược tệp dtb

#### 12.13.1 Dịch ngược trực tiếp tệp dtb

Có thể dịch ngược trực tiếp các tệp dtb hiện có rồi điều chỉnh những tham số liên quan để thích ứng.

```shell
# Cài các phụ thuộc
sudo apt-get update
sudo apt-get install -y device-tree-compiler

# 1. Lệnh dịch ngược (tạo mã nguồn dts từ tệp dtb)
dtc -I dtb -O dts -o xxx.dts xxx.dtb

# 2. Lệnh biên dịch (tạo tệp dtb từ dts)
dtc -I dts -O dtb -o xxx.dtb xxx.dts

# 3. Lưu dữ liệu và khởi động lại
sync && reboot
```

#### 12.13.2 Xuất DTS đầy đủ từ thiết bị đang chạy (khuyến nghị)

Trong quá trình chuyển đổi và bảo trì một số thiết bị, đôi khi chỉ có tệp cây thiết bị nhị phân đã biên dịch (.dtb), còn mã nguồn kernel tương ứng (.dts) không có sẵn. Trong trường hợp đó, nên chạy lệnh sau trên hệ thống Armbian đang hoạt động bình thường để dịch ngược và xuất trực tiếp cây thiết bị hiện hành từ môi trường kernel:

```shell
dtc -I fs -O dts /sys/firmware/devicetree/base > my_runtime.dts
```

Lệnh này trích xuất dữ liệu cây thiết bị trực tiếp từ bộ nhớ kernel, tạo ra kết quả văn bản chính xác và đầy đủ hơn so với việc chỉ dịch ngược tệp .dtb tĩnh trên đĩa. Nguyên nhân là bộ nạp khởi động (như U-Boot) hoặc firmware hệ thống có thể sửa đổi hay bổ sung cây thiết bị động dựa trên kết quả phát hiện phần cứng thực tế trong khi khởi động (ví dụ: cập nhật tham số bootargs, bật/tắt trạng thái một số thiết bị ngoại vi hoặc điều chỉnh địa chỉ thanh ghi reg). Dịch ngược trực tiếp tệp tĩnh trên đĩa sẽ không bao gồm các thay đổi lúc chạy này.

Cây thiết bị Runtime thu được bằng phương pháp này là dạng cuối cùng mà kernel sử dụng, phản ánh chính xác cấu trúc và trạng thái hoạt động thực tế của phần cứng ở cấp thấp. Khi tham khảo, sửa lỗi hoặc chuyển đổi lại mã nguồn .dts cho thiết bị, tệp này rất hữu ích để chẩn đoán xung đột và hoàn thiện cấu hình thiết bị ngoại vi chính xác, hiệu quả hơn.

### 12.14 Cách sửa thiết lập cmdline

Trên thiết bị Amlogic, thêm/sửa/xóa thiết lập trong `/boot/uEnv.txt`. Trên thiết bị Rockchip và Allwinner, cấu hình trong `/boot/armbianEnv.txt` (qua tham số `extraargs` hoặc `extraboardargs`). Thiết bị dùng `/boot/extlinux/extlinux.conf` thì cấu hình trong tệp đó. Sau mỗi thay đổi cần khởi động lại.

- Ví dụ, `Home Assistant Supervisor` chỉ hỗ trợ `docker cgroup v1`, trong khi Docker mặc định dùng v2. Để chuyển sang v1, thêm `systemd.unified_cgroup_hierarchy=0` vào cmdline rồi khởi động lại.

- Thêm `mmc_core.max_freq=50000000` vào cmdline để giới hạn tần số tối đa của eMMC ở `50MHz`. eMMC trên một số box S905L2 không ổn định ở tần số cao (HS200/HS400, từ 100MHz trở lên); giảm tần số có thể khắc phục lỗi khởi động, treo ngẫu nhiên, lỗi đọc/ghi và tình trạng thiếu ổn định nói chung.

- Thêm `max_loop=128` vào cmdline để điều chỉnh số lượng loop mount tối đa.

- Thêm `usbcore.usbfs_memory_mb=1024` vào cmdline để tăng bộ đệm bộ nhớ USBFS từ mặc định `16 mb` (`cat /sys/module/usbcore/parameters/usbfs_memory_mb`), giúp cải thiện việc truyền tệp lớn qua USB.

- Thêm `usbcore.usb3_disable=1` vào cmdline để tắt toàn bộ thiết bị USB 3.0.

- Thêm `usbcore.autosuspend=-1` vào cmdline để tắt chế độ tự động tạm ngưng USB (ngăn thiết bị USB tắt nguồn để tiết kiệm điện); thêm `rootdelay=120` để hệ thống chờ 120 giây trước khi gắn phân vùng gốc lúc khởi động (cho thiết bị USB thời gian sẵn sàng); thêm `mitigations=off` để tắt các biện pháp giảm thiểu lỗ hổng CPU (Spectre/Meltdown), giúp tăng hiệu năng.

- Thêm `extraargs=video=HDMI-A-1:1920x1080@60` vào cmdline để buộc màn hình chạy ở độ phân giải 1080p.

<div style="width:100%;margin-top:40px;margin:5px;">
<img width="700" alt="image" src="https://user-images.githubusercontent.com/68696949/216220941-47db0183-7b26-4768-81cf-2ee73d59d23e.png">
</div>

<div style="width:100%;margin-top:40px;margin:5px;">
<img width="700" alt="image" src="https://github.com/ophub/amlogic-s9xxx-armbian/assets/68696949/a600dcad-d817-47eb-b529-4014019915b3">
</div>

### 12.15 Cách thêm thiết bị được hỗ trợ

Để biên dịch Armbian cho một thiết bị, cần có `tệp cấu hình thiết bị`, `tệp hệ thống`, `tệp u-boot` và `tệp điều khiển quy trình`. Cách thêm từng loại tệp được mô tả dưới đây:

#### 12.15.1 Thêm tệp cấu hình thiết bị

Trong tệp cấu hình [/etc/model_database.conf](../build-armbian/armbian-files/common-files/etc/model_database.conf), thêm cấu hình thiết bị tùy theo trạng thái hỗ trợ đã kiểm thử. Thiết bị có `BUILD` đặt là `yes` sẽ được biên dịch theo mặc định; giá trị `BOARD` tương ứng `phải là duy nhất`. Các thiết bị này có thể dùng trực tiếp hệ thống Armbian mặc định.

Thiết bị đặt là `no` không được đóng gói theo mặc định. Để sử dụng, tải hệ thống Armbian có cùng `FAMILY`, ghi vào `USB`, mở phân vùng khởi động USB trên máy tính rồi sửa `FDT dtb name` trong `/boot/uEnv.txt` cho khớp với thiết bị.

#### 12.15.2 Thêm tệp hệ thống

Các tệp dùng chung được đặt trong `build-armbian/armbian-files/common-files` và được chia sẻ trên mọi nền tảng.

Các tệp riêng cho từng nền tảng được đặt trong `build-armbian/armbian-files/platform-files/<platform>`: [Amlogic](../build-armbian/armbian-files/platform-files/amlogic), [Rockchip](../build-armbian/armbian-files/platform-files/rockchip) và [Allwinner](../build-armbian/armbian-files/platform-files/allwinner). Thư mục `bootfs` chứa các tệp của phân vùng /boot, còn `rootfs` chứa các tệp hệ thống Armbian.

Với thiết bị cần cấu hình đặc biệt, thêm thư mục riêng mang tên `BOARD` trong `build-armbian/armbian-files/different-files`. Tạo thư mục con `bootfs` và `rootfs` khi cần để thêm tệp vào phân vùng `/boot` hoặc các đường dẫn hệ thống khác. Tên thư mục tương ứng với đường dẫn thực tế trong hệ thống Armbian. Các tệp này có thể thêm tệp mới hoặc ghi đè tệp từ thư mục dùng chung và thư mục nền tảng.

#### 12.15.3 Thêm tệp u-boot

Các thiết bị dòng `Amlogic` dùng chung các tệp [bootloader](https://github.com/ophub/u-boot/tree/main/u-boot/amlogic/bootloader) và [u-boot](https://github.com/ophub/u-boot/tree/main/u-boot/amlogic/overload). Nếu có tệp mới, hãy đặt vào thư mục tương ứng. Trong quá trình tạo hệ thống, tệp `bootloader` sẽ tự động được thêm vào thư mục `/usr/lib/u-boot` của Armbian, còn tệp `u-boot` sẽ được thêm vào `/boot`.

Với thiết bị dòng `Rockchip` và `Allwinner`, hãy thêm thư mục [u-boot](https://github.com/ophub/u-boot/tree/main/u-boot) riêng mang tên `BOARD` cho từng thiết bị và đặt các tệp tương ứng của dòng thiết bị vào đó.

Khi tạo image Armbian, tập lệnh rebuild sẽ ghi các tệp u-boot này vào image Armbian tương ứng theo cấu hình trong [/etc/model_database.conf](../build-armbian/armbian-files/common-files/etc/model_database.conf).

Với thiết bị có thể dùng tệp U-Boot tiêu chuẩn, nên ưu tiên sử dụng trực tiếp các tệp đó. Tuy nhiên, một số thiết bị có thể không có U-Boot phù hợp. Nếu thiết bị đã chạy được hệ điều hành Linux khác như Ubuntu, bạn có thể thử giữ lại các phân vùng khởi động quan trọng để cài Armbian hoặc OpenWrt. Các phân vùng thường cần giữ gồm `bootloader`, `reserved` và `env`.

Có thể sao lưu các phân vùng này rồi ghi lại đúng vị trí khi tạo image Armbian hoặc OpenWrt mới. Image sau khi tích hợp các phân vùng khởi động của hệ thống gốc có thể được ghi trực tiếp vào eMMC bằng lệnh `dd` hoặc công cụ cài đặt tích hợp (ví dụ `armbian-install` của Armbian hoặc plugin `Amlogic Service` của OpenWrt).

Hiện tại, các thiết bị dùng phương pháp này gồm [oes(a311d)](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2666), [oes-plus(s922x)](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3029) và [oec-turbo(rk3566)](https://github.com/ophub/amlogic-s9xxx-armbian/pull/2736). Phần tiếp theo lấy thiết bị `oes(a311d)` làm ví dụ để trình bày quy trình chi tiết.

##### 12.15.3.1 Kiểm tra sơ đồ phân vùng

```shell
ampart /dev/mmcblk2

# Thông tin phân vùng thu được như sau:
# ===================================================================================
# IO seek EPT: Seeking to 37748736
# EPT report: 20 partitions in the table:
# ===================================================================================
# ID| name            |          offset|(   human)|            size|(   human)| masks
# -----------------------------------------------------------------------------------
#  0: bootloader                      0 (   0.00B)           400000 (   4.00M)      0
#     (GAP)                                                 2000000 (  32.00M)
#  1: reserved                  2400000 (  36.00M)          4000000 (  64.00M)      0
#     (GAP)                                                  800000 (   8.00M)
#  2: cache                     6c00000 ( 108.00M)         20000000 ( 512.00M)      2
#     (GAP)                                                  800000 (   8.00M)
#  3: env                      27400000 ( 628.00M)           800000 (   8.00M)      0
#     (GAP)                                                  800000 (   8.00M)
#  ... other partitions ...
# ===================================================================================
```

##### 12.15.3.2 Sao lưu các phân vùng quan trọng

```shell
dd if=/dev/mmcblk2 of=bootloader.bin bs=1M count=4 skip=0
dd if=/dev/mmcblk2 of=reserved.bin bs=1M count=8 skip=36
dd if=/dev/mmcblk2 of=env.bin bs=1M count=1 skip=628
```
Đặt các tệp sao lưu vào thư mục tương ứng trong kho [u-boot](https://github.com/ophub/u-boot): [u-boot/amlogic/bootloader/a311d-oes](https://github.com/ophub/u-boot/tree/main/u-boot/amlogic/bootloader/a311d-oes).

Có thể bạn nhận thấy phân vùng reserved có dung lượng 64 MB nhưng chỉ sao lưu 8 MB. Trên thiết bị oes(a311d), chỉ 8 MB đầu chứa dữ liệu quan trọng; 56 MB còn lại trống. Có thể kiểm tra như sau:

```shell
# Trước tiên, sao lưu toàn bộ phân vùng reserved 64 MB:
dd if=/dev/mmcblk2 of=reserved_64M.bin bs=1M count=64 skip=36

# Sau đó, trích xuất 8 MB đầu từ tệp sao lưu reserved_64M.bin:
dd if=reserved_64M.bin of=reserved_first_8M.bin bs=1M count=8

# Tiếp theo, kiểm tra nội dung hệ thập lục phân:
hexdump -C reserved_first_8M.bin | less

# Xem một vài dòng cuối của kết quả:
0071ffd0  4c 5e a8 1f fc 5b 5b 98  ae ef b0 97 0c 3b e8 c2  |L^...[[......;..|
0071ffe0  c8 e0 b2 74 3d 67 d5 3d  24 7b 63 b7 c7 73 f5 d8  |...t=g.=${c..s..|
0071fff0  a1 b8 38 a7 57 d6 b4 b5  e8 1c ba c0 07 0f f5 79  |..8.W..........y|
00720000  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00800000
```

Phân tích kết quả cho thấy địa chỉ của dòng cuối cùng chứa dữ liệu khác 0 là `0071fff0`. Từ địa chỉ `00720000` trở đi, toàn bộ nội dung là `00` (số 0). Tiện ích hexdump dùng dấu sao (`*`) để chỉ các dòng lặp lại, nghĩa là mọi dữ liệu từ `00720000` đến cuối tệp tại `00800000` (mốc 8 MB) đều bằng 0. Đổi `0x00720000` sang thập phân được 7.471.104 byte (7,125 MB). Vì vậy, sao lưu 8 MB là đủ. Tương tự, chỉ 80 KB đầu của phân vùng env chứa dữ liệu hợp lệ, nên 1 MB là đủ.

##### 12.15.3.3 Thêm tệp ghi phân vùng đặc biệt

Để biết chi tiết triển khai, tham khảo hàm `write_board_bootloader` trong [/etc/armbian-board-release.conf](https://github.com/ophub/amlogic-s9xxx-armbian/blob/main/build-armbian/armbian-files/different-files/a311d-oes/rootfs/etc/armbian-board-release.conf). Hàm này được gọi trong quá trình dựng lại image. Tệp cấu hình này cũng là nơi tập trung tùy chỉnh thiết bị: cho phép kiểm soát chính xác sơ đồ và kích thước phân vùng image qua các tham số như `skip_mb="700"`, đồng thời hỗ trợ tập lệnh tùy chỉnh để thao tác kernel hoặc tệp hệ thống. Mọi tùy chỉnh nâng cao theo từng thiết bị đều được quản lý tập trung tại đây.

#### 12.15.4 Thêm tệp điều khiển quy trình

Thêm tùy chọn `BOARD` tương ứng vào `armbian_board` trong [tệp điều khiển workflow yml](../.github/workflows/build-armbian-arm64-server-image.yml) để sử dụng trong `Actions` trên github.com.

### 12.16 Khắc phục lỗi khởi động hoặc lỗi I/O khi ghi eMMC do tần số DTB

Khi tần số DTB được đặt quá cao, một số thiết bị có thể không khởi động đúng cách và bị treo ở màn hình khởi động. Xem ví dụ trong [issue này](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3678#issuecomment-5749939734), với thông báo lỗi sau:

```shell
Loading, please wait...
Starting systemd-udevd version 259.5-0ubuntus.4
Begin: Loading essential drivers ... done.
Begin: Running /scripts/init-premount ... done.
Begin: Mounting root file system... Begin: Running /scripts/local-top ... done.
Begin: Running /scripts/local-premount ... Scanning for Btrfs filesystems
```

Một số thiết bị có thể khởi động Armbian bình thường từ USB/SD/TF nhưng báo lỗi I/O khi ghi vào eMMC, như trường hợp trong [issue này](https://github.com/ophub/amlogic-s9xxx-armbian/issues/989):

```shell
[  284.338449] I/O error, dev mmcblk2, sector 0 op 0x1:(WRITE) flags 0x800 phys_seg 1 prio class 2
[  284.341544] Buffer I/O error on dev mmcblk2, logical block 0, lost async page write
[  284.446972] I/O error, dev mmcblk2, sector 0 op 0x1:(WRITE) flags 0x800 phys_seg 1 prio class 2
[  284.450074] Buffer I/O error on dev mmcblk2, logical block 0, lost async page write
[  284.497746] I/O error, dev mmcblk2, sector 0 op 0x1:(WRITE) flags 0x800 phys_seg 1 prio class 2
[  284.500871] Buffer I/O error on dev mmcblk2, logical block 0, lost async page write
```

Trong những trường hợp này, hãy điều chỉnh tốc độ và tần số chế độ hoạt động của dtb để ổn định khả năng đọc/ghi bộ nhớ. Ở chế độ SDR, tần số gấp đôi tốc độ; ở chế độ DDR, tần số bằng tốc độ. Ví dụ:

```shell
sd-uhs-sdr12
sd-uhs-sdr25
sd-uhs-sdr50
sd-uhs-ddr50
sd-uhs-sdr104

max-frequency = <208000000>;
```

Lấy đoạn mã trong tệp [dts](https://github.com/unifreq/linux-5.15.y/tree/main/arch/arm64/boot/dts/amlogic) của mã nguồn kernel làm ví dụ:

```shell
/* Thẻ SD */
&sd_emmc_b {
	status = "okay";

	bus-width = <4>;
	cap-sd-highspeed;
	sd-uhs-sdr12;
	sd-uhs-sdr25;
	sd-uhs-sdr50;
	max-frequency = <100000000>;
};

/* eMMC */
&sd_emmc_c {
	status = "okay";

	bus-width = <8>;
	cap-mmc-highspeed;
	max-frequency = <100000000>;
};
```

Thông thường, giảm tần số của `&sd_emmc_c` từ `max-frequency = <200000000>;` xuống `max-frequency = <100000000>;` sẽ khắc phục được lỗi. Nếu chưa được, hãy thử `50000000`. Điều chỉnh `&sd_emmc_b` cho thiết lập `USB/SD/TF` và dùng `sd-uhs-sdr` để giới hạn tốc độ. Sửa tệp dts rồi [biên dịch](https://github.com/ophub/amlogic-s9xxx-armbian/tree/main/compile-kernel) để tạo tệp thử nghiệm, hoặc dùng phương pháp dịch ngược ở `Mục 12.13` để chỉnh sửa tệp dtb hiện có. Khi sửa tệp dtb đã dịch ngược, hãy dùng giá trị hệ thập lục phân: thập phân `200000000` = hex `0xbebc200`, `100000000` = `0x5f5e100`, `50000000` = `0x2faf080`, `25000000` = `0x17d7840`. Ngoài ra, có thể tham khảo cách cấu hình cmdline ở `Mục 12.14` và thêm tham số `mmc_core.max_freq=50000000` để giới hạn tần số tối đa của eMMC, qua đó khắc phục lỗi đọc/ghi và tình trạng thiếu ổn định.

Ngoài giải pháp phần mềm, cũng có thể khắc phục vấn đề này bằng cách [nâng cấp phần cứng](https://github.com/ophub/amlogic-s9xxx-armbian/issues/998) hoặc [chỉnh sửa phần cứng](https://www.right.com.cn/forum/thread-901586-1-1.html).

### 12.17 Khắc phục lỗi mất âm thanh ở phiên bản Bullseye

Thông tin nhật ký lỗi âm thanh:

```shell
Mar 29 15:47:18 armbian-ct2000 kernel:  fe.dai-link-0: ASoC: dpcm_fe_dai_prepare() failed (-22)
Mar 29 15:47:18 armbian-ct2000 kernel:  fe.dai-link-0: ASoC: no backend DAIs enabled for fe.dai-link-0
```

Tham khảo cách thiết lập trong [Bullseye NO Sound](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1000).

```shell
curl -fsSOL https://github.com/ophub/kernel/releases/download/tools/bullseye_g12_sound-khadas-utils-4-2-any.tar.gz
tar -xzf bullseye_g12_sound-khadas-utils-4-2-any.tar.gz -C /

systemctl enable sound.service
systemctl restart sound.service
```

Khởi động lại Armbian để kiểm tra. Nếu vẫn không có âm thanh, thiết bị có thể đang dùng cấu hình đầu ra âm thanh cũ. Hãy chú thích cấu hình mới tại `L137-L142` trong /usr/bin/g12_sound.sh (chủ yếu dành cho G12B / S922X; G12A/S905X2 đời cũ và phần lớn SM1/S905X3 dựa trên G12A không dùng được cấu hình này), đồng thời bỏ chú thích cấu hình cũ tại `L130-L134`.

### 12.18 Cách biên dịch tệp boot.scr

Trong hệ thống Armbian, tệp `boot.scr` trong `/boot` là tập lệnh khởi động đã biên dịch. `boot.scr` được tạo từ tệp mã nguồn `boot.cmd`. Hãy sửa `boot.cmd` rồi dùng lệnh mkimage để biên dịch thành `boot.scr`.

Thông thường không cần sửa các tệp này. Nếu cần điều chỉnh, hãy làm theo các bước dưới đây.

```shell
# Cài các phụ thuộc
sudo apt-get update
sudo apt-get install -y u-boot-tools

# Sửa tệp boot.cmd
cd /boot
cp /boot/boot.cmd /boot/boot.cmd.bak
cp /boot/boot.scr /boot/boot.scr.bak
nano boot.cmd

# Biên dịch tệp boot.scr
mkimage -C none -A arm -T script -d boot.cmd boot.scr

# Khởi động lại để kiểm tra
sync
reboot

# Giải thích thêm
# Trên thiết bị Amlogic, tệp dùng trên USB là /boot/boot.scr, còn tệp dùng khi ghi vào eMMC là /boot/boot-emmc.scr.
```

### 12.19 Cách bật Remote Desktop và đổi cổng mặc định

Trong trung tâm phần mềm `armbian-software`, chọn `201` để cài môi trường desktop. Trong quá trình cài đặt, hệ thống sẽ hỏi có bật Remote Desktop hay không — nhập `y` để bật. Cổng Remote Desktop mặc định là `3389`. Để dùng cổng tùy chỉnh:

```shell
sudo nano /etc/xrdp/xrdp.ini
# Đổi sang cổng tùy chỉnh, ví dụ 5000
port=5000
```

### 12.20 Hướng dẫn tối ưu điều khiển tắc nghẽn TCP

Để có trải nghiệm tốt nhất, nên chọn cấu hình ngăn xếp mạng phù hợp với hiệu năng thiết bị. Hãy cấu hình theo khả năng phần cứng bằng cách sửa `/etc/sysctl.conf` và chỉnh sửa (hoặc thêm) các dòng sau:

- Thiết bị Gigabit (hiệu năng cao/kiến trúc hiện đại): khuyến nghị kết hợp `fq + bbr` để tối đa hóa thông lượng và tăng khả năng chịu mất gói.
- Thiết bị 100Mbps (hiệu năng thấp/kiến trúc cũ): nên dùng `fq_codel + cubic` để giảm tải CPU và duy trì độ trễ thấp, ổn định.

```shell
# Tùy chọn A: Khuyến nghị cho thiết bị Gigabit/hiệu năng cao
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr

# Tùy chọn B: Khuyến nghị cho thiết bị 100Mbps/hiệu năng thấp
# net.core.default_qdisc = fq_codel
# net.ipv4.tcp_congestion_control = cubic
```

### 12.21 Cách khắc phục lỗi phát hiện HDMI EDID

**Trường hợp sử dụng**: Trên một số thiết bị, cổng HDMI không đọc được EDID từ màn hình (chip EDID của màn hình không phản hồi trên bus DDC — đặc điểm phần cứng của bo mạch), vì vậy kernel không lấy được danh sách khả năng của màn hình. Triệu chứng là không có hình ảnh hoặc chỉ xuất được ở độ phân giải dự phòng 1024x768 (một trường hợp điển hình là bdy-g98; xem [ophub/fnnas#606](https://github.com/ophub/fnnas/issues/606#issuecomment-5282389038) để biết chi tiết). EDID cũng có thể bị mất hoặc hỏng khi dùng bộ chuyển KVM, bộ chuyển đổi/thiết bị thu HDMI; hoặc trong cấu hình headless (không có màn hình), bạn có thể muốn hệ thống luôn xuất ở độ phân giải cố định. Có thể xử lý mọi trường hợp này bằng cách buộc nạp tệp firmware EDID qua tham số kernel, bỏ qua việc đọc EDID từ màn hình.

**Cách hoạt động**: Image hệ thống có sẵn hook initramfs tự động đóng gói mọi tệp firmware EDID trong `/lib/firmware/edid/` (đã cài sẵn khoảng 30 độ phân giải thông dụng) vào initramfs mỗi khi được tạo hoặc dựng lại. Theo mặc định, cơ chế này không hoạt động — các tệp được đóng gói không có tác dụng nếu chưa thêm tham số kernel.

**Cách bật**: Sửa `/boot/armbianEnv.txt` và thêm nội dung vào cuối dòng `extraargs=` (ví dụ với kernel 6.x):

```shell
extraargs=video=HDMI-A-1:e drm.edid_firmware=HDMI-A-1:edid/1920x1080.bin
```

Ở đây, `video=HDMI-A-1:e` buộc bật giao diện (không bắt buộc), còn `drm.edid_firmware=` chỉ định tệp EDID cần dùng (đường dẫn tương đối với `/lib/firmware/`). Có ba lỗi thường gặp:

- Tệp cấu hình có thể là `/boot/armbianEnv.txt`, `/boot/uEnv.txt` hoặc `/boot/extlinux/extlinux.conf`, v.v. — hãy sửa đúng tệp mà thiết bị của bạn đang dùng.
- **Tiền tố tham số phụ thuộc vào phiên bản kernel**: kernel 6.x dùng `drm.edid_firmware`, còn các phiên bản cũ hơn dùng `drm_kms_helper.edid_firmware`. Nếu chưa rõ, hãy kiểm tra trên thiết bị: nếu `/sys/module/drm/parameters/edid_firmware` tồn tại thì dùng tiền tố `drm.`; nếu không, tìm tệp cùng tên trong `/sys/module/drm_kms_helper/parameters/`. Kernel sẽ âm thầm bỏ qua tiền tố sai — không báo lỗi và không có tác dụng.
- Tên giao diện không nhất thiết là `HDMI-A-1`; kiểm tra tên thực tế trên thiết bị bằng `ls /sys/class/drm/ | grep HDMI`.

Sau khi lưu, hãy dựng lại initramfs và khởi động lại:

```shell
# Nếu thấy "update-initramfs: Not updating initramfs.", hãy chạy lệnh này trước:
sed -i 's/^update_initramfs=.*/update_initramfs=yes/' /etc/initramfs-tools/update-initramfs.conf

update-initramfs -u -k $(uname -r)
reboot
```

**Kiểm tra**:

```shell
lsinitramfs /boot/initrd.img-$(uname -r) | grep edid   # các tệp edid cần xuất hiện trong initramfs
dmesg | grep -i edid                                   # xác nhận kernel đã nạp firmware
cat /sys/class/drm/card0-HDMI-A-1/modes                # độ phân giải đích xuất hiện nghĩa là đã hoạt động
```

**Đổi độ phân giải**: Chọn một tệp khác đã cài sẵn trong danh sách từ `ls /lib/firmware/edid/` (ví dụ `1920x1080_50hz.bin`), cập nhật tham số kernel sang tên tệp mới, sau đó chạy lại lệnh `update-initramfs` ở trên và khởi động lại. Bạn cũng có thể thêm tệp EDID tùy chỉnh (khối cơ sở 128 byte hoặc tệp nhiều khối có phần mở rộng) — quy trình vẫn giống nhau.

**Lưu ý**:

- Các tệp EDID cài sẵn không chứa khối mở rộng CTA, vì vậy **âm thanh HDMI sẽ không hoạt động**; nếu cần âm thanh, hãy dùng tệp EDID có khối mở rộng.
- Kernel phải được biên dịch với `CONFIG_DRM_LOAD_EDID_FIRMWARE=y` (đã bật trong các kernel được biên dịch từ kho lưu trữ này).
- Để khôi phục việc tự động phát hiện màn hình: xóa hai tham số khỏi `extraargs` rồi khởi động lại — không cần thao tác nào khác.

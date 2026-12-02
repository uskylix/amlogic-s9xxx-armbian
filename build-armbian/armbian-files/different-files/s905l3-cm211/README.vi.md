# S905L3 CM211-1: Tự động nạp Wi-Fi UWE5621DS

[中文说明](README.md) | [Tiếng Việt](README.vi.md)

Áp dụng cho CM211-1 có thể sử dụng Wi-Fi bình thường sau khi chạy các lệnh sau:

```sh
sudo modprobe uwe5621_bsp_sdio sdio_host=d0070000.mmc
sudo modprobe sprdwl_ng
```

Bối cảnh: [issue #3799](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3799) ghi nhận hiện tượng nạp trình điều khiển tương tự trên thiết bị UNT400G1. Không thể chỉ dựa vào tên box để xác định chip Wi-Fi; cấu hình này chỉ dành cho thiết bị dùng UWE5621DS và hoạt động với các lệnh trên.

## Tác dụng của cấu hình

- `rootfs/etc/modprobe.d/uwe5621.conf`: lưu tham số host SDIO và dùng `softdep` để khai báo nạp BSP trước, sau đó mới nạp trình điều khiển Wi-Fi.
- `rootfs/etc/modules-load.d/uwe5621.conf`: nạp hai module này khi khởi động.

Đây là cấu hình nạp trình điều khiển trong image; không sửa trình điều khiển kernel hoặc DTB, cũng không khắc phục cơ chế tự nhận diện SDIO bên trong trình điều khiển. Kernel trong image vẫn phải cung cấp hai module và firmware tương ứng.

## Tích hợp vào image mới

Khi đóng gói, chọn `s905l3-cm211`. Tập lệnh `rebuild` ở thư mục gốc kho lưu trữ sẽ tự động chép `rootfs/` trong thư mục này vào root filesystem của image; không cần sửa tập lệnh đóng gói. Cấu hình này không được đưa vào image nếu chọn board khác.

Ví dụ, sau khi chuẩn bị image gốc trong môi trường Linux đáp ứng yêu cầu biên dịch của kho lưu trữ, chạy:

```sh
sudo ./rebuild -b s905l3-cm211 -k 6.18.y
```

## Áp dụng cho hệ thống đã cài đặt

Chép hai tệp `.conf` trong thư mục này vào các đường dẫn tương ứng trên box:

```text
/etc/modprobe.d/uwe5621.conf
/etc/modules-load.d/uwe5621.conf
```

Sau khi khởi động lại, hãy kiểm tra (tên giao diện không dây có thể không phải `wlan0`):

```sh
lsmod | grep -E 'uwe5621_bsp_sdio|sprdwl_ng'
ip -brief link
journalctl -b -u systemd-modules-load --no-pager
```

Kết quả mong đợi là cả hai module đều được nạp và `ip -brief link` liệt kê giao diện không dây. Kết nối Wi-Fi vẫn được cấu hình bằng công cụ quản lý mạng của hệ thống.

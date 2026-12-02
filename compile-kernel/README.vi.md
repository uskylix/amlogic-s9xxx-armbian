# Hướng dẫn biên dịch và sử dụng kernel

[English Instructions](README.md) | [中文说明](README.cn.md) | [日本語説明](README.ja.md) | [Tiếng Việt](README.vi.md)

Kernel đã biên dịch tương thích với cả hệ thống `Armbian` và `OpenWrt`. Có thể sử dụng trong các dự án như [amlogic-s9xxx-armbian](https://github.com/ophub/amlogic-s9xxx-armbian), [amlogic-s9xxx-openwrt](https://github.com/ophub/amlogic-s9xxx-openwrt), [flippy-openwrt-actions](https://github.com/ophub/flippy-openwrt-actions) và [unifreq/openwrt_packit](https://github.com/unifreq/openwrt_packit). Có thể tích hợp kernel trong quá trình biên dịch firmware hoặc cài vào hệ thống hiện có.

Bạn có thể điều chỉnh cấu hình kernel theo nhu cầu, chẳng hạn thêm trình điều khiển và bản vá. Cũng có thể biên dịch kernel cá nhân hóa với chữ ký tùy chỉnh như `5.10.95-happy-new-year`, `5.10.96-beijing-winter-olympics`, `5.10.99-valentines-day`, v.v.

## Kho kernel

Kernel biên dịch sẵn có trong mục [Releases](https://github.com/ophub/kernel/releases) của [ophub/kernel](https://github.com/ophub/kernel).

## Biên dịch cục bộ

- ### Chạy trên hệ thống Ubuntu

1. Clone kho lưu trữ về máy: `git clone --depth 1 https://github.com/ophub/amlogic-s9xxx-armbian.git`

2. Cài các gói cần thiết (dành cho Ubuntu 24.04):

Chuyển đến thư mục gốc `~/amlogic-s9xxx-armbian`, sau đó chạy lệnh cài đặt:

```yaml
sudo apt-get update -y
sudo apt-get full-upgrade -y
# Dành cho Ubuntu 24.04
sudo apt-get install -y $(cat compile-kernel/tools/script/ubuntu2404-build-armbian-depends)
```

3. Chuyển đến thư mục gốc `~/amlogic-s9xxx-armbian`, sau đó chạy `sudo ./recompile -k 5.15.100` hoặc lệnh với tham số khác để biên dịch kernel. Tập lệnh tự tải và cài môi trường biên dịch cùng mã nguồn kernel, rồi hoàn tất cấu hình cần thiết. Các tệp kernel sau khi biên dịch được lưu trong thư mục `compile-kernel/output` của cây mã nguồn hoặc thư mục chỉ định bằng tùy chọn `-h`.

- ### Chạy trên hệ thống Armbian

Bạn có thể biên dịch kernel trực tiếp trên hệ thống [Armbian](https://github.com/ophub/amlogic-s9xxx-armbian/releases), hoặc chạy Armbian trong container [Docker](https://hub.docker.com/u/ophub) trên Ubuntu/Debian để biên dịch. Hướng dẫn tạo image Docker Armbian nằm trong tập lệnh build [armbian_docker](./tools/script/docker).

1. Cập nhật môi trường biên dịch cục bộ và các tệp cấu hình: `armbian-kernel -u`

2. Biên dịch kernel: chạy `armbian-kernel -k 5.15.100` hoặc lệnh với tham số khác. Tập lệnh tự tải và cài môi trường biên dịch cùng mã nguồn kernel, rồi hoàn tất cấu hình cần thiết. Các tệp kernel sau khi biên dịch được lưu trong thư mục `/opt/kernel/compile-kernel/output`.

- ### Tham khảo tham số biên dịch cục bộ

| Tham số | Ý nghĩa | Mô tả |
| --- | --- | --- |
| -r | Repository | Chỉ định kho mã nguồn kernel dùng để biên dịch. Có thể chọn kho mã nguồn kernel trên `github.com`, ví dụ `-r unifreq`. Định dạng tham số hỗ trợ kết hợp ba thành phần `owner/repo@branch`. Tên chủ sở hữu `owner` là bắt buộc; tên kho `/repo` và nhánh `@branch` là tùy chọn. Nếu chỉ chỉ định chủ sở hữu, tập lệnh tự tìm kho có tên `linux-5.x.y` trên nhánh `main` của chủ sở hữu đó. Nếu tên kho hoặc nhánh khác quy ước, hãy chỉ định kết hợp, ví dụ `owner@branch`, `owner/repo` hoặc `owner/repo@branch`. Mặc định: `unifreq` |
| -k | Kernel | Chỉ định phiên bản kernel, ví dụ `-k 5.15.100`. Phân tách nhiều phiên bản bằng `_`, ví dụ `-k 5.15.100_5.15.50`. Dùng `-k all` để biên dịch toàn bộ kernel mainline; hiện tương đương `-k 5.10.y_5.15.y_6.1.y_6.6.y_6.12.y_6.18.y`. Danh sách kernel được điều chỉnh linh hoạt theo trạng thái bảo trì của kho mã nguồn upstream [unifreq](https://github.com/unifreq). |
| -a | AutoKernel | Chọn có tự động dùng phiên bản mới nhất trong cùng nhánh kernel hay không. Khi đặt `true`, tập lệnh kiểm tra xem nhánh của phiên bản chỉ định bằng `-k` (ví dụ `5.15.100`) có phiên bản mới hơn không và tự chuyển sang bản mới nhất nếu có. Khi đặt `false`, biên dịch đúng phiên bản đã chỉ định. Mặc định: `true` |
| -m | MakePackage | Chỉ định danh sách gói để biên dịch kernel. Đặt `all` để tạo mọi tệp gồm `Image, modules, dtbs`; đặt `dtbs` để chỉ tạo 3 tệp DTB. Mặc định: `all` |
| -f | configFlavor | Chỉ định cấu hình `config-*` cần tải từ kho kernel [ophub/kernel](https://github.com/ophub/kernel/tree/main/kernel-config/release) về thư mục cục bộ [tools/config](tools/config). Nếu đã có tệp cấu hình khớp với phiên bản kernel và không đặt tham số này, việc tải xuống sẽ được bỏ qua. Các tùy chọn tương ứng với [tên thư mục](https://github.com/ophub/kernel/tree/main/kernel-config/release) trong kho, ví dụ `stable` / `rk3588` / `rk35xx`. Mặc định: `stable`. |
| -p | AutoPatch | Chọn có áp dụng bản vá kernel tùy chỉnh hay không. Khi đặt `true`, áp dụng các bản vá trong thư mục [tools/patch](tools/patch). Xem [cách thêm bản vá kernel](../documents/README.vi.md#91-cách-thêm-bản-vá-kernel-tùy-chỉnh). Mặc định: `false` |
| -n | CustomName | Đặt chữ ký tùy chỉnh nối vào phiên bản kernel. Ví dụ, đặt `-ophub` sẽ tạo kernel tên `5.15.100-ophub`. Không dùng dấu cách trong chữ ký. Mặc định: `-ophub` |
| -t | Toolchain | Chọn bộ công cụ biên dịch kernel. Các tùy chọn: `clang / gcc / gcc-<version>`. Mặc định: `gcc` |
| -z | CompressFormat | Chọn định dạng nén initrd trong kernel. Các tùy chọn: `xz / gzip / zstd / lzma`. Mặc định: `xz` |
| -s | SilentLog | Chọn bật chế độ im lặng để giảm lượng nhật ký trong quá trình biên dịch hay không. Các tùy chọn: `true / false`. Mặc định: `false` |
| -l | EnableLog | Chọn ghi quá trình biên dịch kernel vào tệp `/var/log/kernel_compile_*.log` hay không. Các tùy chọn: `true / false`. Mặc định: `false` |
| -c | CcacheClear | Chọn xóa bộ nhớ đệm ccache trước khi biên dịch hay không. Các tùy chọn: `true / false`. Mặc định: `false` |
| -d | DeleteSource | Chọn xóa mã nguồn kernel sau khi biên dịch hay không. Các tùy chọn: `true / false`. Mặc định: `false` |
| -h | DockerHostpath | Chỉ định đường dẫn mount trên máy chủ khi biên dịch kernel trong Docker. Mặc định: thư mục hiện tại. |
| -i | DockerImage | Chọn image container Docker dùng để biên dịch kernel. Mặc định: `ophub/armbian-resolute:arm64` |

- `sudo ./recompile`: Biên dịch kernel bằng cấu hình mặc định.
- `sudo ./recompile -k 5.15.100`: Dùng cấu hình mặc định và chỉ định phiên bản kernel cần biên dịch qua `-k`. Nối nhiều phiên bản bằng `_` để biên dịch đồng thời.
- `sudo ./recompile -k 5.15.100 -f stable`: Dùng cấu hình mặc định, chỉ định phiên bản kernel bằng `-k 5.15.100` và chọn tệp cấu hình trong thư mục `stable` của kho kernel bằng `-f stable`.
- `sudo ./recompile -k 5.15.100 -a true`: Dùng cấu hình mặc định và đặt tham số `-a` để chọn có tự động nâng cấp lên kernel mới nhất cùng nhánh trong khi biên dịch hay không.
- `sudo ./recompile -k 5.15.100 -n -ophub`: Dùng cấu hình mặc định và đặt chữ ký kernel tùy chỉnh bằng tham số `-n`.
- `sudo ./recompile -k 5.15.100 -m dtbs`: Dùng cấu hình mặc định và chỉ định chỉ tạo tệp dtbs bằng tham số `-m`.
- `sudo ./recompile -k 5.15.100_6.1.10 -a true -n -ophub`: Dùng cấu hình mặc định và thiết lập nhiều tham số.

💡 Lưu ý: Khuyến nghị dùng mã nguồn kernel từ các kho của `unifreq`, chẳng hạn [linux-6.1.y](https://github.com/unifreq/linux-6.1.y), [linux-5.15.y](https://github.com/unifreq/linux-5.15.y) và [linux-5.10.y](https://github.com/unifreq/linux-5.10.y), vì đã có trình điều khiển và bản vá cho các box được hỗ trợ. Cũng nên dùng mẫu cấu hình trong [ophub/kernel](https://github.com/ophub/kernel/tree/main/kernel-config/release), vốn đã được cấu hình trước cho các box này và có thể tùy chỉnh thêm khi cần.

## Biên dịch kernel bằng GitHub Actions

1. Trên trang [Actions](https://github.com/ophub/amlogic-s9xxx-armbian/actions), chọn **_`Compile the kernel`_** rồi nhấn **_`Run workflow`_** để bắt đầu biên dịch.

2. Tham khảo workflow mẫu [compile-kernel.yml](../.github/workflows/compile-kernel.yml). Cấu hình như sau:

```yaml
- name: Compile the kernel
  uses: ophub/amlogic-s9xxx-armbian@main
  with:
    build_target: kernel
    kernel_version: 6.12.y_6.18.y
    kernel_auto: true
    kernel_sign: -yourname
```

💡 Lưu ý: Nếu bạn `fork` kho lưu trữ và chỉnh sửa, khi sử dụng phải đổi `username` trong Actions thành tên kho của mình, ví dụ:

```yaml
uses: YOUR-REPO/amlogic-s9xxx-armbian@main
```

- ### Tham số đầu vào của GitHub Action

Các tham số này tương ứng với `lệnh biên dịch cục bộ`. Xem mô tả ở trên.

| Tham số | Giá trị mặc định | Mô tả |
| --- | --- | --- |
| build_target | kernel | Tham số cố định `kernel`, đặt mục tiêu biên dịch là kernel. |
| kernel_source | unifreq | Chỉ định kho mã nguồn kernel dùng để biên dịch. Mặc định: `unifreq`. Xem `-r`. |
| kernel_version | 6.12.y_6.18.y | Chỉ định phiên bản kernel, ví dụ `5.15.100`. Xem `-k`. |
| kernel_auto | true | Chọn tự động dùng phiên bản mới nhất trong cùng nhánh kernel hay không. Mặc định: `true`. Xem `-a`. |
| kernel_package | all | Chỉ định danh sách gói để biên dịch kernel. Mặc định: `all`. Xem `-m`. |
| kernel_sign | -ophub | Đặt chữ ký kernel tùy chỉnh. Mặc định: `-ophub`. Xem `-n`. |
| kernel_toolchain | gcc | Chọn bộ công cụ biên dịch kernel. Mặc định: `gcc`. Xem `-t`. |
| config_flavor | stable | Chỉ định cấu hình `config-*` cần tải từ kho kernel [ophub/kernel](https://github.com/ophub/kernel/tree/main/kernel-config/release) về thư mục cục bộ [tools/config](tools/config). Nếu đã có tệp cấu hình khớp phiên bản kernel và tham số này không được đặt, sẽ bỏ qua tải xuống. Các tùy chọn tương ứng với [tên thư mục](https://github.com/ophub/kernel/tree/main/kernel-config/release) trong kho, ví dụ `stable` / `rk3588` / `rk35xx`. Mặc định: `stable`. Nếu đồng thời đặt `kernel_config`, cấu hình chỉ định bởi `config_flavor` được ưu tiên. Hai tham số này loại trừ lẫn nhau: chọn một để dùng cấu hình kernel từ [ophub/kernel](https://github.com/ophub/kernel/tree/main/kernel-config/release), hoặc tham số còn lại để dùng tệp trong kho của bạn. Xem `-f`. |
| kernel_config | false | Theo mặc định, dùng mẫu cấu hình trong thư mục [tools/config](tools/config). Có thể chỉ định thư mục trong kho của bạn chứa các tệp cấu hình kernel, ví dụ `kernel/config_path`. Tên tệp cấu hình trong thư mục phải theo quy ước dựa trên phiên bản chính của kernel, ví dụ `config-5.10`, `config-5.15`, v.v. |
| kernel_patch | false | Chỉ định thư mục trong kho của bạn chứa các bản vá kernel tùy chỉnh. Nếu được đặt, các tệp bản vá sẽ tự động được tải từ thư mục đó trước khi biên dịch. Nếu không, bước này được bỏ qua. |
| auto_patch | false | Chọn có áp dụng bản vá kernel tùy chỉnh hay không. Mặc định: `false`. Xem `-p`. |
| compress_format | xz | Chọn định dạng nén initrd trong kernel. Mặc định: `xz`. Xem `-z`. |
| silent_log | false | Chọn bật chế độ im lặng để giảm nhật ký biên dịch hay không. Mặc định: `false`. Xem `-s`. |
| enable_log | false | Chọn ghi quá trình biên dịch kernel vào `/var/log/kernel_compile_*.log` hay không. Mặc định: `false`. Xem `-l`. |
| ccache_clear | false | Chọn xóa bộ nhớ đệm ccache trước khi biên dịch hay không. Mặc định: `false`. Xem `-c`. |
| delete_source | false | Chọn xóa mã nguồn kernel sau khi biên dịch hay không. Mặc định: `false`. Xem `-d`. |
| docker_hostpath | . | Đặt đường dẫn mount trên máy chủ khi biên dịch kernel trong Docker. Mặc định là thư mục làm việc hiện tại. Xem `-h`. |
| docker_image | ophub/armbian-resolute:arm64 | Chọn image container Docker dùng để biên dịch kernel. Xem `-i`. |

- ### Biến đầu ra của GitHub Action

Để tải lên `Releases`, cần cấp quyền `Workflow read/write permissions` cho kho lưu trữ. Xem [hướng dẫn sử dụng](../documents/README.vi.md#2-thiết-lập-biến-bí-mật-github_token).

| Tham số | Giá trị mặc định | Mô tả |
| --- | --- | --- |
| ${{ env.PACKAGED_OUTPUTTAGS }} | 6.12.y_6.18.y | Tên kernel đã biên dịch. |
| ${{ env.PACKAGED_OUTPUTPATH }} | compile-kernel/output | Đường dẫn thư mục lưu các tệp kernel đã biên dịch. |
| ${{ env.PACKAGED_OUTPUTDATE }} | 04.13.1058 | Ngày biên dịch (tháng.ngày.giờphút). |
| ${{ env.PACKAGED_STATUS }} | success | Trạng thái biên dịch: success / failure. |

## Hướng dẫn sử dụng kernel

Kernel đã biên dịch hỗ trợ cả hệ thống `Armbian` và `OpenWrt`. Các ví dụ dưới đây dùng các dự án của ophub.

### Sử dụng trên Armbian

Các phần dưới đây mô tả cách tích hợp kernel khi biên dịch firmware Armbian và cách cài vào hệ thống hiện có.

- #### Biên dịch firmware Armbian cùng kernel

Có thể biên dịch firmware Armbian cục bộ hoặc trực tuyến bằng GitHub Actions. Xem [Đóng gói cục bộ](../README.md#local-packaging) để biên dịch cục bộ, hoặc [Dùng GitHub Actions để biên dịch](../README.md#use-github-actions-for-compilation) để biên dịch trực tuyến.

- #### Cài kernel vào hệ thống Armbian hiện có

Dùng lệnh `armbian-update` để cài kernel đã biên dịch vào hệ thống Armbian hiện có. Xem hướng dẫn chi tiết tại [Cập nhật kernel Armbian](../README.md#update-armbian-kernel).

- #### Biên dịch module trình điều khiển tùy chỉnh

Một số trình điều khiển chưa có trong kernel Linux mainline. Bạn có thể biên dịch module trình điều khiển tùy chỉnh khi cần. Xem hướng dẫn tại [Biên dịch module trình điều khiển](../documents/README.vi.md#93-cách-tùy-chỉnh-biên-dịch-module-trình-điều-khiển).

### Sử dụng trên OpenWrt

Các phần dưới đây mô tả cách tích hợp kernel khi biên dịch firmware OpenWrt và cách cài vào hệ thống hiện có.

- #### Biên dịch firmware OpenWrt cùng kernel

Có thể biên dịch firmware OpenWrt cục bộ hoặc trực tuyến bằng GitHub Actions. Xem [Đóng gói cục bộ](https://github.com/ophub/amlogic-s9xxx-openwrt/blob/main/README.md#local-packaging) để biên dịch cục bộ, hoặc [Dùng GitHub Actions để biên dịch](https://github.com/ophub/amlogic-s9xxx-openwrt/blob/main/README.md#use-github-actions-for-compilation) để biên dịch trực tuyến.

- #### Cài kernel vào hệ thống OpenWrt hiện có

Dùng plugin [luci-app-amlogic](https://github.com/ophub/luci-app-amlogic) để cài kernel đã biên dịch vào hệ thống OpenWrt hiện có. Xem hướng dẫn chi tiết tại [Cập nhật hệ thống hoặc kernel OpenWrt](https://github.com/ophub/amlogic-s9xxx-openwrt/blob/main/README.md#update-openwrt-system-or-kernel).

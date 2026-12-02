# Tài liệu tham khảo về tệp biên dịch

[English Instructions](README.md) | [中文说明](README.cn.md) | [日本語説明](README.ja.md) | [Tiếng Việt](README.vi.md)

Các tệp cần thiết để biên dịch hệ thống Armbian được sắp xếp trong các thư mục tương ứng.

## armbian-files

Thư mục này chứa toàn bộ tệp được sử dụng trong quá trình biên dịch Armbian. Thư mục con `common-files` lưu các tệp dùng chung, không phụ thuộc nền tảng; `platform-files` lưu tệp riêng cho từng nền tảng; còn `different-files` lưu cấu hình riêng cho từng thiết bị. Xem thêm mục `12.15` trong [tài liệu](../documents/README.vi.md#1215-cách-thêm-thiết-bị-được-hỗ-trợ).

Các tệp firmware cần thiết được tự động tải từ kho [ophub/firmware](https://github.com/ophub/firmware) vào thư mục `common-files/usr/lib/firmware`.

## kernel

Tạo thư mục riêng theo phiên bản trong thư mục `kernel`, ví dụ `stable/5.10.125`. Nếu dùng nhiều kernel, hãy tạo thư mục riêng cho từng phiên bản và đặt các tệp kernel tương ứng vào đó. Có thể tải tệp kernel từ kho [kernel](https://github.com/ophub/kernel) hoặc [tự biên dịch](../compile-kernel). Nếu không có sẵn tệp kernel cục bộ, tập lệnh biên dịch sẽ tự động tải chúng từ kho kernel.

## u-boot

Các tệp bộ nạp khởi động hệ thống. Tùy theo phiên bản kernel, các tập lệnh cài đặt và cập nhật sẽ tự quản lý những tệp u-boot phù hợp khi cần. Tệp u-boot cần thiết được tự động tải từ kho [ophub/u-boot](https://github.com/ophub/u-boot) vào thư mục `u-boot`.
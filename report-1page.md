# FIT4012 Lab 7 - Báo cáo 1 trang: SHA-256

## 1. Mục tiêu / Objective

- Tìm hiểu nguyên lý hoạt động của SHA-256.
- Thực hành băm chuỗi và file.
- Kiểm tra tính toàn vẹn dữ liệu.
- Mô phỏng lưu mật khẩu bằng hash và salt.

## 2. Cách làm / Approach

- Biên dịch chương trình bằng make.
- Chạy self-test SHA-256.
- Băm chuỗi và file bằng sha256.
- Kiểm tra file bằng file_integrity.
- Băm mật khẩu bằng password_hash.
- Băm mật khẩu có salt bằng salted_password_hash.

## 3. Kết quả / Result

- SHA-256 của "abc":
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad

- File sample.txt sau khi bị sửa đã bị phát hiện thay đổi.

- Password đúng đăng nhập thành công.

- Password sai đăng nhập thất bại.

- Hai salted hash khác nhau dù cùng mật khẩu.

## 4. Kết luận / Conclusion

SHA-256 giúp kiểm tra tính toàn vẹn dữ liệu hiệu quả. Chỉ cần thay đổi nhỏ trong dữ liệu thì hash sẽ thay đổi hoàn toàn. Salt giúp tăng độ an toàn khi lưu mật khẩu và giảm nguy cơ bị tấn công bằng rainbow table.

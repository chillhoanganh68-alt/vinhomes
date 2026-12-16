# Tòa S1.01 – mô hình 3D tương tác

Mô phỏng 3D tòa S1.01 (Vinhomes Smart City) chạy trực tiếp trên trình duyệt, dựng từ mặt bằng tầng điển hình. Xoay quanh tòa nhà, bấm vào từng căn để xem diện tích, cắt tầng để xem mặt bằng.

## Cách xem

- Mở `index.html` bằng trình duyệt (cần có mạng để tải thư viện three.js).
- Hoặc bật GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**, trang sẽ có ở `https://<tên-tài-khoản>.github.io/vinhomes/`.

Mở thẳng một chế độ bằng cách thêm vào cuối đường dẫn: `#hoang-hon`, `#dem`, `#mat-bang`.

## Tính năng

- 34 tầng, 19 căn mỗi tầng điển hình, 608 căn theo bản vẽ; mặt dựng có cửa kính, ban công, lam điều hòa.
- Ba thời điểm: ngày, hoàng hôn, đêm (đèn trong căn, đèn đường, xe chạy).
- Bấm vào căn: loại căn, diện tích tim tường / thông thủy, hướng ban công, mặt bằng căn cắt từ bản vẽ.
- Cắt tầng 2–34: phần trên được cắt đi, bản vẽ mặt bằng hiện đúng vị trí.
- Tô màu theo loại căn: Studio, 1PN+1, 2PN, 2PN+1, 3PN.
- Giao diện điện thoại: 3D toàn màn hình, ngăn kéo vuốt lên, thẻ căn trượt từ đáy.

## Dữ liệu và giả định

- Loại căn và diện tích lấy từ mặt bằng tầng điển hình (nhóm A: tầng 2, B: tầng 3–10, C: tầng 11–19 và 21–34, D: tầng 20).
- Tầng 2: bản vẽ chỉ ghi diện tích CH03, CH10, CH11, CH19. Tầng 20: không có CH08A, CH08, CH09, CH10.
- Tỷ lệ bản vẽ suy ra từ diện tích các căn (khoảng 25,5 px/m). Chiều cao tầng 3,15 m, tầng 1 cao 4,8 m là ước lượng.
- Hướng ban công ước tính theo la bàn trên bản vẽ.
- Các tòa lân cận, đại lộ, ga đường sắt, hồ bơi, sân thể thao chỉ là bố cục minh họa.

## Lưu ý

Đây là mô phỏng tham khảo, không phải tài liệu chính thức của chủ đầu tư. Bản vẽ mặt bằng và ảnh nội thất mẫu thuộc quyền của chủ sở hữu.

## Cấu trúc

- `index.html` – mô hình 3D và giao diện (three.js r128).
- `plan-data.js` – bản vẽ mặt bằng tầng điển hình, nhúng dạng base64.
- `img/` – ảnh nội thất mẫu.

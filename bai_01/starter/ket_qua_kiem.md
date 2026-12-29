# Phiếu kết quả đo trang cũ

Họ tên: Nguyễn Đức Tài
Lớp: Công nghệ thông tin 2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chromium bản 157 (chế độ thiết bị, 390 px)

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | `innerWidth` = 980, `scrollWidth` = 980 px; trang dựng ở 980 px rồi thu nhỏ còn 0,4 lần (chữ 14 px của menu hiện còn khoảng 5,6 px, không thấy cuộn ngang nhưng khó đọc) |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | `innerWidth` = 512, `scrollWidth` = 512 px; khung lọc 240 px và thẻ `.product-card` 200 px không co làm nhiều khối vượt mép phải 390 px |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Nút "Thêm vào giỏ" cao 25 px; liên kết menu là chữ 14 px nội tuyến bị bẻ hai dòng |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | `innerWidth` = 390, `scrollWidth` = 390 px; các khối xếp dọc một cột, không phần tử nào vượt mép phải |

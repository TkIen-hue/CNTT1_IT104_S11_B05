# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | tất cả |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | lỗi không vào được |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | lỗi không vào được |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | số thẻ: 1; số cột chân trang: 2; không cần cuộn |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 183.2px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Trắng. `.footer-col h2` có độ ưu tiên 0-1-1 (1 lớp, 1 thẻ), cao hơn `h1, h2, h3` có độ ưu tiên 0-0-1, nên vẫn thắng dù đứng trước |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Xanh mưa. Cả `h2` ở đầu tệp và `h1, h2, h3` phía sau đều có độ ưu tiên 0-0-1, nên quy tắc viết sau thắng |

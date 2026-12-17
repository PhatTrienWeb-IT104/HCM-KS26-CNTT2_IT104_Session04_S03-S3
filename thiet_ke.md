# Kế hoạch trang (điền trước khi viết mã)

## 1. Sơ đồ vùng

```text
+-----------------------------------------------------------------------+
| <header>                                                              |
|   <h1> Hướng dẫn phân loại rác tại Khu trọ Dốc Mây                    |
|   <p> Bảng hướng dẫn điện tử thay thế tờ giấy dán cầu thang           |
|   <nav>                                                               |
|     <ul>                                                              |
|       <li> <a href="#hai-loai-thung">Hai loại thùng rác</a> </li>     |
|       <li> <a href="#cach-xu-ly">Ba bước xử lý</a> </li>              |
|       <li> <a href="#lich-thu-gom">Lịch thu gom</a> </li>             |
|       <li> <a href="#luu-y-khu-tro">Lưu ý khu trọ</a> </li>           |
|     </ul>                                                             |
|   </nav>                                                              |
+-----------------------------------------------------------------------+
| <main>                                                                |
|   <article>                                                           |
|     <h2> Quy định phân loại rác sinh hoạt hằng ngày                   |
|     <p> Giới thiệu 2 loại thùng rác đặt tại góc sân cổng chính        |
|     <section id="hai-loai-thung">                                     |
|       <h3> 1. Phân biệt hai loại thùng rác tại khu trọ                |
|       <ul> Mô tả thùng xanh lá và thùng xám                           |
|     </section>                                                        |
|     <section id="cach-xu-ly">                                         |
|       <h3> 2. Ba bước xử lý rác trước khi bỏ thùng                    |
|       <ol> 3 bước thực hiện ngang hàng                                |
|     </section>                                                        |
|     <section id="lich-thu-gom">                                       |
|       <h3> 3. Lịch xe thu gom rác hằng tuần                           |
|       <table> Bảng lịch thu gom có hàng tên cột (<thead>)             |
|     </section>                                                        |
|   </article>                                                          |
+-----------------------------------------------------------------------+
| <aside id="luu-y-khu-tro"> (Đặt ngoài <article>, <section>, <main>)   |
|   <h2> Lưu ý điểm tập kết và hỗ trợ                                   |
|   <p> Nhắc nhở sự cố tuần đầu xe thu gom trả lại ba thùng vì bỏ lẫn   |
|   <ul> Danh sách 4 lưu ý bổ sung và số điện thoại quản lý phòng 101   |
+-----------------------------------------------------------------------+
| <footer>                                                              |
|   <p> Khu trọ Dốc Mây — Ngõ 18, đường Suối Bạc, phường Đồi Thông.     |
|   <p> Cập nhật năm 2026.                                              |
+-----------------------------------------------------------------------+
```


## 2. Vùng dự kiến – vai trò đo được ở ngăn Accessibility

| Vùng dự kiến | Thẻ HTML sử dụng | Vai trò đo được ở ngăn Accessibility |
|---|---|---|
| Đầu trang chứa tiêu đề chính và thanh điều hướng | `<header>` (con trực tiếp của `<body>`) | `banner` |
| Thanh điều hướng gồm 4 liên kết nhảy nội trang | `<nav>` (nằm trong `<header>`) | `navigation` |
| Vùng nội dung chính duy nhất của trang | `<main>` (con trực tiếp của `<body>`) | `main` |
| Bài hướng dẫn phân loại rác trọn ý | `<article>` (nằm trong `<main>`) | `article` |
| 3 mục nội dung độc lập có tiêu đề `<h3>` | `<section>` (nằm trong `<article>`) | `Section` (khối phân mục bên trong `article`) |
| Khung nội dung phụ đặt ngoài bài hướng dẫn | `<aside>` (con trực tiếp của `<body>`) | `complementary` |
| Chân trang chứa địa chỉ khu trọ và năm cập nhật | `<footer>` (con trực tiếp của `<body>`) | `contentinfo` |

## 3. Bảng tự kiểm (ít nhất 4 dòng)

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Khung nội dung phụ (đặt ngoài bài hướng dẫn) là vùng | Ngăn Accessibility của DevTools | Vai trò `complementary` |
| Các vùng chính (`<header>`, `<nav>`, `<main>`, `<article>`, `<footer>`) nhận diện đúng trong cây trợ năng | Ngăn Accessibility của DevTools | Lần lượt hiển thị `banner`, `navigation`, `main`, `article`, `contentinfo` |
| Mọi hàng trong bảng lịch thu gom chiếm đúng 3 cột | Thẻ Elements, trình kiểm W3C | Cả 4 hàng (1 hàng `<thead>` và 3 hàng `<tbody>`) đều chiếm 3 cột; W3C không báo cảnh báo về số cột |
| Mã HTML hợp lệ, không dùng CSS, JS, ARIA hay thẻ ngoài phạm vi | Trình kiểm W3C (`https://validator.w3.org/nu/`) | Không lỗi (0 errors) và không cảnh báo (0 warnings) |
| Hiển thị trên điện thoại ở 390 px và bấm thử các liên kết điều hướng | Chế độ thiết bị của F12 (390 px) | Không có thanh cuộn ngang, chữ tự xuống dòng vừa khít bề rộng; 4 liên kết trong `<nav>` nhảy tới đúng từng mục trong trang |
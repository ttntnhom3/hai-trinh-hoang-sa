# AGENTS.md: quy tắc làm việc trong kho này

## Dự án là gì
Web game học tập tĩnh (HTML, CSS, JavaScript thuần, không build step) chạy trên GitHub Pages: "Hải trình và tư liệu lịch sử Hoàng Sa, Trường Sa" cho học sinh lớp 8, môn Lịch sử và Địa lí (SGK Kết nối tri thức). Dùng Firebase Realtime Database (SDK compat 10.12.2 qua CDN) cho chức năng lớp học: giáo viên theo dõi và điều khiển. Giao diện tiếng Việt.

## Các tệp
- `index.html`: trang học sinh (game). `gv.html`: trang giáo viên.
- `noi-dung.json`: TOÀN BỘ nội dung giáo dục (câu hỏi, thẻ sự kiện, tư liệu, mục tiêu, cốt truyện, hướng dẫn giáo viên).
- `firebase-config.js`: cấu hình Firebase thật của nhóm.
- `assets/`: ảnh cắt từ sách giáo khoa.

## Quy tắc BẮT BUỘC
1. **Nội dung giáo dục chỉ lấy từ `noi-dung.json`.** Tuyệt đối không tự bịa hay thêm sự kiện, năm, địa danh, số liệu, tư liệu, tên nhân vật lịch sử. Nếu thiếu dữ liệu, bỏ qua và ghi chú trong phần mô tả thay đổi, không tự điền.
2. **Không tự vẽ, sửa, cắt, ghép hay tạo bản đồ Việt Nam, Biển Đông, Hoàng Sa, Trường Sa.** Chỉ dùng ảnh trong `assets/` kèm chú thích nguồn. Sơ đồ mặt cắt các vùng biển và đường hải trình trừu tượng được vẽ bằng SVG, không phải bản đồ lãnh thổ.
3. **KHÔNG sửa** `firebase-config.js` (kể cả khi thấy có vẻ chưa đúng) và không đụng vào các tệp trong `assets/`. Không sửa `database.rules.json` nếu có.
4. Không thêm thư viện hay dịch vụ ngoài (ngoài Firebase CDN đã có). Không thêm khoá bí mật vào mã.
5. Mọi chuỗi lấy từ `noi-dung.json` hoặc từ Firebase phải được escape trước khi đưa vào HTML (tránh chèn HTML).
6. Giữ tương thích dữ liệu Firebase đang dùng: nút `rooms/{code}/students/{uid}` với các trường `uid, n, m, q, nq, sc, r, er, t`; nút `rooms/{code}/ctl`. Chỉ được THÊM trường mới, không đổi hay xoá trường cũ. Khoá trong Firebase không được chứa `. / $ # [ ]`.
7. Giữ nguyên tính năng đang chạy: chơi tự do khi không có mã lớp, tạo lớp, master control, màn kết thúc, khoá điều hướng đến khi hoàn thành.
8. Chữ hiển thị cho học sinh dùng "Địa lí" (không viết "Địa lý").
9. Giao diện ưu tiên điện thoại, có chế độ sáng và tối, tương phản đủ đọc, tôn trọng `prefers-reduced-motion`.

## Cách kiểm tra
Chạy máy chủ tĩnh `python3 -m http.server 8000` rồi mở `http://localhost:8000/`. Có thể dùng Playwright nếu có. Với Firebase có thể dùng bản giả (mock) khi kiểm tra cục bộ, không ghi dữ liệu lên Firebase thật.

## Khi hoàn thành
Nêu rõ: các tệp đã sửa, thay đổi theo từng tệp, những gì đã tự kiểm tra, những gì CHƯA kiểm tra được. Không sửa ngoài phạm vi yêu cầu.

# K-Study — Website ôn thi tiếng Hàn

Website tĩnh HTML/CSS/JavaScript, không cần backend, npm hay API. Giao diện tiếng Việt, câu hỏi tiếng Hàn.

## Chạy trên máy
Giải nén ZIP, mở `index.html` bằng trình duyệt. Có thể dùng VS Code Live Server hoặc chạy `python -m http.server 8000` tại thư mục dự án rồi mở `http://localhost:8000`. Dữ liệu JS được nhúng từ tệp riêng để hỗ trợ mở trực tiếp mà không cần fetch.

## Deploy GitHub Pages
1. Tạo repository GitHub (ví dụ `korean-exam`).
2. Upload toàn bộ **nội dung bên trong thư mục korean-exam** vào repository, sao cho index.html nằm ngay thư mục gốc. Giữ `.nojekyll`.
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → main → / (root) → Save.
4. Mở URL GitHub Pages do GitHub hiển thị, thường là `https://USERNAME.github.io/korean-exam/`.

Có thể dùng Git (PowerShell):
```powershell
cd path\to\korean-exam
git init
git add .
git commit -m "Initial K-Study website"
git branch -M main
git remote add origin https://github.com/USERNAME/korean-exam.git
git push -u origin main
```

## Tính năng
- Lọc môn, bộ đề; số câu tùy chọn; xáo câu và từ gợi ý độc lập.
- Nhập từ tiếng Hàn, kéo thả trên desktop hoặc chạm từ rồi chạm ô trên thiết bị cảm ứng.
- Luyện tập: kiểm tra từng câu; thi thử: chấm khi nộp hoặc hết giờ (thời hạn được lưu, khi mở lại sẽ xử lý nếu hết giờ).
- Ôn câu sai theo kết quả lần chấm gần nhất; flashcard Hàn–Việt, đánh dấu đã nhớ.
- Thống kê số câu đã làm, tỷ lệ đúng từng ô qua mọi lượt, lịch sử phiên, tiến độ theo đề.
- LocalStorage lưu phiên, đáp án, kết quả và từ đã nhớ trên trình duyệt; không đồng bộ giữa thiết bị. Chỉ lưu một phiên đang học; tạo phiên mới sẽ thay phiên cũ sau xác nhận.

## Dữ liệu
`data/question-bank.txt`: bản gốc; `data/questions.json`: dữ liệu có cấu trúc; `data/questions.js`: bản JS được website sử dụng. Mỗi mục có id, subject, set, number, text, answers và vi. Khi chỉnh JSON, cập nhật JS tương ứng bằng lệnh Python tại thư mục dự án:
```python
from pathlib import Path
p = Path('data/questions.json')
Path('data/questions.js').write_text('window.QUESTIONS = ' + p.read_text(encoding='utf-8') + ';\n', encoding='utf-8')
```
84 câu đầy đủ: DIST-A 29, DIST-B 30, PROD-A 25. Thiếu DIST-A-030 và PROD-A-015–019; không đưa vào chấm điểm. Đáp án dựa trên thứ tự từ gợi ý của tài liệu (tham khảo, chưa xác nhận độc lập); nghĩa tiếng Việt do trợ lý dịch. Chấp nhận khác biệt khoảng trắng, dấu chấm, gạch nối, chữ hoa/thường. Nội dung đề gốc không được kiểm chứng về lịch sử/pháp luật.

Không dùng website để tổ chức thi có bảo mật: đáp án có sẵn trong mã nguồn phía trình duyệt. Không thu thập dữ liệu cá nhân.

# Quiz Ôn Tập Sinh Học 12

Ứng dụng web tĩnh (single-file) ôn tập môn Sinh học 12 tổng hợp từ **TÀI LIỆU ÔN TẬP-GV.pdf**, gồm đầy đủ 15 bài học:
- Bài 1: DNA và cơ chế tái bản DNA
- Bài 2: Gene, hệ gene và quá trình truyền đạt thông tin di truyền
- Bài 3: Điều hòa biểu hiện gene
- Bài 4: Đột biến gene
- Bài 5: Công nghệ gene
- Bài 7: Cấu trúc và chức năng của NST
- Bài 8: Học thuyết di truyền Mendel
- Bài 9: Mở rộng học thuyết Mendel
- Bài 10: Di truyền giới tính và di truyền liên kết với giới tính
- Bài 11: Liên kết gene và hoán vị gene
- Bài 12: Đột biến NST
- Bài 13: Di truyền học người và di truyền y học
- Bài 15: Di truyền ngoài nhân
- Bài 16: Tương tác giữa kiểu gene với môi trường và thành tựu của chọn giống
- Bài 18: Di truyền quần thể

## Tính năng
- Đầy đủ 3 dạng câu hỏi: Trắc nghiệm nhiều lựa chọn, Đúng/Sai từng ý (a, b, c, d), Trả lời ngắn.
- Bấm vào câu hỏi/lựa chọn hoặc nút **Xem đáp án & giải thích** để xem đáp án bám theo tài liệu và giải thích.
- Lọc theo bài học, dạng câu hỏi, tìm kiếm từ khóa, tính điểm trực tiếp và chế độ Sáng/Tối.

## Cách đưa lên GitHub Pages
1. Giải nén file ZIP và đẩy `index.html`, `README.md`, `.gitignore` lên repository GitHub.
2. Vào **Settings → Pages**, chọn nhánh `main` và thư mục `/ (root)`, sau đó lưu để mở trực tiếp trên trình duyệt.

- Đã nhúng đầy đủ hình minh họa (base64) cho 25 câu hỏi có hình trích xuất từ `TÀI LIỆU ÔN TẬP-GV.pdf`.

## Cách thêm ảnh cho câu hỏi
Mỗi câu hỏi có thể có thêm dòng `imgs: [...]` (đặt ngay sau dòng `q:`). Ảnh được hiển thị ngay dưới đề bài:
```js
{ id: "b1-mcq-1", ..., q: "Nội dung câu hỏi",
  imgs: ["assets/images/ten-anh.png"],   // có thể thêm nhiều ảnh, cách nhau bằng dấu phẩy
  options: [...], answer: 0, explain: "..." }
```
- Ảnh đường dẫn (`assets/images/...`): nhớ đẩy cả thư mục `assets/` lên GitHub cùng `index.html`.
- Hoặc dùng ảnh nhúng base64 (`data:image/png;base64,...`) để chỉ cần một file `index.html`.

## Ghi chú về đáp án
- Đáp án trắc nghiệm / đúng-sai được đối chiếu tự động với các chỗ gạch chân trong file PDF gốc (148/150 câu khớp 100%).
- Hai câu không có gạch chân trong file (Bài 5 Câu 3, Bài 7 Câu 6) được ghi chú rõ trong phần giải thích.
- Các câu trả lời ngắn chưa có đáp án trong file (Bài 1 Câu 1, Bài 2 Câu 3) đã được bổ sung kèm cách làm.

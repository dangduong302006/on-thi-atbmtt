# Ôn thi An toàn và bảo mật thông tin

**Mở trang web: https://dangduong302006.github.io/on-thi-atbmtt/**

Trang ôn thi một file (`index.html`, không cần build):

- Lý thuyết 13 phần theo 4 chương: tổng quan, mã hóa khóa bí mật, mã hóa khóa công khai, hàm băm và chữ ký điện tử. Mỗi mục có phần "Hiểu nhanh", ví dụ giải từng bước, bảng so sánh, "Tóm tắt để nhớ" và "Hay nhầm". Nội dung ngoài slide (NIST, RFC, giáo trình) nằm riêng trong khung "Mở rộng".
- Hơn 900 câu trắc nghiệm luyện theo từng phần, có giải thích vì sao đúng và vì sao các phương án nhiễu sai.
- 12 đề thi thử theo cấu trúc đề cuối kỳ và 1 đề thi thử ngẫu nhiên. Phần I có 40 câu trắc nghiệm, ưu tiên các chủ đề đề thật đã hỏi. Phần II có 3 câu tự luận TinyDES, DSS, TinyRC4: nhập kết quả vào ô, nộp bài xong xem đáp án và lời giải. Đề thi thử 01 dùng đúng số của đề thật.
- 20 đề cố định khoảng 46 câu (phủ hết kho câu), 4 đề theo chương, đề ngẫu nhiên và đề nhanh, chấm điểm theo từng phần.
- 41 dạng bài tập tính (Caesar, Vigenère, Playfair, A5/1, RC4, mã hóa và giải mã TinyDES, RSA và giải mã bằng định lý Trung Hoa, MHK, Diffie–Hellman, DSS, chữ ký kép SET, Radix-64, đệm MD5/SHA, ...), có ví dụ mẫu từ slide và lời giải từng bước.
- Máy tính modulo (lũy thừa, nghịch đảo, gcd, φ).

Tiến độ được lưu trong `localStorage` của trình duyệt.

Chạy thử trên máy: `python -m http.server 8765`, rồi mở http://127.0.0.1:8765/

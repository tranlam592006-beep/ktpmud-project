# KHAI BÁO SỬ DỤNG AI

- Dự án: Component Lab.
- Mã nhóm: 173820_n31.
- Công cụ AI sử dụng: ChatGPT (OpenAI).

## 1. Phạm vi sử dụng AI

| Giai đoạn | Nội dung AI hỗ trợ |
|---|---|
| Phân tích | Phân tích bài toán và chuẩn hóa yêu cầu |
| Thiết kế | Gợi ý kiến trúc, cơ sở dữ liệu và API |
| Lập trình | Hỗ trợ viết mã nguồn, sửa lỗi và cải thiện chức năng |
| Kiểm thử | Đề xuất kịch bản và phân tích kết quả kiểm thử |
| Tài liệu | Hỗ trợ soạn thảo báo cáo, slide, README và hướng dẫn sử dụng |
| Review chéo | Hỗ trợ rà soát mã nguồn, tài liệu và tổng hợp nhận xét |

## 2. Trách nhiệm của nhóm

- Kiểm tra và lựa chọn các nội dung do AI đề xuất.
- Chỉnh sửa mã nguồn phù hợp với yêu cầu thực tế.
- Trực tiếp chạy thử, kiểm thử và triển khai sản phẩm.
- Xác minh thông tin trước khi đưa vào tài liệu.
- Chịu trách nhiệm về toàn bộ sản phẩm cuối cùng.

## 3. Hạn chế và bảo mật

- Không sử dụng AI để tạo kết quả kiểm thử giả.
- Không cung cấp dữ liệu cá nhân, mật khẩu hoặc khóa bí mật cho AI.
- Không mặc nhiên xem nội dung do AI tạo ra là chính xác.
- Các chức năng nghiệp vụ của Component Lab không tích hợp AI.

## 4. Cam kết

Nhóm công khai việc sử dụng AI trong quá trình thực hiện
đồ án và chịu trách nhiệm về tính chính xác, chất lượng,
bảo mật của sản phẩm nộp.


## Cập nhật khai báo sử dụng AI (30/12/2026)

**Công cụ:** ChatGPT. Nhóm sử dụng AI để hỗ trợ phân tích yêu cầu, viết và chỉnh sửa mã nguồn, soạn báo cáo, slide, sơ đồ, README và tổng hợp kết quả kiểm thử. AI không phải là chức năng tích hợp trong sản phẩm Component Lab.

Nội dung do AI đề xuất chỉ được coi là tài liệu/mã nguồn tham khảo. Nhóm chịu trách nhiệm đối chiếu với yêu cầu, mã nguồn, giao diện và kết quả chạy thực tế trước khi sử dụng. Nhóm phải loại bỏ mật khẩu thật, API key, token, MSSV và dữ liệu cá nhân thật trước khi chia sẻ nội dung với AI hoặc công khai hồ sơ.

### Các giới hạn của AI đã được phát hiện và xử lý

| STT | Giới hạn/lỗi phát hiện | Cách kiểm chứng và xử lý | Minh chứng |
| --- | --- | --- | --- |
| 1 | AI có thể tạo liên kết tài liệu không phù hợp với quyền truy cập của người xem hoặc tổng hợp sơ đồ chưa đầy đủ. Bản sơ đồ ban đầu còn thiếu ERD, DFD hai mức chưa tách tab riêng. | Đối chiếu với yêu cầu của giảng viên và schema SQL tại commit f57fc90; bổ sung ERD gồm 14 bảng, tách DFD mức 0 và 1, đánh số 16 tab. Chuyển sang link viewer dùng tệp Drive có quyền xem công khai, mở thử sơ đồ. | [Schema SQL](src/server/schema.sql), [bộ sơ đồ draw.io](https://viewer.diagrams.net/#Uhttps://drive.google.com/uc?id=1vZxFf6JisVL0dv22taJWzIczLFangUuF&export=download). |
| 2 | AI có thể đề xuất sai đường dẫn hoặc đuôi tệp khi viết Markdown. Hai ảnh minh chứng kiểm thử từng không hiển thị trong README. | Đối chiếu tên và vị trí tệp trong thư mục report; sử dụng đúng tên `Test_Result_01.png.webp` và `Test_Result_02.png.webp` trong liên kết tương đối. Cần kiểm tra hiển thị lại trên GitHub sau khi push README cập nhật. | [Ảnh log chi tiết](report/Test_Result_01.png.webp), [ảnh tổng hợp](report/Test_Result_02.png.webp), [README](README.md). |
| 3 | AI không thay thế việc chạy kiểm thử và có thể diễn giải quá mức tỷ lệ 100% PASS thành hệ thống không có lỗi hoặc độ bao phủ 100%. | Đối chiếu tên test, assertion và ảnh log từ lần nhóm chạy `npm test` ngày 20/12/2026: 31 ca, 31 PASS, 0 FAIL, 0 SKIP, 19,07 giây. Chỉ kết luận 100% trên số ca đã chạy; nêu rõ giới hạn môi trường PGlite của TC20, chưa có kiểm thử tải lớn hoặc kiểm thử riêng PostgreSQL nhiều kết nối. | [Mã kiểm thử](src/tests/business.test.js), [Test Report](report/TEST_REPORT.md), [PHAN_BIEN – Câu 3](PHAN_BIEN.md). |

### Kiểm chứng trước khi nộp

- Đối với mã nguồn: xem lại thay đổi, đối chiếu đặc tả và luồng nghiệp vụ; sử dụng kết quả kiểm thử thực tế, không coi mã do AI gợi ý là bằng chứng đã chạy thành công.
- Đối với báo cáo, slide và sơ đồ: đối chiếu với chức năng đã xây dựng, mã nguồn tại phiên bản nộp, kết quả khảo sát tổng hợp và hình ảnh minh chứng; không tự tạo số liệu hoặc khẳng định chưa kiểm chứng.
- Đối với README và tài liệu công khai: kiểm tra tên tệp, đường dẫn, quyền truy cập, dữ liệu giả và không công khai bí mật hoặc thông tin cá nhân.

Các cập nhật tài liệu ngày 30/12/2026 không thay thế kết quả kiểm thử lịch sử ngày 20/12/2026. Nhóm chịu trách nhiệm về các nội dung cuối cùng và việc xác minh lại liên kết sau khi push bản cập nhật.


# Component Lab — Website tra cứu, mua bán và quản lý linh kiện điện tử

**Nhóm:** 173820_n31  
**Case study:** CS-23 (`linh_kien`)  
**Bản nộp gốc:** 20/12/2026 — **Hồ sơ bổ sung:** 30/12/2026

## 1. Giới thiệu sản phẩm

Component Lab hỗ trợ sinh viên và người mua tra cứu, so sánh, lập danh sách vật tư và mua linh kiện điện tử; đồng thời giúp cửa hàng quản lý sản phẩm, đơn hàng và tồn kho tập trung.

**Người dùng:** Khách hàng, Nhân viên và Chủ cửa hàng.

### Sản phẩm và phiên bản

- **Website:** [Component Lab](https://website-linh-kien.onrender.com/).
- **Video demo:** [Xem video demo Component Lab trên YouTube](https://youtu.be/wWhzb2p8-Rg).
- **Mã nguồn gốc:** [website-linh-kien](https://github.com/tranlam592006-beep/website-linh-kien).
- **Pull Request nộp bài:** [PR #89](https://github.com/fossbk-spec/ktpmud-project/pull/89).
- **Nhánh:** `submit/linh_kien-173820_n31`; thư mục: `submissions/linh_kien_173820_n31/`.
- **Mốc nộp gốc dùng để đối chiếu BKT3, phản biện và mã nguồn:** tag [v1.0](https://github.com/tranlam592006-beep/ktpmud-project/tree/v1.0), commit [f57fc906853f7827f97439c70a34d9300d53c269](https://github.com/fossbk-spec/ktpmud-project/pull/89/commits/f57fc906853f7827f97439c70a34d9300d53c269).
- **Hồ sơ cập nhật:** xem [commit của PR #89](https://github.com/fossbk-spec/ktpmud-project/pull/89/commits) và [CI](https://github.com/fossbk-spec/ktpmud-project/pull/89/checks). Mốc đối chiếu mã nguồn v1.0 không thay đổi chỉ vì cập nhật tài liệu. Phiên bản được chấm thực tế theo xác nhận của giảng viên.

### Khảo sát nhu cầu

Khảo sát qua Google Forms, sử dụng số liệu tổng hợp đã ẩn danh:

| Đối tượng | Số người | Tỷ lệ |
|---|---:|---:|
| Sinh viên/người mua linh kiện | 26 | 92,9% |
| Chủ cửa hàng/người quản lý | 2 | 7,1% |
| **Tổng số mẫu** | **28** | **100%** |

Khảo sát tập trung vào việc tra cứu thông tin kỹ thuật, tìm kiếm linh kiện phù hợp, hỗ trợ dự án và quản lý mua bán/tồn kho. Do mẫu người mua chiếm đa số, kết quả không được khái quát hóa cho toàn bộ cửa hàng. Thời điểm, phương pháp thu thập và nhận xét chi tiết được trình bày trong [báo cáo cuối kỳ](report/). Nhóm sử dụng thống nhất N = 28 (26 người mua, 2 người quản lý), không sử dụng điểm trung bình chưa được đối chiếu. Không công khai dữ liệu phản hồi cá nhân.

## 2. Phạm vi MVP

| Trạng thái | Nội dung |
|---|---|
| ✅ Đã làm | Tra cứu, tìm kiếm, lọc, xem thông số và so sánh linh kiện |
| ✅ Đã làm | BOM, giỏ hàng, đặt hàng COD và theo dõi đơn |
| ✅ Đã làm | Giữ tồn, quản lý đơn hàng, sản phẩm, danh mục và nhà cung cấp |
| ✅ Đã làm | Nhập kho, xuất kho/xuất bán, chuyển vị trí, điều chỉnh tồn và lịch sử kho |
| ✅ Đã làm | Xác thực, phân quyền, quản lý tài khoản, nhật ký hoạt động và báo cáo doanh thu |
| ✅ Đã làm | Kiểm thử tự động nghiệp vụ cốt lõi, sao lưu và khôi phục dữ liệu |
| ⬜ Chưa làm | Kiểm thử tải lớn và PostgreSQL nhiều kết nối; kiểm thử đầy đủ đa trình duyệt/thiết bị |
| ⬜ Chưa làm | Sao lưu tự động định kỳ và kiểm thử xâm nhập chuyên sâu |
| 🚫 Ngoài phạm vi | Thanh toán trực tuyến, tích hợp vận chuyển, hóa đơn điện tử, công nợ, hoàn trả sau giao và chatbot AI |

### Giới hạn và lỗi đã biết tại bản nộp

| Giới hạn | Mức ảnh hưởng | Cách tránh tạm thời và hướng khắc phục |
|---|---|---|
| Chưa kiểm thử tải lớn; TC20 chạy trên PGlite, chưa kiểm thử PostgreSQL nhiều kết nối. | Trung bình | Sử dụng trong phạm vi demo; bổ sung kiểm thử tải và đồng thời trên PostgreSQL. |
| Khóa giao dịch toàn cục có thể hạn chế thông lượng xử lý đơn hàng. | Trung bình | Hạn chế tải đồng thời khi demo; nghiên cứu khóa chi tiết hơn. |
| Chưa kiểm thử đầy đủ trên nhiều trình duyệt, thiết bị. | Thấp | Dùng trình duyệt đã kiểm thử; mở rộng kiểm thử tương thích. |
| Chưa có sao lưu tự động định kỳ. | Trung bình | Sao lưu thủ công trước khi thay đổi dữ liệu; bổ sung lịch sao lưu. |
| Chưa kiểm thử xâm nhập chuyên sâu. | Trung bình | Chỉ dùng dữ liệu giả khi demo; bổ sung kiểm thử bảo mật trước vận hành thực tế. |

Kết quả 31/31 ca kiểm thử PASS không có nghĩa hệ thống hoàn toàn không còn lỗi. Các chức năng ngoài phạm vi được chủ động loại bỏ để tập trung vào nghiệp vụ cốt lõi.

## 3. Kiến trúc & công nghệ

Ứng dụng phân tách giao diện, REST API, tầng nghiệp vụ và cơ sở dữ liệu. Xác thực, phân quyền, đặt hàng, xác nhận chứng từ và cập nhật tồn được thực hiện phía máy chủ.

```mermaid
flowchart LR
    U["Khách hàng / Nhân viên / Chủ cửa hàng"] --> F["React Frontend"]
    F --> A["Express REST API"]
    A --> S["Tầng nghiệp vụ"]
    S --> D[("PGlite / PostgreSQL")]
```

| Thành phần | Công nghệ |
|---|---|
| Frontend | React 19.3.1, Vite 8.3.5 |
| Backend | Node.js 24+, Express 5.3.0 |
| Cơ sở dữ liệu | PGlite 0.5.12; hỗ trợ PostgreSQL qua adapter pg |
| Kiểm thử | Node.js Test Runner |
| Triển khai | Render |
| Quản lý phiên bản | Git, GitHub |

### Cấu trúc và tài liệu kỹ thuật

- [src/frontend/](src/frontend/): Giao diện người dùng.
- [src/server/](src/server/): API, tầng nghiệp vụ, dữ liệu và bảo mật.
- [src/tests/](src/tests/): Bộ kiểm thử tự động.
- [src/scripts/](src/scripts/): Tiện ích hỗ trợ chạy và sao lưu.
- [SRS](report/SRS.md): Đặc tả yêu cầu.
- [C4 Model](report/C4.md): Kiến trúc hệ thống.
- [ERD](report/ERD.md) và [schema SQL](src/server/schema.sql): mô hình dữ liệu 14 bảng.
- [OpenAPI](report/OPENAPI.yaml): Đặc tả REST API.
- [RTM](src/docs/TRACEABILITY.md): Ma trận truy vết yêu cầu.

### Bộ sơ đồ thiết kế draw.io

**[Mở toàn bộ sơ đồ Component Lab — N31](https://viewer.diagrams.net/#Uhttps://drive.google.com/uc?id=1vZxFf6JisVL0dv22taJWzIczLFangUuF&export=download)**

Bộ sơ đồ nằm trong cùng một tệp draw.io, quyền xem công khai, không cần đăng nhập. Có **16 tab** được đánh số:

1. Phân cấp chức năng.
2. Use Case tổng quát.
3. Use Case tài khoản và xác thực.
4. Use Case khách hàng.
5. Use Case nhân viên.
6. Use Case chủ cửa hàng.
7. Use Case hành vi dùng chung.
8. Activity đặt hàng.
9. Activity xử lý đơn hàng.
10. Activity nhập xuất kho.
11. Activity quyền và trạng thái tài khoản.
12. DFD mức 0 – Sơ đồ ngữ cảnh.
13. DFD mức 1 – Các luồng dữ liệu chính.
14. C4 mức 1 (C1) – System Context.
15. C4 mức 2 (C2) – Container.
16. ERD – Cơ sở dữ liệu (14 bảng, 16 quan hệ khóa ngoại).

ERD đối chiếu với `src/server/schema.sql` tại commit f57fc90. Theo checklist tự kiểm của nhóm, link đã mở được, đã kiểm tra quyền truy cập ẩn danh và được đặt tại cuối mục Tài liệu tham khảo trong báo cáo.

## 4. Cài đặt & cách sử dụng

### Môi trường

- Node.js từ phiên bản 24, npm, Git và trình duyệt web.
- Internet để tải thư viện lần đầu.
- PGlite mặc định; không bắt buộc cài PostgreSQL server riêng khi chạy local.

### Cài đặt và chạy local

```bash
git clone --branch submit/linh_kien-173820_n31 https://github.com/tranlam592006-beep/ktpmud-project.git
cd ktpmud-project
git checkout --detach f57fc906853f7827f97439c70a34d9300d53c269
git rev-parse HEAD
cd submissions/linh_kien_173820_n31/src
npm ci
npm run dev
```

Truy cập **http://localhost:5173/**.

Lệnh checkout cố định phiên bản mã nguồn đối chiếu. Nếu giảng viên xác nhận commit khác để chấm, checkout đúng SHA đó trước khi chạy.

| Thao tác | Lệnh |
|---|---|
| Kiểm tra runtime | `node -v`, `npm -v` |
| Cài đặt | `npm ci` |
| Chạy | `npm run dev` |
| Kiểm thử | `npm test` |

### Build và chạy production local

Dừng tiến trình dev trước khi chạy bản production để không có hai backend cùng truy cập thư mục dữ liệu.

```bash
npm run build
npm start
```

Truy cập **http://localhost:3001/**.

### Tài khoản demo

Website: [https://website-linh-kien.onrender.com/](https://website-linh-kien.onrender.com/).

| Vai trò | Tên đăng nhập | Mật khẩu demo | Phạm vi sử dụng |
|---|---|---|---|
| Chủ cửa hàng | `owner@nhom31.local` | `chucuahang` | Quản trị tài khoản, quyền, sản phẩm, đơn hàng, tồn kho và thống kê |
| Nhân viên | `employee@nhom31.local` | `nhanviendemo` | Thực hiện nghiệp vụ kho và đơn hàng theo quyền được cấp |
| Khách hàng | `customer@nhom31.local` | `khachhangdemo` | Tra cứu, BOM, giỏ hàng, đặt COD và theo dõi đơn |

Đây là tài khoản **riêng cho môi trường demo, dữ liệu giả**, được nhóm xác nhận có thể dùng để chấm thử từng vai trò. Không sử dụng các mật khẩu demo trong hệ thống vận hành thực tế; không đưa dữ liệu cá nhân thật, mật khẩu production, token hay API key lên repo.

**Khi chạy local:** lần khởi động đầu tạo dữ liệu minh họa. Tài khoản chủ cửa hàng là `owner@nhom31.local`, đọc mật khẩu khởi tạo tại `data/first-login.txt` nếu phát sinh. Chủ cửa hàng tạo nhân viên và cấp quyền; khách hàng đăng ký tài khoản giả trên giao diện. Không commit tệp mật khẩu khởi tạo hay dữ liệu cục bộ. Mật khẩu trên website demo không mặc nhiên là mật khẩu local.

**Phương án dự phòng:** hướng dẫn chạy local và [video demo](https://youtu.be/wWhzb2p8-Rg).

### Kịch bản sử dụng

1. Khách hàng tìm kiếm linh kiện, xem chi tiết và so sánh; lập BOM cho dự án.
2. Khách hàng đăng nhập, thêm giỏ hàng, nhập thông tin nhận hàng, đặt COD và theo dõi đơn chờ xác nhận.
3. Chủ cửa hàng/nhân viên có quyền xác nhận đơn, lập và xác nhận phiếu xuất bán, cập nhật giao hàng, hoàn thành đơn và đối chiếu doanh thu.
4. Nhân viên có quyền lập phiếu nhập, xác nhận phiếu, kiểm tra tồn tại vị trí và lịch sử biến động.

Chi tiết: [Hướng dẫn sử dụng](report/Huong_Dan_Su_Dung_Web_Component_Lab.docx).

### Kiểm thử

Từ thư mục `src/`:

```bash
npm test
```

Kết quả đã ghi nhận ngày 20/12/2026, trên Windows bằng Node.js Test Runner:

| Chỉ tiêu | Kết quả |
|---|---:|
| Tổng ca kiểm thử | 31 |
| Thành công | 31 |
| Thất bại | 0 |
| Bỏ qua | 0 |
| Tỷ lệ thành công | 100% |
| Tổng thời gian | 19,07 giây |

Bộ kiểm thử bao gồm xác thực, phân quyền, BOM/giỏ hàng, giữ tồn, chống đặt vượt tồn, nghiệp vụ kho, giao dịch, sao lưu/khôi phục và tranh chấp đồng thời. Đây là kết quả kiểm thử lịch sử, không phải tỷ lệ bao phủ mã nguồn hoặc kết quả kiểm thử tải trên production.

- [Test Report](report/TEST_REPORT.md).
- [Mã kiểm thử](src/tests/business.test.js).
- [Ảnh kết quả chi tiết](report/Test_Result_01.png.webp).
- [Ảnh tổng hợp 31/31 PASS](report/Test_Result_02.png.webp).
- Ảnh E2E từ bản chạy thật: [Giỏ hàng](report/e2e-01-cart-redacted.png), [Đơn chờ xác nhận](report/e2e-01-order-pending-redacted.png), [Tồn kho](report/e2e-01-stock-overview.png).

### Bảng truy vết rút gọn

| Mã yêu cầu | Màn hình / API | Kiểm thử / minh chứng | Trạng thái |
|---|---|---|---|
| FR01 – Tài khoản | Đăng ký, đăng nhập, hồ sơ | TC01–02 | Đã triển khai phần xác thực; chưa có test riêng cập nhật hồ sơ. |
| FR02–FR04 – Tra cứu kỹ thuật | Trang chủ, danh mục, chi tiết, so sánh | Ảnh giao diện trong report | Đã triển khai; chưa có test riêng tìm kiếm/lọc/so sánh. |
| FR05–FR06 – BOM, giỏ hàng | BOM dự án, giỏ hàng | TC04, TC08, TC30 | Đã triển khai nghiệp vụ chính. |
| FR07 – Đặt hàng COD, giữ tồn | Giỏ hàng, đơn của tôi; `POST /api/action/order.create` | TC05–07, TC20, E2E-01 | Đã triển khai; TC20 kiểm chứng trong PGlite. |
| FR08, FR19 – Quản lý đơn hàng | Đơn của tôi, xử lý đơn | TC08–10, TC15 | Đã triển khai luồng chính. |
| FR13, FR16 – Chuyển/điều chỉnh tồn | Vị trí kho, phiếu chuyển và điều chỉnh | TC17–19 | Đã triển khai nghiệp vụ chính. |
| FR14 – Nhập kho | Phiếu nhập, tồn kho | TC11, TC16, TC18 | Đã triển khai. |
| FR15 – Xuất kho/xuất bán | Phiếu xuất; `POST /api/action/voucher.confirm` | TC11–13, TC18, TC29 | Đã triển khai. |
| FR21–FR22 – Khóa tài khoản, phân quyền | Quản lý tài khoản, phân quyền | TC03, TC21–24 | Đã triển khai nghiệp vụ chính. |
| FR24 – Thống kê | Báo cáo bán hàng | TC14 | Đã triển khai doanh thu; chưa test riêng mọi chỉ số. |

Bảng truy vết rút gọn và giới hạn/lỗi đã biết có trong báo cáo cuối kỳ. Đối chiếu chi tiết tại [SRS](report/SRS.md), [RTM](src/docs/TRACEABILITY.md), [TEST_REPORT](report/TEST_REPORT.md) và [PHAN_BIEN](PHAN_BIEN.md).

## 5. Hướng phát triển Tuần 11–15

| Tuần | Mục tiêu | Kết quả / minh chứng | Trạng thái |
|:---:|---|---|---|
| 11 | Chuẩn hóa yêu cầu, MVP | [SRS](report/SRS.md), mã nguồn, README | ✅ Đã làm |
| 12 | Kiểm thử nghiệp vụ cốt lõi | [Test Report](report/TEST_REPORT.md), 31 ca PASS | ✅ Đã làm |
| 13 | Bảo mật, AI | [Báo cáo bảo mật và AI](report/SECURITY_AI_REPORT.md), [AI_USAGE](AI_USAGE.md) | ✅ Đã làm |
| 14 | Review chéo, demo | [Review nhóm N33](report/ReviewCheo_N33.md), [video](https://youtu.be/wWhzb2p8-Rg) | ✅ Đã làm |
| 15 | Hoàn thiện và nộp hồ sơ | [PR #89](https://github.com/fossbk-spec/ktpmud-project/pull/89), báo cáo, slide, phản biện | ✅ Đã làm |

Bảng tổng hợp theo lộ trình môn học; không khẳng định mọi công việc hoàn thành đúng từng mốc tuần.

### Danh mục hồ sơ và nơi lưu trên GitHub

| Hồ sơ | Minh chứng / vị trí |
|---|---|
| Thông tin nhóm và mã case study | [submission.json](submission.json) |
| Yêu cầu và truy vết | [SRS](report/SRS.md), [RTM](src/docs/TRACEABILITY.md) |
| Kiến trúc, cơ sở dữ liệu và API | [C4](report/C4.md), [ERD](report/ERD.md), [OpenAPI](report/OPENAPI.yaml) |
| Kiểm thử | [TEST_REPORT](report/TEST_REPORT.md) |
| Bảo mật và đánh giá AI | [SECURITY_AI_REPORT](report/SECURITY_AI_REPORT.md) |
| Khai báo AI cập nhật | [AI_USAGE.md](AI_USAGE.md) |
| Phản biện 3 câu | [PHAN_BIEN.md](PHAN_BIEN.md) |
| Review chéo N33 | [ReviewCheo_N33.md](report/ReviewCheo_N33.md) |
| Báo cáo cuối kỳ và tài liệu kèm theo | [report/](report/) |
| Slide bảo vệ | [slides/](slides/) |
| Hướng dẫn sử dụng | [Hướng dẫn](report/Huong_Dan_Su_Dung_Web_Component_Lab.docx) |
| Video demo | [YouTube](https://youtu.be/wWhzb2p8-Rg) |
| Mã nguồn | [src/](src/) |
| Toàn bộ sơ đồ thiết kế | [draw.io – 16 tab](https://viewer.diagrams.net/#Uhttps://drive.google.com/uc?id=1vZxFf6JisVL0dv22taJWzIczLFangUuF&export=download) |
| Checklist tự kiểm một trang | Hồ sơ nộp kèm: `173820_N31_checklist.pdf` |

### Hồ sơ trên MS Teams và Google Drive

Tên file theo mẫu `173820_N31_<loại-tài-liệu>.<đuôi>`. Nhóm xác nhận đủ **5 loại tài liệu** theo danh mục giảng viên, đúng định dạng và cùng một phiên bản trên hai kênh.

| Tài liệu được yêu cầu | Tên chuẩn |
|---|---|
| Report Word và PDF | `173820_N31_report.docx`, `173820_N31_report.pdf` |
| Slide PowerPoint và PDF | `173820_N31_slide.pptx`, `173820_N31_slide.pdf` |
| Poster A4 | `173820_N31_poster.pdf` |
| Checklist tự kiểm | `173820_N31_checklist.pdf` (1 trang, nộp kèm) |

Các loại tài liệu còn lại theo danh mục chính thức của giảng viên. Tên chuẩn trong bảng áp dụng cho Teams/Drive; các tệp trên GitHub được tra cứu theo thư mục tương ứng.

## 6. Nhóm & tuân thủ

### Phân công và đóng góp

| Mã thành viên | Mảng phụ trách | Công việc |
|---|---|---|
| `173820_n31_tv1` | Yêu cầu và frontend | Khảo sát, SRS, giao diện, BOM/giỏ hàng, báo cáo và slide |
| `173820_n31_tv2` | Backend và cơ sở dữ liệu | API, nghiệp vụ đơn/kho, kiến trúc, ERD, OpenAPI, bảo mật |
| `173820_n31_tv3` | Kiểm thử và bàn giao | Test Report, review chéo, hướng dẫn, video và hồ sơ GitHub |

Cả ba thành viên phối hợp tích hợp, kiểm thử, sửa lỗi, hoàn thiện hồ sơ và bảo vệ.

### Tuân thủ bảo mật và sử dụng AI

- Hồ sơ công khai sử dụng mã thành viên `173820_n31_tv1`, `173820_n31_tv2`, `173820_n31_tv3` thay cho MSSV thật. Bảng đối chiếu danh tính chỉ có trong bài nộp riêng trên Teams.
- Nhóm sử dụng dữ liệu synthetic cho demo và số liệu khảo sát đã ẩn danh. Theo checklist tự kiểm, nhóm đã rà soát nội dung hồ sơ, mã nguồn và lịch sử để không công khai secret thật, token, API key, email SIS, MSSV hoặc dữ liệu cá nhân.
- Không commit `.env`, tệp chứa mật khẩu khởi tạo, khóa bí mật, token hoặc dữ liệu cục bộ. Nếu phát hiện secret thật từng bị commit, thu hồi/rotate khóa ngay và báo giảng viên theo quy định.
- ChatGPT được sử dụng để hỗ trợ phân tích, thiết kế, viết/sửa mã nguồn, kiểm thử, review, báo cáo và slide. AI không phải chức năng nghiệp vụ của Component Lab.
- Nhóm đã bổ sung 3 trường hợp giới hạn của AI và cách xác minh: tính đầy đủ/quyền truy cập bộ sơ đồ; sai tên hoặc đường dẫn ảnh minh chứng; nguy cơ diễn giải quá mức kết quả kiểm thử. Chi tiết xem [AI_USAGE.md](AI_USAGE.md) và [PHAN_BIEN.md](PHAN_BIEN.md).

### Checklist tự kiểm cuối ngày 30/12/2026

Theo checklist đã được nhóm tự xác nhận, **14/14 tiêu chí đạt**:

| STT | Nội dung tự kiểm | Trạng thái |
|---:|---|---|
| 1 | Đủ 5 loại tài liệu theo danh mục, đúng tên | ✅ Đạt |
| 2 | Report DOCX/PDF, slide PPTX/PDF, poster PDF A4 | ✅ Đạt |
| 3 | Cùng phiên bản trên Teams và Google Drive | ✅ Đạt |
| 4 | Demo kiểm chứng được hoặc chạy local | ✅ Đạt |
| 5 | Tài khoản demo cả 3 vai trò | ✅ Đạt |
| 6 | Draw.io đầy đủ 16 tab, có ERD | ✅ Đạt |
| 7 | Draw.io mở ẩn danh, link đặt trong report và README | ✅ Đạt |
| 8 | Bảng RTM rút gọn, mục giới hạn và lỗi đã biết | ✅ Đạt |
| 9 | Ảnh bản chạy thật, số liệu khảo sát N=28 và kiểm thử 31/31 thống nhất | ✅ Đạt |
| 10 | README có điều kiện, lệnh cài đặt, chạy, kiểm thử và địa chỉ truy cập | ✅ Đạt |
| 11 | PHAN_BIEN đủ 3 câu, AI_USAGE đúng vị trí, mã thành viên đúng | ✅ Đạt |
| 12 | AI_USAGE có giới hạn/lỗi và cách kiểm chứng cụ thể | ✅ Đạt |
| 13 | Rà soát không lộ secret và dữ liệu cá nhân | ✅ Đạt |
| 14 | Tag/commit đối chiếu, PR và CI | ✅ Đạt |

Kết quả trên là **tự kiểm hồ sơ của nhóm**, không thay thế kết quả chấm hay nghiệm thu độc lập. Trạng thái CI của từng commit được xem tại [Checks của PR #89](https://github.com/fossbk-spec/ktpmud-project/pull/89/checks). Sau khi cập nhật README hoặc tài liệu, kiểm tra CI tương ứng commit mới, không tự thay đổi tag v1.0.

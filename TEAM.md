# TEAM · Track 5 · Day 05

- **Tên nhóm**: FTS4
- **Lớp**: Cohort 5 - L34 - Track 5
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi**: 

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @kienHD03 | Hoàng Đăng Kiên | 2A202603636 | Người A · Lab 5 Chặng 1 (phân loại): điền `ngay-05/phan-loai-truong.csv` đủ 20 trường (lớp, loại DLCN, căn cứ, owner); bàn giao bảng đã thống nhất cho B và D |
| 2 | @LETHESHIYING | Lê Thế Anh | 2A202603983 | Người B · Lab 5 Chặng 3 (truy cập): điền `ngay-05/ma-tran-truy-cap.csv` đủ 16 dòng, chạy `scripts/kiem_truy_cap.py`, ghi 10 kết quả Y01–Y10 vào `ngay-05/lab-5.md`; gửi D bảng kết quả |
| 3 | @bngcVu | Bùi Ngọc Vũ | 2A202603463 | Người C · Lab 5 Chặng 1–2: viết bộ nhận diện `ngay-05/nhan-dien.json` (SDT, CCCD, BIEN_SO, STK, THE, thêm HO_TEN, DIA_CHI), chính sách che `ngay-05/chinh-sach-che.json`, xuất `ket-qua/chat_kiem_da_che.csv`; bàn giao metrics và lý do cho D |
| 4 | @emvuthosan | Đào Trường Vũ | 2A202603721 | Người D · Lab 5 Chặng 4 (lưu giữ) và Checkpoint 1: điền `ngay-05/lich-luu-giu.csv`, chạy `scripts/kiem_luu_giu.py`, tổng hợp bàn giao của A/B/C vào `ngay-05/lab-5.md`, tích hợp `capstone/van-hanh/charter-v0.md` và `capstone/checkpoint-1.md`, cập nhật `TEAM.md` |

## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · phân loại | | | @VuCaCa |
| Chu trình 2 · truy cập | | @bngcVu | |
| Chu trình 3 · bảo vệ và vòng đời | @bngcVu | | |
| Lab 5 | @emvuthosan | @kienHD03 | @LETHESHIYING |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @kienHD03

- Việc đã làm: phụ trách phần A (phân loại 20 trường dữ liệu của CaseCo) và vai Người đọc trong Lab 5; điền đủ 20 dòng trong `ngay-05/phan-loai-truong.csv` (4 lớp nội bộ, loại dữ liệu cá nhân theo Điều 3 và khoản 1 Điều 4 Nghị định 356/2025/NĐ-CP, căn cứ và chức danh owner nghiệp vụ đối chiếu từ RACI Ngày 2, catalog Ngày 3 và `owners.md` Ngày 4), kiểm tra qua `labkit` và `scripts/kiem_truy_cap.py`, rồi bàn giao kèm các câu hỏi pháp lý chờ Pháp chế xác nhận cho B và D.
- Điều học được: phân loại pháp lý chỉ là mức sàn — trường thuộc dữ liệu cá nhân cơ bản như `tai_xe.so_cccd` (khoản 7 Điều 3) vẫn cần nâng lên lớp `HAN_CHE` vì rủi ro giả mạo lớn, còn `tai_xe.anh_khuon_mat` dùng đối chiếu đăng nhập là dữ liệu sinh trắc học nhạy cảm (điểm đ khoản 1 Điều 4) chứ không phải ảnh cá nhân thông thường; đồng thời cần giữ thống nhất chức danh owner xuyên suốt các ngày và ghi rõ câu hỏi gửi Pháp chế với các trường biên (như lịch sử chuyến, token thẻ, 4 số cuối thẻ) thay vì tự suy đoán căn cứ.

### @LETHESHIYING

- Việc đã làm: Phụ trách phần B; cùng nhóm duyệt ma trận truy cập, sử dụng Codex hỗ trợ điền ma trận, chạy script trên 10 yêu cầu và ghi kết quả vào Chặng 3 của `ngay-05/lab-5.md`.
- Điều học được: Tôi hiểu rõ hơn cách xây dựng và đánh giá ma trận truy cập trong thực tế. Qua phần tổng kết giữa các thành viên, tôi hiểu mục tiêu của dự án và mối liên hệ với những nội dung đã học trước đó. Thời gian thực hành khá ngắn; phần thi giữa các nhóm ở cuối buổi rất sôi nổi, nhưng tôi vẫn cần củng cố thêm kiến thức. Để tiếp tục học quản trị dữ liệu, tôi sẽ đọc và phân tích thêm các tình huống thực tế.

### @bngcVu

- Việc đã làm: viết và kiểm trên tập dev các bộ nhận diện SDT, CCCD, BIEN_SO, STK, THE (thêm HO_TEN, DIA_CHI) trong `ngay-05/nhan-dien.json`, đưa F1 dev từ 0.25 lên 1.00 với 0 báo nhầm; chọn toán tử che cho nhà khoa học dữ liệu (chỉ SDT dùng `token`, các loại khác `thay`) và xuất `ket-qua/chat_kiem_da_che.csv`.
- Điều học được: số đơn khiếu nại 12 số vẫn qua phép kiểm mã tỉnh CCCD, nên với dãy số dễ nhầm phải đặt điểm dưới ngưỡng và để ngữ cảnh kéo lên; token tất định giúp nối bảng nhưng vẫn là dữ liệu cá nhân đã giả danh, nên chỉ dùng cho trường thật sự cần nối.

### @emvuthosan

- Việc đã làm: điền `ngay-05/lich-luu-giu.csv` cho 10 tập dữ liệu (thời hạn, căn cứ, hành động hết hạn, owner là chức danh nghiệp vụ), tra ba sàn luật vận tải thật (Nghị định 158/2024/NĐ-CP Điều 18, Thông tư 71/2024/TT-BCA Điều 11), chạy `scripts/kiem_luu_giu.py` và nhập kết quả (XOA 20.215.000 · AN_DANH 201.499.000 · LUU_TRU_LANH 1.798.000 · GIỮ PHÁP LÝ 1.989.000 dòng) vào `ngay-05/lab-5.md`; tổng hợp bàn giao của A/B/C vào cùng file; tích hợp bốn mục Charter từ fork Ngày 2–4 vào `capstone/van-hanh/charter-v0.md` và điền `capstone/checkpoint-1.md`.
- Điều học được: một lệnh giữ pháp lý chỉ hết hiệu lực khi có ngày `het_hieu_luc` cụ thể trong `giu_phap_ly.csv` — thiếu ngày đó thì script coi là còn giữ vô thời hạn; và soát chéo owner giữa bốn ngày lộ ra một lỗ hổng thật: RACI Ngày 2 không có quyết định nào nêu đích danh từng CDE (`gia_cuoc_vnd`, `trang_thai`, `tai_xe_id`), nên không thể khớp đủ bốn nguồn mà phải ghi rõ là "một phần" thay vì tự nhận là khớp.

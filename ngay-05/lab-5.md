# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm FTS4

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | (chưa ghi lại P/R chi tiết) | (chưa ghi lại P/R chi tiết) | ≈0,25 (báo cáo bàn giao của C, xem `TEAM.md`) | STK: dãy số 9–14 chữ số dễ trùng mã chuyến dạng `CX48...`, mã khiếu nại 12 số, mã giao dịch 16 số |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI | 1.00 | 1.00 | 1.00 | Không còn báo nhầm nào trên tập dev (`python3 scripts/quet_pii.py`, 60 tin, 84 phát hiện, 0 báo nhầm, 0 bỏ sót trên cả 8 loại) |

- Bộ nhận diện nào khó nhất, vì sao: CCCD và STK, vì cả hai đều dựa trên chuỗi 9–14 chữ số dễ nhầm với mã chuyến, mã khiếu nại hay mã giao dịch; phải đặt điểm khởi đầu thấp hơn ngưỡng và để ngữ cảnh (`căn cước`, `stk`, `tài khoản` và các từ tương tự) cùng phép kiểm (`ma_tinh_cccd`, `luhn`) kéo điểm lên hoặc loại trừ.
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): ở cấu hình cuối không còn báo nhầm nào trên tập dev; nếu phải đánh đổi, nhóm chấp nhận để STK báo nhầm một mã giao dịch/mã đơn khiếu nại hơn là bỏ sót một số tài khoản thật, vì theo handout bỏ sót dữ liệu cá nhân đắt hơn báo nhầm khi che trước khi chuyển đi.
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): Nhóm (Người C, `@bngcVu`) tự viết và kiểm trên tập dev theo handout; mẫu EMAIL có sẵn từ đề bài, các mẫu còn lại (SDT, CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI) do nhóm xây dựng và tinh chỉnh ngưỡng/ngữ cảnh.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu (nhóm Phân tích) | Cần nối chat với chuyến theo khách mà không thấy số thật; token tất định (HMAC-SHA256) cho cùng một số luôn ra cùng mã, đủ để `JOIN` theo khách mà không lộ giá trị gốc |
| CCCD | `thay:<CCCD>` | Nhà khoa học dữ liệu | Không cần nối bảng theo CCCD trong bài toán phân tích kênh/giá; chỉ cần biết "ở đây có một CCCD" để loại khỏi phân tích, không có lý do token hóa dữ liệu nhạy cảm bậc cao này |
| STK | `thay:<STK>` | Nhà khoa học dữ liệu | Tương tự CCCD: không phục vụ mục đích `noi_bang_theo_khach` (chỉ SDT cần), nên không cần token |
| THE | `thay:<THE>` | Nhà khoa học dữ liệu | Không cần giá trị hay liên kết theo số thẻ cho phân tích kênh/giá, chỉ cần biết có nhắc tới thẻ |
| HO_TEN | `thay:<HO_TEN>` | Nhà khoa học dữ liệu | Phân tích tổng hợp theo kênh/mô hình giá không cần định danh theo tên |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: `token` làm được vì cùng một số điện thoại luôn cho ra cùng một mã băm, nên có thể `JOIN` hai bảng theo mã đó mà không hiển thị số thật. `thay` không làm được vì mọi số đều bị thay bằng cùng một nhãn cố định (`<SDT>`), không còn phân biệt được khách này với khách khác nên không thể nối bảng.
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: khóa do một vai trò tách biệt khỏi nhà khoa học dữ liệu giữ (ví dụ Trưởng phòng An ninh thông tin/Bảo mật dữ liệu), lưu trong kho bí mật (secrets vault) ngoài repo và ngoài bản giao dữ liệu. Theo ma trận truy cập (`tong_dai_vien, MAT, DAY_DU, co_ticket;trong_ca`), nhân viên tổng đài chỉ thấy số điện thoại thật khi khách đang mở một yêu cầu hỗ trợ (có ticket) và nhân viên đang trong ca.
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: Không. Dữ liệu trong bản đã che thuộc lớp `MAT` (chỉ nhóm cần biết mới được xem), và token tuy không hiện số thật nhưng vẫn là dữ liệu cá nhân đã giả danh (có thể liên kết lại nếu có khóa và dữ liệu bổ sung) chứ không phải đã ẩn danh hoàn toàn; theo quy tắc xử lý tối thiểu của lớp MAT, không được dán vào công cụ AI công cộng, chỉ dùng công cụ AI nội bộ/được duyệt.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP | Phù hợp với ma trận đã duyệt: hai trường ở dạng DAY_DU khi có ticket và trong ca. | Không sửa. |
| Y02 | TỪ CHỐI | Phù hợp với ma trận: mục đích gọi lại không được liệt kê cho lớp HAN_CHE. | Không sửa. |
| Y03 | CẤP MỘT PHẦN | Phù hợp với ma trận: từ chối tọa độ, chỉ cho giá cước dạng TONG_HOP. Cần kiểm tra dữ liệu tổng hợp có đủ huấn luyện mô hình không. | Không sửa. |
| Y04 | CẤP | Phù hợp với ma trận: cả số điện thoại và lịch sử chuyến được cấp dạng TOKEN. Cần kiểm tra token có thể nối đúng giữa hai nguồn. | Không sửa. |
| Y05 | CẤP MỘT PHẦN | Phù hợp với ma trận: không cấp email, chỉ cấp cờ đồng ý ở dạng TONG_HOP. Cần xác nhận cách gửi khuyến mãi có hoạt động với quyền này không. | Không sửa. |
| Y06 | TỪ CHỐI | Phù hợp với ma trận: marketing không được cấp dữ liệu HAN_CHE. | Không sửa. |
| Y07 | CẤP | Phù hợp với ma trận: hai trường được cấp ở dạng CHE, có ticket và trong ca. Cần xác nhận dạng che có đủ để duyệt hồ sơ không. | Không sửa. |
| Y08 | TỪ CHỐI | Phù hợp với ma trận: thiếu ticket và yêu cầu ngoài ca. | Không sửa. |
| Y09 | TỪ CHỐI | Phù hợp với ma trận: yêu cầu ngoài ca. Cần xác nhận quy trình xử lý khiếu nại ngoài ca. | Không sửa. |
| Y10 | CẤP | Phù hợp với ma trận: doanh thu theo kênh được cấp ở dạng TONG_HOP. | Không sửa. |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: tách người đề nghị quyền truy cập dữ liệu Hạn chế khỏi người duyệt quyền; người thực hiện cấp quyền kỹ thuật thực hiện theo quyết định đã duyệt và ghi nhận thay đổi. Chức danh cụ thể cần được nhóm đối chiếu với RACI và thống nhất.

Các nhận xét trên đối chiếu với ma trận nhóm đã duyệt; công cụ chỉ mô phỏng áp dụng quy tắc, không xác minh dữ liệu đã được che hoặc token hóa trong một hệ thống thực tế. Nhóm cần xác nhận các câu hỏi về tính đủ dùng được nêu ở Y03, Y04, Y05, Y07 và Y09.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 20.215.000 |
| AN_DANH | 201.499.000 |
| LUU_TRU_LANH | 1.798.000 |
| GIỮ PHÁP LÝ | 1.989.000 |

(`python3 scripts/kiem_luu_giu.py` tính đến 2026-12-03; xem bảng đầy đủ theo từng tập/năm trong đầu ra của script.)

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: `chuyen_di` — Nghị định 158/2024/NĐ-CP, Điều 18: lưu trữ dữ liệu hợp đồng vận tải điện tử tối thiểu 3 năm (36 tháng). `du_lieu_gsht` — Thông tư 71/2024/TT-BCA, Điều 11: lưu trữ dữ liệu thiết bị giám sát hành trình tối thiểu 1 năm (12 tháng). `hinh_anh_lai_xe` — cùng Điều 11 Thông tư 71/2024/TT-BCA: lưu trữ dữ liệu từ thiết bị ghi nhận hình ảnh người lái xe tối thiểu 3 tháng. `diem_gps_tho` không theo sàn GSHT vì dữ liệu đến từ app tài xế (phần mềm), không phải từ thiết bị GSHT lắp trên xe mà Thông tư 71/2024/TT-BCA điều chỉnh; công ty tự đặt hạn (6 tháng, sau đó ẩn danh) và phải công khai trước khi thu theo Luật Bảo vệ quyền lợi người tiêu dùng 19/2023/QH15, Điều 16-17, 20.
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: `anh_cccd_tai_xe`, `anh_khuon_mat_tai_xe`, `chat_ho_tro`, `diem_gps_tho`, `ghi_am_tong_dai` — không có sàn luật riêng, thời hạn do nhóm tự đặt (6-36 tháng tùy tập). Câu hỏi gửi Pháp chế: với dữ liệu sinh trắc học và ảnh căn cước tài xế (kể cả tài xế đã nghỉ), ghi âm tổng đài và chat hỗ trợ có nghĩa vụ lưu trữ dài hơn theo quy định hồ sơ nhân sự/giải quyết khiếu nại nào khác ngoài thời hiệu khởi kiện dân sự 3 năm (Điều 429 BLDS 2015) không; riêng `log_dang_nhap` áp sàn 12 tháng theo khoản 3 Điều 26 Nghị định 53/2022/NĐ-CP — nhờ Pháp chế xác nhận phạm vi áp dụng trực tiếp cho nhật ký đăng nhập nội bộ của CaseCo và có cần lưu dài hơn cho thanh tra/kiểm toán CNTT không?
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: dữ liệu đang bị giữ pháp lý (ví dụ `chat_ho_tro`, `ghi_am_tong_dai`, `du_lieu_gsht` năm 2022, liên quan vụ kiện tai nạn đang xét xử) là chứng cứ phục vụ tố tụng; xóa theo lịch thông thường sẽ vi phạm nghĩa vụ bảo toàn chứng cứ và gây rủi ro pháp lý cho công ty. Script `kiem_luu_giu.py` tôn trọng `du-lieu/giu_phap_ly.csv`: chỉ khi lệnh giữ có ngày hết hiệu lực (`het_hieu_luc`) đã qua (như `anh_cccd_tai_xe` năm 2020, hết hiệu lực 2025-06-30) thì lịch lưu giữ bình thường mới chạy lại. Trưởng ban Pháp chế (người yêu cầu giữ) là người đặt và gỡ lệnh giữ, ghi ngày hết hiệu lực vào `giu_phap_ly.csv` khi vụ việc kết thúc.
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: owner nghiệp vụ của từng tập trong `ngay-05/lich-luu-giu.csv` (Giám đốc vận hành, Giám đốc tài chính, Trưởng bộ phận Chăm sóc khách hàng, Trưởng phòng An ninh thông tin) ký duyệt lệnh xóa cho tập mình phụ trách; Data Engineering (custodian) chỉ thực hiện xóa theo lệnh đã duyệt, không tự quyết. Bằng chứng xóa (người duyệt, ngày thực hiện, tập/năm đã xóa, phương thức) lưu trong nhật ký vòng đời dữ liệu nội bộ (ticket/sổ nhật ký xóa), tách khỏi chính dữ liệu đã xóa để còn tra cứu được sau khi dữ liệu đã mất.

**Kết luận:** Lịch lưu giữ đã phủ đủ 10 tập trong `du-lieu/kho_luu_tru.csv`: năm tập có sàn luật (`chung_tu_thanh_toan`, `log_dang_nhap`, `chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`) đều được ghi văn bản, điều khoản và đặt đúng hoặc dài hơn sàn; năm tập còn lại (ảnh CCCD, ảnh khuôn mặt, chat hỗ trợ, ghi âm, GPS thô) do công ty tự đặt hạn ngắn (6–36 tháng) kèm câu hỏi gửi Pháp chế; `giu_phap_ly.csv` được tôn trọng đúng như kịch bản (giữ dữ liệu liên quan vụ kiện tai nạn 8/2022, gỡ giữ đúng hạn cho vụ thanh tra thuế 2020). Điểm yếu: các tập không có sàn luật riêng và phạm vi áp dụng sàn an ninh mạng cho log nội bộ vẫn đang "chờ Pháp chế xác nhận", cần được xác nhận trước khi áp dụng chính thức.

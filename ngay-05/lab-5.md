# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm …

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | … | … | … | … |
| Sau khi sửa | … | … | … | … | … |

- Bộ nhận diện nào khó nhất, vì sao: …
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): …
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): …

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | … | … | … |
| CCCD | … | … | … |
| STK | … | … | … |
| THE | … | … | … |
| HO_TEN | … | … | … |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: …
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: …
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: …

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
| XOA | … |
| AN_DANH | … |
| LUU_TRU_LANH | … |
| GIỮ PHÁP LÝ | … |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: …
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: …
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: …
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: …

**Kết luận:** …

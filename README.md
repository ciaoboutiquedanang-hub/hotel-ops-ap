# hotel-ops-ap
## Buồng phòng

- Tab **Buồng phòng**: danh sách phòng theo ngày; phòng cần dọn hiện màu đỏ.
- Quản lý hoặc lễ tân giao phòng cần dọn (bấm vào phòng, hoặc "Giao các phòng trả hôm đó" để giao mọi phòng có khách trả).
- Buồng phòng bấm **Bắt đầu dọn**, chụp ảnh từng khu vực, đủ số ảnh tối thiểu mới bấm **Hoàn thành**.
- Quản lý xem ảnh, bấm **Đạt** hoặc **Yêu cầu dọn lại** (ghi lý do).
- Khu vực cần chụp và số ảnh tối thiểu sửa trong Cài đặt (`config.cleanAreas`, `config.minPhotos`, mặc định 5).
- Dữ liệu: collection `cleaning`, id `<ngày>_<phòng>`; ảnh lưu bằng capability `assets` (chỉ Editor tải ảnh được), id ảnh nằm trong `photos[]`.

## Số công tơ điện

- Mỗi đặt phòng có ô số công tơ điện lúc nhận và lúc trả phòng (cho khách ở kiểu căn hộ). App tính kWh và tiền điện theo giá điện trong Cài đặt (`config.elecPrice`, mặc định 3.500đ/kWh; giá được lưu vào từng đặt phòng lúc tạo). Tiền điện chỉ hiển thị, chưa cộng vào doanh thu.

## Phí dịch vụ

- Mỗi đặt phòng có ô **Phí dịch vụ** (nhập tay: giặt ủi, đưa đón, thuê xe…). Phí này cộng vào doanh thu gộp và thực nhận, không bị trừ hoa hồng OTA, và không tính vào giá TB/đêm (ADR, RevPAR).

## Lịch phòng

- Tab **Lịch phòng**: mỗi dòng là một phòng, mỗi cột là một ngày trong tháng (cuối tuần tô xám, hôm nay có vạch đỏ).
- Mỗi đặt phòng là một thanh màu từ trưa ngày nhận đến trưa ngày trả, ghi "kênh - tên khách": đỏ = đang ở, xanh = sắp đến, vàng = đã trả, xanh sọc = chờ duyệt. Thanh xám = phòng đang sửa (vấn đề ở trạng thái Đang sửa). 👥 = đoàn (cùng tên khách, cùng ngày đến, nhiều phòng).
- Quản lý và lễ tân bấm hoặc **kéo ngang** trên các ô trống của một phòng để chọn khoảng ngày; thả ra là mở form đặt phòng đã điền sẵn phòng, ngày nhận, ngày trả. Bấm thanh màu để sửa. Buồng phòng chỉ xem.

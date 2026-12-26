# hotel-ops-ap
## Buồng phòng

- Tab **Buồng phòng**: danh sách phòng theo ngày; phòng cần dọn hiện màu đỏ.
- Quản lý hoặc lễ tân giao phòng cần dọn (bấm vào phòng, hoặc "Giao các phòng trả hôm đó" để giao mọi phòng có khách trả).
- Buồng phòng bấm **Bắt đầu dọn**, chụp ảnh từng khu vực, đủ số ảnh tối thiểu mới bấm **Hoàn thành**.
- Quản lý xem ảnh, bấm **Đạt** hoặc **Yêu cầu dọn lại** (ghi lý do).
- Khu vực cần chụp và số ảnh tối thiểu sửa trong Cài đặt (`config.cleanAreas`, `config.minPhotos`, mặc định 5).
- Dữ liệu: collection `cleaning`, id `<ngày>_<phòng>`; ảnh lưu bằng capability `assets` (chỉ Editor tải ảnh được), id ảnh nằm trong `photos[]`.

## Số công tơ điện

- Mỗi đặt phòng có ô số công tơ điện lúc nhận và lúc trả phòng (cho khách ở kiểu căn hộ). App tính kWh và tiền điện theo giá điện trong Cài đặt (`config.elecPrice`, mặc định 3.500đ/kWh; giá được lưu vào từng đặt phòng lúc tạo). Tiền điện được cộng vào doanh thu (như phí dịch vụ, không trừ hoa hồng OTA).

## Phí dịch vụ

- Mỗi đặt phòng có ô **Phí dịch vụ** (nhập tay: giặt ủi, đưa đón, thuê xe…). Phí này cộng vào doanh thu gộp và thực nhận, không bị trừ hoa hồng OTA, và không tính vào giá TB/đêm (ADR, RevPAR).

## Lịch phòng

- Tab **Lịch phòng**: mỗi dòng là một phòng, mỗi cột là một ngày trong tháng (cuối tuần tô xám, hôm nay có vạch đỏ).
- Mỗi đặt phòng là một thanh màu từ trưa ngày nhận đến trưa ngày trả, ghi "kênh - tên khách": đỏ = đang ở, xanh = sắp đến, vàng = đã trả, xanh sọc = chờ duyệt. Thanh xám = phòng đang sửa (vấn đề ở trạng thái Đang sửa). 👥 = đoàn (cùng tên khách, cùng ngày đến, nhiều phòng).
- Quản lý và lễ tân bấm hoặc **kéo ngang** trên các ô trống của một phòng để chọn khoảng ngày; thả ra là mở form đặt phòng đã điền sẵn phòng, ngày nhận, ngày trả. Bấm thanh màu để sửa. Buồng phòng chỉ xem.

## Nhận phòng / trả phòng

- Mỗi đặt phòng có `stay`: `booked` (đã đặt, chưa đến), `in` (đang ở), `out` (đã trả), `noshow` (không đến). Hủy vẫn là `status: cancelled`. Đặt phòng cũ không có `stay` và đã qua ngày trả được coi là đã trả.
- Bấm thanh trên Lịch phòng mở bảng thao tác: Nhận phòng (ghi số điện vào, đã thu tiền), Trả phòng (ghi số điện ra, phí dịch vụ phát sinh, đã thu đủ; tự giao Buồng phòng dọn hôm nay), Không đến, Hủy, Hoàn tác, Sửa chi tiết.
- Màu lịch theo trạng thái thật; viền cam = quá ngày đến chưa nhận phòng, hoặc quá hạn trả. Đầu lịch có danh sách chờ nhận phòng / chờ trả phòng.
- Thao tác nhận/trả của lễ tân không đẩy đặt phòng đã duyệt về "chờ duyệt".

## Theo ngày / Căn hộ theo tháng

- Đặt phòng có `kind`: `day` (mặc định: khách lẻ, OTA) hoặc `month` (căn hộ theo tháng). Chỉ căn hộ theo tháng mới hiện ô số công tơ, hỏi số điện lúc nhận/trả phòng và tính tiền điện vào doanh thu. Đặt phòng cũ không có `kind` nhưng có số công tơ được coi là căn hộ.

## Hôm nay, trạng thái phòng, thu tiền, hóa đơn tháng, khách lưu trú

- **Hôm nay** (tab đầu của lễ tân): khách đến / khách đi trong ngày với nút Nhận phòng, Trả phòng; sơ đồ phòng theo tầng; tiền chưa thu; tiền đã thu hôm nay theo hình thức (đối chiếu cuối ca); căn hộ cần chốt số điện và hóa đơn chưa đóng; khai báo lưu trú.
- **Trạng thái buồng phòng** `rooms.hk`: dirty / cleaning / clean / inspected (+ "Đang sửa" khi có sự cố đang sửa). Tự đổi: trả phòng → Bẩn; buồng phòng bắt đầu dọn → Đang dọn; dọn xong → Sạch chờ kiểm; quản lý duyệt ảnh Đạt → Đã kiểm; Dọn lại → Bẩn. Bấm ô phòng để đổi tay.
- **Thu tiền** `bookings.payments[]` {type deposit|pay|refund, amount, method, date, note, by, billId?}. Phải thu = tiền phòng + phí dịch vụ + tiền điện. `paid` tự cập nhật khi đã thu đủ. Phiếu thu xem / in / tải file HTML. Chỉ quản lý xóa được khoản thu.
- **Hóa đơn tháng (căn hộ)** `bookings.bills[]`: chốt số công tơ cuối kỳ, tiền thuê kỳ, điện, dịch vụ, hạn đóng; thu tiền theo hóa đơn; in / tải file.
- **Khách lưu trú** collection `guests` (họ tên, loại và số giấy tờ, quốc tịch, ngày sinh, giới tính, điện thoại, địa chỉ, ảnh giấy tờ); đặt phòng giữ `guestIds`. Nhận ra khách quay lại theo số giấy tờ. Xuất Excel khai báo lưu trú theo ngày, tách người Việt Nam / người nước ngoài.

## Trả phòng sớm / trễ
- Khi trả phòng khác ngày đặt, ngày trả tự đổi (ít nhất 1 đêm) và hộp trả phòng hiện ô **Tiền phòng** kèm gợi ý theo số đêm thực tế. Khách OTA không hoàn tiền thì giữ nguyên.
- Nếu khách đã trả nhiều hơn số phải thu, app báo **Thu thừa, cần hoàn** để ghi Hoàn tiền.

## Đã thu và công nợ tiền phòng
- Tab Doanh thu (quản lý) chia 5 mục bằng thẻ `rvNav`: Tổng doanh thu, Đã thu, Công nợ, Đơn đặt phòng, Các tháng sau. Bộ lọc kênh và ô tìm chỉ hiện ở mục Đơn đặt phòng; lễ tân chỉ thấy danh sách đơn.
- Tab **Doanh thu** (quản lý) có bảng theo kênh, tính cả đơn của khách **nhận phòng** trong tháng: Đã thu (gồm tiền cọc), Chưa thu của khách, Công nợ đối tác, Đối tác khách chưa đến. Bên dưới là danh sách khách đặt trực tiếp chưa đến với tiền cọc và phần còn lại.
- Booking.com và khách lẻ thu đủ khi nhận phòng (hộp Nhận phòng điền sẵn số phải thu). Trước khi khách đến, chỉ tiền cọc là đã thu, phần còn lại là **Chưa thu của khách** (tách khỏi công nợ đối tác). Khách đã đến thì tính đã thu đủ tiền phòng (`byRule`) kể cả khi mới ghi cọc, trừ căn hộ thuê tháng, đơn có hoàn tiền, và đơn có `bookings.owe` (số thu lúc nhận phòng ít hơn số còn thiếu, hoặc giá tăng khi trả phòng). Agoda, Trip.com, Expedia trả sau: khách chỉ phải trả dịch vụ tại quầy. Đổi theo từng kênh trong Cài đặt (`channels[].payout`: `checkin` | `debt`). Kênh "Khác" theo cột công nợ của ezCloud.
- Công nợ = tiền phòng trừ hoa hồng của đơn (`pct`), phát sinh khi khách nhận phòng. Nếu cột công nợ của ezCloud lớn hơn tiền phòng thì phần chênh trong phí dịch vụ cũng do đối tác trả và được cộng vào công nợ (`feeByOta`). Khoản lễ tân thu nhầm còn nằm trên ezCloud ghi ở `bookings.ezVoid` {card, note}: app trừ ra khỏi mọi số đã thu. Theo dõi theo **từng mã booking** (`ez.ota` hoặc `code` nhập tay; một mã có thể nhiều phòng), có số ngày chờ từ ngày trả phòng, quá 15 ngày báo đỏ (Agoda 45 ngày, `debtMax`). Bấm **Đã nhận tiền** ở từng mã; lưu ở `bookings.payout` {date, amount, by, at}. Không ghi được ngày nhận ở tương lai: tiền chưa về vẫn là công nợ. Nếu đối tác đã báo ngày trả, lưu ở `bookings.payoutDue` {date, note}: app hiện "dự kiến về" và chỉ báo đỏ khi qua ngày đó.
- Đoàn nhiều phòng trong ezCloud ghi tiền chung một phòng: nếu tổng đã thu đủ cho cả đoàn thì mọi phòng được coi là đã thu.

## Tài sản từng phòng
- Tab **Tài sản** (mọi vai trò): số món đang theo dõi, món đang hỏng, ô từng phòng, bảng theo loại tài sản. Bấm vào phòng để xem từng món và **Báo hỏng**. Chỉ quản lý thêm / sửa / xóa món, cho một phòng hoặc tất cả các phòng.
- Lưu ở `assets/<roomId>` {items:[{id, name, area, qty, cat, note}]}; phòng chưa có bản ghi dùng danh sách mặc định `ADEF`. Cùng một món ở các phòng có cùng `id`.
- Tình trạng không lưu riêng: món đang hỏng là món có `issues` chưa xong với `issues.asset` = id món. Sửa xong trong Bảo trì thì món tự về "Dùng tốt".
- Phiếu Kiểm tra phòng định kỳ gồm cả danh sách tài sản của phòng (bỏ qua món đã báo hỏng, để không ghi trùng).
- Số lần thay thế: mỗi lần thay là một bản ghi `swaps/<id>` {room, asset, date, qty, cost, note, by, issue?}. Ghi bằng nút **Thay mới**, hoặc tick "Đã thay món mới" khi bấm Sửa xong (id bản ghi = id báo hỏng).

## Số lượng ga, chăn, gối, đệm
- Trong tab **Buồng phòng**, nút **Số lượng ga, chăn, gối, đệm**: đang có, dùng tốt, hỏng chờ xử lý, loại bỏ và nhập mới theo tháng đang chọn, số cần có và số thiếu.
- `linens/<id>` {name, need, order, off?}: loại đồ. Mặc định `LDEF`: Ga giường, Bọc chăn, Vỏ gối, Đệm, Topper.
- `linlog/<id>` {lin, type, date, qty, room, reason, note, cost, ref?, exp?, by, created}. `type`: `count` kiểm kê, `in` nhập mới, `bad` báo hỏng, `fix` sửa được, `out` loại bỏ. `lin` = id loại đồ; `ref` = lần báo hỏng được xử lý; `exp` = khoản chi phí đi kèm.
- Đang có = lần kiểm kê gần nhất + nhập − loại sau đó. Chưa kiểm kê thì hiện "Chưa nhập". Ghi lùi ngày trước lần kiểm kê chỉ vào nhật ký, không đổi số đang có.
- Mọi vai trò có tab Buồng phòng đều báo hỏng được; chỉ quản lý nhập mới, loại bỏ, kiểm kê, sửa loại (ẩn trên giao diện).

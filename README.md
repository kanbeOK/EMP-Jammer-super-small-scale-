# 1. Chuẩn bị linh kiện
Bạn có thể tìm thấy hầu hết những thứ này trong các cửa hàng linh kiện điện tử hoặc tận dụng đồ cũ:

Bộ tăng áp: 1 module tăng áp DC-DC (loại dùng cho máy đánh lửa hoặc mạch vợt muỗi). Đầu vào 3.7V - 6V, đầu ra khoảng vài kV.

Tụ điện cao áp: 1 tụ gốm hoặc tụ kẹo (khoảng 471pF - 2nF / 2000V).

Dây đồng (Dây men): Đường kính khoảng 0.5mm - 1mm để quấn cuộn dây cảm ứng.

Nguồn: 1 viên pin Lithium 18650 (3.7V).

Công tắc: Loại nút nhấn nhả (Momentary switch).

# 2. Các bước thực hiện
Bước 1: Quấn cuộn dây phát
Đây là bộ phận phát ra xung.

Lấy một vật hình trụ đường kính khoảng 2cm (như nắp chai).

Quấn từ 15 đến 20 vòng dây đồng thật chặt và đều nhau.

Dùng băng dính hoặc keo nến cố định cuộn dây sao cho nó không bị bung ra. Cạo sạch lớp men cách điện ở hai đầu dây để hàn.

Bước 2: Lắp ráp mạch điện
Sơ đồ kết nối sẽ đi theo thứ tự:

Pin nối với Công tắc.

Công tắc nối với đầu vào của Module tăng áp.

Hai đầu ra của Module tăng áp nối song song với Tụ điện cao áp.

Tiếp tục nối hai đầu tụ điện đó vào hai đầu của Cuộn dây đồng đã quấn ở Bước 1.

Bước 3: Tạo khe hở đánh lửa - Tùy chọn
Nếu module tăng áp của bạn không có cơ chế ngắt nhịp, bạn có thể để một khoảng hở nhỏ (khoảng 1mm) giữa một đầu dây của tụ điện và cuộn dây. Khi điện áp đủ lớn, nó sẽ phóng tia lửa điện qua khe hở này, tạo ra sự biến thiên dòng điện cực nhanh để kích hoạt xung.

Lưu ý là nếu bấm lâu quá = cháy nhé giữ từ 1 đến 3s thôi 

# Làm lồng Faraday để chống EMP 
Cách 1: Hộp Faraday từ giấy bạc
Bọc thiết bị bằng một lớp vật liệu cách điện . Điều này cực kỳ quan trọng vì nếu điện thoại chạm vào kim loại, nó có thể đóng vai trò như một chiếc anten.

Bọc kín toàn bộ bằng ít nhất 3 lớp giấy bạc.

Quan trọng nhất: Phải đảm bảo không có bất kỳ khe hở nào. Chỉ cần một lỗ nhỏ, sóng điện từ (đặc biệt là sóng ngắn) có thể "lẻn" vào trong.

Cách 2: Thùng Faraday kiên cố (Dùng thùng kim loại)
Nếu bạn muốn bảo vệ các mạch Arduino hoặc linh kiện điện tử khỏi xung EMP mạnh:

Tìm một chiếc thùng sơn bằng kim loại hoặc hộp bánh thiếc có nắp đậy khít.

Lót toàn bộ mặt trong của thùng bằng carton hoặc xốp để cách điện hoàn toàn thiết bị với vỏ thùng.

Cho thiết bị vào trong và đóng nắp.

Dán kín mép nắp bằng băng dính kim loại (loại băng dính bạc dùng cho ống điều hòa) để đảm bảo độ dẫn điện liên tục giữa nắp và thân thùng.

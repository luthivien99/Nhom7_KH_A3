Phạm vi phụ trách: Khách hàng và hợp đồng cơ sở.
I. MỤC TIÊU VÀ PHẠM VI CÔNG VIỆC
1. Mục tiêu
Xây dựng nền tảng quản lý thông tin khách hàng và hợp đồng bảo hiểm; bảo đảm các lớp có thể được sử dụng thống nhất trong chương trình mô phỏng.
Vận dụng các kiến thức lập trình hướng đối tượng trong C++, gồm:
•	Đóng gói dữ liệu.
•	Lớp và đối tượng.
•	Tính kế thừa.
•	Tính đa hình.
•	Lớp trừu tượng và hàm thuần ảo.
2. Phạm vi phụ trách
•	Phân tích thông tin khách hàng và hợp đồng bảo hiểm.
•	Xây dựng lớp KhachHang.
•	Xây dựng lớp trừu tượng HopDongBaoHiem.
•	Xây dựng chức năng lapHopDong().
•	Kiểm tra tính hợp lệ của thông tin khách hàng và hợp đồng.
•	Kiểm tra mã khách hàng và mã hợp đồng bị trùng.
•	Kiểm thử và bàn giao các lớp cho thành viên phụ trách tích hợp.
II. PHÂN TÍCH YÊU CẦU VÀ THIẾT KẾ LỚP
1. Xây dựng lớp KhachHang
Mục đích: Lưu trữ và quản lý thông tin cá nhân của người tham gia bảo hiểm. Thông tin này được sử dụng khi lập hợp đồng, tính phí bảo hiểm và tra cứu hợp đồng.
1.1. Thuộc tính dự kiến
Thuộc tính	Kiểu dữ liệu	Ý nghĩa
maKH	string	Mã khách hàng
hoTen	string	Họ và tên khách hàng
tuoi	int	Tuổi khách hàng
ngheNghiep	string	Nghề nghiệp

1.2. Các phương thức cần xây dựng
Phương thức	Chức năng
KhachHang()	Khởi tạo đối tượng mặc định
KhachHang(...)	Khởi tạo đối tượng có tham số
nhapThongTin()	Nhập thông tin khách hàng
hienThiThongTin()	Hiển thị thông tin khách hàng
kiemTraHopLe()	Kiểm tra tính hợp lệ của thông tin
getMaKH()	Lấy mã khách hàng
getTuoi()	Lấy tuổi khách hàng
getNgheNghiep()	Lấy nghề nghiệp
Các getter khác	Lấy các thông tin thuộc tính cần thiết

1.3. Các điều kiện kiểm tra
•	Mã khách hàng không được để trống.
•	Họ tên không được để trống.
•	Tuổi phải là số nguyên dương.
•	Nghề nghiệp không được để trống.
•	Không cho phép mã khách hàng trùng với khách hàng đã tồn tại.
Kết quả cần đạt: Hoàn thành lớp KhachHang, có khả năng lưu trữ, nhập, hiển thị và kiểm tra thông tin khách hàng.
2. Xây dựng lớp HopDongBaoHiem
Mục đích: Đây là lớp cơ sở chứa các thuộc tính và phương thức chung của tất cả các loại hợp đồng bảo hiểm. Lớp được thiết kế là lớp trừu tượng để các lớp bảo hiểm cụ thể kế thừa và triển khai phương thức riêng.
2.1. Thuộc tính dự kiến
Thuộc tính	Kiểu dữ liệu	Ý nghĩa
maHopDong	string	Mã hợp đồng
khachHang	KhachHang	Thông tin khách hàng
ngayBatDau	string	Ngày bắt đầu hợp đồng
ngayKetThuc	string	Ngày kết thúc hợp đồng
hanMucBaoHiem	double	Hạn mức bảo hiểm
phiBaoHiem	double	Phí bảo hiểm

Các thuộc tính được đóng gói bằng private hoặc protected tùy theo cách thiết kế thống nhất của nhóm.
2.2. Các phương thức cần xây dựng
Phương thức	Chức năng
HopDongBaoHiem(...)	Hàm khởi tạo hợp đồng
nhapThongTin()	Nhập thông tin hợp đồng
hienThiThongTin()	Hiển thị hợp đồng
kiemTraHopLe()	Kiểm tra dữ liệu hợp đồng
conHieuLuc(...)	Kiểm tra thời hạn hợp đồng
getMaHopDong()	Lấy mã hợp đồng
getKhachHang()	Lấy thông tin khách hàng
getHanMucBaoHiem()	Lấy hạn mức bảo hiểm
getPhiBaoHiem()	Lấy phí bảo hiểm

2.3. Các hàm thuần ảo
Theo yêu cầu đề bài, lớp HopDongBaoHiem cần khai báo ba phương thức thuần ảo:
•	tinhPhi(): Tính phí bảo hiểm.
•	mucBoiThuongToiDa(): Xác định mức bồi thường tối đa.
•	kiemTraDieuKien(...): Kiểm tra điều kiện được bảo hiểm.
Các phương thức được khai báo trong lớp cơ sở và do các lớp bảo hiểm cụ thể kế thừa, cài đặt.
2.4. Điều kiện kiểm tra hợp đồng
•	Mã hợp đồng không được để trống.
•	Khách hàng phải tồn tại và có thông tin hợp lệ.
•	Ngày bắt đầu và ngày kết thúc phải hợp lệ.
•	Ngày kết thúc phải sau ngày bắt đầu.
•	Hạn mức bảo hiểm phải lớn hơn 0.
•	Phí bảo hiểm không được âm.
•	Mã hợp đồng không được trùng với hợp đồng đã tồn tại.
Kết quả cần đạt: Hoàn thành lớp trừu tượng HopDongBaoHiem, có đầy đủ thuộc tính chung, phương thức xử lý thông tin và các hàm thuần ảo phục vụ tính kế thừa, đa hình.
III. XÂY DỰNG CHỨC NĂNG LẬP HỢP ĐỒNG
1. Tên chức năng
lapHopDong()
2. Mục đích
Cho phép người dùng nhập thông tin khách hàng và lập hợp đồng bảo hiểm mới. Đảm bảo thông tin đầu vào hợp lệ trước khi chuyển hợp đồng sang bộ phận quản lý và tạo hợp đồng cụ thể.
3. Quy trình thực hiện
1.	Tiếp nhận yêu cầu lập hợp đồng: Người dùng chọn chức năng lập hợp đồng từ menu; chương trình yêu cầu nhập thông tin khách hàng.
2.	Nhập thông tin khách hàng: Nhập mã khách hàng, họ tên, tuổi và nghề nghiệp.
3.	Kiểm tra thông tin khách hàng: Kiểm tra trường bắt buộc, tuổi hợp lệ và mã khách hàng trùng; nếu không hợp lệ thì thông báo và yêu cầu nhập lại.
4.	Nhập thông tin hợp đồng: Nhập mã hợp đồng, ngày bắt đầu, ngày kết thúc và hạn mức bảo hiểm.
5.	Kiểm tra thông tin hợp đồng: Kiểm tra mã trùng, thời hạn và hạn mức; nếu không hợp lệ thì thông báo và yêu cầu nhập lại.
6.	Chọn loại bảo hiểm và chuyển dữ liệu: Chuyển thông tin hợp lệ đến HopDongFactory do TV4 phụ trách; Factory tạo đối tượng thuộc loại bảo hiểm tương ứng; TV4 tiếp nhận và quản lý hợp đồng trong danh sách.
7.	Thông báo kết quả: Nếu thành công, thông báo mã hợp đồng và thông tin cơ bản; nếu thất bại, thông báo nguyên nhân cụ thể.
4. Kết quả cần đạt
Hoàn thành quy trình nhập, kiểm tra và chuyển thông tin hợp đồng hợp lệ cho hệ thống quản lý hợp đồng.
IV. THIẾT KẾ KIỂM TRA DỮ LIỆU
TV1 cần xây dựng và kiểm thử các trường hợp sau:
STT	Trường hợp kiểm thử	Kết quả mong đợi
1	Nhập đầy đủ thông tin hợp lệ	Chấp nhận
2	Bỏ trống mã khách hàng	Báo lỗi
3	Bỏ trống họ tên	Báo lỗi
4	Nhập tuổi bằng 0 hoặc số âm	Báo lỗi
5	Nhập tuổi bằng chữ	Yêu cầu nhập lại
6	Nhập mã khách hàng đã tồn tại	Báo trùng mã
7	Nhập mã hợp đồng đã tồn tại	Báo trùng mã
8	Ngày kết thúc trước ngày bắt đầu	Báo lỗi
9	Hạn mức bảo hiểm bằng 0 hoặc âm	Báo lỗi
10	Nhập hạn mức bằng chữ	Yêu cầu nhập lại
11	Dữ liệu hợp đồng đầy đủ và hợp lệ	Chuyển sang tạo hợp đồng

V. PHÂN CÔNG FILE VÀ SẢN PHẨM BÀN GIAO
STT	Tên file	Nội dung
1	KhachHang.h	Khai báo lớp KhachHang
2	KhachHang.cpp	Cài đặt phương thức lớp KhachHang
3	HopDongBaoHiem.h	Khai báo lớp HopDongBaoHiem
4	HopDongBaoHiem.cpp	Cài đặt phương thức lớp HopDongBaoHiem
5	TV1_Test.cpp	Chương trình kiểm thử riêng phần TV1

Sản phẩm bàn giao gồm: mã nguồn hai lớp; chức năng nhập, hiển thị và kiểm tra thông tin; chức năng lập hợp đồng và kiểm tra mã trùng; kết quả kiểm thử; tài liệu mô tả thuộc tính, phương thức và cách sử dụng các lớp.
VI. KẾ HOẠCH PHỐI HỢP VỚI CÁC THÀNH VIÊN
Thành viên	Nội dung cần phối hợp
TV2	Cung cấp tuổi, nghề nghiệp và hạn mức bảo hiểm để tính phí.
TV3	Cung cấp thông tin hợp đồng, thời hạn và hạn mức để xét duyệt bồi thường.
TV4	Thống nhất cách tạo đối tượng hợp đồng qua HopDongFactory và lưu vào danh sách.
TV5	Thống nhất cách gọi chức năng lập hợp đồng từ menu và tích hợp chương trình.

Nguyên tắc phối hợp:
8.	Thống nhất tên lớp, thuộc tính, kiểu dữ liệu và chữ ký hàm trước khi lập trình.
9.	Không tự ý thay đổi tên thuộc tính hoặc phương thức đã thống nhất.
10.	Các thành viên sử dụng chung kiểu dữ liệu và quy ước đặt tên.
11.	TV1 bàn giao file .h và .cpp để các thành viên khác sử dụng.
12.	Khi phát hiện lỗi liên quan đến lớp cơ sở, thông báo cho các thành viên đang sử dụng lớp đó.
VII. TIẾN ĐỘ THỰC HIỆN DỰ KIẾN
Giai đoạn	Nội dung công việc	Sản phẩm
1	Phân tích yêu cầu, thống nhất thiết kế lớp với nhóm	Bản thiết kế lớp
2	Xây dựng lớp KhachHang	KhachHang.h, KhachHang.cpp
3	Xây dựng lớp HopDongBaoHiem	HopDongBaoHiem.h, HopDongBaoHiem.cpp
4	Xây dựng chức năng lập hợp đồng và kiểm tra dữ liệu	lapHopDong()
5	Kiểm thử các trường hợp dữ liệu	Bảng kết quả kiểm thử
6	Tích hợp, sửa lỗi và bàn giao	Mã nguồn hoàn chỉnh của TV1

VIII. TIÊU CHÍ ĐÁNH GIÁ HOÀN THÀNH
13.	Xây dựng đầy đủ hai lớp KhachHang và HopDongBaoHiem.
14.	Lớp HopDongBaoHiem được thiết kế là lớp trừu tượng.
15.	Khai báo đầy đủ ba hàm thuần ảo theo yêu cầu.
16.	Các thuộc tính được đóng gói hợp lý.
17.	Nhập và hiển thị thông tin chính xác.
18.	Kiểm tra được dữ liệu đầu vào và mã trùng.
19.	Chức năng lập hợp đồng thực hiện đúng quy trình.
20.	Các lớp có thể được sử dụng bởi các thành viên khác khi tích hợp chương trình.
21.	Mã nguồn biên dịch được, không có lỗi và có kết quả kiểm thử.


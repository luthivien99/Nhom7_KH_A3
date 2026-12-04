KẾ HOẠCH THỰC HIỆN – THÀNH VIÊN 5
Đề tài 17: Bảo hiểm (mô phỏng): Tính phí và bồi thường.
Nhiệm vụ phụ trách: Quản lý công ty bảo hiểm và tích hợp hệ thống.
1. Mục tiêu thực hiện
Xây dựng lớp quản lý công ty bảo hiểm, quản lý danh sách hợp đồng và yêu cầu bồi thường; xây dựng chức năng tra cứu, thống kê và điều khiển chương trình. Đồng thời, liên kết các lớp và chức năng của các thành viên để tạo thành một chương trình hoàn chỉnh.
2. Nội dung thực hiện
•	Xây dựng lớp CongTyBaoHiem.
•	Quản lý danh sách hợp đồng bảo hiểm và danh sách yêu cầu bồi thường.
•	Xây dựng chức năng tìm kiếm, tra cứu và hiển thị thông tin hợp đồng theo mã.
•	Xây dựng chức năng thống kê tổng phí bảo hiểm đã thu và tổng số tiền bồi thường đã chi trả.
•	Xây dựng các hàm kiểm tra dữ liệu nhập và xử lý các trường hợp nhập sai kiểu dữ liệu, nhập rỗng hoặc ngoài phạm vi cho phép.
•	Xây dựng menu chức năng dạng lặp, cho phép người dùng lựa chọn chức năng và thoát chương trình.
•	Xây dựng hàm main() để gọi và điều hướng các chức năng tương ứng.
•	Phối hợp với các thành viên để tích hợp mã nguồn, kiểm thử và sửa lỗi chương trình.
3. Dự kiến thiết kế lớp và các hàm chức năng
3.1. Lớp phụ trách
Xây dựng lớp CongTyBaoHiem có nhiệm vụ quản lý dữ liệu và điều phối các hoạt động của hệ thống bảo hiểm.
3.2. Các thuộc tính dự kiến
•	dsHopDong: Lưu trữ danh sách các hợp đồng bảo hiểm.
•	dsYeuCau: Lưu trữ danh sách các yêu cầu bồi thường.
3.3. Các phương thức phụ trách
•	timHopDong(): Tìm kiếm hợp đồng theo mã hợp đồng.
•	traCuuHopDong(): Tra cứu và hiển thị thông tin hợp đồng.
•	thongKe(): Thống kê tổng phí bảo hiểm đã thu và tổng tiền bồi thường đã chi.
•	hienThiMenu(): Hiển thị danh sách các chức năng của chương trình.
3.4. Các hàm hỗ trợ
•	nhapSoNguyen(): Nhập và kiểm tra dữ liệu kiểu số nguyên.
•	nhapSoTien(): Nhập và kiểm tra dữ liệu số tiền.
•	nhapChuoi(): Nhập và kiểm tra dữ liệu kiểu chuỗi.
•	main(): Khởi tạo đối tượng, điều hướng và kết nối các chức năng của chương trình.
3.5. Dự kiến xây dựng menu
1.	Lập hợp đồng bảo hiểm.
2.	Chọn công thức tính phí.
3.	Nộp yêu cầu bồi thường.
4.	Xét duyệt yêu cầu bồi thường.
5.	Tra cứu hợp đồng.
6.	Thống kê phí thu, tiền chi.
7.	Thoát chương trình.
Thành viên 5 trực tiếp xây dựng chức năng số 5, số 6, menu điều khiển và chức năng thoát. Các chức năng còn lại được liên kết với mã nguồn do những thành viên khác phụ trách.
4. Kiến thức lập trình dự kiến vận dụng
•	Lớp và đối tượng trong C++.
•	Tính đóng gói trong quản lý dữ liệu.
•	Tính đa hình thông qua quản lý các đối tượng bảo hiểm bằng lớp cha.
•	Vector và con trỏ trong quản lý danh sách đối tượng.
•	Cấu trúc vòng lặp và rẽ nhánh.
•	Kiểm tra dữ liệu nhập và xử lý lỗi.
•	Tổ chức và liên kết mã nguồn giữa các lớp.
5. Kế hoạch triển khai
•	Bước 1: Phân tích yêu cầu và xác định các chức năng phụ trách.
•	Bước 2: Thiết kế lớp CongTyBaoHiem, xác định các thuộc tính và phương thức.
•	Bước 3: Xây dựng chức năng quản lý danh sách hợp đồng và yêu cầu bồi thường.
•	Bước 4: Xây dựng chức năng tra cứu hợp đồng và thống kê phí thu, tiền chi.
•	Bước 5: Xây dựng các hàm kiểm tra nhập liệu, menu và hàm main().
•	Bước 6: Phối hợp tích hợp mã nguồn của các thành viên.
•	Bước 7: Kiểm thử các chức năng, phát hiện và sửa lỗi chương trình.
•	Bước 8: Hoàn thiện báo cáo và chuẩn bị nội dung thuyết trình phần nhiệm vụ phụ trách.
6. Kết quả dự kiến đạt được
•	Hoàn thành lớp CongTyBaoHiem.
•	Quản lý được danh sách hợp đồng và yêu cầu bồi thường.
•	Tra cứu được thông tin hợp đồng theo mã.
•	Thống kê chính xác tổng phí bảo hiểm đã thu và tổng tiền bồi thường đã chi trả.
•	Xây dựng menu đầy đủ chức năng, hoạt động ổn định và xử lý được dữ liệu nhập không hợp lệ.
•	Tích hợp các thành phần thành một chương trình hoàn chỉnh, đáp ứng yêu cầu đề bài.
•	Hoàn thành báo cáo và nội dung thuyết trình tương ứng với nhiệm vụ được giao.


I. Mục tiêu thực hiện
- Xây dựng chức năng tính phí bảo hiểm dựa trên các yếu tố: độ tuổi khách hàng, mức độ rủi ro và thời hạn hợp đồng.
- Áp dụng mẫu thiết kế Strategy để xây dựng các công thức tính phí linh hoạt.
- Áp dụng mẫu thiết kế Factory để tạo các đối tượng hợp đồng bảo hiểm phù hợp với loại bảo hiểm được lựa chọn.
- Xây dựng chức năng cho phép người dùng lựa chọn công thức tính phí và áp dụng công thức vào hợp đồng.
- Đảm bảo các lớp và phương thức được xây dựng thống nhất với các thành viên khác để thuận tiện cho việc tích hợp chương trình.
II. Nội dung công việc cụ thể
1. Phân tích và xây dựng bảng hệ số tính phí
- Phân tích các yếu tố ảnh hưởng đến phí bảo hiểm: tuổi khách hàng, mức độ rủi ro và thời hạn hợp đồng.
- Xây dựng bảng hệ số tương ứng với từng yếu tố.
- Xác định công thức tính phí cơ sở và cách áp dụng các hệ số.
- Thống nhất bảng hệ số và quy tắc tính phí với các thành viên trong nhóm trước khi lập trình.
2. Xây dựng các lớp tính phí theo mẫu Strategy
Xây dựng lớp trừu tượng CongThucPhi làm giao diện chung cho các công thức tính phí.
Xây dựng 3 lớp kế thừa:
- PhiTheoTuoi: Tính phí dựa trên độ tuổi của khách hàng thông qua getTuoi().
- PhiTheoRuiRo: Tính phí dựa trên mức độ rủi ro của khách hàng thông qua getMucRuiRo().
- PhiTheoThoiHan: Tính phí dựa trên thời hạn hợp đồng (số năm).
Các lớp sử dụng chung phương thức:
double tinhPhi(double phiCoSo, const KhachHang& kh, int thoiHan) const
3. Xây dựng lớp HopDongFactory theo mẫu Factory
- Xây dựng lớp HopDongFactory để tạo đối tượng hợp đồng bảo hiểm.
- Xây dựng phương thức taoHopDong(LoaiBaoHiem loai) trả về đối tượng hợp đồng phù hợp với loại bảo hiểm được lựa chọn.
- Hỗ trợ tạo đúng các loại hợp đồng: bảo hiểm nhân thọ, bảo hiểm sức khỏe, bảo hiểm sức khỏe cao cấp và bảo hiểm xe cơ giới.
- Sau khi tạo đối tượng, dữ liệu hợp đồng được nhập thông qua phương thức nhap().
4. Xây dựng chức năng lựa chọn công thức tính phí
Xây dựng phương thức:
void CongTyBaoHiem::chonCongThucTinhPhi()
Chức năng thực hiện:
- Hiển thị danh sách hợp đồng chưa được thu phí.
- Cho phép người dùng lựa chọn hợp đồng cần tính phí.
- Hiển thị các công thức tính phí để người dùng lựa chọn.
- Tạo đối tượng Strategy tương ứng và gắn vào hợp đồng bằng setCongThucPhi(...).
- Tính phí bảo hiểm theo công thức đã chọn.
- Xác nhận thu phí một lần bằng ghiNhanThuPhi().
- Không cho phép thay đổi công thức tính phí sau khi hợp đồng đã được thu phí.
5. Kiểm thử và hoàn thiện chương trình
- Kiểm tra kết quả của cả 3 công thức tính phí.
- Kiểm tra việc lựa chọn và tạo đúng loại hợp đồng bằng Factory.
- Kiểm tra việc gắn công thức tính phí vào hợp đồng.
- Kiểm tra trường hợp hợp đồng đã thu phí không được thu phí lần thứ hai.
- Kiểm tra các trường hợp nhập dữ liệu không hợp lệ.
- Sửa lỗi trong phần code do mình phụ trách và phối hợp với các thành viên để tích hợp chương trình.
III. Các lớp và file cần xây dựng
Thành phần	            Nhiệm vụ
CongThucPhi	            Lớp Strategy trừu tượng
PhiTheoTuoi            	Tính phí theo tuổi
PhiTheoRuiRo  	        Tính phí theo rủi ro
PhiTheoThoiHan	        Tính phí theo thời hạn
HopDongFactory        	Tạo đối tượng hợp đồng
ChonCongThucPhi.cpp    	Triển khai chức năng lựa chọn công thức tính phí
Các phương thức quan trọng:
- tinhPhi(...): Tính phí theo từng chiến lược.
- taoHopDong(...): Tạo hợp đồng theo loại bảo hiểm.
- chonCongThucTinhPhi(): Lựa chọn và áp dụng công thức tính phí.
IV. Kế hoạch thực hiện theo từng giai đoạn
Giai đoạn	Công việc thực hiện
1. Phân tích	Tìm hiểu nghiệp vụ tính phí và tạo hợp đồng
2. Xây dựng quy tắc	Xây dựng bảng hệ số và công thức tính phí
3. Thiết kế	Thiết kế các lớp Strategy và Factory
4. Lập trình	Xây dựng các lớp và chức năng tính phí, tạo hợp đồng
5. Kiểm thử	Kiểm tra 3 công thức tính phí và chức năng Factory
6. Tích hợp	Phối hợp ghép code với các thành viên trong nhóm
7. Báo cáo	Viết nội dung công thức phí, bảng hệ số, Strategy, Factory và mã nguồn
8. Slide	Thiết kế slide trình bày phần tính phí và mẫu thiết kế
9. Bảo vệ	Trình bày, giải thích code và demo chức năng được giao
V. Sản phẩm cần hoàn thành
1. Bảng hệ số và công thức tính phí bảo hiểm.
2. Bộ lớp CongThucPhi, PhiTheoTuoi, PhiTheoRuiRo, PhiTheoThoiHan.
3. Lớp HopDongFactory thực hiện tạo hợp đồng.
4. Chức năng chonCongThucTinhPhi() hoạt động hoàn chỉnh.
5. File mã nguồn .h, .cpp theo quy ước chung của nhóm.
6. Nội dung báo cáo, slide thuyết trình và kết quả kiểm thử phần việc phụ trách.
VI. Phối hợp với các thành viên khác
- TV1: Phối hợp sử dụng lớp KhachHang, HopDongBaoHiem; thống nhất phương thức nhập hợp đồng và gắn công thức tính phí.
- TV2: Phối hợp với các lớp bảo hiểm để Factory có thể tạo đúng đối tượng hợp đồng của từng loại bảo hiểm.
- TV4: Đảm bảo phí bảo hiểm được ghi nhận chính xác để phục vụ quy trình xét duyệt bồi thường.
- TV5: Phối hợp tích hợp các lớp, khai báo hàm trong CongTyBaoHiem.h và kết nối chức năng tính phí với menu chương trình.
Lưu ý: TV3 chịu trách nhiệm triển khai Strategy, Factory và chức năng lựa chọn công thức tính phí; không tự ý thay đổi tên lớp, kiểu dữ liệu hoặc chữ ký phương thức đã được cả nhóm thống nhất.

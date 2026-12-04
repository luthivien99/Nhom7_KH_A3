1. Mục tiêu và nhiệm vụ chính
- Xây dựng lớp YeuCauBoiThuong.
- Xây dựng chức năng nộp yêu cầu bồi thường.
- Kiểm tra hợp đồng còn hiệu lực hay không.
- Kiểm tra sự kiện yêu cầu có thuộc phạm vi bảo hiểm không.
- Tính số tiền bồi thường được chi trả.
- Cập nhật trạng thái yêu cầu và hạn mức bồi thường còn lại.
- Ngăn chặn việc chi trả trùng cho cùng một yêu cầu.
2. Kế hoạch thực hiện theo từng giai đoạn
Giai đoạn Công việc cụ thể Kết quả cần đạt
1) Phân tích Tìm hiểu quy trình yêu cầu bồi thường bảo hiểm. Xác định thông tin cần có của một yêu cầu. Xác định được các nghiệp vụ cần xây dựng.
2) Xây dựng quy tắc Xác định điều kiện hợp đồng hợp lệ, phạm vi bảo hiểm, hạn mức chi trả và trạng thái yêu cầu. Có bộ quy tắc xét duyệt rõ ràng.
3) Thiết kế Thiết kế lớp YeuCauBoiThuong, thuộc tính và các phương thức xử lý. Vẽ lưu đồ quy trình bồi thường. Hoàn thành thiết kế lớp và lưu đồ.
4) Lập trình Cài đặt chức năng nộp yêu cầu, xét duyệt và tính tiền bồi thường. Hoàn thành chương trình xử lý bồi thường.
5) Kiểm thử Kiểm tra các trường hợp hợp lệ, không hợp lệ, vượt hạn mức và yêu cầu trùng. Có kết quả kiểm thử từng trường hợp.
6) Tích hợp Phối hợp với TV5 để kết nối chức năng bồi thường vào hệ thống chung. Chức năng hoạt động trong chương trình hoàn chỉnh.
7) Viết báo cáo Trình bày quy trình, thiết kế lớp, thuật toán và mã nguồn. Hoàn thành phần báo cáo TV4.
8) Làm slide Chuẩn bị nội dung về quy trình nộp và xét duyệt bồi thường. Hoàn thành slide thuyết trình.
9) Bảo vệ Trình bày chức năng, giải thích code và chạy chương trình minh họa. Có thể giải thích và bảo vệ phần phụ trách.
3. Thiết kế lớp YeuCauBoiThuong
3.1. Các thuộc tính dự kiến
- Thuộc tính Kiểu dữ liệu Ý nghĩa
+ maYeuCau string: Mã yêu cầu bồi thường
+ maHopDong string: Mã hợp đồng bảo hiểm
+ noiDungSuCo string: Nội dung sự cố
+ soTienYeuCau double: Số tiền khách hàng yêu cầu
+ soTienDuocDuyet double: Số tiền được duyệt
+ trangThai string: Trạng thái yêu cầu
+ lyDoTuChoi string: Lý do từ chối nếu có
3.2. Các phương thức chính
Phương thức Chức năng
+ nopYeuCauBoiThuong(): Tiếp nhận yêu cầu bồi thường từ khách hàng.
+ xetDuyet(): Kiểm tra điều kiện và quyết định duyệt hoặc từ chối.
+ tinhTienBoiThuong(): Tính số tiền bồi thường được chi trả.
Đây là ba phương thức chính được giao trong bảng phân chia lớp và hàm C++ ở trang 2 của tài liệu nhóm.
3.3. Quy trình xử lý bồi thường
Bắt đầu
Khách hàng nộp yêu cầu bồi thường
Kiểm tra thông tin hợp đồng
Hợp đồng còn hiệu lực và sự cố thuộc phạm vi bảo hiểm?
Có
Kiểm tra hạn mức và yêu cầu trùng
Tính tiền bồi thường
Duyệt và cập nhật hạn mức
Không
Từ chối yêu cầu và ghi lý do
Kết thúc
4. Nguyên tắc xử lý nghiệp vụ
- TV4 cần thống nhất với các thành viên khác về những quy tắc sau:
+ Kiểm tra hiệu lực: Hợp đồng phải còn thời hạn bảo hiểm tại thời điểm xảy ra sự cố.
+ Kiểm tra phạm vi: Sự cố phải thuộc phạm vi được bảo hiểm.
+ Kiểm tra hạn mức: Số tiền chi trả không vượt quá hạn mức bồi thường còn lại.
+ Kiểm tra trùng lặp: Một yêu cầu đã được chi trả không được tiếp tục chi trả lần nữa.
+ Cập nhật trạng thái: Yêu cầu phải có trạng thái rõ ràng như Chờ duyệt, Đã duyệt, Từ chối, Đã chi trả.
5. Thuật toán tính tiền bồi thường
Có thể sử dụng công thức mô phỏng đơn giản:
T=\min(Y,H,C)
Trong đó:
T : Số tiền được bồi thường.
Y : Số tiền khách hàng yêu cầu.
H : Hạn mức bồi thường còn lại.
C : Mức bồi thường tối đa của loại bảo hiểm.
Ví dụ:
Khách hàng yêu cầu bồi thường 20.000.000 đồng, trong khi:
- Hạn mức còn lại: 15.000.000 đồng.
- Mức bồi thường tối đa: 18.000.000 đồng.
Số tiền được chi trả:
T=\min(20,15,18)=15\text{ triệu đồng}
Sau khi chi trả, hạn mức còn lại được cập nhật:
Hmới = Hcũ - T
6. Kế hoạch kiểm thử chương trình
TV4 cần tự xây dựng các tình huống kiểm thử sau:
STT Trường hợp kiểm thử Kết quả mong đợi
1) Nộp yêu cầu với hợp đồng hợp lệ: Tiếp nhận yêu cầu
2) Hợp đồng đã hết hạn: Từ chối
3) Sự cố không thuộc phạm vi bảo hiểm: Từ chối
4) Số tiền yêu cầu thấp hơn hạn mức: Duyệt theo số tiền yêu cầu
5) Số tiền yêu cầu vượt hạn mức: Chỉ duyệt trong hạn mức cho phép
6) Hạn mức còn lại bằng 0: Không được chi trả
7) Mã yêu cầu bị trùng: Không tiếp nhận yêu cầu trùng
8) Yêu cầu đã được chi trả: Không cho phép chi trả lần nữa
7. Phân chia nội dung báo cáo và thuyết trình
Theo trang 4 của tài liệu phân công, TV4 chịu trách nhiệm viết phần quy trình nộp yêu cầu, xét duyệt, tính tiền bồi thường; tổng hợp bảng kiểm thử và chuẩn bị slide nghiệp vụ bồi thường.
Nội dung báo cáo cá nhân:
- Giới thiệu chức năng bồi thường bảo hiểm.
- Phân tích quy trình nộp yêu cầu.
- Thiết kế lớp YeuCauBoiThuong.
- Trình bày các phương thức xử lý.
- Thuật toán xét duyệt và tính tiền bồi thường.
- Kết quả kiểm thử.
- Một số kết quả chạy chương trình minh họa.
Nội dung slide đề xuất (4–5 slide):
- Slide 1: Giới thiệu nghiệp vụ bồi thường.
- Slide 2: Quy trình nộp yêu cầu và xét duyệt.
- Slide 3: Thiết kế lớp YeuCauBoiThuong.
- Slide 4: Thuật toán tính tiền bồi thường.
- Slide 5: Kết quả chạy chương trình và kiểm thử.
8. Phối hợp với các thành viên khác
Thành viên Nội dung cần phối hợp
TV1 Lấy thông tin hợp đồng, mã hợp đồng, thời hạn bảo hiểm.
TV2 Lấy phạm vi bảo hiểm và mức bồi thường tối đa của từng loại bảo hiểm.
TV3 Tiếp nhận thông tin hợp đồng đã được tạo để xử lý yêu cầu bồi thường.
TV5 Kết nối chức năng bồi thường vào hệ thống, quản lý danh sách yêu cầu và thống kê tiền chi trả.

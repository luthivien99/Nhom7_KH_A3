# KẾ HOẠCH THỰC HIỆN CÔNG VIỆC – TV2
**Đề tài:** Chủ đề 17 – Bảo hiểm (mô phỏng): Tính phí và bồi thường.

## I. Mục tiêu và phạm vi công việc

TV2 phụ trách phân tích, thiết kế và xây dựng 4 lớp bảo hiểm:
1. `BaoHiemNhanTho`
2. `BaoHiemSucKhoe`
3. `BaoHiemSucKhoeCaoCap`
4. `BaoHiemXeCoGioi`

Các lớp được xây dựng dựa trên lớp cơ sở `HopDongBaoHiem` do TV1 phụ trách. Nhiệm vụ chính là thể hiện tính kế thừa, tính đa hình thông qua việc ghi đè các phương thức ảo:

- `tinhPhi()`
- `mucBoiThuongToiDa()`
- `kiemTraDieuKien(...)`

**Sản phẩm cần hoàn thành:** Mã nguồn 4 lớp bảo hiểm, sơ đồ kế thừa, bảng mô tả thuộc tính và phương thức, kết quả kiểm thử, nội dung báo cáo và slide thuyết trình.

## II. Kế hoạch thực hiện theo từng giai đoạn

### Giai đoạn 1. Phân tích yêu cầu

- Đọc và phân tích các yêu cầu liên quan đến 4 loại bảo hiểm.
- Xác định đặc điểm, quyền lợi, hạn mức bồi thường và điều kiện bảo hiểm của từng loại.
- Xác định những thuộc tính được kế thừa từ `HopDongBaoHiem`.
- Xác định những thuộc tính riêng của từng loại bảo hiểm.
- Thống nhất với TV1 về thuộc tính và chữ ký các phương thức của lớp cha.
- Thống nhất với TV3 về cách nhận kết quả từ công thức tính phí Strategy.

**Kết quả:** Bảng phân tích 4 loại bảo hiểm và danh sách thuộc tính, phương thức cần xây dựng.

### Giai đoạn 2. Thiết kế các lớp bảo hiểm

Xây dựng cây kế thừa theo thiết kế nhóm đã thống nhất:

```text
       HopDongBaoHiem
              |
       BaoHiemNhanTho
              |
       BaoHiemSucKhoe
              |
     BaoHiemSucKhoeCaoCap

       HopDongBaoHiem
              |
       BaoHiemXeCoGioi
```

Thiết kế trách nhiệm của từng lớp:

**1. BaoHiemNhanTho**
- Kế thừa từ `HopDongBaoHiem`.
- Đại diện cho hợp đồng bảo hiểm nhân thọ.
- Xây dựng cách tính phí và hạn mức bồi thường riêng.
- Kiểm tra điều kiện đối với sự kiện tử vong theo quy tắc mô phỏng.

**2. BaoHiemSucKhoe**
- Kế thừa từ `BaoHiemNhanTho` theo thiết kế của nhóm.
- Đại diện cho bảo hiểm sức khỏe thông thường.
- Bổ sung quyền lợi nhập viện, điều trị.
- Ghi đè các phương thức cần thiết để thể hiện đặc điểm riêng.

**3. BaoHiemSucKhoeCaoCap**
- Kế thừa từ `BaoHiemSucKhoe`.
- Đại diện cho gói bảo hiểm sức khỏe cao cấp.
- Có hạn mức và phạm vi quyền lợi cao hơn gói thông thường theo hệ số giả định của nhóm.
- Có thể bổ sung quyền lợi phẫu thuật.

**4. BaoHiemXeCoGioi**
- Kế thừa trực tiếp từ `HopDongBaoHiem`.
- Đại diện cho bảo hiểm xe cơ giới.
- Bổ sung thông tin xe như biển số, loại xe, giá trị xe.
- Xây dựng quy tắc bồi thường đối với va chạm và hư hỏng xe.

### Giai đoạn 3. Lập trình C++

- Tạo các file `.h` và `.cpp` tương ứng cho 4 lớp.
- Xây dựng hàm tạo, hàm hủy và các phương thức cần thiết.
- Sử dụng danh sách khởi tạo để gọi hàm tạo lớp cha.
- Sử dụng `override` khi ghi đè phương thức ảo.
- Khai báo thuộc tính `private` hoặc `protected` phù hợp.
- Đảm bảo hàm hủy của lớp cha là hàm hủy ảo.
- Kiểm tra khả năng gọi phương thức thông qua con trỏ lớp cơ sở.

Các phương thức cần triển khai:

| Phương thức | Nhiệm vụ |
|---|---|
| `tinhPhi()` | Tính phí theo quy tắc của từng loại bảo hiểm |
| `mucBoiThuongToiDa()` | Xác định hạn mức bồi thường |
| `kiemTraDieuKien(...)` | Kiểm tra sự kiện có thuộc phạm vi bảo hiểm không |

Lưu ý: Công thức tính phí cụ thể phải phối hợp với TV3 vì TV3 phụ trách Strategy và bảng hệ số. TV2 tập trung xác định đặc điểm riêng của từng loại hợp đồng.

### Giai đoạn 4. Kiểm thử các lớp

Tiến hành kiểm thử độc lập từng lớp:

- Kiểm tra khởi tạo đối tượng của từng loại bảo hiểm.
- Kiểm tra tính phí với dữ liệu đầu vào hợp lệ.
- Kiểm tra hạn mức bồi thường.
- Kiểm tra sự kiện được bảo hiểm và không được bảo hiểm.
- Kiểm tra trường hợp hợp đồng hết hiệu lực.
- Kiểm tra ghi đè phương thức và đa hình qua con trỏ lớp cha.
- Kiểm tra các trường hợp dữ liệu không hợp lệ.

Sau khi kiểm thử riêng, phối hợp với TV4 và TV5 để chạy thử toàn bộ chương trình.

### Giai đoạn 5. Tích hợp chương trình

- Gửi các file `.h`, `.cpp` cho TV5 và nhóm.
- Phối hợp với TV1 để thống nhất cấu trúc lớp cơ sở.
- Phối hợp với TV3 để kết nối công thức tính phí.
- Phối hợp với TV4 để kiểm tra điều kiện bồi thường và hạn mức.
- Sửa lỗi phát sinh khi ghép các lớp vào chương trình chính.
- Chạy thử quy trình lập hợp đồng, tính phí, nộp yêu cầu và xét duyệt.

### Giai đoạn 6. Viết báo cáo

TV2 phụ trách các nội dung:

- Phân tích 4 loại bảo hiểm.
- Thiết kế các lớp bảo hiểm.
- Sơ đồ kế thừa và giải thích quan hệ kế thừa.
- Phân tích tính đa hình thông qua phương thức ghi đè.
- Trích dẫn và giải thích đoạn mã nguồn tiêu biểu.
- Trình bày kết quả kiểm thử các lớp.

### Giai đoạn 7. Chuẩn bị slide và thuyết trình

- Thiết kế slide giới thiệu 4 loại bảo hiểm.
- Trình bày sơ đồ cây kế thừa.
- Giải thích tính kế thừa và đa hình trong chương trình.
- Minh họa đoạn code sử dụng `virtual`, `override`.
- Chuẩn bị ví dụ chạy chương trình và trả lời câu hỏi về thiết kế lớp.

## III. Sản phẩm bàn giao

1. Bốn lớp bảo hiểm hoàn chỉnh.
2. Các file mã nguồn `.h` và `.cpp`.
3. Sơ đồ UML và cây kế thừa.
4. Bảng thuộc tính, phương thức của từng lớp.
5. Bảng kiểm thử và kết quả chạy thử.
6. Nội dung báo cáo phần TV2.
7. Slide và nội dung thuyết trình phần kế thừa, đa hình.

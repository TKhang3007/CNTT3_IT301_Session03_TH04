# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng     |     Dữ liệu nhập (kiểu) |               Kết quả in ra khi hợp lệ                                  |               Thông báo trong các bẫy       |
 1 (2 cách xem)         String                  Hiển thị bảng theo thứ tự ban đầu hoặc doanh số giảm dần                    Hiển thị không còn nhân viên
 2 (2 thao tác)         String                  Cập nhật doanh số hoặc xóa nhân viên                                        Hiển thị lỗi mã nhân viên không tồn tại, số sai, doanh số, 
                                                                                                                        ngưỡng KPI không phải số nguyên dương: đúng thông báo trong docstring
 3                      String                  Hiển thị nhân viên có doanh số cao nhất và thấp nhất                        Hiển thị doanh số bằng nhau
 4 (2 thống kê)         String                  Hiển thị số nhân viên đạt KPI hoặc doanh số trung bình                      Hiển thị không có nhân viên đạt KPI
Menu chính, menu phụ    String                  Chuyển đến chức năng tương ứng hoặc thông báo lỗi                           Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5

## 2. Luồng chương trình
Khởi tạo danh sách gồm 5 nhân viên mẫu
Hiển thị menu chính
Người dùng chọn chức năng
    Nếu chọn 1:
        Hiển thị menu xem bảng
        Chọn xem theo thứ tự ban đầu hoặc xếp hạng
        In danh sách nhân viên

    Nếu chọn 2:
        Hiển thị menu cập nhật
        Chọn cộng doanh số hoặc xóa nhân viên
        Kiểm tra dữ liệu nhập vào
        Nếu hợp lệ thì thực hiện cập nhật
        Nếu không hợp lệ thì thông báo lỗi

    Nếu chọn 3:
        Tìm nhân viên có doanh số cao nhất và thấp nhất
        Hiển thị kết quả

    Nếu chọn 4:
        Chọn đếm nhân viên đạt KPI hoặc tính trung bình
        Thực hiện thống kê và hiển thị kết quả

    Nếu chọn 5:
        Kết thúc chương trình
Nếu chưa thoát thì quay lại menu chính
## 3. Xếp hạng: sort() hay sorted()
- sort(): Sắp xếp trực tiếp danh sách ban đầu, làm thay đổi
thứ tự của danh sách
- sorted(): Tạo ra một danh sách mới đã được sắp xếp,
không làm thay đổi danh sách ban đầu

Trong bài này em chọn sorted() vì yêu cầu của đề là khi
xem bảng xếp hạng thì không được thay đổi thứ tự của
bảng doanh số gốc

Độ phức tạp thời gian của hai cách sắp xếp trong trường
hợp trung bình là O(n log n)

sorted() cần thêm bộ nhớ O(n) để tạo danh sách mới,
còn sort() sắp xếp trực tiếp trên danh sách ban đầu
và không cần tạo thêm một danh sách mới
## 4. Cao nhất và thấp nhất trong một lượt

| Cách                      |           Big-O thời gian         |           Bộ nhớ phụ                |
 Một lượt duyệt                         O(n)	                                O(1)
 Sắp xếp rồi lấy đầu, cuối              O(n log n)	                O(n) nếu dùng sorted()

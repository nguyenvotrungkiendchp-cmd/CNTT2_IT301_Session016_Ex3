# phân tích và thiết kế đơn thuốc an khang
## 1 input / output
| chức năng | dữ liệu nhập | kết quả hợp lệ | thông báo trong các bẫy |
| tạo đơn | số điện thoại chuỗi và chuỗi thuốc cách nhau dấu phẩy | trả về mã đơn mới dạng DTxxxx và in đã tạo đơn | số điện thoại sai báo số điện thoại phải gồm 10 chữ số bắt đầu bằng 0 dòng thuốc sai dạng báo dòng thuốc sai dạng kèm phần sai thuốc lặp báo thuốc lặp trong đơn kèm mã thuốc và không tăng mã đơn |
| tra cứu danh sách đơn | số điện thoại chuỗi và chọn 1 | in danh sách mã đơn theo thứ tự tạo | khách chưa có đơn hoặc đã hủy hết đơn báo khách kèm số điện thoại chưa có đơn |
| tra cứu thuốc mua nhiều nhất | số điện thoại chuỗi và chọn 2 | in mã thuốc và tổng số lượng cao nhất nếu bằng nhau lấy thuốc xuất hiện trước | khách chưa có đơn hoặc đã hủy hết đơn báo khách kèm số điện thoại chưa có đơn |
| hủy đơn | mã đơn chuỗi | xóa đơn khỏi sổ trả về số điện thoại và in đã hủy đơn của khách | mã đơn không có hoặc đã hủy rồi báo không có đơn kèm mã đơn |
| thoát | chọn 4 | in số đơn đang lưu và tạm biệt rồi dừng vòng lặp | chọn ngoài 1 đến 4 báo lựa chọn không hợp lệ vui lòng nhập số từ 1 đến 4 |
## 2 luồng chương trình
- bước 1 gọi `make_book` để tạo sổ mẫu gồm 3 đơn đầu tiên và đặt `next` bằng 4
- bước 2 lặp vô hạn in menu chính và đọc lựa chọn từ người dùng
- bước 3 nếu chọn 1 thì đọc số điện thoại và chuỗi thuốc rồi gọi `add_order` nếu hợp lệ thì in mã đơn mới nếu lỗi thì in dòng lỗi và quay lại menu
- bước 4 nếu chọn 2 thì đọc số điện thoại và lựa chọn phụ nếu chọn 1 thì gọi `orders_of` nếu chọn 2 thì gọi `top_medicine` nếu sai lựa chọn phụ thì báo không hợp lệ
- bước 5 nếu chọn 3 thì đọc mã đơn rồi gọi `cancel_order` nếu có đơn thì xóa khỏi cả `orders` và `by_phone` nếu danh sách đơn của khách rỗng thì xóa luôn khóa số điện thoại đó
- bước 6 nếu chọn 4 thì in tổng số đơn đang có trong `orders` rồi thoát vòng lặp
## 3 hai dict sau từng thao tác
| thao tác | orders | by_phone |
| khởi tạo từ make_book | có 3 đơn DT0001 của 0912345678 với PARA x2 VITC x1 và DT0002 của 0987654321 với AMOX x1 và DT0003 của 0912345678 với VITC x3 | 0912345678 giữ list DT0001 DT0003 còn 0987654321 giữ list DT0002 |
| chọn 2 tra 0912345678 mục 1 | giữ nguyên 3 đơn như cũ | giữ nguyên không đổi |
| chọn 2 tra 0912345678 mục 2 | giữ nguyên 3 đơn như cũ | giữ nguyên không đổi |
| chọn 1 tạo đơn lỗi lặp PARA | không thêm đơn mới và `next` vẫn giữ là 4 | giữ nguyên không đổi |
| chọn 1 tạo đơn lỗi AMOX 2 | không thêm đơn mới và `next` vẫn giữ là 4 | giữ nguyên không đổi |
## 4 thời điểm tạo mã đơn và big-o tra theo khách
- tạo mã đơn sau khi đã kiểm tra xong dữ liệu vì nếu tạo mã và tăng `next` trước khi kiểm tra thì khi gặp đơn lỗi mã đơn bị nhảy cóc làm đứt quãng thứ tự DTxxxx
- big-o của tra đơn theo khách dùng dict `by_phone` là `O(1)` để lấy thẳng danh sách mã đơn của số điện thoại đó không phụ thuộc tổng số đơn `N` của cả chuỗi nhà thuốc
- so với cách cũ duyệt hết list toàn bộ đơn tốn `O(N)` thì cách dùng dict nhanh hơn rất nhiều khi có 30000 đơn và 3000 lần tra liên tiếp

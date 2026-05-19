Khi kiểu trả về của method là String, Spring MVC sẽ ghi thẳng chuỗi đó
vào response body mà không qua Jackson — tức là không có bước chuyển đổi sang JSON.
Vấn đề là movies.toString() không tạo ra JSON. Vì class Movie không override toString(),
Java dùng mặc định từ Object, trả về dạng ClassName@hashCode. Khi gọi toString() 
trên một List, nó gom tất cả lại thành [Movie@3a1b2c3d, Movie@4f2e1a0b]
đây là thứ client nhận được, không phải JSON.
Để sửa, đổi kiểu trả về thành List<Movie> và bỏ .toString().
Lúc này Spring nhận ra đây là object, tự gọi Jackson để serialize 
thành JSON đúng chuẩn, và thêm getter cho các field để Jackson có thể đọc được giá trị.
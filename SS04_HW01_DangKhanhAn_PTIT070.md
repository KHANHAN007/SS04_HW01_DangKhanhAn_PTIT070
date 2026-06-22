# BÀI 1: Phân tích & Lựa chọn

## Thực hành thiết kế prompt tối ưu hóa mã nguồn

## Đáp án lựa chọn

**Phương án B**

## Phân tích lý do lựa chọn

Phương án B là prompt tối ưu nhất vì mô tả rõ ràng yêu cầu refactor và có đầy đủ 5 thành phần quan trọng của một prompt hiệu quả.

* **Vai trò:** Prompt yêu cầu AI đóng vai trò là **Java Senior Developer**. Điều này giúp AI trả lời theo hướng chuyên nghiệp, ưu tiên Clean Code và khả năng bảo trì.
* **Mục tiêu:** Mục tiêu được nêu cụ thể là tái cấu trúc logic `if-else` lồng nhau trong class `DiscountService`.
* **Ngữ cảnh:** Prompt cho biết đoạn code hiện tại có nhiều điều kiện lồng nhau phức tạp và cần chuyển sang cách viết dễ đọc hơn.
* **Ràng buộc:** Prompt yêu cầu dùng **guard clauses / return sớm**, giữ nguyên logic nghiệp vụ, không thay đổi kiểu dữ liệu đầu vào/đầu ra và sử dụng Java 11.
* **Định dạng:** Prompt yêu cầu kết quả là khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt.

Nhờ các thông tin trên, AI có thể hiểu chính xác cần refactor theo hướng nào mà không làm sai nghiệp vụ tính chiết khấu ban đầu.

## Phân tích các phương án còn lại

### Phương án A

Phương án A quá chung chung vì chỉ yêu cầu “code đẹp hơn”. Prompt này không nói rõ cần dùng guard clauses, không yêu cầu giữ nguyên logic nghiệp vụ và cũng không quy định định dạng đầu ra. Kết quả là AI có thể tự ý thay đổi cấu trúc hoặc chỉnh sửa logic tính chiết khấu không đúng yêu cầu.

### Phương án C

Phương án C có nhắc đến việc bỏ bớt `if-else`, nhưng lại yêu cầu sử dụng **Java Stream API**. Đây không phải lựa chọn phù hợp vì bài toán này là xử lý logic điều kiện nghiệp vụ, không phải thao tác trên tập hợp dữ liệu. Việc ép dùng Stream API có thể làm code khó hiểu hơn, không đúng mục tiêu guard clauses và có nguy cơ làm sai logic tính chiết khấu ban đầu.

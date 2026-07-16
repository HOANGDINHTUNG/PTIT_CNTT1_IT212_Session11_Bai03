# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Lý do thất bại của cách tiếp cận "giao phó AI tìm lỗi mù" (Blind Debugging)

- Việc dùng Prompt _"Tìm lỗi và sửa code giúp tôi"_ mà không cung cấp Business Rule (Luật nghiệp vụ) sẽ khiến AI hoạt động ở khía cạnh **Phân tích Cú pháp (Syntax Analysis)** thay vì phân tích ngữ nghĩa (Semantic).
- Vì biểu thức `if (order.getTotalAmount() > 500000)` hoàn toàn đúng đắn xét về mặt ngữ pháp ngôn ngữ lập trình Java (code biên dịch thành công, không báo lỗi đỏ trong IDE), AI mặc định đoạn mã này đang hoạt động tốt.
- Do thiếu Context đối chiếu từ BA (đơn hàng >= 500K mới được freeship), AI không có căn cứ nào để biết rằng dấu `>` đang thiếu đi dấu `=` (để trở thành `>=`), dẫn đến việc nó bỏ qua lỗi nghiệp vụ nghiêm trọng này và trích xuất giải pháp vô ích (thường là cố gắng sử dụng toán tử 3 ngôi (Ternary operator) để rút gọn cấu trúc if-else một cách máy móc).

## 2. Prompt nâng cao để phân tích hàm và Refactoring

````markdown
Đóng vai Senior Software Engineer trong dự án TechShop.
Nhiệm vụ: Tìm lỗi logic nghiệp vụ (Logic Bug) ẩn trong hàm kiểm tra điều kiện Freeship dưới đây, sửa lại lỗi đó và tiến hành tái cấu trúc (Refactor) hàm theo tiêu chuẩn Clean Code.
Ngữ cảnh: Khách hàng đang khiếu nại rằng tính năng Freeship thu phí sai đối với một số đơn hàng lẽ ra được miễn phí.
Ràng buộc:

- Đối chiếu kỹ với Luật nghiệp vụ (Business Rule) của dự án: "Đơn hàng phải đạt mức tổng giá trị từ 500.000 VNĐ trở lên (>= 500_000) mới được hệ thống xét duyệt freeship".
- Bắt buộc phải chỉ ra và sửa lại lỗi sai toán tử logic (nếu có) để khớp với nghiệp vụ.
- Refactor bỏ cấu trúc if-else rườm rà dư thừa, tinh gọn toàn bộ thân hàm thành chỉ một câu lệnh `return` trả về giá trị boolean trực tiếp.
  Định dạng: Trả về một khối lệnh duy nhất chứa mã nguồn Java sửa lỗi và đã tái cấu trúc xong (sử dụng ```java block), đừng giải thích bằng chữ bên ngoài. Đoạn code cần sửa:
  [Dán code check freeship hiện tại vào đây]
````

## 3. Kết quả AI sinh ra từ Prompt nâng cao

```java
    /**
     * Trả về kết quả đánh giá xem đơn hàng này có đủ tiêu chuẩn để áp dụng Freeship không.
     * Quy tắc nghiệp vụ ưu tiên (Business Rule): Yêu cầu đơn hàng >= 500.000 VND.
     *
     * @param order Đối tượng hóa đơn thực tại.
     * @return boolean Trả về true nếu đạt điều kiện freeship, ngược lại false.
     */
    public boolean isEligibleForFreeship(Order order) {
        // Validation safety null object check.
        // Đã sửa lỗi toán tử (>) thành (>=) theo Business Rule và refactor bằng cách gom đánh giá boolean vào return.
        return order != null && order.getTotalAmount() >= 500000;
    }
```

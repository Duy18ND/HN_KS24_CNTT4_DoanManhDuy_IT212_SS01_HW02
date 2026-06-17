# BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

### 1. Nội dung Prompt sau khi tối ưu

```text
Hãy phân tích ngắn gọn các điều kiện rẽ nhánh và ý nghĩa giá trị đầu ra của hàm Java `checkLevel` dưới đây. Vui lòng giải thích trực tiếp vào logic phân loại hạng thành viên thay vì giải thích cú pháp cơ bản.
```

### 2. Đoạn phản hồi nhận được từ AI sau khi chạy thử prompt đã tối ưu

```text
Hàm `checkLevel` thực hiện phân loại hạng thành viên của khách hàng dựa trên tham số điểm số (`points`). Logic rẽ nhánh hoạt động như sau:

- **Điều kiện rẽ nhánh:** + Nếu khách hàng đạt từ 1000 điểm trở lên (`points >= 1000`), khối lệnh `if` được thực thi và hàm lập tức trả về chuỗi `"VIP"`.
  + Nếu khách hàng có dưới 1000 điểm, chương trình bỏ qua khối `if` và đi tới dòng lệnh cuối cùng, trả về chuỗi mặc định là `"Standard"`.

- **Ý nghĩa đầu ra:** Kết quả trả về là một chuỗi văn bản (String) quy định rõ cấp bậc hiện tại của khách hàng ("VIP" hoặc "Standard"), giúp các module nghiệp vụ khác trong hệ thống biết để áp dụng các chính sách ưu đãi tương ứng.
```

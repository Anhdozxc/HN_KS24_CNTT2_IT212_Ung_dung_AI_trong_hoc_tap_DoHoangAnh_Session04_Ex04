# BÀI TẬP 4: Phân tích và Lựa chọn

## Kỹ thuật Prompt lặp tối ưu hóa thuật toán

---

## 1. Đáp án lựa chọn

**Chọn phương án B.**

> "Hàm fib đệ quy trên có độ phức tạp O(2^N), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long."

---

## 2. Lý do phương án B là tối ưu nhất

Phương án B thể hiện đúng kỹ thuật **Iterative Prompting**: dựa trực tiếp trên đầu ra AI đã sinh ở lượt trước, chỉ rõ vấn đề hiệu năng và đưa ra yêu cầu chỉnh sửa cụ thể.

- **Xác định đúng nguyên nhân:** Hàm đệ quy cổ điển gọi lặp lại nhiều lần các giá trị Fibonacci đã tính, làm độ phức tạp thời gian tăng theo cấp số mũ `O(2^N)`.
- **Nêu rõ tình huống lỗi:** Với `n = 50`, số lượng lời gọi đệ quy rất lớn nên chương trình có thể chạy chậm hoặc bị treo.
- **Chỉ định hướng giải quyết:** Yêu cầu dùng Dynamic Programming với hai lựa chọn phù hợp là Tabulation hoặc Memoization.
- **Đưa ra chỉ tiêu kỹ thuật rõ ràng:** Thời gian cần giảm về `O(N)`; bộ nhớ được phép là `O(1)` hoặc `O(N)`.
- **Giữ ràng buộc tương thích:** Yêu cầu bảo toàn kiểu trả về `long`, tránh làm thay đổi giao diện của hàm cũ.

Nhờ đầy đủ vấn đề, kỹ thuật cần dùng, mục tiêu độ phức tạp và ràng buộc kiểu dữ liệu, AI có thể sinh ra lời giải chính xác và dễ kiểm chứng.

---

## 3. Phân tích nhược điểm của các phương án còn lại

### Phương án A

> "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

Phương án A chỉ mô tả chung chung rằng chương trình chạy chậm. Prompt không nêu nguyên nhân là đệ quy lặp lại, không yêu cầu Dynamic Programming, không đặt mục tiêu độ phức tạp và không quy định kiểu dữ liệu trả về. Vì vậy, AI có thể đề xuất giải pháp không phù hợp hoặc vẫn giữ cách đệ quy chưa tối ưu.

### Phương án C

> "Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

Phương án C chọn sai hướng tối ưu. Vấn đề chính không nằm ở việc thiếu chạy song song mà nằm ở số lượng lời gọi đệ quy trùng lặp rất lớn. Dùng `Stream API` hoặc `parallel` không loại bỏ được bản chất `O(2^N)` của thuật toán đệ quy cổ điển, đồng thời còn tăng độ phức tạp mã nguồn và chi phí quản lý luồng. Dynamic Programming mới là giải pháp phù hợp để giảm số phép tính lặp.

---

## 4. Mã nguồn tham khảo sau khi AI tối ưu

```java
public class Fibonacci {

    public static long fib(int n) {
        if (n < 0) {
            throw new IllegalArgumentException("n phai lon hon hoac bang 0");
        }

        if (n <= 1) {
            return n;
        }

        long previous = 0;
        long current = 1;

        for (int i = 2; i <= n; i++) {
            long next = previous + current;
            previous = current;
            current = next;
        }

        return current;
    }
}
```

Đoạn mã trên sử dụng Tabulation với hai biến lưu hai giá trị Fibonacci gần nhất. Thuật toán chỉ duyệt từ `2` đến `n`, do đó có độ phức tạp thời gian `O(N)` và độ phức tạp không gian `O(1)`.

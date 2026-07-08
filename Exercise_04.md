# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp và tối ưu - Iterative Prompting)

**Họ và tên:** Lu Nhựt Đình
**Mã sinh viên:** N24DTCN022

## 1. Đáp án lựa chọn
**Phương án C:** Giữ nguyên phiên chat cũ, phản hồi trực tiếp cho AI bằng cách chỉ rõ điểm chưa tối ưu (vòng lặp chạy đến n-1 quá chậm) và đưa ra chỉ dẫn bổ sung (yêu cầu sửa vòng lặp chỉ chạy đến căn bậc hai của n).

## 2. Phân tích sự tối ưu của Phương án C (Iterative Prompting)
Phương án C thể hiện chính xác tư duy và quy trình cốt lõi của **Kỹ thuật Prompt lặp (Iterative Prompting)**. Quy trình này bao gồm 3 bước liên hoàn:
- **Đánh giá (Evaluate):** Người học nhận ra rằng dù code chạy đúng logic cơ bản nhưng hiệu năng lại kém (độ phức tạp $O(n)$).
- **Nhận diện lỗi (Identify):** Xác định chính xác "nút thắt cổ chai" nằm ở điều kiện dừng của vòng lặp `for (int i = 2; i < n; i++)`.
- **Tinh chỉnh (Refine):** Phản hồi trực tiếp yêu cầu AI thay đổi giới hạn vòng lặp thành `Math.sqrt(n)`. Việc giữ nguyên phiên chat là cực kỳ quan trọng để AI **kế thừa ngữ cảnh (Context)** của đoạn code cũ, từ đó nó chỉ tập trung sửa phần chưa tối ưu mà không phải tạo lại code từ đầu hay hỏi lại các yêu cầu trước đó.

## 3. Phân tích điểm yếu của các phương án còn lại
- **Phương án A (Bỏ cuộc và tự code):**
  - Không tận dụng được công cụ. Mô hình AI không phải lúc nào cũng đưa ra đáp án hoàn hảo 100% ngay lần đầu tiên. Việc bỏ cuộc ngay khi AI trả về kết quả chưa tối ưu chứng tỏ người dùng chưa làm chủ được vai trò "người hướng dẫn" (Prompt Engineer).
- **Phương án B (Mở chat mới và viết hoa prompt cũ):**
  - Việc mở phiên chat mới làm **mất hoàn toàn ngữ cảnh** của đoạn hội thoại cũ. 
  - Thay đổi định dạng văn bản (viết hoa) mà không thay đổi bản chất thông tin đầu vào (không cung cấp thêm điều kiện giới hạn vòng lặp) là một hành động vô nghĩa với LLMs (Mô hình ngôn ngữ lớn). Nếu thông tin truyền vào vẫn như cũ, AI nhiều khả năng sẽ lặp lại chính xác thuật toán $O(n)$ chậm chạp kia.

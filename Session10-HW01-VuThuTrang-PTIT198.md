Dưới đây là bài làm có thể nộp dưới dạng **Markdown**.

\# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

\#\# Đáp án lựa chọn  
\*\*Chọn: Phương án B\*\*

\> Khởi tạo workspace trong Antigravity (version 1.23+), index toàn bộ thư mục Guai-api và sử dụng prompt yêu cầu AI phân tích toàn bộ luồng Checkout Flow để sinh tài liệu SRS.

\---

\# Lý do lựa chọn phương án B

Phương án B là tối ưu nhất vì tận dụng đúng sức mạnh của công cụ được học trong Session 10\.

\#\#\# 1\. AI có đầy đủ ngữ cảnh (Full Project Context)

\- Antigravity index toàn bộ source code của dự án.  
\- AI không chỉ đọc từng file riêng lẻ mà còn hiểu:  
  \- Controller  
  \- Service  
  \- Repository  
  \- Entity  
  \- Security Filter  
  \- JWT Authentication  
  \- Dependency Injection  
\- Có khả năng lần theo toàn bộ luồng xử lý từ API cho tới Database.

\=\> Không bị thiếu thông tin khi phân tích nghiệp vụ.

\---

\#\#\# 2\. Hiểu được luồng nghiệp vụ xuyên nhiều lớp

Checkout Flow không nằm trong một file duy nhất.

Ví dụ:

\`\`\`  
CheckoutController  
        ↓  
CheckoutService  
        ↓  
CartService  
        ↓  
ProductRepository  
        ↓  
PaymentService  
        ↓  
OrderRepository  
        ↓  
JWT Filter  
\`\`\`

Antigravity có thể tự động truy vết các lời gọi hàm (Call Graph) giữa nhiều class.

Điều này rất phù hợp khi viết tài liệu SRS.

\---

\#\#\# 3\. Sinh tài liệu ở mức nghiệp vụ thay vì giải thích code

Prompt yêu cầu:

\> "Act as a System Analyst..."

AI sẽ chuyển từ:

\- code

thành

\- Use Case  
\- Preconditions  
\- Main Flow  
\- Exceptions

Đây chính là mục tiêu của tài liệu SRS.

\---

\#\#\# 4\. Giảm thời gian đọc mã nguồn

Thay vì:

\- mở hàng chục file  
\- đọc từng method  
\- tự ghép logic

AI tự tổng hợp toàn bộ.

Tiết kiệm rất nhiều thời gian đối với dự án lớn.

\---

\#\#\# 5\. Giảm nguy cơ bỏ sót logic

Ví dụ:

\- JWT Filter  
\- Validation  
\- Transaction  
\- Exception Handler  
\- Repository

đều có thể ảnh hưởng đến Checkout Flow.

Antigravity sẽ tìm được toàn bộ các thành phần liên quan.

\---

\# Phân tích phương án A

\#\# Mô tả

Mở từng file trong VSCode và dùng GitHub Copilot Chat giải thích từng đoạn code.

\#\# Ưu điểm

\- Có thể giải thích chi tiết từng method.  
\- Phù hợp để học code.  
\- Tích hợp ngay trong IDE.

\---

\#\# Hạn chế

\#\#\# 1\. Context rất nhỏ

Copilot chủ yếu nhìn:

\- file hiện tại  
\- đoạn code được chọn

không hiểu đầy đủ toàn bộ project.

\---

\#\#\# 2\. Người dùng phải tự ghép logic

Ví dụ phải tự nối:

\`\`\`  
Controller

↓

Service

↓

Repository

↓

Security

↓

Exception  
\`\`\`

Điều này rất dễ sai.

\---

\#\#\# 3\. Dễ bỏ sót nghiệp vụ

Nếu quên mở:

\- JWT Filter  
\- Validation  
\- Utility  
\- Config

thì tài liệu SRS sẽ thiếu.

\---

\#\#\# 4\. Không phù hợp với dự án lớn

Nếu project có:

\- 200 class  
\- 500 service  
\- hàng nghìn method

thì việc mở từng file là rất mất thời gian.

\---

\# Phân tích phương án C

\#\# Mô tả

Copy 5 file Java vào ChatGPT/Gemini để yêu cầu viết tài liệu SRS.

\---

\#\# Ưu điểm

\- Thực hiện đơn giản.  
\- Không cần cài đặt công cụ.  
\- AI vẫn có thể sinh tài liệu khá tốt nếu dữ liệu đầy đủ.

\---

\#\# Hạn chế

\#\#\# 1\. Context Loss (mất ngữ cảnh)

Đây là nhược điểm lớn nhất.

AI chỉ thấy đúng những file được copy.

Không biết còn:

\- class khác  
\- interface khác  
\- repository khác  
\- security khác

liên quan hay không.

\---

\#\#\# 2\. Có nguy cơ thiếu file

Nếu quên copy:

\- PaymentService  
\- JWT Filter  
\- Exception Handler

thì AI sẽ hiểu sai toàn bộ Checkout Flow.

\---

\#\#\# 3\. Giới hạn độ dài ngữ cảnh

Các mô hình AI đều có giới hạn context window.

Project lớn thường vượt quá giới hạn nên phải:

\- cắt bớt  
\- chia nhỏ

\=\> làm mất thông tin.

\---

\#\#\# 4\. Không cập nhật theo dự án

Mỗi lần code thay đổi đều phải:

\- copy lại  
\- dán lại

rất mất thời gian.

\---

\# So sánh ba phương án

| Tiêu chí | A \- Copilot | B \- Antigravity | C \- ChatGPT/Gemini |  
|-----------|-------------|-----------------|--------------------|  
| Hiểu toàn bộ project | ❌ | ✅ | ⚠️ |  
| Theo dõi luồng nhiều class | ⚠️ | ✅ | ⚠️ |  
| Sinh tài liệu SRS | ⚠️ | ✅ | ✅ |  
| Nguy cơ Context Loss | Cao | Thấp | Rất cao |  
| Phù hợp dự án lớn | ❌ | ✅ | ❌ |  
| Tốc độ hoàn thành | Trung bình | Nhanh nhất | Trung bình |

\---

\# Kết luận

\*\*Đáp án: Phương án B\*\*

\*\*Lý do:\*\*

\- Antigravity index toàn bộ dự án nên AI có đầy đủ ngữ cảnh.  
\- Có khả năng truy vết luồng xử lý xuyên suốt từ Controller đến Service, Repository và Security Filter.  
\- Tự động tổng hợp thành tài liệu SRS theo đúng định dạng yêu cầu (Pre-conditions, Main Flow, Exceptions).  
\- Giảm đáng kể nguy cơ mất ngữ cảnh (Context Loss), hạn chế bỏ sót nghiệp vụ và phù hợp với các dự án có quy mô lớn.

Ngược lại:

\- \*\*Phương án A\*\* chỉ phân tích từng file riêng lẻ, người dùng phải tự tổng hợp nên dễ bỏ sót logic.  
\- \*\*Phương án C\*\* phụ thuộc vào các file được sao chép thủ công, dễ xảy ra thất thoát ngữ cảnh và không phản ánh đầy đủ toàn bộ hệ thống.


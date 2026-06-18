# BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

## Đáp án lựa chọn

**Phương án B**

## Phân tích tại sao phương án B tối ưu nhất

Phương án B áp dụng đầy đủ và rõ ràng 5 thành phần cốt lõi của một prompt chất lượng cao gồm: **Role, Goal, Context, Constraint, Format**. Nhờ đó AI có đủ thông tin để sinh mã nguồn chính xác ngay từ lần đầu tiên.

### 1. Role (Vai trò)

> "Hãy đóng vai trò là một Java Developer chuyên nghiệp."

AI được định hướng rõ ràng về vai trò cần đảm nhận. Điều này giúp AI lựa chọn cách thiết kế mã nguồn, đặt tên biến, tổ chức lớp và áp dụng các thực hành phù hợp với lập trình viên Java chuyên nghiệp.

### 2. Goal (Mục tiêu)

> "Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."

Prompt xác định chính xác sản phẩm cần tạo là class `UserService` và chức năng chính là `registerUser`, tránh việc AI tạo thừa hoặc hiểu sai yêu cầu.

### 3. Context (Bối cảnh)

> "Dự án sử dụng Spring Boot 3.x và Java 17."

Thông tin này giúp AI sinh mã nguồn tương thích với phiên bản công nghệ đang sử dụng, tránh việc dùng API cũ hoặc các cú pháp không phù hợp.

### 4. Constraint (Ràng buộc)

> "Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."

Đây là các quy tắc nghiệp vụ bắt buộc. AI được hướng dẫn chính xác cách kiểm tra email, cách xử lý lỗi và yêu cầu bảo mật mật khẩu, từ đó giảm nguy cơ sinh mã nguồn sai logic.

### 5. Format (Định dạng đầu ra)

> "Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."

Prompt quy định rõ hình thức trả lời nên AI sẽ tạo kết quả đúng mong muốn thay vì chỉ giải thích bằng văn bản hoặc đưa ra mã nguồn thiếu chú thích.

### Kết luận

Phương án B cung cấp đầy đủ vai trò, mục tiêu, bối cảnh, ràng buộc và định dạng đầu ra. Đây là prompt có chất lượng cao nhất và có khả năng tạo ra kết quả chính xác ngay từ lần đầu tiên.

---

## Tại sao phương án A chưa đạt chuẩn

**Prompt A:**

> "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

### Thành phần còn thiếu

* **Role:** Không xác định AI đóng vai trò gì.
* **Context:** Không nêu phiên bản Java 17 hay Spring Boot 3.x.
* **Constraint:** Không chỉ rõ phải dùng `userRepository.existsByEmail()` hay ném `DuplicateEmailException`.
* **Format:** Không yêu cầu định dạng hoặc chú thích.

### Hệ quả

AI có thể:

* Tự tạo cách kiểm tra email khác.
* Dùng Exception khác.
* Sinh mã nguồn không tương thích phiên bản dự án.
* Không có chú thích hoặc giải thích theo yêu cầu.

---

## Tại sao phương án C chưa đạt chuẩn

**Prompt C:**

> "Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

### Thành phần còn thiếu

* **Role:** Không xác định vai trò chuyên gia Java.
* **Context:** Không có Java 17, Spring Boot 3.x.
* **Constraint:** Thiếu yêu cầu mã hóa mật khẩu bằng `PasswordEncoder`.
* **Format:** Chỉ yêu cầu code Java nhưng không yêu cầu chú thích chi tiết.

### Hệ quả

AI có thể:

* Bỏ qua bước mã hóa mật khẩu.
* Tạo mã nguồn không đúng chuẩn bảo mật.
* Thiếu giải thích logic.
* Sinh mã nguồn theo phong cách khác với kiến trúc dự án mong muốn.

### Kết luận

Phương án C tốt hơn A ở chỗ đã có một phần ràng buộc nghiệp vụ, nhưng vẫn thiếu nhiều thành phần quan trọng nên chất lượng phản hồi chưa thể tối ưu bằng phương án B.

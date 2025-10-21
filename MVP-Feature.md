# 4️⃣ MVP Features

Mục tiêu của phiên bản **MVP (Minimum Viable Product)** là tập trung giải quyết **hành vi cốt lõi của người dùng** – tra cứu thuốc, kiểm tra tương tác, chia sẻ thông tin y học và quản lý dữ liệu thuốc – với **nỗ lực phát triển hợp lý nhất**.  
Dựa trên phân tích use case và mô hình Impact–Effort Matrix, nhóm xác định **04 tính năng trọng tâm** cần có trong lần ra mắt đầu tiên.

---
<p align="center">
  <img width="1483" height="833" alt="image" src="https://github.com/user-attachments/assets/c50f47f0-a0b0-434e-a6bf-160c9923a321" />
  <br>
  <em>Ma trận Impact–Effort thể hiện mức độ quan trọng và độ phức tạp của các tính năng trong MedicineTMDT.</em>
</p>

## 4.1 Tra cứu Tương tác Thuốc (Drug Interaction Lookup)

**Mô tả:**  
Cho phép người dùng **tra cứu tương tác giữa các hoạt chất hoặc thuốc cụ thể**. Người dùng có thể nhập tên thuốc/thành phần hoạt chất hoặc **upload ảnh đơn thuốc**, hệ thống sẽ phân tích và trả về **danh sách các cặp thuốc có tương tác** kèm mức độ nguy hiểm (nhẹ, trung bình, nghiêm trọng) và khuyến cáo sử dụng.

**Lý do lựa chọn (Why this feature?):**  
- Đây là **nhu cầu cốt lõi nhất** đối với người dùng phổ thông lẫn chuyên môn, giúp họ **phát hiện sớm rủi ro khi dùng nhiều loại thuốc cùng lúc.**  
- Các nền tảng hiện tại (như TrungTamThuoc hoặc nhic.vn) **chưa hỗ trợ upload ảnh đơn thuốc** hoặc **giao diện tra cứu chưa thân thiện**.  
- Tính năng này giải quyết **vấn đề an toàn và hiểu biết dược lý**, đồng thời là điểm khác biệt chính của MedicineTMDT.

👉 Tính năng “Tra cứu Tương tác Thuốc” là **linh hồn của hệ thống**, trực tiếp hỗ trợ người dùng bảo vệ sức khỏe và tránh sai lầm khi tự phối hợp thuốc.

---

## 4.2 Tra cứu Thông tin Thuốc (Drug Information Lookup)

**Mô tả:**  
Người dùng có thể tìm kiếm thuốc **theo tên thương mại hoặc hoạt chất**, đồng thời xem thông tin chi tiết gồm: **chỉ định, liều dùng, tác dụng phụ, hình ảnh minh họa, chống chỉ định, và tài liệu tham khảo chính thống.**  
Ngoài ra, tính năng còn cho phép **duyệt danh sách thuốc theo danh mục hoặc bệnh lý điều trị**, giúp người dùng nhanh chóng tìm đúng loại thuốc cần tra cứu.

**Lý do lựa chọn (Why this feature?):**  
- 83% người dùng khi tìm kiếm thông tin thuốc mong muốn có **nguồn dữ liệu rõ ràng, có tham khảo từ Bộ Y tế hoặc dược sĩ.**  
- Phần lớn các nền tảng hiện nay chỉ cung cấp mô tả ngắn, **thiếu phân tích lâm sàng và cảnh báo chống chỉ định.**  
- Việc kết hợp danh mục và bệnh lý giúp **trải nghiệm tìm kiếm trực quan hơn**.

👉 Đây là tính năng cốt lõi thứ hai, đóng vai trò **cơ sở dữ liệu nền tảng** cho mọi hoạt động khác của MedicineTMDT.

---

## 4.3 Blog Chia sẻ Kiến thức Y học (Medical Knowledge Blog)

**Mô tả:**  
Một diễn đàn chia sẻ kiến thức nơi người dùng có thể **đăng bài viết, bình luận, upvote/downvote**, và **gắn thẻ người khác (@tag)** trong phần thảo luận.  
Hệ thống hỗ trợ **kiểm tra chính tả, gợi ý tên thuốc hoặc hoạt chất**, và **đề xuất bài viết liên quan** dựa trên hành vi tương tác hoặc chuyên ngành quan tâm của người dùng.

**Lý do lựa chọn (Why this feature?):**  
- 71% người dùng mong muốn có **không gian trao đổi kiến thức y khoa đáng tin cậy**, thay vì chỉ đọc thông tin một chiều.  
- Đa số nền tảng y tế Việt Nam hiện nay **thiếu tính năng cộng đồng và hệ thống đánh giá chất lượng bài viết.**  
- Blog không chỉ cung cấp nội dung mà còn **tạo ra cộng đồng y – dược sôi động**, góp phần lan tỏa kiến thức chính thống.

👉 Tính năng Blog giúp MedicineTMDT vượt ra khỏi vai trò “cổng tra cứu” để trở thành **nền tảng chia sẻ và cộng đồng y khoa trực tuyến đầu tiên ở Việt Nam.**

---

## 4.4 Quản trị Hệ thống (System Management – Admin)

**Mô tả:**  
Cung cấp công cụ quản trị để **phê duyệt, chỉnh sửa hoặc xóa đóng góp của người dùng**, cũng như **quản lý dữ liệu thuốc, tương tác, bài viết và tài khoản**.  
Admin có thể phản hồi, duyệt yêu cầu đóng góp hoặc cập nhật dữ liệu mới từ người dùng.

**Lý do lựa chọn (Why this feature?):**  
- Đảm bảo tính **chính xác, minh bạch và kiểm duyệt nội dung** – yếu tố sống còn trong lĩnh vực y tế.  
- Cho phép hệ thống hoạt động ổn định, an toàn và có thể mở rộng dữ liệu nhờ cộng đồng đóng góp.  
- Phù hợp với mô hình “Wiki y học có kiểm duyệt”, giúp duy trì chất lượng nội dung.

👉 Tính năng này là **xương sống vận hành**, giúp đội ngũ quản trị duy trì chất lượng dữ liệu và đảm bảo MedicineTMDT là nguồn thông tin đáng tin cậy.

---

> 💡 *Tóm lại*, bốn tính năng trên được lựa chọn vì chúng **phản ánh hành vi cốt lõi nhất của người dùng MedicineTMDT** – tra cứu, học hỏi, và đóng góp vào hệ thống – với mục tiêu dài hạn là **xây dựng cộng đồng y học số thông minh, an toàn và đáng tin cậy tại Việt Nam.**

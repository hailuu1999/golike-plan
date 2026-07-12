# Đề xuất Dự án: Nền tảng Tương tác Mạng Xã Hội (Tương tự GoLike)

## 1. Tổng quan Nền tảng
Một nền tảng toàn diện, đa chiều được thiết kế để kết nối **Khách hàng/Nhà quảng cáo** (những người muốn mua tương tác trên mạng xã hội) với **Cộng tác viên** (những người thực hiện nhiệm vụ để kiếm tiền). Hệ thống được xây dựng với khả năng mở rộng cao, giao dịch tài chính bảo mật và xác minh nhiệm vụ tự động.

Hệ sinh thái bao gồm ba cổng thông tin chính, được vận hành bởi một hệ thống máy chủ (backend) có khả năng xử lý đồng thời lượng truy cập lớn.

---

## 2. Hệ thống Quản trị (Admin Dashboard)
*Các tính năng dành cho chủ sở hữu/nhân viên quản lý nền tảng.*

*   **Bảo mật Đăng nhập Admin:** Quản lý đăng nhập và phiên làm việc an toàn.
*   **Bảng điều khiển Tổng quan (Dashboard):** Thống kê tổng số người dùng, tổng doanh thu, các chiến dịch đang chạy và các nhiệm vụ đang chờ xử lý.
*   **Quản lý Người dùng:** Tìm kiếm, xem chi tiết, đình chỉ hoặc khóa vĩnh viễn tài khoản của Cộng tác viên và Khách hàng.
*   **Quản lý Tài chính & Điểm thưởng:**
    *   Cài đặt **Tỷ giá quy đổi Điểm - Tiền mặt** (Ví dụ: 1000 Điểm = 10.000 VNĐ).
    *   Phê duyệt hoặc từ chối các yêu cầu rút tiền của Cộng tác viên.
    *   Phê duyệt hoặc từ chối các giao dịch nạp tiền thủ công từ Khách hàng.
*   **Quản lý Tin tức & Thông báo:** Tạo, chỉnh sửa và gửi các bài viết tin tức hoặc thông báo hệ thống trực tiếp đến ứng dụng của Cộng tác viên.
*   **Quản lý Hệ thống Nhiệm vụ (Missions):** Tạo và cấu hình các "Nhiệm vụ" hàng ngày hoặc hàng tuần (Ví dụ: *Hoàn thành 50 lượt thích hôm nay để nhận thưởng 500 điểm*) nhằm tăng mức độ tương tác của cộng tác viên.
*   **Kiểm duyệt Chiến dịch:** Xem toàn bộ các chiến dịch đang hoạt động với khả năng tạm dừng hoặc hủy bỏ các chiến dịch vi phạm.
*   **Hàng đợi Xác minh Nhiệm vụ:** Giao diện xét duyệt thủ công để phê duyệt/từ chối các hình ảnh bằng chứng (screenshot) do Cộng tác viên tải lên.

---

## 3. Cổng thông tin Khách hàng (Advertiser Portal)
*Các tính năng dành cho khách hàng muốn trả tiền để mua lượt thích, theo dõi và tương tác.*

*   **Xác thực Người dùng:** Đăng ký, đăng nhập và khôi phục mật khẩu.
*   **Bảng điều khiển Khách hàng:** Xem tổng quan các chiến dịch đang hoạt động, tổng số tiền đã chi tiêu và các chỉ số tương tác.
*   **Quản lý Chiến dịch:**
    *   **Tạo Chiến dịch:** Biểu mẫu để chọn nền tảng mạng xã hội, loại hành động (Thích/Theo dõi/Chia sẻ), dán đường dẫn (URL) bài viết, đặt số lượng cần thiết và phân bổ ngân sách.
    *   **Theo dõi Chiến dịch:** Theo dõi tiến độ theo thời gian thực (Ví dụ: Đã hoàn thành 45/100 Lượt thích).
*   **Ví tiền & Thanh toán:**
    *   Xem số dư ví tiền mặt hiện tại.
    *   **Nạp tiền:** Giao diện để nạp tiền qua cổng thanh toán tự động hoặc hướng dẫn chuyển khoản ngân hàng thủ công.
    *   **Lịch sử Giao dịch:** Nhật ký chi tiết về các khoản tiền đã nạp và số tiền đã chi tiêu cho các chiến dịch.

---

## 4. Ứng dụng Cộng tác viên (Worker App / Web)
*Các tính năng dành cho người dùng cuối hoàn thành nhiệm vụ để nhận thưởng.*

*   **Xác thực Người dùng:** Đăng ký, đăng nhập và khôi phục mật khẩu.
*   **Bảng điều khiển Cộng tác viên:** Xem tổng quan tổng số Điểm đã kiếm được, tỷ lệ hoàn thành nhiệm vụ thành công và truy cập nhanh vào hệ thống Missions.
*   **Bảng tin (News Feed):** Chuyên mục riêng để đọc các thông báo và cập nhật nền tảng mới nhất từ Admin.
*   **Trung tâm Nhiệm vụ (Mission Center):** Xem các mục tiêu hàng ngày/hàng tuần và theo dõi tiến độ để kiếm Điểm thưởng.
*   **Quản lý Tài khoản Mạng xã hội:** Thêm, liên kết và quản lý an toàn các hồ sơ mạng xã hội cá nhân (Facebook, TikTok, Instagram...).
*   **Chợ Nhiệm vụ (Job Feed):** Xem danh sách các công việc hiện có phù hợp với các tài khoản đã liên kết của họ.
*   **Quy trình Thực hiện Nhiệm vụ:**
    *   Nhận một nhiệm vụ để giữ chỗ.
    *   Mở bài viết mục tiêu trực tiếp trong ứng dụng mạng xã hội.
    *   Gửi nhiệm vụ (thông qua API xác minh tự động hoặc tải lên hình ảnh bằng chứng).
*   **Ví Điểm thưởng & Rút tiền:**
    *   Xem số dư **Điểm thưởng** hiện tại.
    *   **Quy đổi & Rút tiền:** Chuyển đổi Điểm kiếm được thành tiền mặt dựa trên tỷ giá của nền tảng và gửi yêu cầu rút tiền về Ngân hàng/Ví điện tử.
    *   **Lịch sử Thu nhập:** Xem nhật ký số điểm kiếm được cho mỗi nhiệm vụ/Missions.

---

## 5. Hệ thống Cốt lõi & Công cụ Tự động hóa
*Các tính năng backend ẩn giúp đảm bảo hoạt động kinh doanh diễn ra trơn tru.*

*   **Xác minh Nhiệm vụ Đa tầng:**
    *   *Tầng 1:* Xác minh tức thì, tự động thông qua API tùy chỉnh (giảm khối lượng công việc cho admin).
    *   *Tầng 2:* Tải lên hình ảnh bằng chứng thủ công đưa vào hàng đợi phê duyệt của Admin.
*   **Tự động Chống gian lận:** Giới hạn tần suất nhận nhiệm vụ để ngăn chặn sử dụng phần mềm tự động (bot), và tự động hủy nhiệm vụ nếu cộng tác viên nhận nhưng không gửi bằng chứng trong khoảng thời gian quy định.
*   **Sổ cái Tài chính Xử lý Đồng thời Cao:** Kiến trúc cơ sở dữ liệu mạnh mẽ chuẩn ngân hàng đảm bảo số dư ví chính xác tuyệt đối và loại bỏ lỗi "chi tiêu kép" (double-spending), ngay cả khi có hàng ngàn người dùng thao tác cùng lúc.
*   **Truy cập Đa nền tảng:** Nền tảng có thể truy cập qua Trình duyệt Web (dành cho Khách hàng/Admin) và Ứng dụng di động/Giao diện thân thiện thiết bị di động (dành cho Cộng tác viên).

---

## 6. Ước tính Thời gian Thực hiện
Tổng thời gian dự kiến để hoàn thành toàn bộ hệ thống là **khoảng 10 đến 14 tuần (2.5 - 3.5 tháng)**. Dưới đây là phân bổ thời gian tham khảo:

*   **Giai đoạn 1 (Tuần 1 - 4):** Xây dựng Hệ thống Cốt lõi (Backend Golang, Cơ sở dữ liệu PostgreSQL) & Thiết kế UI/UX.
*   **Giai đoạn 2 (Tuần 5 - 8):** Phát triển Ứng dụng Cộng tác viên (Worker App) & Tích hợp API Xác minh Nhiệm vụ.
*   **Giai đoạn 3 (Tuần 9 - 11):** Phát triển Cổng thông tin Khách hàng (Advertiser Portal) & Bảng điều khiển Quản trị (Admin Dashboard).
*   **Giai đoạn 4 (Tuần 12 - 14):** Kiểm thử toàn diện (QA/Testing), sửa lỗi, tối ưu hóa và Triển khai chính thức.

*(Lưu ý: Thời gian thực tế có thể thay đổi tùy thuộc vào mức độ ưu tiên của các tính năng và phản hồi trong quá trình phát triển).*

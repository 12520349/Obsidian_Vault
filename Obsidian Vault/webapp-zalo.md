Tôi muốn tạo 1 webapp nền tảng nodejs phục vụ việc hỗ trợ trả lời câu hỏi (chat) của khách thông qua bộ tài liệu đã có sẵn.
Webapp nhận sự kiện là câu hỏi từ mqtt push lên hoặc nhập tay thủ công trên UI.
Webapp sẽ cho chạy API ví dụ http://abc.xyz=query?question sẽ nhận được response ví dụ: { Loại phòng và Cài đặt, Danh sách loại phòng, Cài đặt chung... } từ đó tạo ra các hashtag trên UI, khi tôi nhấn vào hashtag này sẽ sinh ra các trường câu trả lời gợi ý chuẩn bị sẵn (từ 2-6 row), mỗi row có nút copy, có nút gửi tương ứng.
Hãy phân tích và gợi ý UI cho lập trình viên




Cấu hình mqtt:
- Host: 18.138.40.49:1883
  Username:admin
- Password:0902166970
- topic "Zalo_question"


update code thêm menu chuột trái khi click vào mỗi dòng chát, menu list như sau:
"Tra cứu thông tin" , "Phân tích", "Trả lời ngay", "Đợi xíu", "=> Hỗ trợ KT", "Cảm ơn".
ứng với mỗi mục khi click sẽ thực hiện các chức năng tương ứng.
Khi click "Tra cứu thông tin" sẽ thực hiện gọi API: https://example.com/queryinfo=namegroup.

Khi click "Phân tích" sẽ thực hiện gọi API: https://example.com/list=namegroup

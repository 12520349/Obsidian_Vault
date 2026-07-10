##### 15 PHÚT TÔI ĐÃ THẤY HẾT DỮ LIỆU ĐƠN HÀNG CỦA WEB APP (VIBE CODE)

Dạo này số lượng dự án web app sử dụng vibe coding nhiều vô số kể, mà cứ kiểm tra đại thì đa số thấy đều cũng dính lỗi bảo mật nghêm trọng. Tthấy vấn đề này đang phổ biến dần nên tôi lên bài này chia sẻ luôn ![😃](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f603.png) 

Anh em chơi vibe coding (dùng lovebale .dev, v0 .dev..) thường kết nối Supabase và hay lộ apikey là chính. Tôi làm trước một bài với 1 app ngẫu nhiên thử thì thấy:

- Xem được toàn bộ đơn hàng của app giấu tên.
    

- Biết đơn thanh toán chưa, giá trị bao nhiêu.
    

- Có thể sửa trạng thái chưa thanh toán > đã thanh toán.
    

- Hoặc xóa luôn dữ liệu ![:3](https://static.xx.fbcdn.net/images/emoji.php/v9/eb4/1/16/FACE_WITH_COLON_THREE.png) 
    

**Và điều đáng sợ nhất là..**

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Người làm app KHÔNG HỀ BIẾT tôi đang làm gì

> Và tôi không chỉ thao tác được dữ liệu của chính tôi, mà còn của một user bất kỳ trên hệ thống

**Tôi cũng không ha. ck** gì cả (không có năng lực đó), tôi chỉ làm vài thao tác với Chrome DevTools thôi:

- Nhấn F12 (hoặc bấm chuột phải Inspect) trên Chrome mà ai cũng làm được.
    

- Xem tab Network - nơi tất cả request được gửi đi.
    

- Copy 2 thứ: Authority và API Key (xem hình bên dưới)
    

- Và boommmm... tôi có "chìa khóa" để vào database của họ.
    

Bạn cũng không cần hiểu mục 3 trên là gì, chỉ cần biết nó là địa chỉ nhà và chìa khóa trên database của ứng dụng.

_--> vấn đề là chìa khóa này không có hàng rào bảo vệ nào cả, lại thêm việc không phân quyền chặt chẽ bên dưới nên tôi vào thoải mái thôi._

**Những gì tôi có thể làm được** (tưởng tượng thử):

- Vào xem danh sách các bảng dữ liệu
    

- Tìm tới bảng Orders (đơn hàng)
    

- Mở lên xem 1 đơn hàng bất kỳ và sửa nó.
    

- Ví dụ giờ sửa 6.255.900đ -> thành 1đ  
    hoặc trạng thái pending -> completed thì sao.
    

Có khi tôi được xài free ứng dụng trọn đời? (nói chung chưa rảnh test thêm nên chưa chắc hihi..)

**Tại sao chuyện này xảy ra?**

(nói thì dài dòng nên gạch 2 dòng trước)

- Anh em Vibe Coder rất nhiều người không biết code hoặc chỉ là dân Front-end (không rành database, system..)  
    --> nên không nghĩ tới, hoặc không biết bảo mật.
    

- Rành tech nhưng không rành bảo mật trên Supabase (database mà ae chơi v0 hay lovable hay dùng)  
    --> có một thứ gọi là RLS (Row Level Security) để bảo vệ cho từng dòng dữ liệu, nhưng mặc định ae TẮT.
    

...

**Điều này ảnh hưởng tới ai?**

- Startup làm MVP nhanh bằng AI.
    

- Freelancer nhận làm app cho khách.
    

- Agency xây landing page có form thu thập data hoặc web app cho khách.
    

- Doanh nghiệp vừa và nhỏ dùng no-code/low-code tools mà.. public.
    

- Anh chị tự nghĩ thêm... ^^
    

Tạm tới đây, anh chị em quan tâm thì cmt động viên mình viết tiếp P2, còn không thì tới đây được rồi ![😃](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f603.png)
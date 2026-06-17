Đáp án: C
Phân tích

Phương án C là tối ưu nhất vì lựa chọn đúng công cụ cho từng loại công việc, đồng thời giảm thiểu Context Switching (chuyển đổi ngữ cảnh) và tận dụng tối đa Context Window (phạm vi hiểu ngữ cảnh) của từng công cụ.

1. Viết tài liệu API Guide → Web Chat

Web Chat có khả năng xử lý ngôn ngữ tự nhiên, lập luận và trình bày nội dung dài rất tốt. Khi viết tài liệu Markdown, AI có thể nhanh chóng tạo cấu trúc tài liệu, mô tả nghiệp vụ và ví dụ sử dụng API một cách rõ ràng.

2. Refactor đối tượng Book trên nhiều file → Agentic/Repository-wide Assistant

Đây là tác vụ liên quan đến nhiều tệp:

Book.java
BookService.java
BookController.java
BookRepository.java

Agentic Assistant có thể quét toàn bộ repository, hiểu mối quan hệ phụ thuộc giữa các file và thực hiện thay đổi đồng bộ trên toàn dự án. Điều này giúp tránh bỏ sót nơi cần cập nhật và giảm nguy cơ phát sinh lỗi do thay đổi không nhất quán.

3. Sửa lỗi cú pháp nhỏ → Inline Code Assistant

Các lỗi như:

Thiếu dấu ;
Sai kiểu dữ liệu
Sai tên biến

thường chỉ ảnh hưởng đến một vài dòng code. Inline Assistant hoạt động ngay trong IDE nên có thể đề xuất sửa lỗi tức thì mà không cần rời khỏi môi trường làm việc.

Vì sao phương án C tối ưu về quản lý ngữ cảnh?
Mỗi công cụ được dùng đúng thế mạnh của nó.
Hạn chế tối đa việc copy/paste dữ liệu giữa IDE và AI.
Giảm thời gian chuyển đổi giữa các môi trường làm việc.
Agent có thể truy cập ngữ cảnh toàn bộ dự án thay vì chỉ một đoạn code được dán vào.
Tăng năng suất và giảm lỗi do mất ngữ cảnh.
Nhược điểm của phương án A
Sử dụng Web Chat cho cả 3 tác vụ

Vấn đề lớn nhất: mất ngữ cảnh liên tục.

Phải sao chép từng file từ IDE sang Web Chat.
Phải sao chép kết quả từ Web Chat ngược lại IDE.
Khi refactor nhiều file, AI chỉ nhìn thấy những gì được dán vào cuộc trò chuyện.
Dễ bỏ sót các dependency hoặc vị trí cần cập nhật.

Hậu quả:

Tăng Context Switching.
Tốn thời gian thao tác thủ công.
Dễ phát sinh lỗi đồng bộ giữa các file.
Nhược điểm của phương án B
Dùng Inline Assistant cho cả 3 tác vụ

Inline Assistant rất mạnh với:

Gợi ý code
Auto-completion
Quick Fix

Tuy nhiên nó không phải công cụ tối ưu cho:

Viết tài liệu API
Không mạnh về soạn thảo tài liệu dài.
Khó tạo cấu trúc Markdown hoàn chỉnh.
Thiếu khả năng trình bày nghiệp vụ ở mức tài liệu.
Refactor toàn dự án
Thường chỉ có ngữ cảnh cục bộ quanh file đang mở.
Khó phân tích đầy đủ quan hệ giữa nhiều module.
Nguy cơ sửa một nơi nhưng bỏ sót nơi khác.

Do đó phương án B tận dụng tốt cho sửa lỗi nhỏ nhưng chưa phù hợp với các tác vụ yêu cầu ngữ cảnh rộng trên toàn repository.

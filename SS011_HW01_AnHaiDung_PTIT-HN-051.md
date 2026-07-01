BÀI LÀM BÀI 1: PHÂN TÍCH & LỰA CHỌN PHƯƠNG ÁN TẠO MÃ NGUỒN

1. Phương án lựa chọn
Đáp án chọn:Phương án B.

2. Phân tích lý do chọn Phương án B (Dựa trên cấu trúc 5 thành phần của Prompt)
 Vai trò (Role): Định nghĩa rõ ràng vị trí (`Senior Java Developer`), giúp AI kích hoạt vùng tri thức chuyên sâu, viết code chuẩn hóa, tối ưu và sạch sẽ.
 Nhiệm vụ (Task): Xác định cụ thể yêu cầu cần thực hiện (`Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng`).
 Ngữ cảnh (Context): Cung cấp môi trường ứng dụng thực tế (`Hệ thống E-commerce, cần validate trước khi gửi API thanh toán`), giúp AI hiểu rõ tầm quan trọng và vị trí của đoạn code trong hệ thống.
 Ràng buộc (Constraint): Đưa ra các tiêu chí kỹ thuật rất chặt chẽ (`Dùng Java 17`, `triển khai thuật toán Luhn`, `ném ra ngoại lệ IllegalArgumentException nếu thẻ rỗng hoặc chứa chữ cái`). Điều này đảm bảo code sinh ra đáp ứng đúng nghiệp vụ và không bị thừa thãi.
 Định dạng đầu ra (Output Format): Yêu cầu rõ ràng (`Chỉ trả về mã nguồn Java trong một code block, không giải thích`), giúp lập trình viên dễ dàng sao chép và tích hợp trực tiếp vào dự án mà không cần lọc bỏ văn bản thừa.

3. Phân tích lỗ hổng của các phương án bị loại trừ

*Phương án A:
    Lỗ hổng: Quá mơ hồ và thiếu thông tin. Không chỉ định phiên bản Java, không có ràng buộc về xử lý lỗi (validation ngoại lệ) hay ngữ cảnh hệ thống.
    Rủi ro ảo tưởng (Hallucination): AI có thể tự chế ra các cách xử lý dữ liệu lỗi không đồng bộ với toàn bộ dự án, hoặc sử dụng các thư viện cũ/không an toàn. Từ khóa "ngắn gọn thôi nhé" dễ khiến AI bỏ qua các bước kiểm tra dữ liệu đầu vào (edge cases) quan trọng, dẫn đến lỗ hổng bảo mật.

*Phương án C:
    Lỗ hổng: Ôm đồm, đi quá xa mục tiêu cốt lõi (vừa viết code Java, vừa tạo database SQL, vừa hướng dẫn kết nối JDBC). 
    Rủi ro sai lệch ngữ cảnh: Việc bắt AI làm quá nhiều việc không liên quan trong cùng một prompt sẽ làm loãng ngữ cảnh. AI dễ sinh ra cấu trúc database không tối ưu, hướng dẫn cài đặt dông dài, và nghiêm trọng nhất là đoạn code `PaymentValidator` chính sẽ không được đầu tư kỹ lưỡng, dễ bị lỗi logic hoặc sai thuật toán Luhn.
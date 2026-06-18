*Đáp án lựa chọn: B
*Lý do chọn dựa trên trách nhiệm của người học và tiêu chuẩn kỹ thuật thực tế
-Phương án B thể hiện đúng trách nhiệm học thuật và vai trò của người học như một "kiểm duyệt viên" (Verifier) khi sử dụng AI.
-Mặc dù AI có thể sinh ra mã nguồn hoạt động được, người học vẫn phải tự đánh giá tính đúng đắn của giải pháp trong bối cảnh nghiệp vụ thực tế. Đối với các phép tính 
tài chính, việc sử dụng double hoặc float có thể gây sai số do cơ chế biểu diễn số thực dấu phẩy động trong hệ nhị phân. Trong thực tế, các hệ thống ngân hàng, kế toán
và tài chính thường ưu tiên sử dụng BigDecimal để đảm bảo độ chính xác của các phép tính tiền tệ.
-Ngoài việc yêu cầu AI cải tiến giải pháp bằng BigDecimal và RoundingMode, phương án B còn bao gồm việc:
+Tra cứu tài liệu chính thức để xác minh kiến thức.
+Thiết kế prompt tốt hơn cho AI.
+Tự viết các trường hợp kiểm thử biên (edge cases).
+Xác nhận kết quả trước khi nộp bài.
-Đây là cách sử dụng AI có trách nhiệm và phù hợp với tiêu chuẩn kỹ thuật thực tế.
*Nhược điểm của Phương án A
-Sao chép nguyên văn mã nguồn của AI và nộp bài ngay
+Phụ thuộc hoàn toàn vào AI mà không kiểm chứng tính đúng đắn.
+Bỏ qua rủi ro sai số trong bài toán tài chính.
+Hệ thống kiểm thử đơn giản có thể không phát hiện lỗi, nhưng điều đó không đồng nghĩa giải pháp là đúng trong thực tế.
+Thể hiện thiếu trách nhiệm học thuật vì không tự đánh giá và xác minh kết quả
*Nhược điểm của Phương án C
-Đổi từ double sang float để tiết kiệm bộ nhớ
+float có độ chính xác thấp hơn double, làm vấn đề sai số trở nên nghiêm trọng hơn.
+Không giải quyết được bản chất của lỗi làm tròn trong tính toán tài chính.
+Không tra cứu tài liệu hay xác minh giải pháp.
+Đây là quyết định kỹ thuật không phù hợp đối với các phép tính liên quan đến tiền tệ.
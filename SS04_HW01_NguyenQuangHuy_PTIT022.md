# BÀI 1: Phân tích & Lựa chọn (Thực hành thiết kế prompt tối ưu hóa mã nguồn)

## Đáp án: **Phương án B**

## Phân tích — Phương án B tối ưu nhất

Phương án B áp dụng đầy đủ 5 thành phần cốt lõi của Prompt chuẩn:

| Thành phần | Nội dung trong Prompt B |
|---|---|
| **Role (Vai trò)** | "Đóng vai trò là một Java Senior Developer" → Kích hoạt vùng kiến thức chuyên sâu về Clean Code, refactoring best practices. |
| **Goal (Mục tiêu)** | "Tái cấu trúc logic rẽ nhánh lồng nhau thành guard clauses / return sớm" → Mục tiêu cụ thể, AI biết chính xác kỹ thuật cần áp dụng. |
| **Context (Ngữ cảnh)** | Đính kèm class DiscountService với logic if-else lồng nhau → AI hiểu đoạn code đang xử lý nghiệp vụ gì. |
| **Constraint (Ràng buộc)** | "Giữ nguyên logic nghiệp vụ, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11" → Ngăn AI tự ý đổi signature hàm hoặc thay đổi logic tính chiết khấu. |
| **Format (Định dạng)** | "Khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt" → Kết quả sử dụng được ngay. |

Nhờ chỉ rõ kỹ thuật "guard clauses" và ràng buộc giữ nguyên nghiệp vụ, AI sẽ chỉ thay đổi cấu trúc code (flatten if-else) mà không làm sai logic tính chiết khấu ban đầu.

## Nhược điểm Phương án A

Prompt A: *"Tái cấu trúc code Java trên để nó đẹp hơn."*

- **Thiếu Role:** Không gán vai trò → AI có thể refactor ở mức cơ bản, không áp dụng best practice.
- **Thiếu Goal cụ thể:** "Đẹp hơn" là khái niệm chủ quan — AI có thể hiểu là đổi tên biến, thêm comment, hoặc chuyển sang design pattern phức tạp không cần thiết.
- **Thiếu Constraint:** Không ràng buộc giữ nguyên logic → AI có thể thay đổi giá trị chiết khấu, đổi kiểu trả về, hoặc bỏ mất trường hợp `return 0`.
- **Thiếu Format:** Không yêu cầu giải thích → nhận code trần không comment, khó hiểu thay đổi.

## Nhược điểm Phương án C

Prompt C: *"Sửa code Java này, bỏ bớt if-else lồng nhau và sử dụng Java Stream API để viết ngắn gọn nhất."*

- **Thiếu Role:** Không gán vai trò chuyên môn.
- **Sai hướng kỹ thuật:** Yêu cầu dùng Stream API cho bài toán rẽ nhánh điều kiện là không phù hợp. Stream API dùng để xử lý tập hợp dữ liệu (Collection), không phải để thay thế logic if-else. Ép AI dùng Stream sẽ sinh ra code gượng ép, khó đọc hơn bản gốc và có nguy cơ cao thay đổi logic nghiệp vụ.
- **Thiếu Constraint:** Không yêu cầu giữ nguyên logic → "ngắn gọn nhất" có thể khiến AI cắt bỏ các trường hợp biên (như `return 0` khi amount <= 500 cho khách thường).

# Bài tập 4: Điều hướng AI thiết lập Tiêu chuẩn Phi chức năng (NFR)

## 1. Thiết kế Prompt (Dành cho Antigravity AI)
```text
Vai trò (Role): Đóng vai trò là một Software Architect (Kiến trúc sư phần mềm) cấp cao chuyên về thiết kế hệ thống chịu tải cao.

Mục tiêu (Task): Viết tài liệu Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) cho hệ thống backend `Guai-api` của dự án Shop AI. Tài liệu này nhằm chuẩn bị hạ tầng đáp ứng lượng truy cập (traffic) khổng lồ trong các sự kiện Flash Sale sắp tới.

Ràng buộc (Constraints): Không sử dụng các từ ngữ chung chung (như "nhanh", "bảo mật tốt"). Bạn BẮT BUỘC phải phân tích và đưa ra các chỉ tiêu kỹ thuật (metrics) bằng những con số đo lường được cho 3 khía cạnh trọng tâm sau:
1. Thời gian phản hồi (Response Time): Xác định mức trần (tối đa) độ trễ cho các endpoint tra cứu và tìm kiếm sản phẩm.
2. Hiệu suất cơ sở dữ liệu (MySQL): Đưa ra chỉ số hiệu suất tối thiểu và bắt buộc phải đề xuất một "Chiến lược Indexing" cụ thể cho các bảng dữ liệu sản phẩm.
3. Bảo mật và xác thực (JWT): Xác định độ trễ tối đa cho luồng cấp phát/kiểm tra token, đồng thời quy định các tiêu chuẩn bảo mật nghiêm ngặt đi kèm (thuật toán mã hóa, thời gian sống token, cách lưu trữ).

Định dạng (Format): Toàn bộ tài liệu phải được trình bày dưới dạng một Bảng Markdown (Markdown Table) thống nhất, bao gồm 4 cột: Hạng mục (Category), Tiêu chuẩn NFR (NFR Metric), Mô tả chi tiết (Description), và Giải pháp Đề xuất (Proposed Solution).
```

## 2. Kết quả AI trả về: Bảng Đặc tả NFR

```markdown
### Tài liệu Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements) - Hệ thống `Guai-api`

| Hạng mục (Category) | Tiêu chuẩn NFR (NFR Metric) | Mô tả chi tiết (Description) | Giải pháp Kỹ thuật Đề xuất (Proposed Solution) |
| :--- | :--- | :--- | :--- |
| **Hiệu năng API (Response Time)** | **P95 < 200ms**<br>**P99 < 500ms** | Các endpoint tra cứu/tìm kiếm danh sách sản phẩm (`GET /api/v1/products`) phải phản hồi với tổng thời gian (bao gồm cả xử lý và network I/O) không quá 200ms cho 95% lượng request, và không quá 500ms cho 99% lượng request ngay cả trong giờ cao điểm. | - Áp dụng cơ chế **Cache Lớp 1 (Redis)** cho các kết quả tìm kiếm phổ biến và thông tin catalog sản phẩm.<br>- Sử dụng phân trang (Pagination - Limit/Offset hoặc Cursor) để giới hạn khối lượng dữ liệu JSON trả về cho mỗi request. |
| **Hiệu suất Cơ sở dữ liệu (MySQL)** | **Query Time < 50ms**<br>**Throughput > 5000 QPS** | Database phải xử lý các câu lệnh đọc (SELECT) liên quan đến sản phẩm trong dưới 50ms và chịu được thông lượng truy vấn tối thiểu 5000 Queries Per Second. Tránh hoàn toàn lỗi Full Table Scan. | **Chiến lược Indexing bắt buộc:**<br>- Tạo **B-Tree Index** trên cột `category_id`, `status`.<br>- Tạo **Composite Index** trên `(category_id, price)` để tối ưu các bộ lọc tìm kiếm theo giá sản phẩm.<br>- Hạn chế dùng toán tử `LIKE '%...'`. Nếu cần tìm kiếm văn bản đầy đủ trên `product_name`, yêu cầu sử dụng **Full-Text Search Index** của MySQL hoặc offload sang Elasticsearch. |
| **Bảo mật & Độ trễ Xác thực (JWT)** | **Auth Latency < 20ms**<br>**Token TTL = 15 phút** | Thời gian xử lý mã hóa (cấp phát khi login) và giải mã (xác thực qua Filter) JWT không được chiếm quá 20ms của tổng vòng đời một request. Token phải tuân thủ chuẩn an toàn nghiêm ngặt để chống giả mạo, đánh cắp. | - **Thuật toán:** Sử dụng `RS256` (Asymmetric key) để tăng tính bảo mật thay vì `HS256`.<br>- **Vòng đời:** Access Token chỉ có thời hạn (TTL) 15 phút. Triển khai cơ chế Refresh Token Rotation (có blacklist trên Redis để thu hồi).<br>- **Lưu trữ:** Phía Client bắt buộc lưu Token trong **HttpOnly, Secure, SameSite=Strict Cookie** để vô hiệu hóa hoàn toàn rủi ro tấn công XSS (Cross-Site Scripting). |
```

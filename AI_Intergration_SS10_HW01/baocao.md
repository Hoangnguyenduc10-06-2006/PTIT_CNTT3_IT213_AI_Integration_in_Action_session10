## 1. Bảng so sánh 3 phương án triển khai Langfuse Self-Host

| Tiêu chí                                          | Phương án A (Postgres-only Local)                                                                                                                            | Phương án B (Postgres + ClickHouse)                                                                                  | Phương án C (Postgres External - RDS/Server riêng)                                                                                      |
| :------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **Bảo mật dữ liệu (Data Privacy)**                | **Trung bình.** Dữ liệu nằm trong Docker volume local, có nguy cơ lộ hoặc mất dữ liệu nếu container bị tấn công/hủy hoại mà không cấu hình volume đúng cách. | **Trung bình.** Lưu dữ liệu phân tán trên nhiều container local, tăng diện tích bề mặt bị tấn công (attack surface). | **Rất cao (Tối ưu).** Dữ liệu tài chính/mã hóa được lưu trữ tại DB chuyên dụng đạt chuẩn ngân hàng (VPC, IAM, SSL, mã hóa KMS).         |
| **Chi phí & Tài nguyên (CPU/RAM/Storage)**        | **Thấp nhất.** Tiết kiệm tài nguyên local, chỉ tốn ~1-2GB RAM để vận hành.                                                                                   | **Rất cao.** ClickHouse ngốn rất nhiều RAM (tối thiểu 4-8GB RAM riêng) và CPU cao khi ghi trace liên tục.            | **Tối ưu & Linh hoạt.** Tài nguyên local nhẹ (chỉ chạy ứng dụng), chi phí DB tính riêng theo hạ tầng Cloud/On-premise của doanh nghiệp. |
| **Độ phức tạp triển khai**                        | Rất đơn giản (chạy 1 file `docker-compose.yml` gọn nhẹ).                                                                                                     | Phức tạp (Cần quản lý cluster ClickHouse, Zookeeper/Keeper, migration nhiều CSDL cùng lúc).                          | Trung bình (Chỉ cần cấu hình connection string `DATABASE_URL` kết nối tới DB external).                                                 |
| **Khả năng Sao lưu/Phục hồi (Backup & Recovery)** | Thủ công (phải dùng `pg_dump` từ container). Dễ gây gián đoạn dịch vụ hoặc gián đoạn I/O khi backup.                                                         | Phức tạp (Phải backup đồng bộ cả 2 cơ sở dữ liệu Postgres và ClickHouse để tránh lệch dữ liệu trace/metadata).       | **Tự động & An toàn tuyệt đối.** Hỗ trợ Auto-backup, Snapshots, Point-In-Time Recovery (PITR) không gây downtime.                       |

---

## 2. Lựa chọn phương án tối ưu cho hệ thống RikkeiPay

**Đề xuất:** Chọn **Phương án C (Triển khai Langfuse Self-Host kết nối PostgreSQL External)**.

### Lý do lựa chọn:

1. **Đáp ứng tiêu chuẩn an toàn thông tin tài chính (Banking Security):** RikkeiPay xử lý các giao dịch tài chính nhạy cảm. Việc đưa Database ra ngoài Docker network nội bộ giúp cách ly dữ liệu, áp dụng các chính sách mã hóa (Encryption at rest/in transit), quản lý truy cập chặt chẽ (IAM roles, IP Whitelisting) và tuân thủ các chứng chỉ an toàn bảo mật.
2. **Đảm bảo tính sẵn sàng cao (High Availability) & Khôi phục sự cố:** Các dịch vụ như AWS RDS hoặc Postgres Server vật lý của doanh nghiệp cung cấp cơ chế Multi-AZ, tự động sao lưu định kỳ và khôi phục sự cố chỉ trong vài phút, loại bỏ hoàn toàn rủi ro mất mát dữ liệu giám sát khi container ứng dụng gặp sự cố.
3. **Dễ dàng mở rộng và giảm tải vận hành:** Tách biệt hoàn toàn phần xử lý logic giám sát (Langfuse WebApp/Server trong Docker) và phần lưu trữ dữ liệu (Database). Đội ngũ vận hành (DevOps) không phải tốn thời gian bảo trì hay backup database thủ công trong Docker.

---

## 3. Nhược điểm và rủi ro của các phương án bị loại bỏ

### Phương án A (Chỉ sử dụng PostgreSQL local trong Docker):

- **Rủi ro mất dữ liệu cực cao:** Trường hợp container hoặc docker volume bị xóa do sự cố vận hành mà không có cơ chế backup tự động ngoài, toàn bộ lịch sử trace/logs của hệ thống sẽ bị mất hoàn toàn.
- **Giới hạn hiệu năng:** Khi hệ thống RikkeiPay scale lên hàng chục ngàn giao dịch/ngày, việc ghi log dồn dập vào cùng một Postgres DB nằm trong Docker sẽ nhanh chóng gây nghẽn I/O và cạn kiệt tài nguyên Server.

### Phương án B (Kết hợp PostgreSQL + ClickHouse local):

- **Tốn kém tài nguyên không cần thiết:** Chạy ClickHouse yêu cầu lượng RAM khổng lồ và tài nguyên xử lý cao, không phù hợp nếu triển khai hạ tầng local/stage ban đầu.
- **Rủi ro vận hành & Phức tạp trong Backup:** Việc duy trì tính đồng bộ dữ liệu giữa 2 hệ quản trị CSDL khác nhau (Postgres và ClickHouse) vô cùng phức tạp. Khi gặp sự cố sập nguồn hoặc hỏng ổ đĩa, việc khôi phục đồng bộ cả 2 database này là thách thức rất lớn đối với đội ngũ vận hành.

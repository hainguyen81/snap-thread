# ⚙️ BUSINESS FLOW SPECIFICATION: SNAPTHREAD

### 📑 Mô tả Luồng Nghiệp vụ
SnapThread vận hành theo mô hình **Event-Driven Architecture (Kiến trúc hướng sự kiện)** kết hợp với **Edge Processing (Xử lý tại biên)**. Luồng nghiệp vụ được thiết kế để tách biệt quá trình nạp tệp tin nhị phân dung lượng lớn và quá trình đồng bộ hóa metadata. Việc sử dụng Message Queue (Amazon SQS) làm trung gian giúp hệ thống đảm bảo tính bền vững dữ liệu ngay cả khi tầng Database gặp sự cố hoặc quá tải đột ngột.

### 🌊 Diễn giải các giai đoạn chính
1.  **Giai đoạn nạp ảnh (Secure Ingestion):** Client thực hiện nén ảnh và lấy quyền upload trực tiếp lên S3 qua Presigned URL. Bước này giải phóng hoàn toàn băng thông và bộ nhớ cho cụm API Backend.
2.  **Giai đoạn đồng bộ hóa (Metadata Sync):** Sau khi upload thành công, Client gửi tọa độ chú thích và ngữ cảnh thảo luận về API. Tại đây, cơ chế Row-Level Security (RLS) được thực thi để kiểm tra quyền hạn tổ chức.
3.  **Giai đoạn chịu tải & Kháng lỗi (Resilience Layer):** Toàn bộ yêu cầu ghi được chuyển qua Message Queue. Nếu hệ thống ổn định, dữ liệu sẽ được commit vào RDS PostgreSQL. Nếu có sự cố, dữ liệu nằm an toàn trong hàng đợi (DLQ) chờ tái xử lý.
4.  **Giai đoạn phản hồi thực tế (Real-time Broadcast):** WebSocket đảm nhiệm việc thông báo cho các bên liên quan (Kỹ sư, Mua hàng) về sự cố mới mà không cần F5 trình duyệt.

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 Ứng dụng Client
    participant S3 as 📦 Kho AWS S3
    participant SQS as 📥 Hàng đợi SQS
    participant Srv as ⚙️ Hệ thống Backend

    Note over App: Giai đoạn 1: Tối ưu tại thiết bị
    App->>App: Nén ảnh & Tạo mã định danh UUID
    
    Note over App, Srv: Giai đoạn 2: Thiết lập nạp bảo mật
    App->>Srv: POST /photos/presigned-url
    Srv-->>App: Trả về Presigned URL + S3 Key

    Note over App, S3: Giai đoạn 3: Tải ảnh trực tiếp
    App->>S3: PUT File ảnh thô lên thẳng S3
    S3-->>App: 200 OK (Ghi file thành công)

    Note over App, Srv: Giai đoạn 4: Đồng bộ Metadata
    App->>Srv: POST /annotations (Tọa độ, Ngữ cảnh)
    
    rect rgba(30, 41, 59, 0.95)
        Note right of Srv: Giai đoạn 5: Bảo mật & Xếp hàng
        Srv->>Srv: Kiểm tra điều kiện RBAC & RLS
        Srv->>SQS: Đẩy gói tin vào hàng đợi Ingest
        SQS-->>Srv: ACK (Đã lưu gói tin)
        Srv-->>App: 202 Accepted (Ghi nhận)
    end

    Note over SQS, Srv: Giai đoạn 6: Lưu trữ bất đồng bộ
    SQS->>Srv: Thực thi Giao dịch Commit vào DB
    Srv-->>SQS: Xác nhận xóa tin nhắn khỏi hàng đợi

    Note over Srv, App: Giai đoạn 7: Đồng bộ thời gian thực
    Srv->>App: Phát tín hiệu WS (Cập nhật UI lập tức)

    opt Sự cố hệ thống (Cầu dao ngắt)
        SQS->>SQS: Chuyển dữ liệu vào hàng đợi lỗi (DLQ)
        Note over SQS: Chờ Redrive tái đồng bộ khi DB Online
    end
```

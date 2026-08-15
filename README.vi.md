---
project_name: "SnapThread"
sub_system: "Visual Collaboration Core"
document_type: "Technical Architecture & System Design Specification"
status: "Draft / MVP Proposal"
version: "1.0.0"
---

# 🚀 TỔNG QUAN DỰ ÁN: SNAPTHREAD

### 📝 Mô tả Dự án
**SnapThread** là nền tảng giao tiếp bất đồng bộ thời gian thực, hiệu năng cao, được thiết kế nhằm tối ưu hóa luồng phản hồi giữa công nhân vận hành hiện trường, kỹ sư và bộ phận mua hàng. Hệ thống cho phép người dùng tại nhà máy hoặc các địa điểm từ xa chụp ảnh sự cố ngay lập tức, vẽ đè các lớp chú thích dạng vector (như khung bao, mũi tên, hình tròn) và mở các luồng thảo luận ngữ cảnh gắn trực tiếp với tọa độ không gian chính xác trên hình ảnh tài sản.

Bằng cách ưu tiên mô hình hạ tầng không máy chủ (Zero-Infrastructure) và chuyển toàn bộ tải trọng tính toán hình ảnh về phía trình duyệt của client, SnapThread loại bỏ nhu cầu sử dụng các máy chủ xử lý ảnh nặng nề nhằm đạt tốc độ tối đa, giảm chi phí vận hành và khả năng mở rộng cộng tác linh hoạt dưới áp lực thời gian bàn giao gấp rút.
---

# Tài liệu Thiết kế Kiến trúc Kỹ thuật
**Dự án:** SnapThread (Nền tảng cộng tác trực quan ngành Sản xuất & Kỹ thuật)  
**Tác giả:** Kỹ sư Trưởng Hệ thống  

---

## 1. 🎯 Tóm tắt Dự án & Tiếp cận Chiến lược
Tài liệu này phác thảo kiến trúc kỹ thuật ban đầu cho "SnapThread", nền tảng giao tiếp trực tuyến giúp tinh giản quy trình cộng tác qua tài nguyên hình ảnh. Để đẩy nhanh tốc độ đưa sản phẩm ra thị trường và giảm thiểu khối lượng vận hành hệ thống giai đoạn đầu (MVP), chiến lược thiết kế ưu tiên sử dụng dịch vụ đám mây quản lý hoàn toàn (PaaS/Serverless). Mô hình này giải phóng đội ngũ kỹ sư khỏi bài toán quản lý máy chủ vật lý, tập trung nguồn lực xây dựng logic nghiệp vụ và tối ưu hóa tính năng.

## 2. 💡 Các Giả định Kiến trúc Cốt lõi
* **Quy mô & Tải lượng hệ thống:** Triển khai thử nghiệm cho các nhà máy doanh nghiệp lớn (quy mô trên 500 nhân sự hiện trường). Giai đoạn đầu tập trung vào tính chính xác của dữ liệu, phân quyền đa tổ chức (multi-tenant) và tính bảo mật thay vì chịu tải lượng truy cập khổng lồ.
* **Đặc tính Dữ liệu:** Hình ảnh kỹ thuật hoặc ảnh chụp linh kiện (PNG/JPEG) có dung lượng trung bình từ 5MB đến 10MB mỗi tệp tin.
* **Ràng buộc Mạng lưới:** Kỹ sư và công nhân làm việc trong môi trường nhà máy chịu ảnh hưởng của kết cấu kim loại, sóng Wi-Fi/4G không ổn định. Kiến trúc phải duy trì trạng thái dữ liệu cục bộ phía client khi mất kết nối đột ngột.
* **Tổ chức Nhân sự:** Cấu trúc mã nguồn phải hỗ trợ khả năng lập trình song song độc lập, giảm thiểu xung đột mã khi đội ngũ mở rộng quy mô.

## 3. 🥞 Lựa chọn Ngăn xếp Công nghệ
Ngăn xếp công nghệ được lựa chọn nhằm cân bằng giữa khả năng triển khai nhanh chóng và khả năng bảo trì lâu dài ở quy mô doanh nghiệp.
* **Frontend Framework:** `React.js` kết hợp `TypeScript` + `Vite` giúp biên dịch siêu nhanh và đảm bảo an toàn kiểu dữ liệu (type safety).
* **Xử lý Canvas:** `Konva.js` (Thư viện bọc HTML5 Canvas) để xử lý mượt mà các hoạt động vẽ chú thích phía client (vẽ hình tròn, kéo thả thẻ chữ) mà không gây giật lag trên các thiết bị di động hoặc máy tính bảng cấu hình thấp.
* **Backend API:** `Python (FastAPI)` triển khai trên `AWS Lambda` (thông qua Serverless Framework). FastAPI tự động khởi tạo tài liệu OpenAPI chuẩn chỉnh và mang lại hiệu năng xử lý bất đồng bộ hàng đầu.
* **Cơ sở dữ liệu chính:** `Amazon RDS for PostgreSQL`. Cung cấp khả năng hỗ trợ gốc cho các luồng giao tiếp có quan hệ chặt chẽ, đảm bảo tính toàn vẹn của giao dịch (transactional integrity) và chỉ mục mạnh mẽ cho dữ liệu có cấu trúc.
* **Lớp lưu trữ:** `Amazon S3` kích hoạt chế độ Intelligent-Tiering để tự động tối ưu hóa chi phí lưu trữ cho các hình ảnh lịch sử ít truy cập.
* **Đồng bộ thời gian thực:** `AWS API Gateway (WebSockets)` quản lý các trạng thái kết nối hai chiều nhằm gửi phản hồi tin nhắn trong luồng hội thoại ngay lập tức.

### 💻 3.1 API Sinh S3 Presigned URL (Python & Boto3)
Luồng nạp dữ liệu này cho phép client tải trực tiếp file ảnh nhị phân lên Amazon S3, loại bỏ hoàn toàn nguy cơ gây cạn kiệt tài nguyên RAM của hệ thống API trung gian:

```python
import uuid
import boto3
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from botocore.config import Config

app = FastAPI()

s3_client = boto3.client(
    's3',
    region_name='ap-northeast-1',
    config=Config(signature_version='s3v4')
)

BUCKET_NAME = "production-operator-attachments-ap-northeast-1"
SUPPORTED_MEDIA_TYPES = {"image/jpeg", "image/png"}

class PresignedUrlRequest(BaseModel):
    organization_id: str
    file_type: str

@app.post("/api/v1/photos/presigned-url")
async def get_presigned_url(payload: PresignedUrlRequest):
    if payload.file_type not in SUPPORTED_MEDIA_TYPES:
        raise HTTPException(status_code=400, detail="INVALID_MEDIA_TYPE")
        
    ext = "jpg" if payload.file_type == "image/jpeg" else "png"
    object_key = f"tenants/{payload.organization_id}/uploads/{uuid.uuid4()}.{ext}"
    
    try:
        url = s3_client.generate_presigned_url(
            'put_object',
            Params={
                'Bucket': BUCKET_NAME,
                'Key': object_key,
                'ContentType': payload.file_type
            },
            ExpiresIn=900 
        )
        return {
            "upload_url": url,
            "object_key": object_key
        }
    except Exception as e:
        raise HTTPException(status_code=500, detail="STORAGE_INIT_FAILED")
```

### 📂 3.2 Cấu trúc Thư mục Dự án Mô hình Enterprise Monorepo
Mã nguồn dự án được phân tách rõ ràng theo mô hình Monorepo, cho phép các nhóm kỹ sư Frontend và Backend phát triển song song mà không gây xung đột hệ thống:

```text
├── .github/workflows/          # Đường ống CI/CD tự động (GitHub Actions)
│   └── deploy.yml
├── backend/                    # Mã nguồn dịch vụ không máy chủ (Serverless Backend)
│   ├── src/
│   │   ├── api/                # Các Router chính của FastAPI (V1 Core)
│   │   ├── core/               # Kết nối CSDL, Cấu hình bảo mật, AWS Clients
│   │   ├── models/             # Định nghĩa thực thể dữ liệu (SQLModel)
│   │   └── services/           # Xử lý logic nghiệp vụ cốt lõi (Business Logic)
│   ├── tests/                  # Kịch bản kiểm thử tự động với Pytest
│   ├── serverless.yml          # File định nghĩa hạ tầng dưới dạng code (IaC) trên AWS
│   └── requirements.txt
├── frontend/                   # Mã nguồn ứng dụng giao diện (React Client)
│   ├── src/
│   │   ├── components/         # Các thành phần tái sử dụng (Canvas, UI components)
│   │   ├── hooks/              # Các React Hooks tùy chỉnh (Bộ máy đồng bộ offline)
│   │   └── services/           # Các dịch vụ gọi REST API và WebSocket
│   ├── package.json
│   └── vite.config.ts
└── README.md
```

### 📷 3.3 Bộ máy Nén ảnh phía Trình duyệt (Client-Side Progressive Image Compression)
Để tối ưu hóa dung lượng truyền tải mạng và tiết kiệm chi phí băng thông, ứng dụng Frontend tự động xử lý nén dữ liệu qua Web Worker trước khi gửi yêu cầu URL:
* Ảnh thô gốc độ phân giải cao (~12MB) được lấy mẫu lại (resample) xuống kích thước cố định 2048x1536 bằng thuật toán nội suy song khối (Bicubic Interpolation).
* Tệp tin được xuất dưới dạng Progressive JPEG với chất lượng 80%. Quy trình này giảm ~85% dung lượng file (xuống còn ~1.5MB) nhưng vẫn bảo toàn độ tương phản sắc nét của vết nứt, vết xước, rút ngắn thời gian upload xuống dưới 2 giây.

## 4. 🗺️ Sơ đồ Kiến trúc Hệ thống Tổng thể
Kiến trúc phân tách rõ ràng luồng nạp file nhị phân và luồng đồng bộ metadata, tự động co giãn dựa trên sự kiện kích hoạt.

```text
[ Trình duyệt của Công nhân Hiện trường / Kỹ sư ]
   │
   ├──► (1) Yêu cầu Presigned URL ──► [ AWS API Gateway (REST) ] ──► [ AWS Lambda ]
   │                                                                      │
   ├──► (2) Tải trực tiếp file Nhị phân ──────────────────────────────────┼──► [ Amazon S3 ]
   │                                                                      │
   ├──► (3) Gửi Metadata/Bình luận ─► [ AWS API Gateway (WebSockets) ]    │
   │                                           │                          │
   │                                           ▼                          ▼
   └───────────────────────────────────► [ Lambda Workers ] ──────► [ Amazon RDS (PostgreSQL) ]
                                               │
                                               ▼
                                     [ Amazon CloudWatch ] ──► [ Slack Alerts ]
```

### Các Luồng Xử lý Kiến trúc Cốt lõi
1. **Nạp ảnh Bất đồng bộ:** Trình duyệt sử dụng đường dẫn S3 Presigned URL để đẩy file nhị phân thẳng lên S3 bucket, giải phóng hoàn toàn áp lực xử lý cho các máy chủ backend.
2. **Chú thích dựa trên Dữ liệu gốc:** Tọa độ vẽ `(x, y, radius)` được lưu riêng biệt dưới dạng các dòng dữ liệu JSONB trong database. Ảnh gốc được giữ nguyên trạng nhằm phục vụ mục đích lưu trữ bằng chứng thô kỹ thuật.
3. **Lớp Luồng dữ liệu Phản ứng:** AWS API Gateway WebSockets quản lý việc duy trì trạng thái kết nối trực tiếp, chỉ gọi thực thi hàm Lambda khi có sự kiện đẩy tin nhắn.

## 5. 🧮 Sơ đồ Quan hệ Thực thể Cơ sở dữ liệu (ERD)
Mô hình quan hệ có cấu trúc được lựa chọn để duy trì tính toàn vẹn tham chiếu nghiêm ngặt và đồng bộ khóa Tenant trên toàn bộ hệ thống lưu trữ luồng tin nhắn.

```text
  +-------------------+          +-------------------+

  |   ORGANIZATIONS   |          |     USERS         |
  +-------------------+          +-------------------+

  | pk: id            |◄-------- | pk: id            |
  |     name          |          | fk: org_id        |
  |     tier          |          |     name          |
  +-------------------+          |     role_type     |
                                 +-------------------+
                                           │
                                           │ 1
                                           ▼ 0..*
  +-------------------+          +-------------------+

  |   PHOTOS          |          |   ANNOTATIONS     |
  +-------------------+          +-------------------+

  | pk: id            |◄-------- | pk: id            |
  | fk: org_id        |          | fk: org_id        |
  | fk: uploaded_by   |          | fk: photo_id      |
  |     s3_bucket_key |          | fk: created_by    |
  |     created_at    |          |     vector_coords | (JSONB)
  +-------------------+          +-------------------+
                                           │
                                           │ 1
                                           ▼ 1
                                 +-------------------+

                                 |   MESSAGE_THREADS |
                                 +-------------------+

                                 | pk: id            |
                                 | fk: org_id        |
                                 | fk: annotation_id |
                                 |     is_resolved   |
                                 +-------------------+
                                           │
                                           │ 1
                                           ▼ 0..*
                                 +-------------------+

                                 |   COMMENTS        |
                                 +-------------------+

                                 | pk: id            |
                                 | fk: org_id        |
                                 | fk: thread_id     |
                                 | fk: user_id       |
                                 |     message_text  |
                                 |     created_at    |
                                 +-------------------+
```

### 🧩 5.1 Chi tiết Cấu trúc Dữ liệu JSONB cho Khối Chú thích (Annotations)
Mọi loại hình vẽ hình học (hình tròn, khung vuông, mũi tên) được ánh xạ tọa độ theo tỷ lệ **phần trăm (%)** kết hợp góc xoay để đảm bảo hiển thị chuẩn xác trên mọi độ phân giải màn hình hoặc hướng xoay của camera:

```json
{
  "type": "circle", 
  "bounding_box": {
    "x_min_pct": 12.45,
    "y_min_pct": 45.20,
    "width_pct": 8.50,
    "height_pct": 8.50
  },
  "geometry": {
    "center_x_pct": 16.70,
    "center_y_pct": 49.45,
    "radius_pct": 4.25
  },
  "canvas_meta": {
    "original_width_px": 4032,
    "original_height_px": 3024,
    "exif_rotation_deg": 90,
    "stroke_color": "#FF0000",
    "stroke_width": 3
  }
}
```

## 6. ⚖️ Đánh đổi Kỹ thuật mang tính Chiến lược

| Lựa chọn Kỹ thuật | Nợ kỹ thuật / Rủi ro chấp nhận | Chiến lược & Biện pháp giảm thiểu |
| :--- | :--- | :--- |
| **Điện toán Không máy chủ AWS Lambda** | **Cold Starts:** Độ trễ (1-3s) có thể xuất hiện trong lần khởi tạo container đầu tiên. | Ưu tiên hàng đầu cho giai đoạn MVP là tốc độ triển khai. Có thể bổ sung cấu hình Provisioned Concurrency để triệt tiêu độ trễ sau này. |
| **Relational DB (PostgreSQL)** | **Giới hạn Mở rộng Dọc:** Quy trình mở rộng ngang phức tạp hơn so với các kho lưu trữ NoSQL. | Logic hệ thống phụ thuộc hoàn toàn vào cấu trúc dữ liệu quan hệ chặt chẽ. SQL giúp đảm bảo các câu lệnh join phức tạp hoạt động ổn định và chính xác. |
| **Canvas phía Client** | **Device Inconsistency:** Nguy cơ lệch pixel nhỏ giữa các tỷ lệ hiển thị màn hình khác nhau. | Xử lý tọa độ canvas bằng tỷ lệ phần trăm giúp loại bỏ hoàn toàn các tầng dựng ảnh phức tạp ở backend, đẩy nhanh tiến độ làm sản phẩm. |

## 7. 🔒 Rào chắn Bảo vệ Phi chức năng

### 🛡️ Chiến lược Phân quyền Đa tầng (Multi-Tenancy) & Quản lý Quyền truy cập (RBAC)
Cơ chế cách ly dữ liệu giữa các công ty khách hàng được xử lý triệt để ngay tại tầng dữ liệu bằng tính năng **PostgreSQL Row-Level Security (RLS)** thông qua Session context kết nối động:

```sql
ALTER TABLE photos ENABLE ROW LEVEL SECURITY;
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;

CREATE POLICY photo_tenant_isolation_policy ON photos FOR ALL USING (org_id = current_setting('app.current_org_id', true));
CREATE POLICY comment_tenant_isolation_policy ON comments FOR ALL USING (org_id = current_setting('app.current_org_id', true));

BEGIN;
SET LOCAL app.current_org_id = 'org_enterprise_tenant_991';
SELECT * FROM photos; 
COMMIT;
```

#### 📋 Ma trận Phân quyền theo Vai trò (RBAC Matrix)

| Vai trò (Role) | Thao tác trên Ảnh | Thao tác trên Chú thích | Thao tác trên Bình luận |
| :--- | :--- | :--- | :--- |
| **Factory Worker** | Xem ảnh phân xưởng, Tạo yêu cầu tải lên | Vẽ chú thích sự cố | Bình luận trên luồng do mình tạo ra |
| **Mechanical Engineer** | Xem toàn bộ kho tài liệu kỹ thuật dự án | Xem và ghi các chú thích chuyên môn | Toàn quyền thảo luận và đóng luồng sự cố |
| **Procurement** | Chỉ xem các ảnh được gắn thẻ linh kiện | Xem metadata của chú thích | Thảo luận trong luồng liên quan giá cả |

### 🔄 7.1 Chiến lược Kháng lỗi Mạng & Chế độ Ngoại tuyến (Offline Mode)
Ứng dụng Frontend quản lý dữ liệu cục bộ để xử lý tình trạng mạng chập chờn tại phân xưởng:
1. **Bộ nhớ tạm Cục bộ IndexedDB:** Nếu thiết bị mất mạng (`navigator.onLine === false`), file ảnh dạng blob và metadata chú thích sẽ tự động ghi vào `IndexedDB`.
2. **Tiến trình Đồng bộ Ngầm:** Một Service Worker chạy nền theo dõi trạng thái mạng, tự động đẩy dữ liệu lên server theo thứ tự hàng đợi (FIFO) ngay khi thiết bị có kết nối trở lại.

### 🚀 7.2 Tự động hóa Hạ tầng: GitHub Actions CI/CD Pipeline
Quy trình kiểm thử và tự động hóa triển khai hạ tầng được thiết lập qua file cấu hình `.github/workflows/deploy.yml`:

```yaml
name: SnapThread Continuous Integration & Deployment
on:
  push:
    branches: [ main ]
jobs:
  quality-gate-and-test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v5
      with:
        python-version: '3.11'
    - run: |
        python -m pip install --upgrade pip
        pip install ruff pytest fastapi boto3
    - run: ruff check .
    - run: pytest
  deploy-to-staging:
    needs: quality-gate-and-test
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: '20'
    - run: npm install -g serverless
    - uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ap-northeast-1
    - run: serverless deploy --stage staging
```

### 🔄 7.3 Kiểm soát Xử lý Đồng thời & Quản lý Khóa bí mật
* **Xử lý Đồng thời:** Áp dụng mô hình Kiểm soát đồng thời lạc quan (OCC) qua trường `version_id (INT)` để ngăn hiện tượng xungดูก dữ liệu khi nhiều kỹ sư cùng thực hiện cập nhật trạng thái luồng chat.
* **Quản lý Khóa bí mật:** Tách biệt cấu hình khỏi mã nguồn. Thông tin tài khoản và chuỗi kết nối database được Lambda Backend gọi động từ AWS Secrets Manager thông qua quyền hạn phân cấp của IAM Role.

## 7.6 🚨 Xử lý Ngoại lệ Toàn cục (Global Exception Handling) & Kháng lỗi Hệ thống
1. **FastAPI Exception Middleware:** Hệ thống bẫy lỗi tập trung tại lớp ngoài cùng (Edge), chuẩn hóa mọi lỗi hạ tầng về định dạng RFC 7807, tuyệt đối không trả về log lỗi database thô cho client.
2. **Cơ chế Cầu dao cách ly (Circuit Breaker):** Khi database chính gặp sự cố kết nối, hệ thống tự động chuyển hướng các yêu cầu lưu trữ dữ liệu khẩn cấp vào hàng đợi **Amazon SQS Dead Letter Queue (DLQ)** để duy trì tính hoạt động liên tục cho ứng dụng.

```text
[ Amazon SQS DLQ ] ──► (1) Kích hoạt Tự động ──► [ AWS Lambda Redrive Worker ]
                                                          │
   ┌──────────────────────────────────────────────────────┴──► (2) Kiểm tra Sức khỏe DB
   │
   ▼ (3) Xử lý dữ liệu
[ Amazon RDS (PostgreSQL) ] ◄── (5) Thành công (Xóa gói tin khỏi SQS)
            │
            └──► (4) Thất bại ──► [ Tính toán Trễ tăng dần + Jitter ] ──► [ Trả lại DLQ ]
```

### 🔁 7.6.1 Quy trình Xử lý Tiếp tục & Tái đồng bộ Dữ liệu từ Hàng đợi Lỗi (DLQ Redrive Pipeline)
Khi Hệ quản trị Cơ sở dữ liệu chính (PostgreSQL) khôi phục thành công sau sự cố, hệ thống cần tiêu thụ các gói tin báo cáo đang bị ứ đọng trong Amazon SQS DLQ một cách an toàn mà không gây ra hiện tượng "nghẽn mạng" (Stampede Effect) lên cụm database.
1. **Điều tiết luồng Tái đồng bộ tự động (DLQ Redrive):** Một hàm **AWS Lambda Redrive Worker** được cấu hình để lắng nghe hàng đợi lỗi. Tuy nhiên, chỉ số chạy song song (Concurrency limit) được bóp chặt ở mức tối thiểu (ví dụ: tối đa 5 tiến trình chạy cùng lúc) để kiểm soát tốc độ ghi, tránh làm sập database một lần nữa khi vừa mới hoạt động lại.
2. **Xác thực Trạng thái Database Động:** Trước khi rút các tin nhắn ra khỏi hàng đợi để xử lý, Worker sẽ thực thi một câu lệnh kiểm tra sức khỏe nông (Shallow Health Check: `SELECT 1;`) tới PostgreSQL. Nếu kết nối bị lỗi hoặc DB chưa sẵn sàng nhận tải lớn, tiến trình sẽ lập tức thoát, giữ nguyên dữ liệu an toàn trong hàng đợi.
3. **Cơ chế Ghi dữ liệu Bất biến (Idempotent Ingestion):** Vì một gói tin sự cố có thể bị đẩy đi đẩy lại nhiều lần trong quá trình thử lại, logic của mã nguồn Lambda bắt buộc phải sử dụng cơ chế ghi bất biến. Sử dụng các câu lệnh dạng Upsert (`ON CONFLICT DO NOTHING`) dựa trên mã định danh duy nhất `photo_id` hoặc `comment_id` để đảm bảo dữ liệu không bao giờ bị ghi trùng lặp (Duplicate) trong Database.
4. **Áp dụng Trễ tăng dần kết hợp Nhiễu ngẫu nhiên (Exponential Backoff & Jitter):** Nếu quá trình ghi dữ liệu gặp lỗi khóa tạm thời (Row Lock) do database đang bị nghẽn tải, Worker sẽ lùi thời gian thử lại theo cấp số nhân kết hợp một khoảng nhiễu ngẫu nhiên để phân tán áp lực lên database.
5. **Xác nhận Hoàn tất & Xóa Gói tin (Acknowledgment):** Gói tin chỉ được xóa bỏ hoàn toàn khỏi hàng đợi SQS sau khi transaction của PostgreSQL trả về kết quả thành công (`COMMIT`). Điều này đảm bảo dữ liệu của công nhân hiện trường không bao giờ bị mất (Zero Data Loss).

### 🚨 7.6.2 Cơ chế Giám sát Thời gian thực & Cảnh báo Sự cố qua Slack (Incident Alerting)
Hệ thống cấu hình một bộ giám sát **Amazon CloudWatch Alarm** theo dõi chỉ số `ApproximateNumberOfMessagesVisible` của SQS. Nếu hàng đợi lỗi tích tụ vượt quá 10 gói tin trong 5 phút, cảnh báo kích hoạt sẽ gửi dữ liệu qua **Amazon SNS** tới một hàm **AWS Lambda Notifier** để bắn thẻ thông báo lỗi trực quan về kênh Slack kỹ thuật nội bộ:

```json
{
  "text": "🚨 *CẢNH BÁO SỰ CỐ NGHIÊM TRỌNG: LỖI NẠP DỮ LIỆU HỆ THỐNG*",
  "attachments": [
    {
      "color": "#FF0000",
      "fields": [
        { "title": "Thành phần Hạ tầng", "value": "Amazon SQS DLQ (`snapthread-ingest-dlq`)", "short": true },
        { "title": "Trạng thái Cảnh báo", "value": "🔴 ALARM BREACHED", "short": true },
        { "title": "Số gói tin bị kẹt", "value": "34 Messages Thất bại", "short": true },
        { "title": "Nguyên nhân Cốt lõi", "value": "Mất kết nối tới Amazon RDS PostgreSQL (Connection Timeout)", "short": false }
      ],
      "footer": "Hệ thống Tự động hóa AWS CloudWatch"
    }
  ]
}
```

### 🔏 7.7 Tính Bất biến của Lưu trữ Vật lý & Phòng chống Mã độc Tống tiền (Ransomware)
Để đáp ứng tiêu chuẩn tuân thủ nghiêm ngặt và ngăn chặn hoàn toàn rủi ro hủy hoại dữ liệu, vô tình xóa file, hoặc thao túng bằng chứng lỗi từ hiện trường, các rào chắn sau được cấu hình trực tiếp tại tầng lưu trữ vật lý của đám mây:
* **Kích hoạt S3 Object Versioning:** Tính năng lưu trữ đa phiên bản được bật toàn cục trên bucket `snapthread-secure-assets`. Mọi thao tác xóa phát sinh do lỗi code ứng dụng hoặc tài khoản kỹ sư bị chiếm quyền sẽ chỉ tạo ra một "Delete Marker", cho phép khôi phục lại dữ liệu gốc tại bất kỳ thời điểm nào trong lịch sử.
* **S3 Object Lock (Mô hình WORM - Ghi một lần, Đọc nhiều lần):** Các tệp nhật ký kiểm toán kỹ thuật (Audit trails) được khóa cứng bằng chính sách tuân thủ (Compliance mode) trong vòng 1 năm, khiến dữ liệu trở nên bất biến tuyệt đối trước pháp luật.

### ⚡ 7.8 Tối ưu hóa Kết nối Cơ sở dữ liệu Hiệu năng cao qua AWS RDS Proxy
Do các thực thể AWS Lambda co giãn (scale-out) rất nhanh theo chiều ngang vào các khung giờ đổi ca (ví dụ: hàng trăm công nhân cùng truy cập báo cáo lúc 5:00 chiều), một thực thể PostgreSQL thông thường sẽ lập tức bị sập do cạn kiệt tài nguyên kết nối (Lỗi `Too many connections`). Kiến trúc inject thêm thành phần **AWS RDS Proxy** nằm giữa lớp Lambda và cụm Cơ sở dữ liệu:
* **Connection Pooling:** RDS Proxy duy trì một bể các kết nối ấm (warm connections) sẵn có tới PostgreSQL, giảm thiểu thời gian khởi tạo kết nối và độ trễ hệ thống tới 90%.
* **Kháng lỗi khi Chuyển vùng (Failover Resilience):** Khi xảy ra sự cố chuyển vùng database (Multi-AZ Failover), RDS Proxy tự động duy trì hàng đợi kết nối ứng dụng mà không cần đợi cập nhật DNS của hệ thống, giảm thời gian chết (Downtime) từ 30 giây xuống dưới 2 giây.

## 8. 👥 Chiến lược Nhân sự & Mở rộng Đội ngũ
Với tư cách là kỹ sư nền tảng đầu tiên thiết lập hệ thống này, kiến trúc này trực tiếp định hình các yêu cầu tuyển dụng cấp bách sắp tới của chúng ta:
* **Giai đoạn 1 (Tháng 1 - Xác thực):** 1 Kỹ sư (Bản thân) tập trung xây dựng core API và thiết lập đường ống S3, PostgreSQL.
* **Giai đoạn 2 (Tháng 2 - Tăng tốc):** Điều chuyển/Tuyển dụng thêm **1 Chuyên gia Frontend** để quản lý các luồng xử lý canvas phức tạp trên di động và **1 Kỹ sư Sản phẩm (Product Engineer)** để xây dựng hệ thống thông báo và các luồng cộng tác.

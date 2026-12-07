# AMD201 — Nhóm 1: Poll & Survey Builder (Microservices)

Hệ thống tạo bình chọn nhanh (Poll) & khảo sát (Survey) theo kiến trúc **Microservices** sử dụng **ASP.NET Core 8 Web API**, **Ocelot API Gateway** (kèm Rate Limiting & Caching), và **SQLite** (Database-per-Service).

## 1. Kiến trúc hệ thống

```text
Client (Web UI / Postman)
        │  HTTP/HTTPS (chỉ gọi duy nhất qua cổng 9999)
        ▼
┌───────────────────────────┐
│      OcelotGateway        │  Port 9999 (RateLimit + FileCache + Web UI)
└─────────────┬─────────────┘
              │
     ┌────────┴────────┐
     ▼                 ▼
┌──────────────┐ ┌──────────────┐
│ PollService  │ │ VoteService  │
│  Port 1234   │ │  Port 5678   │
│  (poll.db)   │ │  (vote.db)   │
└──────────────┘ └──────────────┘
```

### Danh sách API qua Ocelot Gateway (`http://localhost:9999`)
- **PollService**
  - `GET /gateway/surveys` — Lấy danh sách khảo sát (có RateLimit & Cache)
  - `GET /gateway/surveys/{id}` — Xem chi tiết 1 khảo sát
  - `POST /gateway/surveys` — Tạo khảo sát mới
  - `DELETE /gateway/surveys/{id}` — Xóa khảo sát
- **VoteService**
  - `POST /gateway/votes` — Gửi lượt bình chọn
  - `GET /gateway/votes/results/{surveyId}` — Xem thống kê số phiếu & phần trăm
  - `DELETE /gateway/votes/survey/{surveyId}` — Xóa lượt bình chọn của khảo sát

---

## 2. Hướng dẫn cho thành viên code trên Windows (Visual Studio)

Không cần cài SQL Server hay Docker — project dùng **SQLite** tự khởi tạo DB và dữ liệu mẫu ngay khi chạy.

1. Clone repo về máy:
   ```bash
   git clone https://github.com/HenryMDB/amd201-nhom1-poll-survey.git
   ```
2. Mở file **`PollSurvey.sln`** bằng Visual Studio 2022+.
3. Chuột phải vào **`Solution 'PollSurvey'`** → **`Configure Startup Projects...`** → chọn **`Multiple startup projects`** → đặt cả 3 project (`OcelotGateway`, `PollService`, `VoteService`) thành **`Start`** → bấm **OK**.
4. Bấm **F5 (Start)**:
   - Giao diện Web mở tại: `http://localhost:9999`
   - Swagger `PollService`: `http://localhost:1234/swagger`
   - Swagger `VoteService`: `http://localhost:5678/swagger`

### Quy tắc làm việc nhóm trên Git
- Mỗi thành viên tạo nhánh riêng cho tính năng của mình:
  ```bash
  git checkout -b feat/ten-tinh-nang
  ```
- Code xong commit & push nhánh lên GitHub, sau đó tạo **Pull Request** để merge vào `main`.

---

## 3. Quy trình CI/CD tự động (Test → Build → Docker Hub) & Deploy lên Surface Pro 4

```text
Git Push / Pull Request ──► GitHub Actions (dotnet build + dotnet test)
                                    │ (khi Merge vào main & Test PASS)
                                    ▼
                        GitHub Actions (Build & Push 3 Docker Images)
                                    │
                                    ▼
                               Docker Hub (henrymdb/amd201-*)
                                    │ (docker compose pull && up -d)
                                    ▼
                          Surface Pro 4 (Other PC)
                                    │
                                    ▼
                 Cloudflare Tunnel (https://amd201.henrymdb.qzz.io)
```

### Cách 1 (Khuyên dùng — chuẩn workflow Docker Hub, KHÔNG cần build trên Surface)
Mỗi khi nhóm push/merge code vào nhánh `main`:
1. **GitHub Actions** tự chạy Unit Test (`PollSurvey.Tests`). Nếu test đạt, tự build và push 3 image lên Docker Hub:
   - `henrymdb/amd201-poll-service:latest`
   - `henrymdb/amd201-vote-service:latest`
   - `henrymdb/amd201-ocelot-gateway:latest`
2. Trên **Surface Pro 4**, kéo bản mới về chạy:
```bash
docker compose -f docker-compose.hub.yml pull
docker compose -f docker-compose.hub.yml up -d
```

### Cách 2 (Build trực tiếp từ source trên server)
```bash
git pull
docker compose up -d --build
```

### Mở ra Internet qua Cloudflare Tunnel
- Chỉ duy nhất **`OcelotGateway`** mở cổng `9999` ra host (`PollService` và `VoteService` chạy kín trong mạng nội bộ Docker `pollnet`).
- Dữ liệu SQLite được lưu bền vững tại `./docker-data/poll/poll.db` và `./docker-data/vote/vote.db`.
- Trên **Cloudflare Zero Trust → Tunnels**, trỏ Public Hostname (ví dụ `nhom1.ten-mien.qzz.io`) về **`http://localhost:9999`**.

<div align="center">

# VeriChainIDS

**Real-Time AI-Powered Intrusion Detection System & Blockchain Immutable Audit Platform**

[![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![React 18](https://img.shields.io/badge/React-18-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Isolation_Forest-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![SQL Server](https://img.shields.io/badge/SQL_Server-Partitioned_DB-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)

*Hệ thống phát hiện xâm nhập mạng thời gian thực (Real-time IDS) kết hợp Học máy không giám sát, Trí tuệ nhân tạo có giải thích (XAI), thực thi chặn gói tin cấp Kernel (WinDivert) và lưu vết kiểm toán chống giả mạo bằng Blockchain.*

[Kiến trúc 4 tầng](#-kiến-trúc-hệ-thống-4-tier-architecture) • [Cơ chế AI & XAI](#-cơ-chế-phát-hiện-xâm-nhập-ai--xai) • [Cấu trúc mã nguồn](#-cấu-trúc-mã-nguồn) • [Hướng dẫn cài đặt](#-hướng-dẫn-cài-đặt--chạy-hệ-thống)

</div>

---

## Tổng quan

**VeriChainIDS** giải quyết 3 bài toán cốt lõi của các hệ thống giám sát an ninh mạng (IDS/SOC) truyền thống:

1. **Phát hiện tấn công Zero-day & giảm báo động giả (False Positives):** Kết hợp mô hình học không giám sát `Isolation Forest` trên vector 27 đặc trưng mạng cùng Rolling Baseline thích ứng theo hành vi thực tế và Sổ cái Rủi ro (Stateful Risk Ledger).
2. **Phản ứng tự động ở độ trễ thấp (Real-time Enforcement):** Đẩy lệnh cô lập IP hai chiều qua SignalR trực tiếp xuống Edge Agent để chặn gói tin ở tầng Kernel (`WinDivert`) và tường lửa hệ điều hành (`netsh advfirewall`).
3. **Toàn vẹn bằng chứng kiểm toán (Tamper-Proof Audit):** Ghi nhận hàm băm nhật ký sự cố quan trọng lên Blockchain nhằm ngăn chặn kẻ tấn công xóa hoặc chỉnh sửa log sau xâm nhập.

---

## Kiến trúc hệ thống (4-Tier Architecture)

Hệ thống được tách biệt thành **4 tầng độc lập** nhằm tối ưu khả năng mở rộng ngang (Horizontal Scaling) và cô lập tài nguyên xử lý:

```mermaid
graph TD
    subgraph Tier1["Tầng 1: Presentation Tier (React 18 + TypeScript)"]
        UI["SOC Real-time Dashboard<br/>SignalR Client • Alerts • Ticketing • VNPay"]
    end

    subgraph Tier2["Tầng 2: Application Tier (ASP.NET Core 8.0)"]
        API["RESTful API & JWT / RBAC"]
        Hub["SignalR AgentHub (2-Way Command Control)"]
        BG["Background Ticket & SLA Processor"]
        DB[("SQL Server<br/>Monthly Partitioned Log DB")]
        BC["Blockchain Audit Layer"]
        API --> DB
        API --> BC
        Hub --> API
    end

    subgraph Tier3["Tầng 3: Intelligence Tier (Python AI Engine)"]
        FE["27-Dim Feature Extractor"]
        ML["Isolation Forest + RobustScaler (40%)"]
        BL["Exponential Rolling Baseline α=0.15 (30%)"]
        RL["Stateful Risk Ledger + Decay (30%)"]
        FE --> ML & BL
        ML & BL --> RL
    end

    subgraph Tier4["Tầng 4: Edge Collection & Enforcement"]
        Agent["Edge Agent (Health Server :5050)"]
        WD["WinDivert Kernel Packet Drop"]
        FW["Windows Firewall (netsh advfirewall)"]
        Agent --> WD & FW
    end

    UI <-->|"HTTPS / WebSockets"| Tier2
    Tier4 -->|"HTTP Log Push (5s)"| Tier2
    Tier3 <-->|"Poll Logs / Push Alerts"| Tier2
    Tier2 -->|"SignalR Block IP Command"| Tier4
```

---

## Cơ chế phát hiện xâm nhập (AI & XAI)

### 1. Bộ trích xuất Vector 27 đặc trưng (`Al-Engine/ai_engine.py`)
Mỗi chu kỳ 5 giây, lưu lượng theo từng IP được chuẩn hóa thành vector 27 chiều thuộc 4 nhóm:
- **Lưu lượng & Tần suất:** Request count, Total Bytes In/Out, Request Rate, Burstiness.
- **Tỷ lệ giao thức:** SYN/ACK ratio, DNS Amplification ratio, Internal Lateral Movement ratio.
- **Độ hỗn loạn (Shannon Entropy):** Port Entropy & Destination IP Entropy giúp phát hiện chính xác hành vi Port Scanning / Network Scanning.
- **Payload Fingerprinting:** Đếm mẫu khớp dấu hiệu SQLi, XSS, Webshell, Malware, Crypto-mining, Command Injection.

### 2. Chấm điểm bất thường 3 lớp (Ensemble Scoring)
| Thành phần | Trọng số | Cơ chế hoạt động |
| :--- | :---: | :--- |
| **Isolation Forest** | `40%` | Cô lập điểm bất thường với độ phức tạp $O(n)$, thời gian dự đoán `< 10 ms`. |
| **Statistical Rolling Baseline** | `30%` | Trung bình động suy giảm lũy thừa ($\alpha = 0.15$) học hành vi chuẩn theo khung giờ từng server. |
| **Stateful Risk Ledger** | `30%` | Tích lũy điểm rủi ro theo thời gian (`Risk Decay = 0.12 / cycle`), tự động chặn khi vượt ngưỡng `AUTO_BLOCK_THRESHOLD = 0.80`. |

### 3. Trí tuệ nhân tạo có giải thích (Explainable AI & MITRE ATT&CK)
Mỗi cảnh báo đẩy lên Dashboard không chỉ hiển thị điểm bất thường mà đi kèm đầy đủ ngữ cảnh cho kỹ thuật viên SOC:
- **Feature Deviation Analysis:** Chỉ rõ chỉ số lệch chuẩn so với Baseline (VD: `Request Rate` tăng 4.5x, `Port Entropy = 0.88`).
- **Payload Evidence Extraction:** Đính kèm tối đa 5 chuỗi Payload/Header thô gây vi phạm.
- **MITRE ATT&CK Mapping:** Tự động gắn mã kỹ thuật (VD: `T1190`, `T1046`) kèm giải thích ngôn ngữ tự nhiên.

---

## Cấu trúc mã nguồn

```text
VeriChainIDS/
├── Frontend/              # React 18 + TypeScript + TailwindCSS SOC Dashboard
├── Backend/               # ASP.NET Core 8.0 API, SignalR AgentHub, EF Core, JWT Auth
├── Al-Engine/             # Python AI Engine (27-dim extractor, Isolation Forest, Risk Ledger)
├── Agent/                 # Edge Agent (agent_core.py, windivert_blocker.py, netsh enforcement)
├── Blockchain/            # Lớp lưu vết & xác thực toàn vẹn nhật ký kiểm toán
├── Database/              # SQL Server scripts & Monthly Partitioning schema
├── DemoLauncher/          # Công cụ khởi chạy nhanh các thành phần demo
├── Demo_Tools/            # Bộ kịch bản mô phỏng tấn công kiểm thử (DDoS, Port Scan, SQLi...)
└── VeriChainIDS.sln       # Visual Studio Solution
```

---

## Hướng dẫn cài đặt & chạy hệ thống

### Yêu cầu môi trường
- **.NET 8.0 SDK**
- **Node.js 18+** & **npm**
- **Python 3.10+** (`scikit-learn`, `numpy`, `requests`, `pydivert`)
- **Microsoft SQL Server 2019 / 2022**

### Khởi chạy nhanh
1. **Khởi tạo cơ sở dữ liệu:** Chạy các script SQL trong thư mục `Database/` trên SQL Server và cập nhật Connection String trong `Backend/VeriChainIDS.API/appsettings.json`.
2. **Chạy Backend API (.NET 8):**
   ```bash
   cd Backend/VeriChainIDS.API
   dotnet restore
   dotnet run
   ```
3. **Chạy AI Engine (Python):**
   ```bash
   cd Al-Engine
   pip install -r requirements.txt
   python ai_engine.py
   ```
4. **Chạy Frontend Dashboard (React):**
   ```bash
   cd Frontend
   npm install
   npm run dev
   ```
5. **Chạy Edge Agent (chạy với quyền Administrator để kích hoạt WinDivert / Firewall):**
   ```bash
   cd Agent
   python windivert_blocker.py
   ```

---

## Ảnh minh họa hệ thống

> *Gợi ý: Bạn chụp 2–3 ảnh màn hình thực tế (SOC Dashboard, Cảnh báo XAI/MITRE ATT&CK, Terminal chặn IP WinDivert), lưu vào thư mục `docs/screenshots/` rồi bỏ comment các dòng bên dưới.*

<!--
![SOC Dashboard](docs/screenshots/dashboard.png)
![XAI Alert & MITRE Mapping](docs/screenshots/alerts.png)
-->

---

## Tác giả

**Nguyễn Trần Gia Bảo** — Lead Architect & Full-stack Developer  
- GitHub: [@BaoNe2204](https://github.com/BaoNe2204)
- Email: `minhtenbao24@gmail.com`

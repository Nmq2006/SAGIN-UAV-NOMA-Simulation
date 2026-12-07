[🇬🇧 English](README.md) | 🇻🇳 Tiếng Việt
# Dự án Mô phỏng SAGIN-UAV-NOMA

Khung mô phỏng Monte Carlo và phân tích hiệu năng cho **Mạng tích hợp Không gian – Trên không – Mặt đất (SAGIN)** được hỗ trợ bởi **UAV chuyển tiếp** và **Đa truy nhập phi trực giao (NOMA)**.

Kho mã nguồn này cung cấp các biểu thức suy dẫn lý thuyết (**dạng đóng** và **tiệm cận ở vùng SNR cao**) được kiểm chứng bằng mô phỏng **Monte Carlo** trên **7 kịch bản đánh giá**, tập trung vào Xác suất dừng (Outage Probability – OP).

---

## Tổng quan hệ thống

- **Kiến trúc mạng:** Một nguồn/vệ tinh ở tầng cao ($\text{S}$) truyền tin đến hai người dùng mặt đất ($\text{D}_1$: người dùng xa, $\text{D}_2$: người dùng gần) thông qua $N$ UAV chuyển tiếp theo giao thức Giải mã và Chuyển tiếp (DF) ($\text{U}_1, \dots, \text{U}_N$).
- **Lựa chọn chuyển tiếp:** Chọn UAV tốt nhất (`src/noma/select_best_uav.m`) nhằm tối đa hóa chất lượng liên kết đầu cuối.
- **Đa truy nhập:** NOMA đường xuống với Khử nhiễu tuần tự (SIC) tại người dùng gần ($\text{D}_2$).
- **Mô hình kênh:** Fading Rayleigh độc lập kèm suy hao đường truyền phụ thuộc khoảng cách ($\lambda = d^{-\nu}$).
- **Thước đo hiệu năng:** Xác suất dừng (OP) của cả $\text{D}_1$ và $\text{D}_2$.
<p align="center">
  <img src="figures/System_Model.drawio.png" alt="Mô hình hệ thống SAGIN-NOMA sử dụng UAV chuyển tiếp" width="600">
  <br>
  <em>Hình 1: Mô hình hệ thống — Vệ tinh S, N UAV chuyển tiếp và hai người dùng mặt đất D<sub>1</sub>, D<sub>2</sub>.</em>
</p>

---

## Tham số mô phỏng mặc định

| Tham số | Ký hiệu | Giá trị mặc định |
| :--- | :---: | :---: |
| Hệ số phân bổ công suất | $\alpha_1, \alpha_2$ | $0.75, \; 0.25$ |
| Tốc độ dữ liệu mục tiêu | $R_1, R_2$ | $0.8, \; 1.5\text{ bps/Hz}$ |
| Số UAV chuyển tiếp | $N$ | $\{1, 2, 4, 8\}$ |
| Dải SNR phát | $\text{SNR}$ | $0\text{ đến }40\text{ dB}$ |
| Độ cao chuẩn hóa ($\text{S}$, UAV) | $h_\text{S}, h_\text{U}$ | $3.0, \; 0.4$ |
| Số mũ suy hao đường truyền ($\text{S} - \text{U}$, $\text{U} - \text{D}$, $\text{S} - \text{D}$) | $\nu_\text{SU}, \nu_\text{UD}, \nu_\text{SD}$ | $2.0, \; 3.0, \; 3.5$ |
| Số lần thử Monte Carlo | $N_{\text{trials}}$ | $10^6$ |

---

## Các kịch bản mô phỏng

| Kịch bản | Tập lệnh | Mô tả |
| :---: | :--- | :--- |
| **1** | [`simulations/sim1_op_vs_snr.m`](simulations/sim1_op_vs_snr.m) | Xác suất dừng theo SNR (lý thuyết dạng đóng so với Monte Carlo cho $\text{D}_1, \text{D}_2$) |
| **2** | [`simulations/sim2_uav_number.m`](simulations/sim2_uav_number.m) | Ảnh hưởng của số lượng UAV chuyển tiếp ($N$) |
| **3** | [`simulations/sim3_asymptotic.m`](simulations/sim3_asymptotic.m) | Phân tích tiệm cận vùng SNR cao (dạng đóng so với tiệm cận so với mô phỏng) |
| **4** | [`simulations/sim4_power_alloc.m`](simulations/sim4_power_alloc.m) | Ảnh hưởng của hệ số phân bổ công suất ($\alpha_1, \alpha_2$) |
| **5** | [`simulations/sim5_uav_position.m`](simulations/sim5_uav_position.m) | Ảnh hưởng của vị trí UAV và khoảng cách liên kết ($d$) |
| **6** | [`simulations/sim6_noma_vs_oma.m`](simulations/sim6_noma_vs_oma.m) | So sánh hiệu năng giữa NOMA và OMA |
| **7** | [`simulations/sim7_uav_vs_direct.m`](simulations/sim7_uav_vs_direct.m) | Đánh giá lợi ích của UAV chuyển tiếp (có UAV so với liên kết trực tiếp) |

---

## Cấu trúc dự án

```text
SAGIN-UAV-NOMA-Simulation/
├── .gitignore                  # Bỏ qua các tệp tạm của MATLAB, LaTeX và hệ điều hành
├── LICENSE                     # Giấy phép MIT
├── README.md                   # Tài liệu dự án
├── startup.m                   # Tự động thêm src/ vào đường dẫn MATLAB
│
├── src/                        # Thư viện lõi dùng chung
│   ├── channel/                # Mô hình hóa kênh truyền
│   │   ├── calculate_channel_params.m
│   │   └── rayleigh_channel.m
│   ├── noma/                   # Thuật toán UAV-NOMA & biểu thức giải tích
│   │   ├── select_best_uav.m
│   │   ├── gamma_1.m
│   │   ├── gamma_2.m
│   │   ├── sim_OP_NOMA.m
│   │   ├── CF_OP_D1.m
│   │   ├── CF_OP_D2.m
│   │   ├── ASYM_OP_D1.m
│   │   └── ASYM_OP_D2.m
│   └── baselines/              # Các sơ đồ đối chứng (OMA & liên kết trực tiếp)
│       ├── select_best_uav_OMA.m
│       ├── gamma_OMA.m
│       ├── sim_OP_OMA.m
│       ├── CF_OP_D1_OMA.m
│       ├── CF_OP_D2_OMA.m
│       ├── sim_OP_noUAV.m
│       ├── CF_OP_D1_noUAV.m
│       └── CF_OP_D2_noUAV.m
│
├── simulations/                # 7 kịch bản đánh giá
│   ├── sim1_op_vs_snr.m
│   ├── sim2_uav_number.m
│   ├── sim3_asymptotic.m
│   ├── sim4_power_alloc.m
│   ├── sim5_uav_position.m
│   ├── sim6_noma_vs_oma.m
│   └── sim7_uav_vs_direct.m
│
└── figures/                    # Hình mô hình hệ thống & hình kết quả đã xuất
```

---

## Yêu cầu

- **Phần mềm:** MATLAB R2020b trở lên.
- **Phông chữ:** `Times New Roman` (đã được cấu hình sẵn trong các tập lệnh để xuất hình đạt chuẩn công bố).

---

## Hướng dẫn chạy

1. Clone hoặc tải kho mã nguồn này về máy.
2. Mở MATLAB tại thư mục gốc của kho (hoặc mở trực tiếp một tập lệnh bất kỳ trong `simulations/`). Mỗi tập lệnh mô phỏng sẽ tự động thêm `src/` vào đường dẫn MATLAB.
3. Chạy một kịch bản bất kỳ từ Command Window của MATLAB, ví dụ:
   ```matlab
   run('simulations/sim1_op_vs_snr.m')
   ```
4. Tập lệnh sẽ tính các đường cong lý thuyết và chạy mô phỏng Monte Carlo (mặc định `1e6` lần thử cho mỗi điểm SNR), sau đó vẽ hình theo định dạng công bố.

> **Lưu ý:** Chạy với `Ntrials = 1e6` có thể mất từ vài giây đến vài phút tùy vào CPU. Để chạy thử nhanh, bạn có thể tạm giảm `Ntrials` (ví dụ `1e5` hoặc `5e5`) trong tập lệnh tương ứng.

---

## Tác giả & Giấy phép

- **Tác giả:** Nguyễn Minh Quân — Lớp D24CQVT01-N, Khoa Viễn thông 2, PTIT cơ sở TP. Hồ Chí Minh.
- **Đề tài nghiên cứu:** Nghiên cứu khoa học sinh viên (NCKH 2026), mã số 15-SV-2026-VT2 — Học viện Công nghệ Bưu chính Viễn thông (PTIT).
- **Giấy phép:** Phân phối theo Giấy phép MIT. Xem tệp [`LICENSE`](LICENSE) để biết thêm chi tiết.

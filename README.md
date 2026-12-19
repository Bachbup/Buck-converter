# Buck Converter — Average Current Mode Control (ACMC)
### Thiết kế mạch vòng điều khiển cho bộ biến đổi Buck theo chế độ dòng điện trung bình

<p align="center">
  <a href="#-tiếng-việt">🇻🇳 Tiếng Việt</a> •
  <a href="#-english">🇬🇧 English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MATLAB-R2022b%2B-0076A8?logo=mathworks&logoColor=white" alt="MATLAB R2022b+">
  <img src="https://img.shields.io/badge/Simulink-Simscape%20Electrical-orange" alt="Simulink">
  <img src="https://img.shields.io/badge/Control-Dual--Loop%20PI%20(ACMC)-brightgreen" alt="ACMC">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License">
</p>

---

## 🇻🇳 Tiếng Việt

### 1. Giới thiệu & Thông tin học phần

Dự án trình bày quá trình **tính chọn phần tử mạch lực**, **mô hình hóa không gian trạng thái trung bình** (State-Space Averaging), **tổng hợp hai mạch vòng điều khiển PI nối tầng** theo chế độ dòng điện trung bình (*Average Current Mode Control – ACMC*) và **mô phỏng kiểm chứng trên MATLAB/Simulink** cho bộ biến đổi DC-DC giảm áp (Buck Converter) hoạt động ở chế độ dẫn dòng liên tục (CCM).

| Thông tin | Chi tiết |
| :--- | :--- |
| **Đơn vị** | Trường Điện – Điện tử, Đại học Bách khoa Hà Nội (HUST) |
| **Môn học** | Thiết kế Điện tử Công suất |
| **Giảng viên hướng dẫn** | PGS. Trần Trọng Minh |
| **Sinh viên thực hiện** | Nguyễn Huy Hoàng Bách |
| **Thời gian** | 11/2026 |

---

### 2. Cấu trúc thư mục dự án

```text
Buck-converter/
├── docs/
│   ├── Buck_converter.pdf               # Báo cáo bài tập môn học đầy đủ (15 trang, LaTeX)
│   └── baocaodtcs_nop_msteam.pptx       # Slide thuyết trình báo cáo (33 trang)
├── simulation/
│   ├── Design2loopsforBuckConv.mlx      # MATLAB Live Script tính hàm truyền, PI & vẽ Bode
│   └── BuckConv_2loopPIi.slx            # Mô hình mô phỏng bộ biến đổi Buck trên Simulink
├── images/                              # Hình ảnh sơ đồ mạch, biểu đồ Bode & dạng sóng mô phỏng
├── LICENSE                              # Giấy phép MIT
└── README.md
```

---

### 3. Yêu cầu thiết kế & Lựa chọn linh kiện

<p align="center">
  <img src="images/buck_schematic.png" width="75%" alt="Sơ đồ nguyên lý mạch lực Buck">
  <br>
  <em>Sơ đồ nguyên lý mạch lực bộ biến đổi Buck có xét đến các thành phần ký sinh</em>
</p>

#### Thông số yêu cầu

| Thông số | Ký hiệu | Giá trị |
| :--- | :---: | :---: |
| Điện áp đầu vào | $V_{in}$ | $12\text{ V}$ |
| Điện áp đầu ra | $V_o$ | $5\text{ V}$ |
| Dòng tải định mức | $I_o$ | $1\text{ A}$ ($R = 5\,\Omega$) |
| Tần số đóng cắt | $f_s$ | $100\text{ kHz}$ ($T_s = 10\,\mu\text{s}$) |
| Hệ số điều chế lý tưởng | $D$ | $0.416$ |
| Độ đập mạch dòng cuộn cảm cho phép | $\Delta I_L$ | $\le 10\%\,I_L$ ($0.1\text{ A}$) |
| Độ đập mạch điện áp đầu ra cho phép | $\Delta V_o$ | $\le 1\%\,V_o$ ($0.05\text{ V}$) |

#### Linh kiện mạch lực được chọn

| Phần tử | Yêu cầu tính toán | Linh kiện lựa chọn | Thông số thực tế |
| :--- | :--- | :--- | :--- |
| **Cuộn cảm ($L$)** | $L \ge 291\,\mu\text{H}$ | **SRR1208-331KL** | $L = 330\,\mu\text{H}$, $r_L = 0.65\,\Omega$ |
| **Tụ lọc ($C$)** | $C \ge 2.5\,\mu\text{F}$, $R_{ESR} \le 0.5\,\Omega$ | **TPSD157\*016\#0060** (Tantalum) | $C = 150\,\mu\text{F}$, $R_{ESR} \le 0.06\,\Omega$ |
| **MOSFET** | $I_{V,\max} = 1.05\text{ A}$, $I_{V,\text{tb}} = 0.416\text{ A}$ | **AO3400** (N-Channel) | $V_{DS,\max} = 30\text{ V}$, $I_{DS,\max} = 5.8\text{ A}$, $R_{DSon} = 27.3\text{ m}\Omega$ |
| **Diode** | $V_{D,\text{ng},\max} = 12\text{ V}$, $I_{D,\text{tb}} = 0.583\text{ A}$ | **SS12** (Schottky) | $V_{D,\text{ng},\max} = 20\text{ V}$, $I_{D,\max} = 1\text{ A}$, $V_{Don} = 0.5\text{ V}$ |

---

### 4. Cấu trúc điều khiển & Tổng hợp bộ điều chỉnh PI

Hệ thống áp dụng **điều khiển hai mạch vòng nối tầng (Cascade Control)** theo chế độ dòng điện trung bình (ACMC), gồm vòng dòng điện bên trong đáp ứng nhanh và vòng điện áp bên ngoài ổn định điện áp tải.

<p align="center">
  <img src="images/control_structure.png" width="75%" alt="Cấu trúc điều khiển ACMC">
  <br>
  <em>Cấu trúc điều khiển bộ biến đổi Buck hai mạch vòng nối tầng (ACMC)</em>
</p>

#### Hàm truyền đối tượng tín hiệu nhỏ

- **Vòng dòng điện** (coi $\tilde{v}_C(s) \approx 0$ ở dải tần cao):

$$G_{id}(s) = \left.\frac{\tilde{i}_L(s)}{\tilde{d}(s)}\right|_{\tilde{v}_C=0} = \frac{17.314}{4.58 \times 10^{-4}s + 1}$$

- **Vòng điện áp** (điểm zero $f_{zv} = 17.68\text{ kHz} \gg f_{pv} = 209.69\text{ Hz}$ nên xấp xỉ bậc nhất):

$$G_{voc}(s) = \frac{\tilde{v}_o(s)}{\tilde{i}_L(s)} = \frac{5\,(0.9 \times 10^{-5}s + 1)}{0.000759s + 1} \approx \frac{5}{0.000759s + 1}$$

#### Thông số bộ điều chỉnh PI ($H_c(s) = k_p\left(1 + \frac{1}{T_i s}\right)$, hệ số tắt dần $\zeta = 0.707$)

| Mạch vòng | Hằng số thời gian $T_o$ | Hệ số $k_p$ | Hằng số tích phân $T_i$ | Băng thông vòng kín | Dự trữ pha (PM) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Vòng dòng điện (vòng trong)** | $2.19 \times 10^{-5}\text{ s}$ | $k_{ic} = 1.65$ | $T_{ic} = 2.9919 \times 10^{-5}\text{ s}$ | $\approx 14.5\text{ kHz}$ | $66^\circ$ |
| **Vòng điện áp (vòng ngoài)** | $2.19 \times 10^{-4}\text{ s}$ | $k_{iv} = 0.7801$ | $T_{iv} = 2.4648 \times 10^{-4}\text{ s}$ | $\approx 1.18\text{ kHz}$ | $71.6^\circ$ |

<table>
  <tr>
    <td align="center" width="50%">
      <img src="images/bode_current_loop.png" alt="Biểu đồ Bode vòng dòng điện"><br>
      <em>Biểu đồ Bode vòng dòng điện (G<sub>id</sub>, G<sub>id</sub>G<sub>pic</sub>, Closed)</em>
    </td>
    <td align="center" width="50%">
      <img src="images/bode_voltage_loop.png" alt="Biểu đồ Bode vòng điện áp"><br>
      <em>Biểu đồ Bode vòng điện áp (G<sub>voc</sub>, G<sub>voc</sub>G<sub>piv</sub>, Closed)</em>
    </td>
  </tr>
</table>

---

### 5. Mô phỏng & Kết quả kiểm chứng (MATLAB/Simulink)

<table>
  <tr>
    <td align="center" width="55%">
      <img src="images/simulink_power_circuit.png" alt="Mạch công suất Simulink"><br>
      <em>Mạch công suất trên Simulink</em>
    </td>
    <td align="center" width="45%">
      <img src="images/simulink_controller.png" alt="Mạch điều khiển Simulink"><br>
      <em>Mạch điều khiển 2 vòng PI + PWM 100 kHz</em>
    </td>
  </tr>
</table>

#### Tổng hợp kết quả qua 3 kịch bản kiểm chứng

| Kịch bản kiểm chứng | Độ đập mạch $i_L$ | Độ đập mạch $v_o$ | Độ quá điều chỉnh / Sụt áp | Thời gian xác lập |
| :--- | :---: | :---: | :---: | :---: |
| **Yêu cầu thiết kế** | $\le 10\%$ | $\le 1\%$ | $< 15\%$ | Nhanh |
| **KB1:** Thay đổi đặt $3\text{ V} \to 5\text{ V}$ (tại $t = 10\text{ ms}$) | $7.1\%$ | $\approx 0.1\%$ | $10.4\%$ ($3\text{ V}$) / $4.54\%$ ($5\text{ V}$) | $1.166\text{ ms}$ / $1.0\text{ ms}$ |
| **KB2:** Thay đổi tải đột ngột $+1\text{ A}$ ($4\text{ ms} \to 8\text{ ms}$) | $4.8\%$ | $\approx 0.06\%$ | Sụt $0.642\text{ V}$ / Quá điều chỉnh $12.76\%$ | $1.7\text{ ms}$ / $0.785\text{ ms}$ |
| **KB3:** Nhiễu nguồn hình sin $10\%\,V_{in}$ ($100\text{ Hz}$) | $4.6\%$ | $\approx 0.06\%$ | $4.38\%$ | $1.256\text{ ms}$ |

<details>
<summary><strong>Xem chi tiết dạng sóng mô phỏng của 3 kịch bản</strong></summary>

<br>

**Kịch bản 1: Thay đổi điện áp đặt 3 V → 5 V**
<table>
  <tr>
    <td align="center" width="50%"><img src="images/sim_scenario1_current.png" alt="KB1 dòng điện"><br><em>Dòng điện cuộn cảm i<sub>L</sub></em></td>
    <td align="center" width="50%"><img src="images/sim_scenario1_voltage.png" alt="KB1 điện áp"><br><em>Điện áp đầu ra v<sub>o</sub></em></td>
  </tr>
</table>

**Kịch bản 2: Thay đổi tải đột ngột +1 A (từ 4 ms đến 8 ms)**
<table>
  <tr>
    <td align="center" width="50%"><img src="images/sim_scenario2_current.png" alt="KB2 dòng điện"><br><em>Dòng điện cuộn cảm i<sub>L</sub></em></td>
    <td align="center" width="50%"><img src="images/sim_scenario2_voltage.png" alt="KB2 điện áp"><br><em>Điện áp đầu ra v<sub>o</sub></em></td>
  </tr>
</table>

**Kịch bản 3: Nguồn đầu vào có nhiễu hình sin 10% V<sub>in</sub> (100 Hz)**
<table>
  <tr>
    <td align="center" width="50%"><img src="images/sim_scenario3_current.png" alt="KB3 dòng điện"><br><em>Dòng điện cuộn cảm i<sub>L</sub></em></td>
    <td align="center" width="50%"><img src="images/sim_scenario3_voltage.png" alt="KB3 điện áp"><br><em>Điện áp đầu ra v<sub>o</sub></em></td>
  </tr>
</table>

</details>

---

### 6. Hướng dẫn chạy mô phỏng

1. **Yêu cầu phần mềm:** MATLAB & Simulink **R2022b** trở lên, có cài đặt **Control System Toolbox** và **Simscape Electrical (Specialized Power Systems)**.
2. Mở MATLAB và chuyển thư mục làm việc hiện tại (`Current Folder`) vào thư mục `simulation/`.
3. Mở và chạy toàn bộ file [`simulation/Design2loopsforBuckConv.mlx`](simulation/Design2loopsforBuckConv.mlx) để:
   - Khởi tạo các biến thông số mạch lực (`Vin`, `Vo`, `L`, `rL`, `C`, `Resr`, `RDSon`, `VDon`, `Rload`, `fs`, ...),
   - Tính toán tham số hai bộ điều chỉnh PI (`kic`, `T_ic`, `kiv`, `T_iv`) nạp sẵn vào MATLAB Workspace,
   - Vẽ biểu đồ Bode vòng dòng điện và vòng điện áp,
   - Tự động mở mô hình [`simulation/BuckConv_2loopPIi.slx`](simulation/BuckConv_2loopPIi.slx).
4. Trong cửa sổ Simulink, nhấn **Run** (khuyến nghị `Max step size = 0.1e-6`) và mở các khối **Scope** để quan sát dạng sóng $i_L$ và $v_o$.

### 7. Hướng phát triển tiếp theo

- Mở rộng thiết kế cho các dải điện áp đầu vào $12\text{ V} / 48\text{ V}$ và điện áp đầu ra $5\text{ V} / 4\text{ V}$.
- Kiểm chứng bộ điều khiển với **tải công suất không đổi (Constant Power Load – CPL)** mang tính phi tuyến nhằm mô phỏng sát hơn điều kiện thực tế (ví dụ các tầng DC-DC nối tiếp hoặc mạch điều khiển động cơ).

---
---

## 🇬🇧 English

### 1. Overview & Course Information

This project presents the complete **power stage component selection**, **state-space averaging & small-signal modeling**, **dual-loop cascade PI controller synthesis** using **Average Current Mode Control (ACMC)**, and **MATLAB/Simulink verification** for a DC-DC Buck Converter operating in Continuous Conduction Mode (CCM).

| Field | Details |
| :--- | :--- |
| **Institution** | School of Electrical and Electronic Engineering, Hanoi University of Science and Technology (HUST) |
| **Course** | Power Electronics Design (*Thiết kế Điện tử Công suất*) |
| **Supervisor** | Assoc. Prof. Tran Trong Minh (*PGS. Trần Trọng Minh*) |
| **Author** | Nguyen Huy Hoang Bach (*Nguyễn Huy Hoàng Bách*) |
| **Date** | 11/2026 |

---

### 2. Repository Structure

```text
Buck-converter/
├── docs/
│   ├── Buck_converter.pdf               # Full technical report (15 pages, LaTeX, Vietnamese)
│   └── baocaodtcs_nop_msteam.pptx       # Presentation slides (33 slides, Vietnamese)
├── simulation/
│   ├── Design2loopsforBuckConv.mlx      # MATLAB Live Script: modeling, PI synthesis & Bode plots
│   └── BuckConv_2loopPIi.slx            # Simulink model of the dual-loop ACMC Buck converter
├── images/                              # Schematics, Bode plots, and simulation waveforms
├── LICENSE                              # MIT License
└── README.md
```

---

### 3. Design Specifications & Power Component Selection

#### Specifications

| Parameter | Symbol | Value |
| :--- | :---: | :---: |
| Input Voltage | $V_{in}$ | $12\text{ V}$ |
| Output Voltage | $V_o$ | $5\text{ V}$ |
| Rated Load Current | $I_o$ | $1\text{ A}$ ($R = 5\,\Omega$) |
| Switching Frequency | $f_s$ | $100\text{ kHz}$ ($T_s = 10\,\mu\text{s}$) |
| Ideal Steady-State Duty Cycle | $D$ | $0.416$ |
| Max Inductor Current Ripple | $\Delta I_L$ | $\le 10\%\,I_L$ ($0.1\text{ A}$) |
| Max Output Voltage Ripple | $\Delta V_o$ | $\le 1\%\,V_o$ ($0.05\text{ V}$) |

#### Selected Components

| Component | Analytical Requirement | Selected Part | Actual Rating / Parasitics |
| :--- | :--- | :--- | :--- |
| **Inductor ($L$)** | $L \ge 291\,\mu\text{H}$ | **SRR1208-331KL** | $L = 330\,\mu\text{H}$, $r_L = 0.65\,\Omega$ |
| **Output Capacitor ($C$)** | $C \ge 2.5\,\mu\text{F}$, $R_{ESR} \le 0.5\,\Omega$ | **TPSD157\*016\#0060** (Tantalum) | $C = 150\,\mu\text{F}$, $R_{ESR} \le 0.06\,\Omega$ |
| **MOSFET** | $I_{V,\max} = 1.05\text{ A}$, $I_{V,\text{avg}} = 0.416\text{ A}$ | **AO3400** (N-Channel) | $V_{DS,\max} = 30\text{ V}$, $I_{DS,\max} = 5.8\text{ A}$, $R_{DSon} = 27.3\text{ m}\Omega$ |
| **Diode** | $V_{D,\text{rev},\max} = 12\text{ V}$, $I_{D,\text{avg}} = 0.583\text{ A}$ | **SS12** (Schottky) | $V_{D,\text{rev},\max} = 20\text{ V}$, $I_{D,\max} = 1\text{ A}$, $V_{Don} = 0.5\text{ V}$ |

---

### 4. Control Architecture & Dual-Loop PI Design

The converter employs a **cascade dual-loop ACMC architecture**: an outer voltage PI loop generates the inductor current reference $I_L^*$, while a fast inner current PI loop regulates the average inductor current $i_L$ via a $100\text{ kHz}$ PWM generator.

#### Small-Signal Plant Transfer Functions

- **Control-to-inductor-current transfer function** (with $\tilde{v}_C(s) \approx 0$ at high frequency):

$$G_{id}(s) = \frac{17.314}{4.58 \times 10^{-4}s + 1}$$

- **Inductor-current-to-output-voltage transfer function** (zero at $17.68\text{ kHz} \gg$ pole at $209.69\text{ Hz}$, approximated as first-order):

$$G_{voc}(s) = \frac{5\,(0.9 \times 10^{-5}s + 1)}{0.000759s + 1} \approx \frac{5}{0.000759s + 1}$$

#### Synthesized PI Controllers ($H_c(s) = k_p\left(1 + \frac{1}{T_i s}\right)$, damping ratio $\zeta = 0.707$)

| Control Loop | Desired Time Constant $T_o$ | Proportional Gain $k_p$ | Integral Time $T_i$ | Closed-Loop Bandwidth | Phase Margin |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Inner Current Loop** | $2.19 \times 10^{-5}\text{ s}$ | $k_{ic} = 1.65$ | $T_{ic} = 2.9919 \times 10^{-5}\text{ s}$ | $\approx 14.5\text{ kHz}$ | $66^\circ$ |
| **Outer Voltage Loop** | $2.19 \times 10^{-4}\text{ s}$ | $k_{iv} = 0.7801$ | $T_{iv} = 2.4648 \times 10^{-4}\text{ s}$ | $\approx 1.18\text{ kHz}$ | $71.6^\circ$ |

---

### 5. Simulation Verification Results

The closed-loop system was validated in MATLAB/Simulink across three operating scenarios (see waveform plots in the Vietnamese section above):

| Test Scenario | Inductor Ripple $\Delta I_L$ | Output Ripple $\Delta V_o$ | Overshoot / Voltage Dip | Settling Time |
| :--- | :---: | :---: | :---: | :---: |
| **Design Target** | $\le 10\%$ | $\le 1\%$ | $< 15\%$ | Fast |
| **Scenario 1:** Reference step $3\text{ V} \to 5\text{ V}$ (at $t = 10\text{ ms}$) | $7.1\%$ | $\approx 0.1\%$ | $10.4\%$ ($3\text{ V}$) / $4.54\%$ ($5\text{ V}$) | $1.166\text{ ms}$ / $1.0\text{ ms}$ |
| **Scenario 2:** Load step $+1\text{ A}$ ($4\text{ ms} \to 8\text{ ms}$) | $4.8\%$ | $\approx 0.06\%$ | Dip $0.642\text{ V}$ / Overshoot $12.76\%$ | $1.7\text{ ms}$ / $0.785\text{ ms}$ |
| **Scenario 3:** Sinusoidal $V_{in}$ disturbance $10\%\,V_{in}$ ($100\text{ Hz}$) | $4.6\%$ | $\approx 0.06\%$ | $4.38\%$ | $1.256\text{ ms}$ |

---

### 6. How to Run the Simulation

1. **Prerequisites:** MATLAB & Simulink **R2022b** or newer with **Control System Toolbox** and **Simscape Electrical (Specialized Power Systems)**.
2. Open MATLAB and set the Current Folder to `simulation/`.
3. Open and run [`simulation/Design2loopsforBuckConv.mlx`](simulation/Design2loopsforBuckConv.mlx) — this initializes all circuit parameters and PI gains (`kic`, `T_ic`, `kiv`, `T_iv`) in the workspace, plots the open/closed-loop Bode diagrams, and launches [`simulation/BuckConv_2loopPIi.slx`](simulation/BuckConv_2loopPIi.slx).
4. Click **Run** in Simulink (recommended solver `Max step size = 0.1e-6`) and inspect the **Scope** blocks for $i_L$ and $v_o$.

### 7. Future Work

- Extend the design to $12\text{ V} / 48\text{ V}$ input and $5\text{ V} / 4\text{ V}$ output voltage levels.
- Replace the resistive load with a nonlinear **Constant Power Load (CPL)** model to stress-test controller stability under more realistic downstream converter or motor-drive loads.

---

### License

This project is licensed under the [MIT License](LICENSE).

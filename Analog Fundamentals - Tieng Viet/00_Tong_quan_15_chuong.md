# 00 — Tổng quan 15 chương (Mục lục dịch tiếng Việt)

> Cuốn sách theo **cách tiếp cận hệ thống** (*systems approach*): mỗi chương không chỉ dạy linh kiện/mạch mà còn chỉ chỗ nó đứng trong một hệ thống hoàn chỉnh (microphone → khuếch đại → loa, anten → mixer → IF → loa, cảm biến → ADC → vi xử lý…). Đây là điểm khác lớn nhất so với giáo trình điện tử tương tự truyền thống.

## Mục lục song ngữ

| Chương | Tên tiếng Anh | Tên tiếng Việt | Trang sách |
|---|---|---|---|
| 1 | Basic Analog Concepts | Khái niệm cơ bản về tương tự | 1 |
| 2 | Diodes and Applications | Diode và các ứng dụng | 42 |
| 3 | Bipolar Junction Transistors (BJTs) | Transistor lưỡng cực (BJT) | 111 |
| 4 | Field-Effect Transistors (FETs) | Transistor hiệu ứng trường (FET) | 177 |
| 5 | Multistage, RF, and Power Amplifiers | Khuếch đại đa tầng, RF và công suất | 239 |
| 6 | Operational Amplifiers | Bộ khuếch đại thuật toán (op-amp) | 307 |
| 7 | Op-Amp Responses | Đáp ứng tần số của op-amp | 354 |
| 8 | Basic Op-Amp Circuits | Các mạch op-amp cơ bản | 385 |
| 9 | Active Filters | Bộ lọc tích cực | 425 |
| 10 | Oscillators and Timers | Bộ dao động và mạch định thời | 462 |
| 11 | Voltage Regulators | Bộ ổn áp | 506 |
| 12 | Special-Purpose Amplifiers | Khuếch đại chuyên dụng | 547 |
| 13 | Communications Circuits | Mạch truyền thông | 585 |
| 14 | Data Conversion | Chuyển đổi dữ liệu (ADC/DAC) | 631 |
| 15 | Measurement and Control | Đo lường và điều khiển | 691 |
| — | Appendix: Derivations of Selected Equations | Phụ lục: suy diễn một số công thức | 733 |
| — | Answers to Odd-Numbered Problems | Đáp án bài tập lẻ | 739 |
| — | Glossary | Bảng thuật ngữ | 749 |
| — | Index | Chỉ mục | 755 |

---

## Tóm tắt từng chương

### Chương 1 — Khái niệm cơ bản về tương tự (`1–1` đến `1–5`)
- `1–1` Điện tử tương tự: tín hiệu liên tục vs rời rạc; **đường đặc tính** (characteristic curve) I–V; điện trở DC (`R = V/I`) và **điện trở AC** (`r_ac = ΔV/ΔI`); dòng quy ước vs dòng electron.
- `1–2` Tín hiệu tương tự: lấy mẫu (sampling) + lượng hóa (quantizing); tín hiệu tuần hoàn, chu kỳ `T`, tần số `f`; sóng sin `y(t)=A sin(ωt+φ)`; giá trị đỉnh, **rms = 0,707·đỉnh**, trung bình = 0,637·đỉnh; miền thời gian vs miền tần số; sóng hài, chuỗi Fourier; hệ thống analog ví dụ (microphone → ampli → loa, máy thu FM).
- `1–3` Nguồn tín hiệu: nguồn độc lập; định lý **Thevenin** (nguồn áp + điện trở nối tiếp) và **Norton** (nguồn dòng + điện trở song song); **đường tải** (load line) và điểm làm việc **Q-point**; cảm biến thụ động (cần nguồn kích thích) vs cảm biến chủ động (tự phát tín hiệu).
- `1–4` Bộ khuếch đại: hệ số khuếch đại áp `A_v = V_out/V_in`, công suất `A_p = P_out/P_in`; đường truyền (transfer curve), bão hòa; mô hình Thevenin/Norton có **nguồn phụ thuộc**; ghép tầng (cascading) và ảnh hưởng tải; **decibel**: `dB = 10 log(P2/P1)`, `A'_p = 10 log(P_out/P_in)`, `A'_v = 20 log(V_out/V_in)`, dBm.
- `1–5` Xử lý sự cố (troubleshooting): phân tích triệu chứng → lập kế hoạch → đo; **half-splitting** (chia đôi); hàn, mô phỏng dao động, thiết bị đo (oscope, DMM, nguồn, máy phát tín năng), chẩn đoán nhiệt (thermal imaging).

### Chương 2 — Diode và ứng dụng (`2–1` đến `2–10`)
Cấu trúc nguyên tử của chất bán dẫn (silicon, germanium), liên kết cộng hóa trị, vùng năng lượng, pha tạp (doping); tiếp xúc **PN**, vùng nghèo (depletion), thế rào ~0,7 V (Si); phân cực thuận/ngược; đặc tính I–V; **chỉnh lưu** nửa chu kỳ, toàn chu kỳ, cầu; tụ lọc, ổn áp IC; mạch giới hạn (limiter/clipper) và kẹp (clamper/dc restorer); diode đặc biệt: Zener, varactor, LED, photodiode; đọc datasheet; sửa nguồn điện.

### Chương 3 — Transistor lưỡng cực BJT (`3–1` đến `3–9`)
Cấu trúc npn/pnp (emitter–base–collector), hai tiếp xúc PN; phân cực: base bias, collector-feedback, voltage-divider (ổn định nhất), emitter bias; đường tải và Q-point; `I_E = I_C + I_B`, `β = I_C/I_B`, `r'_e ≈ 25 mV/I_E`; ba cấu hình **CE / CC / CB** và đặc điểm (đảo/không đảo, trở kháng vào/ra, hệ số áp); Darlington; transistor như công tắc (cutoff/saturation); chân linh kiện và xử lý sự cố.

### Chương 4 — Transistor hiệu ứng trường FET (`4–1` đến `4–8`)
JFET (thường mở, cổng phân cực ngược) và MOSFET (cổng cách điện): depletion (D-MOSFET) vs enhancement (E-MOSFET), n-channel/p-channel; đường đặc tính máng (ohmic/constant-current), độ dẫn `g_m`; phân cực self-bias, voltage-divider, current-source; ba cấu hình **CS / CD / CG**; công tắc analog và số; lưu ý **ESD** khi cầm MOSFET.

### Chương 5 — Khuếch đại đa tầng, RF và công suất (`5–1` đến `5–8`)
Ghép tầng qua tụ, qua biến áp, trực tiếp; nhiễu và các biện pháp khử nhiễu (dây ngắn, tụ bypass, tiếp địa một điểm, băng thông vừa đủ); cáp đồng trục `Z_0 = √(L/C)`; bộ khuếch đại chỉnh (tuned) và **mixer** tạo IF; phản hồi âm ổn định độ lợi; công suất **Class A (hiệu suất tối đa 25%) / B (79%) / AB / C / D (PWM)**; IC công suất.

### Chương 6 — Op-amp (`6–1` đến `6–7`)
Op-amp lý tưởng (trở vào vô cực, ra = 0, khuếch đại vô cực, CMRR vô cực) vs thực tế (offset, bias current, slew rate); tầng vi sai, input đơn/vi sai, common-mode, CMRR; **phản hồi âm** và các cấu hình: đảo, không đảo, voltage-follower; trở kháng vào/ra có feedback; datasheet; xử lý sự cố.

### Chương 7 — Đáp ứng của op-amp (`7–1` đến `7–5`)
Đáp ứng vòng hở/ vòng kín; tần số tới hạn, băng thông, tích **gain × bandwidth = hằng số**; mạng RC bên trong gây suy giảm −20 dB/decade và dịch pha; phản hồi dương, độ lợi vòng, **phase margin** (tối thiểu 45°), tiêu chí ổn định; **bù pha** (Miller, nulling resistor, feedforward) — mục `7–5` có thể học sau.

### Chương 8 — Các mạch op-amp cơ bản (`8–1` đến `8–5`)
So sánh (comparator), **Schmitt trigger** có hysteresis (UTP/LTP), giới hạn đầu ra (bounding); bộ cộng, bộ trung bình, bộ cộng có trọng số; tích phân (integrator) và vi phân (differentiator); bộ chuyển đổi V–I, I–V, đỉnh, log; xử lý sự cố.

### Chương 9 — Bộ lọc tích cực (`9–1` đến `9–7`)
Đáp ứng low-pass / high-pass / band-pass / band-stop / all-pass; **pole**, tốc độ dốc (roll-off −20 dB/decade mỗi cực); đặc tính **Butterworth** (phẳng), **Chebyshev** (gợn sóng, dốc hơn), **Bessel** (pha tuyến tính); hệ số `Q = f_0/BW`, damping factor `DF`; mạch Sallen–Key và multiple-feedback; đo đáp ứng (swept frequency, mẫu điểm).

### Chương 10 — Dao động và định thời (`10–1` đến `10–7`)
Điều kiện **Barkhausen**: tổng dịch pha 0° và độ lợi vòng ≥ 1; dao động RC (Wien bridge, phase-shift, twin-T), LC (Colpitts, Clapp, Hartley, Armstrong), thạch anh (ổn định nhất); dao động thư giãn, VCO; IC **555** ở chế độ astable và one-shot (monostable).

### Chương 11 — Ổn áp (`11–1` đến `11–6`)
Ổn áp = nguồn tham chiếu + bộ so lỗi + mạch lấy mẫu + phần tử điều khiển + bảo vệ; **linear** (series/shunt) so với **switching** (buck, boost, inverting); line regulation, load regulation; IC 3 chân 78xx (dương), 79xx (âm), LM317/LM337 (điều chỉnh), transistor công suất ngoài; M78S40.

### Chương 12 — Khuếch đại chuyên dụng (`12–1` đến `12–4`)
**Instrumentation amplifier** (3 op-amp + 7 điện trở, trở `R_G` đặt gain, CMRR cao — dùng cho cảm biến tín hiệu nhỏ trong nhiễu lớn); **isolation amplifier** (cách ly đầu vào/đầu ra về mặt điện, dùng trong y tế và môi trường điện áp cao); **OTA** (chuyển áp→dòng, gain chỉnh bằng `I_BIAS`); **log / antilog amplifier** và bộ nhân tương tự dựa trên tính chất log của tiếp xúc PN.

### Chương 13 — Mạch truyền thông (`13–1` đến `13–9`)
Máy thu superheterodyne; **bộ nhân tuyến tính** và điều chế biên độ AM (sóng mang bị triệt tiêu → balanced modulation); mixer (RF → IF), giải điều chế AM; IF 455 kHz (AM) và 10,7 MHz (FM), limiter/discriminator, de-emphasis; điều chế tần số FM và VCO; **PLL** (phase detector + LPF + VCO); modem; sợi quang (lõi, lớp phủ, góc tới hạn, single/multimode).

### Chương 14 — Chuyển đổi dữ liệu (`14–1` đến `14–8`)
Công tắc analog (SPST/SPDT/DPST), multiplexer, **sample-and-hold** (aperture time, acquisition time, droop, feedthrough); cầu nối analog–digital; **DAC** trọng số nhị phân và R–2R ladder; **ADC** các loại: flash (nhanh nhất), successive approximation (phổ biến nhất), single/dual-slope, tracking, counter; tần số lấy mẫu Nyquist; V/F và F/V; lỗi DAC/ADC (missing code, incorrect code, offset); xử lý sự cố.

### Chương 15 — Đo lường và điều khiển (`15–1` đến `15–5`)
Bộ chuyển RMS→DC (bình phương → trung bình → căn); đo góc (synchro, resolver, RDC); đo nhiệt độ (thermocouple, RTD, thermistor); đo biến dạng/áp suất/chuyển động (strain gage, gage factor, LVDT, accelerometer); điều khiển công suất (zero-voltage switching, SCR, triac).

---

## Lộ trình học gợi ý (theo thứ tự sách)

```
Nền tảng        Chương 1 → 2        (tín hiệu, diode, chỉnh lưu)
Transistor      Chương 3 → 4 → 5     (BJT, FET, khuếch đại)
Op-amp          Chương 6 → 7 → 8     (quan trọng nhất trong môn)
Tín hiệu        Chương 9 → 10 → 11   (lọc, dao động, nguồn)
Nâng cao        Chương 12 → 13 → 14 → 15
```

**Ưu tiên nếu thời gian ít:** Chương 1 → 2 → 3 → 6 → 8 → 9. Đây là phần thi/exam hay ra nhất.

## Mẹo đọc sách gốc khi tiếng Anh chưa tốt

- Mỗi chương có: **OUTLINE**, **OBJECTIVES**, **KEY TERMS**, **INTRODUCTION**, các mục `x–y`, **System Note / System Example**, **Section Checkup**, **Summary**, **Key Formulas**, **Self-Test**, **Problems**, và đáp án ở cuối chương.
- Đọc theo trình tự: **Summary → Key Terms → Key Formulas → mục cần học → Self-Test**. Cách này nhanh hơn đọc từ trang đầu.
- Các ví dụ trong sách có **Practice Exercise** ngay sau — đáp án nằm ở cuối chương (mục *Answers to Practice Exercises for Examples*). Làm các bài này trước khi làm Problems.
- Đáp án bài **lẻ** nằm ở cuối sách (trang 739+); bài **chẵn** thường không có đáp án — hỏi giảng viên hoặc dùng mình để kiểm tra.
- Phần mô phỏng **Multisim** (F01-xx, F08-09…) là file có trên website Pearson; không bắt buộc, có thể thay bằng **LTspice** miễn phí.

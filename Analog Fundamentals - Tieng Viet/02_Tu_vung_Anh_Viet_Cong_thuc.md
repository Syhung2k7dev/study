# 02 — Bảng từ vựng Anh–Việt + Công thức toàn sách

> Dịch từ **Glossary** (trang 749–754) và mục **Key Formulas** cuối mỗi chương của sách gốc. Giữ nguyên ký hiệu toán học của sách để bạn đối chiếu dễ dàng.

## PHẦN 1 — TỪ VỰNG THEO CHỦ ĐỀ

### A. Tín hiệu & khái niệm chung

| English | Tiếng Việt | Giải thích ngắn |
|---|---|---|
| Analog signal | Tín hiệu tương tự | Nhận liên tục một dải giá trị trong giới hạn nhất định |
| Digital signal | Tín hiệu số | Tín hiệu không liên tục, gán số rời rạc cho từng mức |
| Continuous / Discrete | Liên tục / Rời rạc | Thay đổi trơn tru / chỉ có giá trị nhất định |
| Sampling | Lấy mẫu | Cắt dạng sóng thành các "lát" theo thời gian |
| Quantizing | Lượng hóa | Gán số cho dữ liệu đã lấy mẫu |
| Quantization error | Sai số lượng hóa | Sai số do áp thay đổi trong thời gian chuyển đổi A/D |
| Aliasing | Hiện tượng rợ (bí danh) | Tín hiệu tần số cao bị đọc nhầm thành tần số thấp do lấy mẫu quá chậm |
| Nyquist rate | Tốc độ Nyquist | Tần số lấy mẫu tối thiểu = 2× tần số thành phần cao nhất |
| Periodic | Tuần hoàn | Dạng sóng lặp lại theo khoảng thời gian đều |
| Period (T) | Chu kỳ | Thời gian của một chu kỳ sóng |
| Cycle | Chu kỳ (dãy giá trị) | Toàn bộ dãy giá trị trước khi mẫu lặp lại |
| Frequency | Tần số | Số lần lặp trong một đơn vị thời gian |
| Phase angle | Góc pha | Phần của chu kỳ bị dịch so với sóng mốc cùng tần số |
| Phase shift | Dịch pha | Độ dịch góc của hàm theo thời gian so với mốc |
| Amplitude | Biên độ | Độ lệch cực đại so với trục ngang |
| Peak / Peak-to-peak | Đỉnh / Đỉnh–đỉnh | Giá trị cực đại / khoảng cách đỉnh dương đến đỉnh âm (`V_pp = 2V_p`) |
| RMS (root-mean-square) | Giá trị hiệu dụng | Giá trị AC tương đương DC cùng hiệu ứng nhiệt |
| Average (mean) | Giá trị trung bình | Trung bình trị tuyệt đối của sóng trong một chu kỳ = 0,637 V_p (sin) |
| Harmonics | Sóng hài | Bội số nguyên của tần số cơ bản |
| Fundamental | Tần số cơ bản | Tần số lặp lại thấp nhất của dạng sóng |
| Odd / Even harmonics | Hài lẻ / hài chẵn | Bội lẻ (3f, 5f…) / bội chẵn (2f, 4f…) |
| Fourier series | Chuỗi Fourier | Biểu diễn sóng tuần hoàn bằng tổng các sin |
| Fourier transform | Biến đổi Fourier | Biểu diễn phổ của tín hiệu không tuần hoàn |
| Spectrum | Phổ | Đồ thị biên độ theo tần số |
| Time domain | Miền thời gian | Tín hiệu biểu diễn theo thời gian (trục hoành = t) |
| Frequency domain | Miền tần số | Tín hiệu biểu diễn theo tần số (trục hoành = f) |
| Distortion | Méo | Sai lệch hình dạng tín hiệu |
| Harmonic distortion | Méo hài | Méo do linh kiện phi tuyến tạo ra hài mới |
| Intermodulation distortion (IMD) | Méo điều hòa tương hỗ | Tạo tổng/hiệu tần số khi có 2+ tần số vào linh kiện phi tuyến |
| Noise | Nhiễu | Dao động áp/dòng không mong muốn |
| Crossover distortion | Méo vùng giao thoa | Méo ở điểm chuyển trạng thái của ampli class B push-pull |
| Dynamic range | Dải động | Tỷ số giữa tín hiệu lớn nhất và nhỏ nhất có thể phân biệt |
| Signal compression | Nén tín hiệu | Giảm biên độ tín hiệu (vd bằng log amp) |
| Vector | Vectơ | Đại lượng có cả độ lớn và hướng |
| Decibel (dB) | Decibel | `10 log` tỷ số công suất hoặc `20 log` tỷ số áp |
| dBm | dBm | Mức công suất với mốc 1 mW |
| Attenuation | Suy giảm | Giảm mức công suất/dòng/áp |
| Gain | Độ lợi | Tỷ số đầu ra/đầu vào |
| Transfer curve | Đường truyền | Đồ thị output theo input |
| Characteristic curve | Đường đặc tính | Đồ thị quan hệ I–V của linh kiện |
| Linear / Nonlinear component | Linh kiện tuyến tính / phi tuyến | I tỉ lệ V / không tỉ lệ |
| AC resistance (`r_ac`) | Điện trở xoay chiều | `ΔV/ΔI` tại một điểm; còn gọi điện trở động, tín hiệu nhỏ |
| DC resistance | Điện trở một chiều | `V/I` tại một điểm |
| Loading effect | Hiệu ứng tải | Ảnh hưởng của tải lên tầng trước |
| Instrument loading | Tải của dụng cụ đo | Dụng cụ đo trở thành một phần mạch và làm sai kết quả |
| Efficiency (power) | Hiệu suất công suất | Công suất tín hiệu ra / công suất nguồn DC |

### B. Linh kiện bán dẫn & diode

| English | Tiếng Việt | Giải thích ngắn |
|---|---|---|
| Semiconductor | Chất bán dẫn | Vật liệu có độ dẫn giữa dẫn thể và cách điện (Si, Ge) |
| Intrinsic (pure) | Bán dẫn thuần khiết | Tinh thể sạch, ít electron tự do |
| Doping | Pha tạp | Thêm tạp chất để điều khiển tính dẫn |
| Acceptor / Donor | Tạp chất nhận / cho | Tạo bán dẫn p / n |
| Electron / Hole | Electron / Lỗ trống | Hạt mang điện âm / chỗ trống mang điện dương giả |
| Valence electron | Electron hóa trị | Electron ở lớp ngoài cùng |
| Conduction electron | Electron dẫn | Electron thoát khỏi liên kết, di chuyển tự do |
| Ion | Ion | Nguyên tử mất/nhận electron → điện tích dương/âm |
| Crystal | Tinh thể | Cấu trúc nguyên tử lặp đều |
| Covalent bond | Liên kết cộng hóa trị | Chia sẻ cặp electron giữa các nguyên tử |
| Energy band / Band gap | Dải năng lượng / Khoảng cách dải | Vùng năng lượng cho phép / khoảng cấm giữa valence và conduction |
| Valence band / Conduction band | Dải hóa trị / dải dẫn | Dải electron liên kết / dải electron tự do |
| PN junction | Tiếp xúc PN | Ranh giới giữa vật liệu n và p |
| Depletion region | Vùng nghèo | Vùng gần tiếp xúc không có hạt mang đa số |
| Barrier potential | Thế rào | Áp nội tại trên vùng nghèo (~0,7 V với Si) |
| Forward bias | Phân cực thuận | PN dẫn dòng |
| Reverse bias | Phân cực ngược | PN chặn dòng |
| Anode / Cathode | Cực dương / cực âm (của diode) | Terminal dương/âm khi phân cực thuận |
| Diode | Diode | Linh kiện cho dòng đi một chiều |
| Rectifier | Bộ chỉnh lưu | Mạch biến AC thành DC xung |
| Half-wave / Full-wave rectifier | Chỉnh lưu nửa/whole chu kỳ | Dùng 1 nửa / cả 2 nửa của sóng sin |
| Bridge rectifier | Cầu chỉnh lưu | Chỉnh lưu full-wave 4 diode, `V_out ≈ V_sec − 1,4 V` |
| Filter | Bộ lọc | Mạch cho qua một dải tần số, chặn các tần số khác |
| Ripple voltage | Áp gợn | Biến động nhỏ trên DC đầu ra sau lọc |
| Zener diode | Diode Zener | Hoạt động ở vùng đánh thủng ngược để ổn áp |
| Varactor | Diode biến tần (varactor) | Tụ điện điều khiển bằng áp |
| LED | Diode phát quang | Phát sáng khi có dòng thuận (electroluminescence) |
| Photodiode | Photodiode | Điện trở ngược thay đổi theo ánh sáng |
| PIV (peak inverse voltage) | Áp ngược cực đại | Áp ngược lớn nhất diode phải chịu |
| SCR / Triac | Thyristor điều khiển silicon / Triac | Linh kiện 4 lớp dẫn khi kích, dùng điều khiển công suất |
| Thyristor | Thyristor | Họ linh kiện bán dẫn 4 lớp p-n-p-n |

### C. Transistor (BJT, FET) & khuếch đại

| English | Tiếng Việt | Giải thích ngắn |
|---|---|---|
| Transistor | Transistor | Linh kiện bán dẫn dùng khuếch đại/đóng cắt |
| BJT | Transistor lưỡng cực | Có 3 vùng: emitter, base, collector; 2 tiếp xúc PN |
| Bipolar | Lưỡng cực | Dòng gồm cả electron và lỗ trống |
| Emitter / Base / Collector | Emitơ / Bazơ / Collector | 3 vùng của BJT |
| npn / pnp | npn / pnp | Hai loại BJT |
| Cutoff | Cắt (ngưng dẫn) | Trạng thái không dòng collector |
| Saturation | Bão hòa | Dòng collector cực đại, không phụ thuộc `I_B` |
| Q-point (quiescent point) | Điểm làm việc tĩnh | Giao điểm đường tải và đường đặc tính, không có tín hiệu |
| Load line | Đường tải | Tập hợp mọi điểm làm việc có thể của mạch cấp |
| `β_DC` (dc beta) | Hệ số khuếch đại dòng DC | `I_C/I_B` |
| `β_ac` | Hệ số khuếch đại dòng AC | `ΔI_C/ΔI_B` |
| `r'_e` | Điện trở emitơ động | ≈ `25 mV / I_E` |
| Base bias | Phân cực bazơ | 1 điện trở từ nguồn tới bazơ |
| Collector-feedback bias | Phân cực hồi tiếp collector | 1 điện trở từ collector tới bazơ |
| Voltage-divider bias | Phân cực chia áp | 2 điện trở chia áp cho bazơ — rất ổn định |
| Emitter bias | Phân cực emitơ | Dùng 2 nguồn, ổn định |
| Common-emitter (CE) | Bazơ chung emitơ | Đảo pha, độ lợi áp cao |
| Common-collector (CC) | Bazơ chung collector | Không đảo, `A_v ≈ 1`, trở vào cao (emitter follower) |
| Common-base (CB) | Bazơ chung bazơ | Không đảo, trở vào thấp |
| Cascode amplifier | Ampli cascode | CS + CG nối tiếp, tăng băng thông |
| Darlington pair | Cặp Darlington | 2 transistor ghép = transistor có β rất lớn |
| Complementary symmetry | Bù trừ đối xứng | Cặp npn/pnp hoặc n/p kênh phù hợp |
| FET | Transistor hiệu ứng trường | Điều khiển dòng bằng áp cổng |
| JFET | JFET | Cổng phân cực ngược, **thường mở** |
| MOSFET | MOSFET | Cổng cách điện (SiO₂), có D-mode và E-mode |
| Depletion mode | Chế độ nghèo | Có sẵn kênh ở `V_GS = 0` (JFET, D-MOSFET) |
| Enhancement mode | Chế độ tăng cường | Kênh chỉ hình thành khi có áp cổng (E-MOSFET) |
| Drain / Source / Gate | Drain / Source / Gate | 3 cực của FET (tương đương C/E/B của BJT) |
| Common-source (CS) | Nguồn chung | Độ lợi áp cao, trở vào cao |
| Common-drain (CD) | Drain chung | `A_v ≈ 1`, trở vào cao |
| Common-gate (CG) | Cổng chung | Độ lợi áp cao, trở vào thấp |
| Transconductance (`g_m`) | Độ dẫn truyền | `ΔI_D/ΔV_GS`, đơn vị siemens |
| Pinch-off voltage | Áp nghẹt | `V_DS` mà tại đó `I_D` bắt đầu không đổi |
| `I_DSS` | Dòng drain bão hòa | `I_D` khi `V_GS = 0` (JFET) |
| Ohmic region | Vùng ohm | `V_DS` nhỏ, FET acting như điện trở điều khiển bằng cổng |
| Constant-current region | Vùng dòng không đổi | `I_D` không phụ thuộc `V_DS` |
| Swamping resistor | Điện trở "nhấn" | Điện trở không bị bypass, ổn định độ lợi |
| Bypass capacitor | Tụ bypass | Tụ song song điện trở, tạo đường AC trở kháng thấp |
| Coupling capacitor | Tụ ghép | Tụ nối tiếp, chặn DC cho tín hiệu AC qua |
| ESD | Phóng tĩnh điện | Xả điện áp cao qua đường cách điện, dễ hỏng MOSFET |
| Class A / B / AB / C / D | Cấp A / B / AB / C / D | Cách phân cực amplifier công suất |
| Push-pull | Đẩy–kéo | 2 transistor phiên nhau dẫn nửa chu kỳ |
| Power amplifier | Khuếch đại công suất | Cung cấp công suất cho tải (loa, motor…) |
| Open-loop / Closed-loop gain | Độ lợi vòng hở / vòng kín | Không có / có phản hồi |
| Negative feedback | Phản hồi âm | Trả một phần output về input để triệt tiêu thay đổi |
| Positive feedback | Phản hồi dương | Trả output cùng pha về input để tạo dao động |
| Loop gain | Độ lợi vòng | `A_ol × B` (độ lợi vòng hở × hệ số phản hồi) |
| Neutralization | Trung hòa | Dùng phản hồi âm triệt tiêu phản hồi dương do tụ nội tại |
| Impedance matching | Phối hợp trở kháng | Cho `Z_load = Z_source*` để truyền công suất tối đa |
| Characteristic impedance `Z_0` | Trở kháng đặc tính | `√(L/C)` của đường truyền (coax thường 50–100 Ω) |
| Standing wave | Sóng đứng | Sóng do chồng sóng tới và sóng phản xạ |
| Quality factor (Q) | Hệ số Q | `f_0/BW`; năng lượng tích trữ / năng lượng mất mát |
| Tuned amplifier | Ampli chỉnh | Dùng mạch cộng hưởng chọn một dải tần |
| Mixer | Bộ trộn tần | Nhân RF với local oscillator → IF (tổng/hiệu tần số) |
| Intermediate frequency (IF) | Tần số trung tần | Tần số cố định sau mixer (AM 455 kHz, FM 10,7 MHz) |

### D. Op-amp, mạch tích cực, nguồn

| English | Tiếng Việt | Giải thích ngắn |
|---|---|---|
| Operational amplifier (op-amp) | Bộ khuếch đại thuật toán | Trở vào cao, trở ra thấp, độ lợi rất lớn |
| Differential amplifier | Ampli vi sai | Output tỉ lệ hiệu của 2 input |
| Differential / Single-ended input | Input vi sai / một đầu | Giữa 2 chân / giữa 1 chân với mass |
| Common mode | Chế độ đồng phân | Cùng tín hiệu xuất hiện ở cả 2 input |
| CMRR | Tỷ số triệt chế độ đồng | `A_v(d)/A_cm`, hay ở dạng dB |
| Input offset voltage `V_OS` | Áp lệch đầu vào | Áp vi sai cần để đưa output về 0 |
| Input bias current | Dòng phân cực đầu vào | Dòng DC trung bình cần cho 2 input |
| Slew rate | Tốc độ chuyển áp | `ΔV_out/Δt` (V/µs) khi input là bước |
| Comparator | Bộ so sánh | So 2 áp, output ở 1 trong 2 trạng thái |
| Schmitt trigger | Kích Schmitt | Comparator có hysteresis |
| Hysteresis | Trễ (hysteresis) | Ngưỡng chuyển lên (UTP) khác ngưỡng chuyển xuống (LTP) |
| UTP / LTP | Ngưỡng trên / ngưỡng dưới | `V_HYS = V_UTP − V_LTP` |
| Bounding / Clipping | Giới hạn đầu ra | Giới hạn biên độ output |
| Summing amplifier | Bộ cộng | Output tỉ lệ tổng đại số các input |
| Averaging amplifier | Bộ trung bình | Bộ cộng có hệ số = 1/số input |
| Integrator / Differentiator | Bộ tích phân / vi phân | Output ≈ diện tích / đạo hàm của input |
| Peak detector | Bộ phát hiện đỉnh | Giữ đỉnh input trên tụ |
| Instrumentation amplifier | Ampli đo lường | Ampli vi sai trở vào cao, độ lợi chỉnh bằng 1 điện trở |
| Isolation amplifier | Ampli cách ly | Input và output không nối điện với nhau |
| OTA | Ampli chuyển dẫn thuật toán | `I_out = g_m · V_in`, `g_m = K·I_BIAS` |
| Log / Antilog amplifier | Ampli log / phản log | Dùng tính chất log của tiếp xúc PN |
| Active filter | Bộ lọc tích cực | Lọc dùng op-amp/transistor + R, C |
| Pole | Cực | Mỗi mạng RC cho −20 dB/decade |
| Roll-off | Độ dốc suy giảm | Tốc độ giảm độ lợi ngoài băng thông |
| Passband / Critical frequency | Băng thông / tần số tới hạn | Dải tần cho qua / ranh giới băng thông |
| Bandwidth (BW) | Băng thông | `f_cao − f_thấp` |
| Butterworth | Butterworth | Đáp ứng phẳng nhất trong băng thông |
| Chebyshev | Chebyshev | Có gợn sóng trong băng thông, dốc hơn |
| Bessel | Bessel | Pha tuyến tính, dốc chậm hơn −20 dB/decade/pole |
| Damping factor (DF) | Hệ số tắt dần | `R2/R1 − 1`, xác định dạng đáp ứng lọc |
| Sallen-Key | Sallen–Key | Cấu trúc lọc tích cực phổ biến |
| Multiple-feedback (MFB) | Phản hồi nhiều | Cấu trúc lọc tích cực khác |
| Oscillator | Bộ dao động | Tự tạo sóng với phản hồi dương, không cần input |
| Wien bridge / Phase-shift / Colpitts / Hartley / Clapp / Armstrong | Các loại dao động | RC hoặc LC hoặc biến áp |
| Crystal oscillator | Dao động thạch anh | Ổn định nhất nhờ hiệu ứng áp điện |
| Relaxation oscillator | Dao động thư giãn | Dùng RC + phần tử đổi trạng thái, sóng không sin |
| VCO | Dao động điều khiển bằng áp | Tần số đổi theo áp DC điều khiển |
| Astable / Monostable | Không ổn định / một trạng thái ổn định | Dao động tự chạy / one-shot |
| 555 timer | Timer 555 | IC làm dao động hoặcone-shot |
| Voltage regulator | Bộ ổn áp | Giữ áp ra không đổi khi input/tải đổi |
| Line regulation | Ổn định đường nguồn | `%ΔV_out/ΔV_in` |
| Load regulation | Ổn định tải | `%ΔV_out`/thay đổi dòng tải |
| Linear regulator | Ổn áp tuyến tính | Phần tử điều khiển làm việc vùng tuyến tính |
| Switching regulator | Ổn áp chuyển mạch | Phần tử điều khiển đóng cắt (buck/boost/inverting) |
| Series / Shunt regulator | Ổn áp nối tiếp / song song | Transistor điều khiển mắc nối tiếp / song song tải |
| LDO | Ổn áp chênh áp thấp | Linear regulator hoạt động với chênh áp vào–ra nhỏ |
| Fold-back current limiting | Giới hạn dòng dạng gập | Bảo vệ quá tải bằng cách giảm dòng khi quá ngưỡng |

### E. Truyền thông, chuyển đổi dữ liệu, đo lường

| English | Tiếng Việt | Giải thích ngắn |
|---|---|---|
| Modulation / Demodulation | Điều chế / Giải điều chế | Dùng tín hiệu thông tin đổi biên độ/tần số/pha của sóng mang / quá trình ngược |
| Carrier | Sóng mang | Tín hiệu RF tần số cao mang thông tin |
| AM / FM | Điều chế biên độ / tần số | Thay biên độ / tần số sóng mang |
| Envelope | Bao | Đường bao đỉnh của sóng AM |
| Balanced modulation | Điều chế cân bằng | AM triệt sóng mang (suppressed carrier) |
| Linear multiplier | Bộ nhân tuyến tính | `V_out = K·V_X·V_Y` |
| Four-quadrant multiplier | Bộ nhân 4 góc phần tư | Nhận mọi dấu của 2 input |
| PLL | Vòng khóa pha | Phase detector + LPF + VCO, khóa theo tần số vào |
| Modem | Modem | Modulator/demodulator |
| DTE / DCE | Thiết bị đầu cuối số / thiết bị truyền thông số | Thuật ngữ truyền dữ liệu |
| Fiber optics | Sợi quang | Truyền thông tin bằng xung sáng trong sợi |
| Core / Cladding / Jacket | Lõi / lớp phủ / vỏ bọc | 3 phần của cáp quang |
| Critical angle | Góc tới hạn | Góc mà trên đó xảy ra phản xạ toàn phần |
| Analog switch | Công tắc tương tự | MOSFET đóng/ngắt tín hiệu analog bằng tín hiệu điều khiển |
| Analog multiplexer | Ghép kênh tương tự | Nối nhiều tín hiệu vào 1 output lần lượt |
| Sample-and-hold | Lấy mẫu–giữ | Lấy giá trị tức thời rồi giữ trên tụ |
| Acquisition time | Thời gian thu nhận | Thời gian để switch đạt giá trị cuối sau khi chuyển hold→sample |
| Aperture time / jitter | Thời gian cửa sổ / jitter | Độ bất định của thời điểm lấy mẫu |
| Droop | Sụt giữ | Thay đổi giá trị mẫu trong khoảng hold |
| Feedthrough | Xuyên qua | Thành phần output vẫn theo input sau khi ngắt |
| DAC | Bộ chuyển số→tương tự | `D/A conversion` |
| ADC | Bộ chuyển tương tự→số | `A/D conversion` |
| Binary-weighted DAC | DAC trọng số nhị phân | Mỗi input một điện trở khác nhau |
| R-2R ladder DAC | DAC thang R–2R | Chỉ cần 2 giá trị điện trở |
| Flash ADC | ADC flash (song song) | Nhanh nhất, dùng nhiều comparator |
| Successive approximation | Xấp xỉ liên tiếp | Phương pháp ADC phổ biến nhất |
| Single / Dual-slope ADC | ADC một/dốc kép | Đo bằng thời gian tích phân |
| Resolution | Độ phân giải | Số bit chuyển đổi; với DAC = 1/số mức rời rạc |
| Monotonicity | Đơn điệu | DAC có đủ mức, không bước bị thiếu/đảo |
| Missing / Incorrect code | Mã bị thiếu / sai | Lỗi ADC thường gặp |
| Offset error | Sai số lệch | ADC đọc áp lớn hơn giá trị thực |
| V/F, F/V converter | Bộ đổi áp→tần, tần→áp | `f_out ∝ V_in` / `V_out ∝ f_in` |
| RMS-to-DC converter | Bộ đổi RMS→DC | Bình phương → trung bình → căn |
| Transducer | Cảm biến/bộ chuyển đổi | Đổi đại lượng vật lý sang điện |
| Thermocouple | Cặp nhiệt điện | 2 kim loại khác nhau → áp tỉ lệ nhiệt độ |
| RTD | Điện trở nhiệt | `R ∝ T`, hệ số dương |
| Thermistor | Nhiệt trở | `R` đổi theo T (thường NTC) |
| Strain gage | Cảm biến biến dạng | Dãn → R tăng; `GF = (ΔR/R)/(ΔL/L)` |
| Synchro / Resolver | Synchro / Resolver | Cảm biến góc trục (3 / 2 cuộn stator) |
| RDC / SDC | Bộ đổi resolver/synchro sang số | Trả mã số biểu diễn góc trục |
| LVDT | Cảm biến dịch chuyển tuyến tính vi sai | Đo dịch chuyển bằng cuộn dây |
| Accelerometer | Gia tốc kế | Đo gia tốc |
| Zero-voltage switching | Chuyển mạch tại điểm quá không | Giảm nhiễu RF khi đóng cắt tải |
| Troubleshooting | Xử lý sự cố | Dùng tư duy logic để tìm và sửa lỗi |
| Half-splitting | Chia đôi | Chia mạch thành 2 nửa để khoanh vùng lỗi nhanh |
| Stimulus-response testing | Thử kích thích–đáp ứng | Cấp tín hiệu vào và quan sát đáp ứng |

---

## PHẦN 2 — CÔNG THỨC THEO CHƯƠNG

### Chương 1 — Khái niệm cơ bản
```
I = V/R                        (1–1)  Định luật Ohm
y(t) = A sin(ωt + φ)           (1–2)  Sóng sin
f = ω/(2π)                     (1–3)  rad/s → Hz
T = 1/f ; f = 1/T              (1–4, 1–5)
V_avg = 0,637 V_p              (1–6)  Trung bình sin
P = IV                         (1–7)  Công suất
V_rms = 0,707 V_p              (1–8)  Hiệu dụng sin
A_v = V_out/V_in               (1–9)  Độ lợi áp
A_p = P_out/P_in               (1–10) Độ lợi công suất
dB = 10 log(P2/P1)             (1–11)
A'_p = 10 log(P_out/P_in)      (1–12)
A'_v = 20 log(V_out/V_in)      (1–13)
```

### Chương 2 — Diode
```
V_p(out) ≈ V_p(in) − 0,7 V     (2–1)  Chỉnh lưu nửa/full (1 diode dẫn)
V_out ≈ V_sec − 1,4 V          (2–2)  Cầu chỉnh lưu (2 diode dẫn)
Line regulation = (ΔV_out/ΔV_in)×100%     (2–3)
Load regulation = [(V_NL−V_FL)/V_FL]×100% (2–4)
Z_Z = ΔV_Z/ΔI_Z                (2–5)  Trở kháng Zener
```

### Chương 3 — BJT
```
I_E = I_C + I_B                (3–1)
β_DC = I_C/I_B                 (3–2)
I_C = β_DC(V_CC − V_BE)/R_B    (3–3)  Base bias
I_C ≈ (V_CC − V_BE)/(R_C + R_B/β_DC)   (3–4) Collector-feedback
V_B = [R2/(R1+R2)]V_CC         (3–5)  Voltage-divider
V_E = V_B − 0,7 V              (3–6)
V_C = V_CC − I_C R_C           (3–7)
β_ac = ΔI_C/ΔI_B               (3–8)
r'_e ≈ 25 mV/I_E               (3–9)
A_v ≈ −R_c/r'_e                (3–10) CE
R_in(tot) = R1∥R2∥[β_ac(r'_e + R_E1)]  (3–11)
A_v ≈ 1                        (3–12) CC (emitter follower)
A_i = R_in(tot)/R_L            (3–14)
A_v ≈ R_c/r'_e                 (3–15) CB
```

### Chương 4 — FET
```
g_m = ΔI_D/ΔV_GS               (4–1)
R_IN = |V_GS|/I_GSS            (4–2)
V_D = V_DD − I_D R_D           (4–3)
V_DS = V_DD − I_D(R_D+R_S)     (4–4)
V_G = [R2/(R1+R2)]V_DD         (4–5)
r'_s = 1/g_m                   (4–6)  Trở nguồn AC nội tại
A_v = −g_m R_d                 (4–7)  CS
A_v = R_s/(r'_s + R_s)         (4–9)  CD
A_v = g_m R_s/(1+g_m R_s)      (4–10) CD (dạng khác)
r_DS(on) ≈ |V_GS(off)|/(2I_DSS) (4–11)
```

### Chương 5 — Đa tầng, RF, công suất
```
Z_0 = √(L/C)                   (5–1)  Trở kháng đường truyền
f_r = 1/(2π√(LC))              (5–2)  Cộng hưởng
Q = X_L/R = f_r/BW              (5–3)
R'_L = (N_sec/N_pri)² R_L       (5–4)  Trở kháng phản hồi qua biến áp
A_p = P_L/P_in                  (5–5)
A_p = A_v²(R_in/R_L)            (5–6)
P_DQ = I_CQ·V_CEQ               (5–7)  Công suất transistor
P_out(max) = 0,5 I_CQ V_CEQ     (5–8)  Class A
I_c(sat) = V_CC/R_L             (5–9)  Push-pull 2 nguồn
```
> Hiệu suất tối đa: **Class A = 25%, Class B = 79%**.

### Chương 6 — Op-amp
```
CMRR = A_v(d)/A_cm             (6–1) ; CMRR(dB) = 20 log(...) (6–2)
CMRR = A_ol/A_cm               (6–3) ; CMRR(dB) = 20 log(...) (6–4)
Slew rate = ΔV_out/Δt          (6–5)
A_cl(NI) = 1 + R_f/R_i         (6–6)  Không đảo
A_cl(VF) = 1                   (6–7)  Voltage follower
A_cl(I) = −R_f/R_i             (6–8)  Đảo
Z_in(NI) = (1 + A_ol B) Z_in    (6–9)
Z_out(NI) = Z_out/(1 + A_ol B)  (6–10)
Z_in(I) ≈ R_i                  (6–13)
Z_out(I) = Z_out/(1 + A_ol B)   (6–14)
```

### Chương 7 — Đáp ứng op-amp
```
BW = f_cu                      (7–1)
A_ol = A_ol(mid)/√[1+(f/f_c)²]  (7–2)
φ = −tan⁻¹(f/f_c)              (7–3)  Dịch pha mỗi mạng RC
f_c(cl) = f_c(ol)(1 + A_ol(mid) B)   (7–4)
BW_cl = BW_ol(1 + A_ol(mid) B) (7–5)
A_cl · f_c(cl) = unity-gain frequency (7–6)  Tích độ lợi–băng thông
Loop gain = A_ol B             (7–7)
φ_pm = 180° − |φ_tot|          (7–8)  Phase margin
```
> Ổn định nếu đường `A_cl` cắt đường `A_ol` trên đoạn dốc **−20 dB/decade**; `φ_pm ≥ 45°`.

### Chương 8 — Mạch op-amp cơ bản
```
V_REF = [R2/(R1+R2)](±V)       (8–1)  Ngưỡng comparator
V_HYS = V_UTP − V_LTP          (8–2)
V_UTP = [R2/(R1+R2)](+V_out(max)) ; V_LTP = [R2/(R1+R2)](−V_out(max))
V_out(suming) = −(R_f/R_1)V_1 − (R_f/R_2)V_2 − …
V_out(integrator) = −(1/R_i C_f)∫V_in dt
V_out(differentiator) = −R_f C (dV_in/dt)
```

### Chương 9 — Bộ lọc tích cực
```
BW = f_c                       (9–1)  Low-pass
BW = f_c2 − f_c1               (9–2)  Band-pass
f_0 = √(f_c1·f_c2)             (9–3)  Tần số trung tâm
Q = f_0/BW                     (9–4)
DF = R2/R1 − 1                 (9–5)  Damping factor
f_c = 1/(2π√(R_A R_B C_A C_B)) (9–6)  Sallen-Key bậc 2
A_0 = R2/(2R1)                 (9–8)  Gain MFB
```
> Roll-off: **−20 dB/decade/pole** (= −6 dB/octave/pole).

### Chương 10 — Dao động & định thời
```
V_out/V_in = 1/3               (10–1) Wien bridge (tại f_r)
f_r = 1/(2πRC)                 (10–2) Wien bridge
B = 1/29                       (10–3) Phase-shift
f_r ≈ 1/(2π√6 RC)              (10–4) Phase-shift
f_r ≈ 1/(2π√(LC_T))            (10–5) Colpitts (C_T = C1C2/(C1+C2))
f_r ≈ 1/(2π√(L_T C))           (10–7) Hartley (L_T = L1+L2+2M)
f = (1/4RC)(R2/R3)             (10–10) Tam giác
f = 1,44/[(R1+2R2)C_ext]        (10–12) 555 astable
Duty cycle = (R1+R2)/(R1+2R2)×100%   (10–13)
t_W = 1,1 R_ext C_ext          (10–15) 555 one-shot
```
> Điều kiện dao động: **tổng dịch pha = 0° (hay 360°) và độ lợi vòng = 1** (lúc khởi động > 1).

### Chương 11 — Ổn áp
```
Line regulation = (ΔV_out/ΔV_in)×100%           (11–1)
Load regulation = [(V_NL−V_FL)/V_FL]×100%       (11–3)
V_out ≈ (1 + R2/R3)V_REF                        (11–5) Series regulator
I_L(max) ≈ 0,7 V/R4                             (11–6) Giới hạn dòng
V_out = (t_on/T)V_in                            (11–8) Buck
V_out = V_REF(1+R2/R1) + I_ADJ R2                (11–9) LM317
```

### Chương 12 — Ampli chuyên dụng
```
V_out = (1 + 2R/R_G)(V_in2 − V_in1)   (12–1) Instrumentation amp
R_G = 2R/(A_cl − 1)                   (12–2)
R_G = 50,5 kΩ/(A_v − 1)               (12–3) AD622
g_m = K·I_BIAS                        (12–6) OTA
V_out ≈ −(0,025 V) ln(V_in/(I_R1 R1)) (12–8) Log amp
V_out ≈ −I_EBO R_F · antilog(V_in/25mV) (12–10) Antilog
V_out = V_in1·V_in2                   (12–11) Bộ nhân log
```

### Chương 13 — Mạch truyền thông
```
V_OUT = K·V_X·V_Y                     (13–1) Bộ nhân
v_1v_2 = (V_1p V_2p/2)[cos2π(f1−f2)t + cos2π(f1+f2)t]  (13–2) Tổng/hiệu
θ_c = cos⁻¹(n2/n1)                    (13–4) Góc tới hạn cáp quang
```
> IF: **AM = 455 kHz**, **FM = 10,7 MHz**. Sóng vuông chỉ dùng hài lẻ; phổ AM gồm sóng mang + 2 bên; phổ balanced modulation chỉ có 2 bên.

### Chương 14 — Chuyển đổi dữ liệu
```
t_os = C_os(6,8×10³ s/F) + 3×10⁻⁷ s          (14–1) V/F
ΔV_int = [(1 mA − I_in)t_os]/C_int            (14–2)
t_int = (1 mA/I_in − 1)t_os                   (14–3)
f_out = I_in/[t_os(1 mA)]                     (14–4) V/F output
```
> Nguyên tắc nhớ: `f_s ≥ 2 f_max`; DAC R–2R chỉ dùng 2 giá trị R; ADC flash nhanh nhất, successive approximation phổ biến nhất.

### Chương 15 — Đo lường & điều khiển
```
V_rms = √(2·avg(V_in²))    (15–1)
R = ρL/A                   (15–3) Điện trở vật liệu
GF = (ΔR/R)/(ΔL/L)         Gage factor
```
> Quy trình RMS→DC: **bình phương → lấy trung bình (LPF) → căn bậc hai**.

---

## Mẹo ghi nhớ nhanh

| Cần nhớ | Giá trị |
|---|---|
| Diode Si phân cực thuận | ~0,7 V (Ge ~0,3 V) |
| Cầu chỉnh lưu | trừ 1,4 V |
| `r'_e` (BJT) | 25 mV / I_E |
| `V_BE` (BJT đang dẫn) | ~0,7 V |
| Hệ số 0,707 | peak → rms (sin) |
| Hệ số 0,637 | peak → average (sin) |
| `3 dB` | công suất ×2 (hoặc ÷2) |
| `6 dB` | áp ×2 (hoặc ÷2) |
| `20 dB` | áp ×10 |
| Hiệu suất Class A / B | 25% / 79% |
| IF AM / FM | 455 kHz / 10,7 MHz |
| Phase margin tối thiểu | 45° |
| Ngưỡng ổn định op-amp | cắt ở −20 dB/decade |
| Tần số lấy mẫu tối thiểu | `f_s > 2 f_max` |

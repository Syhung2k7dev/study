# 01 — Chương 1: Khái niệm cơ bản về tương tự
### Basic Analog Concepts (trang 1–41 của sách)

> **Mục tiêu chương (OBJECTIVES):** (1) nêu đặc điểm cơ bản của điện tử tương tự; (2) mô tả tín hiệu tương tự; (3) phân tích nguồn tín hiệu; (4) giải thích đặc điểm bộ khuếch đại; (5) mô tả quy trình sửa lỗi mạch.

---

## 1–1 Điện tử tương tự (Analog Electronics)

### Ý chính
- Điện tử chia làm 2 loại tín hiệu: **digital** (biểu diễn bằng số nhị phân, rời rạc) và **analog** (liên tục, nhận vô số giá trị trong một giới hạn).
- Điện tử tương tự gồm: khuếch đại, vi phân, tích phân, lọc, nhân, trộn tín hiệu…
- Dù ngày nay âm thanh/hình ảnh/dữ liệu đều được số hóa để truyền đi, **con người là "máy analog"** — ta không tương tác trực tiếp với thế giới số. Cảm biến và loa, anten, nguồn điện đều là analog.
- **Đường đặc tính (characteristic curve)**: đồ thị biểu diễn quan hệ giữa 2 đại lượng của linh kiện, thường là **I theo V** (I trục tung vì I là biến phụ thuộc).
  - **Linh kiện tuyến tính** (linear): đường thẳng qua gốc tọa độ; tăng V thì I tăng tỉ lệ → tuân Ohm. Ví dụ điện trở.
  - **Linh kiện phi tuyến** (nonlinear): đường cong; ví dụ diode. Vẫn là analog vì nhận đầu vào liên tục.

### Công thức nền tảng
| Công thức | Ý nghĩa | Ghi chú |
|---|---|---|
| `y = mx + b` | Phương trình đường thẳng | `m` = hệ số góc (slope), `b` = giao điểm trục y |
| `I = V / R` `(1–1)` | Định luật Ohm | Dạng `I = G·V`, với `G = 1/R` là **độ dẫn** (conductance), đơn vị siemens (S) |
| `slope = Δy / Δx` | Độ dẫn của đường I–V | `G = ΔI/ΔV` |
| `R_dc = V / I` | Điện trở một chiều | Tỷ số V/I tại một điểm |
| `r_ac = ΔV / ΔI` | **Điện trở xoay chiều** (còn gọi điện trở động, tín hiệu nhỏ, bulk) | Lấy **đạo hàm tại một điểm**; giá trị thay đổi theo điểm đang xét |

**Ví dụ 1–1 (giải thích lại):** Đồ thị Hình 1–1 có điểm `(8 V, 10 mA)` thuộc đường `R₁`.
```
G₁ = ΔI/ΔV = (10 mA − 0)/(8 V − 0) = 1,25 mS
R₁ = 1/G₁ = 1/1,25 mS = 0,8 kΩ
```
> Bài tập ngay sau: tìm `G₂`, `R₂`. Đáp án: `G₂ = 375 µS; R₂ = 2,67 kΩ` (xem file 03).

**Ví dụ về diode (Hình 1–2):** Tại điểm `V = 0,6 V`, chọn tam giác nhỏ: `ΔI = 3,4 − 1,2 = 2,2 mA`, `ΔV = 0,66 − 0,54 = 0,12 V`.
```
g = ΔI/ΔV = 2,2 mA / 0,12 V = 18,3 mS
r_ac = 1/g = 1/18,3 mS ≈ 54,5 Ω
```
👉 **Điểm mấu chốt:** điện trở AC của diode **không cố định** — nó phụ thuộc vào vị trí bạn đo trên đường cong. Khi V tăng, diode dẫn mạnh hơn nên `r_ac` giảm.

### Dòng quy ước vs dòng electron
- **Conventional current** (dòng quy ước): đi từ **+ → −** (theo Benjamin Franklin). Kỹ sư và hầu hết sách vẽ mũi tên theo chiều này.
- **Electron flow** (dòng electron): electron thực sự đi từ **− → +** trong dẫn thể kim loại.
- Sách dùng: **một chiều duy nhất để nối ampe kế DC** là chiều đúng (có cực tính). Bạn chọn cách hình dung nào cũng được, nhưng khi đo phải nối đúng cực.

### Câu hỏi tự kiểm tra `1–1` (đáp án trong file 03)
1. Đường đặc tính của linh kiện là gì?
2. Đường của điện trở lớn hơn so với điện trở nhỏ hơn thế nào?
3. Khác nhau giữa điện trở DC và AC?

---

## 1–2 Tín hiệu tương tự (Analog Signals)

### Tín hiệu là gì?
Tín hiệu = đại lượng vật lý mang thông tin. Trong điện tử: thông tin được mang bởi sóng điện trong dây dẫn hoặc trường điện từ.

| | Analog | Digital |
|---|---|---|
| Giá trị | Liên tục trong một miền | Rời rạc, gán số cho từng mức |
| Ví dụ | Điện áp từ potentiometer theo góc quay; âm thanh; AM/FM | Encoder 3-bit: 000, 001, … 111 |
| Ưu điểm | Đơn giản, tốc độ cao, chi phí thấp, mô phỏng tự nhiên | Chống nhiễu, không trôi, lưu trữ/xử lý dễ |
| Nhược điểm | Nhiễu, trôi, sai số linh kiện | Mất thông tin khi lấy mẫu |

### Từ analog sang digital: 2 bước
1. **Sampling (lấy mẫu)**: cắt dạng sóng thành từng "lát" theo thời gian. Luôn mất một phần thông tin.
2. **Quantizing (lượng hóa)**: gán giá trị số cho mỗi lát → thành số nhị phân cho máy tính xử lý.
Ngược lại, DAC chuyển số về analog (ví dụ: nhạc số trên CD → tín hiệu analog → loa).

**Ví dụ hệ thống (System Note):** Điện thoại di động — mic thu giọng nói (analog) → chuyển số → điều chế lên sóng mang RF (analog) → anten → trạm. Chiều về: tín hiệu RF → **LNA (low-noise amplifier)** → xuống tần số → DAC → khuếch đại công suất âm thanh → loa.

### Tín hiệu tuần hoàn (Periodic signals)
- **Period `T`**: thời gian để hoàn thành một chu kỳ. **Cycle**: toàn bộ dãy giá trị trước khi lặp lại.
- `f = 1/T`, `T = 1/f` `(1–4, 1–5)`. Đơn vị: 1 chu kỳ/giây = 1 **Hz**.
- Dạng sóng: sin, vuông, chữ nhật, tam giác, răng cưa.
- Sóng sin được tạo khi chiếu hình chiếu của một **vector quay** đều lên trục tung:

| Công thức | Ý nghĩa |
|---|---|
| `y(t) = A sin(ωt + φ)` `(1–2)` | `A` biên độ; `ω` tần số góc (rad/s); `φ` góc pha (rad); `t` thời gian (s) |
| `ω = 2πf` → `f = ω/(2π)` `(1–3)` | Đổi rad/s sang Hz |
| `v(t) = V_p sin(ωt + φ)` | Dạng áp tức thời |
| `V_avg = 2V_p/π = 0,637 V_p` `(1–6)` | Giá trị trung bình (lấy trị tuyệt đối của nửa âm) |
| `V_rms = V_p/√2 = 0,707 V_p` `(1–8)` | Giá trị hiệu dụng (tương đương nhiệt với DC); `I_rms = 0,707 I_p` |
| `V_pp = 2V_p` | Đỉnh–đỉnh (dễ đo bằng oscilloscope) |
| `P = IV` `(1–7)` | Định luật công suất |

> **Ví dụ 1–2:** `v(t) = 15 sin(600t)` → `V_p = 15 V`; `V_avg = 0,637×15 = 9,56 V`; `ω = 600 rad/s`; tại `t = 10 ms`: `v = 15 sin(600×0,01) = 15 sin 6 ≈ −4,19 V` (dấu âm = nằm dưới trục).
> Practice: `V_rms = 10,6 V; f = 95 Hz; T = 10,5 ms`.

**Lưu ý góc tính bằng radian**, không phải độ — đây là lỗi sai rất hay gặp.

### Miền thời gian vs miền tần số
- **Time domain** (miền thời gian): trục hoành là thời gian; dụng cụ = **oscilloscope**.
- **Frequency domain** (miền tần số): trục hoành là tần số, trục tung là biên độ (thường log); đồ thị gọi là **spectrum**; dụng cụ = **spectrum analyzer**. Một sóng sin = **một đường thẳng đơn** trên phổ. Phổ không cho biết góc pha.

**Sóng hài (harmonics):**
- Tần số cơ bản (fundamental) = tần số lặp lại cơ bản.
- Harmonic = bội số nguyên của fundamental.
- **Sóng vuông** chỉ có **harmonic lẻ** (1f, 3f, 5f, 7f…). Ví dụ vuông 1 kHz gồm 1 kHz + 3 kHz + 5 kHz + …
- **Chuỗi Fourier**: mọi sóng tuần hoàn (trừ sin) đều là tổng của các sin. Sóng không tuần hoàn (xung, tiếng nói) dùng **Fourier transform** → phổ liên tục, không phải đường rời rạc.
- **Méo (distortion)**: harmonic distortion do linh kiện phi tuyến (vd: đẩy ampli quá ngưỡng); **intermodulation distortion (IMD)** tạo ra tổng/hiệu của các tần số — loại này đặc biệt không mong muốn.

### Hệ thống ví dụ
- **Hệ thống analog thuần**: micro → tín hiệu audio nhỏ → ampli tuyến tính → loa.
- **Máy thu FM superheterodyne**: anten 88–108 MHz → RF amp → mixer (với local oscillator) → IF 10,7 MHz → limiter → discriminator → de-emphasis → audio power amp → loa.

### Câu hỏi tự kiểm tra `1–2`
1. Khác nhau giữa tín hiệu analog và digital?
2. Mô tả phổ của sóng vuông.
3. Phổ của sóng lặp lại khác sóng không lặp lại thế nào?

---

## 1–3 Nguồn tín hiệu (Signal Sources)

### Nguồn độc lập
- **Ideal independent voltage source**: áp không đổi bất kể dòng tải.
- **Ideal independent current source**: dòng không đổi bất kể áp trên tải.
- Nguồn thực = nguồn lý tưởng + điện trở (hoặc linh kiện thụ động với nguồn AC).

### Định lý Thevenin
> Mạch tuyến tính 2 cực phức tạp ≡ **nguồn áp lý tưởng `V_TH` nối tiếp `R_TH`**.

- `V_TH` = áp **hở mạch** (không tải) tại 2 cực ra (`V_NL`).
- `R_TH` = điện trở nhìn từ 2 cực ra khi **thay mọi nguồn bằng nội trở của nó** (nguồn áp → đoản mạch 0 Ω; nguồn dòng → hở mạch ∞ Ω).

**Ví dụ 1–3:** Mạch có `V_S = 12 V`, `R1=150Ω`, `R2=470Ω`, `R3=220Ω`, `R4=100Ω`, tải `R_L = 330Ω`.
```
V_TH = 12 × 470/(150+470+220) = 6,71 V
R_TH = [(R1+R3) ∥ R2] + R4 = [(150+220) ∥ 470] + 100 = 307 Ω
V_L = 6,71 × 330/(330+307) = 3,48 V   (practice)
```

### Định lý Norton
> Mạch tuyến tính 2 cực ≡ **nguồn dòng `I_N` song song `R_N`**.

- `I_N` = dòng qua tải khi **ngắn mạch 2 cực** (`I_short`).
- `R_N = R_TH` (cùng giá trị), nhưng nằm **song song** với nguồn dòng.
- Mũi tên nguồn dòng luôn hướng về cực **dương**.

**Ví dụ 1–4:** Cùng mạch trên → `I_T = 12/452,5 = 26,5 mA`; `I_N = 26,5 × 470/(470+100) = 21,9 mA`; `R_N = 307 Ω`; `V_L` vẫn = 3,48 V (practice). 👉 Thevenin và Norton cho **cùng kết quả**.

### Đường tải (Load line) và điểm Q
- Vẽ trên đồ thị I–V: lấy 2 điểm cực đoan:
  - **Ngắn mạch**: `V_L = 0`, `I_L = V_TH/R_TH` (dòng cực đại).
  - **Hở mạch**: `I_L = 0`, `V_L = V_TH` (áp cực đại).
- Nối 2 điểm → **đường tải**. Đường này mô tả **mạch cấp nguồn**, không phải bản thân tải.
- Chồng đường đặc tính I–V của tải lên → **giao điểm = điểm làm việc Q (quiescent point)**.

**Ví dụ:** `V_TH = 10 V`, `R_TH = 1,0 kΩ`, tải `R_L = 800 Ω` → đọc đồ thị được `V_L ≈ 4,4 V`, `I_L ≈ 5,6 mA`. Khái niệm này sẽ dùng lại ở Chương 3 cho transistor.

### Cảm biến (Transducer)
- **Transducer** = thiết bị đổi đại lượng vật lý (vị trí, áp suất, nhiệt độ…) sang đại lượng điện (V, I, R).
- **Thụ động (passive)**: cần nguồn nuôi riêng gọi là **excitation** (ví dụ: strain gage).
- **Chủ động (active)**: tự phát tín hiệu (ví dụ: thermocouple, piezoelectric).
- Cả hai thường được mô hình hóa bằng Thevenin hoặc Norton.
- Chọn ampli: nếu `R_TH` nhỏ → dùng Thevenin (gần nguồn áp lý tưởng); nếu `R_TH` lớn → dùng Norton (gần nguồn dòng lý tưởng). Nguồn trở kháng rất cao (vd: máy đo pH) → **bắt buộc ampli trở kháng vào rất cao**.

**Ví dụ 1–5:** Transducer piezoelectric có `V_TH = 60 mV` hở mạch; khi nối oscilloscope `R_L = 10 MΩ` thì áp chỉ còn `40 mV`.
```
V_L = V_TH · R_L/(R_L+R_TH)  →  R_TH = R_L(V_TH/V_L − 1) = 10 MΩ(60/40 − 1) = 5,0 MΩ
```

### Câu hỏi tự kiểm tra `1–3`
1. Nguồn độc lập là gì?
2. Khác nhau giữa mạch Thevenin và Norton?
3. Khác nhau giữa cảm biến thụ động và chủ động?

---

## 1–4 Bộ khuếch đại (Amplifiers)

### Khuếch đại tuyến tính
- Ampli lý tưởng: phóng đại tín hiệu **không nhiễu, không méo**, output là bản sao tỉ lệ của input.
- Ampli thực: có giới hạn → **bão hòa (saturation)**; cần nguồn DC để cấp năng lượng (ampli **biến một phần năng lượng DC thành năng lượng tín hiệu**).
- **Đường truyền (transfer curve)**: đồ thị output theo input. Tuyến tính = đường thẳng; đến ngưỡng thì bão hòa.

| Công thức | Ý nghĩa |
|---|---|
| `A_v = V_out / V_in` `(1–9)` | Hệ số khuếch đại áp (không đơn vị). Dùng rms, peak hay pp đều được **nếu cả 2 cùng loại** |
| `A_p = P_out / P_in` `(1–10)` | Hệ số khuếch đại công suất |
| `A_p = (I_out·V_out)/(I_in·V_in)` | Dạng khác |
| `A_p = (V_out²/R_L)/(V_in²/R_in)` | Dạng dùng điện trở |

**Ví dụ 1–6:** Trên oscope: `V_in` chiếm 2,0 div × 0,2 V/div = 0,4 V pp; `V_out` chiếm 3,2 div × 5 V/div = 16 V pp → `A_v = 16/0,4 = 40`.
Practice: input 20 mV, `A_v = 300` → output `6 V`.

### Khuếch đại phi tuyến
- **Waveshaping amplifier**: đổi hình dạng sóng.
- **Switching amplifier**: tạo ra sóng chữ nhật từ sóng đầu vào bất kỳ (dùng làm tín hiệu điều khiển số).

### Mô hình ampli và ghép tầng
- Đầu vào ampli trình bày `R_in` cho nguồn → tạo **bộ chia áp** với `R_s` (hoặc `R_TH`).
- Đầu ra được mô hình bằng nguồn Thevenin/Norton **phụ thuộc** (dependent source): giá trị phụ thuộc vào `A_v` và `V_in`. ⚠️ **Định lý chồng chất không áp dụng cho nguồn phụ thuộc.**
- Khi ghép nhiều tầng, mỗi tầng "tải" tầng trước. Tính từng vòng một bằng bộ chia áp:

**Ví dụ 1–7 (quiz kinh điển):** `V_s = 10 mV`, `R_s = 50 kΩ`; tầng 1: `R_in1=100 kΩ`, `A_v1=35`, `R_th1=22 kΩ`; tầng 2: `R_in2=47 kΩ`, `A_v2=30`, `R_th2=330 Ω`; tải `R_L=1 kΩ`.
```
Loop 1: V_in1 = 10 mV × 100/(100+50)      = 6,67 mV
        V_th1  = 35 × 6,67 mV              = 233 mV
Loop 2: V_in2 = 233 mV × 47/(47+22)        = 159 mV
        V_th2  = 30 × 159 mV               = 4,77 V
Loop 3: V_L    = 4,77 V × 1000/(1000+330)  = 3,59 V
```
👉 Dù `A_v1×A_v2 = 1050`, áp thực chỉ tăng từ 10 mV lên 3,59 V (≈359 lần) vì **bị tải ở 3 vòng**. Đây là ý quan trọng nhất của mục 1–4.

### Logarit và decibel
- `y = b^x` → `x = log_b(y)`. `log` = cơ số 10; `ln` = cơ số e.
- `log(A×B) = log A + log B` → nhân độ lợi = **cộng dB**.

| Công thức | Ý nghĩa |
|---|---|
| `dB = 10 log(P2/P1)` `(1–11)` | Định nghĩa decibel |
| `A'_p = 10 log(P_out/P_in)` `(1–12)` | Độ lợi công suất (dB) |
| `A'_v = 20 log(V_out/V_in)` `(1–13)` | Độ lợi áp (dB) — hệ số 20 vì `P ∝ V²` |
| `dBm = 10 log(P/1 mW)` | Công suất tuyệt đối, chuẩn 1 mW (RF thường 50 Ω, audio 600 Ω) |

**Mốc nhớ nhanh:**
- `3 dB` ≈ công suất **×2** (hay ÷2 nếu là −3 dB) → chính là mốc **tần số cắt**.
- `10 dB` = ×10 công suất; `20 dB` = ×10 áp; `6 dB` = ×2 áp.
- `−20 dB` = suy giảm 100 lần công suất (thử tự giải thích tại sao ở file 03).

**Ví dụ 1–9:** Từ ví dụ 1–7: `P_in = (6,67 mV)²/100 kΩ = 445 pW`; `P_out = (3,59 V)²/1 kΩ = 12,9 mW` → `A_p = 29×10⁶`; `A'_p = 10 log(29×10⁶) = 74,6 dB`.
Practice: sách ghi đáp án **49 dB**. Để có 49 dB với output 4 W thì input phải là **50 µW** (`10 log(4/50×10⁻⁶) = 49 dB`). Nếu đề in là "50 mW" thì kết quả là 19 dB — đây có thể là lỗi OCR/ín ấn; bạn đối chiếu lại bản PDF gốc khi làm bài.

**Ví dụ 1–10:** Radar 10 kW → bộ ghép −40 dB + 2 tụ giảm 3 dB = −46 dB → `P = 10 kW × 10^(−4,6) = 251 mW`.

⚠️ **Cảnh báo:** công thức dB áp `20 log` chỉ cho kết quả giống dB công suất khi `R_in = R_L`. Nếu khác trở kháng, hai con số sẽ khác nhau (xem Ví dụ 1–11: 146 dB công suất nhưng 105 dB áp).

### Câu hỏi tự kiểm tra `1–4`
1. Ampli lý tưởng là gì? 2. Nguồn phụ thuộc là gì? 3. Decibel là gì?

---

## 1–5 Xử lý sự cố (Troubleshooting)

**Quy trình 3 bước:**
1. **Analysis (phân tích)**: hỏi — mạch từng chạy chưa? Hỏng trong điều kiện nào? Triệu chứng gì? Nguyên nhân có thể?
2. **Planning (lập kế hoạch)**: đọc sơ đồ, hướng dẫn sử dụng; nhớ đó lỗi có thể do **người vận hành**, không phải mạch. Chuẩn bị sơ đồ có ghi áp/dạng sóng tại các điểm thử.
3. **Measuring (đo)**: đo có chủ đích để loại trừ dần; kế hoạch được **sửa đổi liên tục** theo kết quả đo.

**Half-splitting (chia đôi):** Ví dụ dây 16 đèn mắc nối tiếp không sáng. Đo áp nguồn → có 120 V. Chia mạch làm 2 nửa, đo điện trở từng nửa → nhanh chóng khoanh vùng đèn hỏng. Kỹ thuật này giảm số lần đo từ 16 xuống vài lần.

**Hàn (soldering):**
- Dùng mũi dẹt (chisel) để truyền nhiệt khi tháo linh kiện.
- Làm sạch khu vực, dùng cồn/chất tẩy mỡ; **solder phải loại lõi nhựa (resin-core)** — **tuyệt đối không dùng acid solder** trong điện tử.
- Thiếc bôi vào **mối hàn, không bôi vào mũi hàn**; giữ yên khi nguội. Mối hàn tốt = bóng, mượt; mối hàn xấu = xỉn.
- Coi chừng **solder bridge** (thiếc ngắn 2 chân IC); sau khi hàn phải lau sạch flux bằng cồn.

**Thiết bị đo cơ bản:**
| Thiết bị | Dùng để | Lưu ý |
|---|---|---|
| **Oscilloscope** (2 kênh) | Xem dạng sóng, nhiễu, ringing | Dùng probe ×1/×10 (×1 làm mất băng thông); DSO lưu được sự cố ngắt quãng |
| **DMM** | Đo V/I/R, thông mạch, diode | Trở vào rất cao; sai số nếu tần số > vài kHz |
| **VOM** | Kim chỉ thị | Ít nhạy hơn nhưng ít nhiễu, không cấp nguồn cho mạch |
| **Function generator** | Cấp tín hiệu kích thích (stimulus-response testing) | Sine, square, triangle; ghép qua tụ để không làm xáo trộn phân cực DC |
| **Nguồn DC** | Cấp áp cho mạch | Nên có 2 chiều, chỉnh được 0–15 V |
| **Pulser + current tracer** | Tìm điểm ngắn mạch | Dùng cho cả mạch số và analog |

**Kiểm tra bằng sóng vuông (bài tập hay hỏi):** nếu output sóng vuông **bị võng xuống (sags)** → **tần số thấp bị suy giảm**; nếu **đỉnh bị bo tròn (rolls over)** → **tần số cao bị suy giảm**. Thời gian lên (rise time) đo gián tiếp băng thông.

**Thermal imaging (System Example 1–2):** Mọi linh kiện tỏa nhiệt. Máy ảnh nhiệt (thermal imager) tạo ảnh màu giả của bức xạ hồng ngoại, **không cần chạm vào mạch**, phát hiện linh kiện nóng bất thường trước khi hỏng hẳn — rất hữu ích cho amplifier công suất.

**Câu hỏi tự kiểm tra `1–5`:** (1) Bước đầu tiên của sửa lỗi? (2) Half-splitting là gì? (3) Instrument loading là gì?

---

## Từ khóa chương 1 (Key Terms — giải thích ngắn gọn)

| Tiếng Anh | Tiếng Việt |
|---|---|
| Amplifier | Bộ khuếch đại |
| Analog signal | Tín hiệu tương tự (liên tục) |
| Attenuation | Suy giảm (mức công suất/dòng/áp giảm) |
| Characteristic curve | Đường đặc tính (đồ thị I theo V) |
| Cycle | Chu kỳ (dãy giá trị trước khi lặp lại) |
| Decibel | Đơn vị log của tỉ số công suất (10 log) hoặc áp (20 log) |
| Digital signal | Tín hiệu số (rời rạc) |
| Frequency | Tần số (số lần lặp / đơn vị thời gian) |
| Gain | Độ lợi (tỷ output/input) |
| Load line | Đường tải (tập hợp điểm làm việc của mạch cấp) |
| Period (T) | Chu kỳ (thời gian của một lần lặp) |
| Phase angle | Góc pha (phần của chu kỳ bị dịch so với mốc) |
| Thevenin's theorem | Định lý Thevenin |
| Transducer | Cảm biến/bộ chuyển đổi vật lý→điện |

## 13 công thức chương 1 (tóm tắt để học thuộc)

```
(1–1)  I = V/R                         Định luật Ohm
(1–2)  y(t) = A sin(ωt + φ)             Giá trị tức thời sóng sin
(1–3)  f = ω/(2π)                       rad/s → Hz
(1–4)  T = 1/f                          Tần số → chu kỳ
(1–5)  f = 1/T                          Chu kỳ → tần số
(1–6)  V_avg = 0,637 V_p                Trung bình (sin)
(1–7)  P = IV                           Công suất
(1–8)  V_rms = 0,707 V_p                Hiệu dụng (sin)
(1–9)  A_v = V_out/V_in                 Độ lợi áp
(1–10) A_p = P_out/P_in                 Độ lợi công suất
(1–11) dB = 10 log(P2/P1)                Định nghĩa dB
(1–12) A'_p = 10 log(P_out/P_in)         dB công suất
(1–13) A'_v = 20 log(V_out/V_in)         dB áp
```

---
**Tiếp theo:** đọc `02_Tu_vung_Anh_Viet_Cong_thuc.md` để tra cứu từ lạ, và `03_Giai_bai_tap_Chuong_1.md` để làm bài.

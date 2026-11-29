# 03 — Đáp án & hướng dẫn giải bài tập Chương 1

> Đối chiếu với mục **Answers** cuối chương 1 (trang 39–41) và **Answers to Odd-Numbered Problems** (trang 739). Những chỗ đáp án sách có vẻ lệch đơn vị/lỗi in, mình đã ghi chú rõ.

---

## A. Đáp án Section Checkup (tự kiểm tra từng mục)

### `1–1` Analog Electronics
1. **Đường đặc tính** của linh kiện là đồ thị biểu diễn quan hệ giữa **dòng I và áp V** của linh kiện đó.
2. Độ dốc của đường **nhỏ hơn** đối với điện trở lớn hơn (vì `G = 1/R = ΔI/ΔV`; R càng lớn → G càng nhỏ → đường càng "nằm ngang").
3. **DC resistance** = `V/I` tại một điểm. **AC resistance** = `ΔV/ΔI` (độ dốc của đường cong tại điểm đang xét). Với linh kiện tuyến tính hai giá trị này bằng nhau; với diode thì khác nhau.

### `1–2` Analog Signals
1. Tín hiệu **analog** nhận một dải giá trị liên tục; tín hiệu **digital** biểu diễn thông tin bằng số mã rời rạc.
2. Phổ của sóng vuông là **phổ đường** (line spectrum): một đường ở tần số cơ bản và các đường ở các **hài lẻ** (3f, 5f, 7f…).
3. Phổ của sóng **tuần hoàn** là phổ đường (các vạch rời rạc); phổ của sóng **không tuần hoàn** là phổ **liên tục**.

### `1–3` Signal Sources
1. **Nguồn độc lập** là nguồn áp hoặc nguồn dòng có thể xác định được **không phụ thuộc vào thông số nào khác** của mạch.
2. **Thevenin** = nguồn áp nối tiếp điện trở; **Norton** = nguồn dòng song song điện trở. Cả hai đều tái tạo đúng hành vi của mạch gốc với mọi tải.
3. **Cảm biến thụ động** cần nguồn điện riêng (excitation); **cảm biến chủ động** tự sinh tín hiệu điện.

### `1–4` Amplifiers
1. **Ampli lý tưởng** không thêm nhiễu hay méo; output là bản sao chính xác của input theo thời gian (chỉ khác độ lớn).
2. **Nguồn phụ thuộc** là nguồn có giá trị phụ thuộc vào áp/dòng ở chỗ khác trong mạch (vd `V_th = A_v·V_in`). ⚠️ Không dùng định lý chồng chất cho nguồn phụ thuộc.
3. **Decibel** là số không thứ nguyên bằng `10 × log` của tỷ số hai công suất (hoặc `20 × log` tỷ số hai áp).

### `1–5` Troubleshooting
1. Bước đầu: **phân tích triệu chứng** bằng các câu hỏi — mạch từng chạy chưa? hỏng trong điều kiện nào? triệu chứng gì? nguyên nhân có thể là gì?
2. **Half-splitting** = chia đôi vấn đề để xác định nửa mạch nào có khả năng hỏng, rồi tiếp tục chia đôi cho đến khi khoanh vùng được linh kiện.
3. **Instrument loading** = hiện tượng mạch bị thay đổi áp/dòng khi **nối dụng cụ đo vào** (dụng cụ trở thành một phần của mạch).

---

## B. Self-Test (trắc nghiệm) — đáp án + giải thích

| Câu | Đáp án | Giải thích |
|---|---|---|
| 1 | **(a)** | Đồ thị của phương trình tuyến tính luôn có **độ dốc không đổi**. Không nhất thiết qua gốc (do `b`), không nhất thiết dốc dương. |
| 2 | **(b)** | `r_ac = ΔV/ΔI` — lấy phần **thay đổi nhỏ**, không phải `V/I`. |
| 3 | **(e)** | Tín hiệu rời rạc **không** thay đổi trơn tru, **không** nhận mọi giá trị và **không** giống analog → cả (a),(b),(c) đều sai. |
| 4 | **(c)** | Gán giá trị số cho mẫu = **quantizing (lượng hóa)**. Sampling chỉ là cắt mẫu theo thời gian. |
| 5 | **(a)** | `f = 1/T` → nghịch đảo của chu kỳ là **tần số**. |
| 6 | **(c)** | `V_rms = 0,707 × 10 V = 7,07 V`. |
| 7 | **(b)** | `V_p = 325/2 = 162,5 V` → `V_rms = 0,707 × 162,5 ≈ 115 V`. |
| 8 | **(b)** | `v(t) = 200 sin(500t)` → biên độ (đỉnh) = **200 V**; 500 là `ω` (rad/s), không phải đỉnh. |
| 9 | **(a)** | Harmonic = **bội số nguyên** của tần số cơ bản. |
| 10 | **(d)** | Thevenin = **nguồn áp nối tiếp điện trở**. |
| 11 | **(a)** | Norton = **nguồn dòng song song điện trở**. |
| 12 | **(b)** | Đường tải mô tả **mạch cấp nguồn (driving circuit)**, không phải đường I–V của tải. |
| 13 | **(d)** | Giao điểm giữa đường I–V và đường tải = **điểm làm việc Q**. |
| 14 | **(c)** | 20 dB suy giảm = `10^(20/10) = 100` lần. (10 dB = ×10; 20 dB = ×100.) |
| 15 | **(d)** | `A_v = 10^(100/20) = 10⁵ = 100.000` lần. |
| 16 | **(e)** | Sai hết: không dùng thiếc acid; thiếc bôi vào mối hàn, không bôi vào mũi hàn; không được đung đưa mối hàn lúc nguội. |

---

## C. Troubleshooter's Quiz (dây 16 đèn mắc nối tiếp)

| Câu | Đáp án | Vì sao |
|---|---|---|
| 1 | **increase** | Tháo một bóng → mạch hở. Áp rơi hết lên ổ cắm trống → tăng từ ~7,5 V lên ~120 V. |
| 2 | **decrease** | Không còn dòng → áp trên các bóng còn lại về **0** (giảm). |
| 3 | **not change** | Áp nguồn 120 V không đổi. |
| 4 | **increase** | Ổ cắm bị ngắn (bóng tháo ra) → tổng điện trở giảm nhẹ, dòng tăng → áp trên mỗi bóng còn lại tăng. |
| 5 | **not change** | Tổng áp cấp cho mạch vẫn là 120 V. |
| 6 | **increase** | Dòng tăng → công suất và độ sáng của các bóng còn lại tăng. |
| 7 | **decrease** | Một ổ cắm bị ngắn → tổng điện trở đo được giảm. |
| 8 | **increase** | Một bóng hở → mạch hở → tổng điện trở rất lớn (∞). |

---

## D. Đáp án Practice Exercise trong các ví dụ

| Ví dụ | Đáp án |
|---|---|
| 1–1 | `G₂ = 375 µS`; `R₂ = 2,67 kΩ` |
| 1–2 | `V_rms = 10,6 V`; `f = 95 Hz`; `T = 10,5 ms` |
| 1–3 | `V_RL = 3,48 V`; `I_N = 12 nA`; `R_N = 5,0 MΩ` |
| 1–4 | `V_RL = 3,48 V` (Norton cho cùng kết quả Thevenin) |
| 1–5 | Vẽ mạch Norton: `I_N = V_TH/R_TH = 60 mV/5 MΩ = 12 nA` song song `5 MΩ` |
| 1–6 | `V_out = 20 mV × 300 = 6 V` |
| 1–7 | `V_RL = 1,34 V` |
| 1–8 | `log 0,04 = −1,398`; `log 0,4 = −0,398`; `log 4 = 0,602`; `log 40 = 1,602`; `10^4,8 = 63.096` |
| 1–9 | `49 dB` — xem ghi chú về đơn vị input (50 µW) trong file `01_...md` |
| 1–10 | (a) `−43 dB`; (b) `503 mW` |
| 1–11 | Với `R_in = R_L = 75 Ω`, dB công suất và dB áp **bằng nhau**; `A_v = 1,0/0,02 = 50` → `20 log 50 = 34 dB` |

> **Lưu ý:** đáp án 1–11 trong bản PDF trích xuất bị lệch ("one-half the decibel voltage gain"). Con số **34 dB** là đúng với dữ liệu đề bài; bạn đối chiếu lại bản in chính thức.

---

## E. Bài tập lẻ (Odd-numbered problems) — đáp án + cách làm

**1.** `G = 1/R = 1/22 kΩ = 45,4 µS`.
> Sách in "45,4 mS" — rõ ràng là **lỗi đơn vị** (45 mS tương đương 22 Ω). Đáp án đúng là **45,4 µS**.

**3.** Chọn `ΔV = 0,75 − 0,65 = 0,10 V`, `ΔI = 8,0 − 3,2 = 4,8 mA`:
```
r_ac = 0,10 V / 4,8 mA ≈ 21 Ω
```
(Đáp án phụ thuộc vào tam giác bạn chọn trên đường cong — sách ghi "answers vary".)

**5.** `v(t) = 100 sin(200t + 0,52)`
- (a) `V_p = 100 V`; `V_avg = 0,637 × 100 = 63,7 V`; `ω = 200 rad/s`.
- (b) Tại `t = 2,0 ms`: `góc = 200(0,002) + 0,52 = 0,92 rad` → `v = 100 sin 0,92 ≈ 79,6 V`.

**7.** `T = 27 µs` → `f = 1/T = 1/(27×10⁻⁶) ≈ 37 kHz`.

**9.** Form factor = `V_rms/V_avg = 0,707/0,637 ≈ 1,11`.

**11.** Sóng vuông chỉ chứa **hài lẻ** (odd harmonics).

**13.** Với mạch Hình 1–25 (`V_TH ≈ 4,54 V`, `R_TH ≈ 2,75 kΩ` — tính từ `V_S=12 V`, `R1=3,3k`, `R2=5,6k`, `R3=1,5k`):
```
R_L = 1,0 kΩ → V_L ≈ 1,65 V
R_L = 2,7 kΩ → V_L ≈ 3,25 V
R_L = 3,6 kΩ → V_L ≈ 3,79 V
```
👉 Công thức dùng: `V_L = V_TH · R_L/(R_TH + R_L)`.

**15.** Vẽ đường tải: điểm ngắn mạch `I = 15 V/200 kΩ = 75 µA`, điểm hở mạch `V = 15 V`; chồng đường I–V của điện trở 150 kΩ → Q-point. (Xem Figure ANS–1 trong sách.)

**17.** Norton của cảm biến ở bài 16: `V_TH = 10 mV`, `R_TH = 100 kΩ(10/5 − 1) = 100 kΩ` → `I_N = 10 mV/100 kΩ = 100 nA`, `R_N = 100 kΩ`. (Figure ANS–2.)

**19.** `V_out = A_v · V_in = 50 × 80 mV = 4,0 V`.

**21.** Decibel voltage gain của ampli 2 tầng ở bài 20: sách ghi **51 dB**. Cách làm đúng: tính `A_v(tổng) = V_L/V_s` với cả 3 vòng chia áp rồi lấy `20 log A_v`. (Đáp án có thể khác nhau tùy giả thiết của đề; hãy đối chiếu lại với giảng viên.)

**23.** Suy giảm 1000 lần: `dB = 20 log(V2/V1) = 20 log(1/1000) = −60 dB`. (Cũng có thể nghĩ: 3 đoạn −20 dB = −60 dB.)

**25.** (a) Giới hạn công suất vào: `2 W/20 W = 0,1` → `10 log 0,1 = −10 dB`.
(b) Với `R = 50 Ω`: `V_max = √(P·R) = √(2 × 50) = 10 V`.

**27.** (Sửa lỗi kênh 2) Nguồn dùng chung cho cả 2 kênh → loại trừ nguồn. Đổi chéo tín hiệu ở đầu vào ampli:
- Nếu kênh 2 **vẫn hỏng** → lỗi ở ampli hoặc loa kênh 2 (thử đổi loa).
- Nếu lỗi **chuyển sang kênh 1** → lỗi ở phía trước đầu vào: micro A₂, dây dẫn hoặc công tắc SW1.

**29.** Dùng **vòng đeo tay chống tĩnh điện** (static-safe wrist strap) và bàn làm việc chống tĩnh điện; chạm vào điểm tiếp địa trước khi cầm linh kiện nhạy tĩnh điện (MOSFET, IC CMOS).

---

## F. Cách tự kiểm tra nhanh trước giờ học

1. Không nhìn đáp án, làm **Self-Test 16 câu** trong 5 phút.
2. Sai câu nào → mở file `01_Chuong_1_Basic_Analog_Concepts.md` đọc lại đúng mục tương ứng (`1–1` cho câu 1–2, `1–2` cho câu 3–9, `1–3` cho câu 10–13, `1–4` cho câu 14–15, `1–5` cho câu 16).
3. Làm lại **Practice Exercises 1–1 đến 1–7** — đây là dạng bài giảng viên hay lấy làm bài kiểm tra 15 phút.
4. Nhớ 3 con số: **0,707** (rms), **0,637** (avg), **3 dB = ×2 công suất**.

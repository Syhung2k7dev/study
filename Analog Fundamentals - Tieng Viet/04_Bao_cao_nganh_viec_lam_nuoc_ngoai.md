# 04 — Tổng hợp 5 báo cáo nghiên cứu (cập nhật 11/2026)

> Nguồn: 5 sub-agent chạy song song theo yêu cầu ban đầu. Số liệu có kèm năm và nguồn; các con số tự suy ra được ghi **[Ước lượng]**.

---

## PHẦN 1 — NGÀNH KỸ THUẬT ĐIỆN TỬ VIỄN THÔNG & CHƯƠNG TRÌNH ĐÀO TẠO

### 1.1 Ngành này là gì?
Kỹ thuật Điện tử – Viễn thông (Electronics & Telecommunications Engineering, ETE) nằm ở giao điểm giữa **phần cứng** (chip, mạch, anten, tín hiệu) và **hệ thống** (mạng, cloud, dữ liệu, AI). Khác với CNTT thuần phần mềm, bạn học cả mạch điện, vật lý sóng, vi điều khiển lẫn lập trình nhúng và giao thức mạng.

| Nhánh | Nội dung | Việc làm tiêu biểu |
|---|---|---|
| Điện tử & vi điện tử | Mạch tương tự/số, linh kiện bán dẫn, thiết kế IC, layout | Chip, cảm biến, module nguồn |
| Viễn thông & mạng | 4G/5G, truyền dẫn quang, vi ba, vệ tinh, TCP/IP | RAN, core network, data center |
| Xử lý tín hiệu (DSP) | Âm thanh/hình ảnh, radar, y sinh | Tín hiệu y tế, định vị |
| Hệ thống nhúng | STM32, Arduino, RTOS, C/C++, FPGA | IoT, robot, xe điện |
| Bán dẫn & vi mạch | RTL/Verilog, synthesis, place&route, đóng gói–kiểm thử | Design house, OSAT, EDA |
| IoT & AI biên | Cảm biến, gateway, TinyML, NPU | Smart home, nhà máy thông minh |

**Chuỗi giá trị:** vật liệu/EDA → thiết kế chip → chế tạo (fab) → đóng gói & kiểm thử (OSAT) → sản xuất thiết bị → triển khai mạng → vận hành/tối ưu → dịch vụ số.

Việt Nam hiện tham gia hầu hết công đoạn, mạnh nhất ở **thiết kế, đóng gói–kiểm thử và sản xuất thiết bị**; có hơn **50 doanh nghiệp thiết kế chip, ~7.000 kỹ sư thiết kế, >241 dự án FDI với tổng vốn >14,2 tỷ USD** (Văn phòng Chính phủ, 3/2026).

### 1.2 Chương trình trong nước — mã ngành dễ nhầm
- `7520207` = **Kỹ thuật Điện tử – Viễn thông** (định hướng kỹ thuật sâu).
- `7510302` = **Công nghệ kỹ thuật Điện tử – Viễn thông** (định hướng ứng dụng).

| Trường | Điểm chuẩn tham khảo | Ghi chú |
|---|---|---|
| **ĐH Bách khoa Hà Nội (HUST)** – mã ET1 | 2023: 26,46 → 2024: 27,41 → 2025: 28,07 → **2026: 28,57** | 4 năm; học phí 14–17,5 triệu/học kỳ. Vi điện tử & nano 28,64; nhúng–IoT 28,40 |
| **ĐH Bách khoa TP.HCM (HCMUT)** – mã 108 (thang 100) | 2024: 80,03 → 2025: 80,77 → **2026: 84,29** | Thiết kế vi mạch mới mở 2025 lấy 83,09; Kỹ thuật bán dẫn 2026: **85,80** (cao nhất trường) |
| **PTIT** – mã 7520207 | 2025: 25,10 (Bắc), 21,00 (Nam); 2026 mới công bố **điểm sàn** 20/16,5 (chưa phải điểm trúng tuyển) | 152 tín chỉ, 2,5–4,5 năm; học phí 29,6–37,6 triệu/năm |
| **ĐH Điện lực (EPU)** – mã 7510302 | **2026: 23,15** | 4,5 năm, 157 tín chỉ, 4 chuyên ngành |
| **ĐH Công nghiệp Hà Nội** | 2026: trung bình **22,87** | Nhóm Điện – Điện tử – Viễn thông |
| **VKU Đà Nẵng** | Đóng gói & kiểm thử vi mạch **24,50**; Thiết kế vi mạch **24,00** | Gần cụm công nghiệp |
| **EIU** | 27 triệu/năm, 190 tín chỉ, cam kết không tăng | 4 năm |

> **[Ước lượng]** Thang 30: 28+ (HUST) ≈ top 1–2% thí sinh; 25–26 (PTIT) cạnh tranh cao; 21–24 là nhóm trường kỹ thuật địa phương. Không so sánh trực tiếp điểm thang 30 và thang 100.

### 1.3 Quốc tế
QS World University Rankings by Subject 2026 (ngành Electrical & Electronic Engineering): **MIT (96,9), Stanford (93,6), NUS (91,4), NTU Singapore (90,4), UC Berkeley (90,2), Cambridge (89,9)**. Tên chương trình thường gặp: MIT Course 6-2, Stanford EE, NUS EE, NTU EEE, ETH Zürich EE, Tsinghua (hạng 11).

Lộ trình phổ biến: **cử nhân ETE trong nước → thạc sĩ EE/EECS/Embedded/Photonics nước ngoài**. Cần GPA, IELTS/TOEFL, GRE (tùy trường) và portfolio dự án phần cứng. **[Ước lượng]** học phí đại học quốc tế 35.000–60.000 USD/năm.

### 1.4 Xu hướng 2025–2030
- **Bán dẫn là động lực lớn nhất:** Quyết định 1018/QĐ-TTg đặt mục tiêu 2030: ≥100 doanh nghiệp thiết kế chip, 1 fab quy mô nhỏ, 10 nhà máy đóng gói–kiểm thử, doanh thu bán dẫn >25 tỷ USD/năm, điện tử >225 tỷ USD/năm, **>50.000 kỹ sư/cử nhân**.
- WSTS: doanh số bán dẫn toàn cầu 2025 đạt **795,6 tỷ USD (+26,2%)**; dự báo 2026 vượt 1,5 nghìn tỷ USD chủ yếu nhớ **HBM/AI**. (Con số dự báo biến động mạnh — đọc kèm chú thích.)
- **5G → 6G:** Chiến lược 1132/QĐ-TTg: 5G phủ 99% dân số, cáp quang 1 Gb/s cho 100% người dùng, sẵn sàng thử nghiệm 6G, ~4 kết nối IoT/người vào 2030. 3GPP Rel-21 (bản 6G đầu tiên): Stage-1 freeze 3/2027, Stage-2 6/2028, Stage-3 12/2028; thương mại hóa ~2030 (Ericsson).
- **AI biên/xe điện/tự động hóa:** ranh giới giữa "kỹ sư điện tử" và "kỹ sư máy tính/AI" tiếp tục mờ; tuyển dụng ưu tiên người vừa đọc schematic, vừa viết C/C++/Python, vừa hiểu mạng/cloud.

### 1.5 Chứng chỉ bổ trợ
| Nhóm | Chứng chỉ | Thông tin |
|---|---|---|
| Mạng | **Cisco CCNA (200-301)** | 120 phút, 300 USD, hiệu lực 3 năm; phiên bản v2.0 từ 3/2/2027. CCNP sau CCNA |
| Cloud | **AWS SAA-C03** | 65 câu/130 phút, 150 USD, hiệu lực 3 năm |
| Nhúng | STM32/ESP32/FreeRTOS, C/C++ | Lab phổ biến trong ngành |
| Phần cứng | KiCad/Altium, SPICE | Kỹ năng lab tiêu biểu |
| FPGA/vi mạch | Verilog/SystemVerilog, Vivado/Quartus, Synopsys/Cadence | Năm 3–4 |
| Học thuật | **IEEE** là tổ chức tiêu chuẩn, **không phải chứng chỉ thi** — ghi CV cho đúng |

---

## PHẦN 2 — VIỆC LÀM TRONG NƯỚC

### 2.1 Tỷ lệ có việc sau tốt nghiệp
Các trường trọng điểm công bố **85%–100%** (phần lớn 91–99%) trong vòng 12 tháng: TDTU 97,58% (2026) / 96,34% (2025); UET-VNU 97%; BK Đà Nẵng 97,1%; UTC 99%; PTIT 91,32%; ĐH Điện lực 100%; BK TP.HCM (nhóm Điện–Điện tử–Viễn thông–Tự động hóa–Vi mạch) 100%; ĐH Quy Nhơn 85,19%.
> ⚠️ Đây là tỷ lệ "có việc làm" do **chính trường khảo sát**, gồm cả làm không đúng ngành và học tiếp — không phải tỷ lệ "đúng ngành". Chưa có thống kê tập trung riêng cho ngành này.

### 2.2 Lương theo kinh nghiệm (VNĐ/tháng)
| Kinh nghiệm | Mức phổ biến |
|---|---|
| Mới tốt nghiệp / thực tập | 3–5 triệu (thực tập); **8–15 triệu** (NV mới) |
| 1–3 năm | 12–20 triệu |
| 3–5 năm | **20–30 triệu** |
| >5 năm / chuyên gia / quản lý | **30–50 triệu+** |
| Nhóm đặc biệt | IoT 10–15 → 25–40 → 40–70 triệu; tự động hóa 10–15 → 25–35 → 35–60 triệu |

Báo cáo Michael Page 2025: Sales Engineer ~30 triệu; QA/QC Manager 80; Engineering Manager 100; R&D Director 200; Plant Director 250 triệu/tháng. PERSOLKELLY 2025 (USD/tháng, quy đổi ~25.000 VNĐ/USD): TE Engineer 1.200–2.000 (~30–50 triệu), SMT/Process Engineer 1.000–1.500 (~25–37 triệu), AI Engineer 1.500–3.000 (~37–75 triệu), Solution Architect 4.500–6.500 (~112–162 triệu). CGP 2025: tăng lương khi chuyển việc **25–40%**, nhu cầu automation/robotics tăng **20–25%/năm**.

### 2.3 Vị trí & doanh nghiệp
- **Vị trí:** phần cứng/PCB, firmware/embedded, RF/viễn thông, mạng/hạ tầng, test–QA–automation, tự động hóa (PLC/SCADA), kỹ sư bán dẫn (front-end RTL, middle-end, back-end physical design, ATP, process/equipment), support/pre-sales.
- **Doanh nghiệp tiêu biểu:** Intel (~4,1 tỷ USD vốn đăng ký), Amkor (~1,6 tỷ), Hana Micron (~673 triệu), Marvell (tăng 300 → >500 kỹ sư thiết kế), Qorvo (tuyển ~100 người), Coherent (nhà máy mới ở Đồng Nai), Faraday, Synopsys, Renesas; Samsung, LG, Foxconn, VinFast; FPT, Viettel, VNPT; EVN.
- **Địa lý:** Hà Nội & TP.HCM (R&D, thiết kế, quản lý), Đà Nẵng (1 trong 4 phòng thí nghiệm bán dẫn quốc gia), Bắc Ninh/Bắc Giang/Thái Nguyên/Hải Phòng (nhà máy FDI), Đồng Nai/Bình Dương (sản xuất, đóng gói).

### 2.4 Cơ hội & thách thức
**Cơ hội:** chuyển dịch chuỗi cung ứng; ngành bán dẫn VN tăng **15–17%/năm**; ~170 dự án FDI công nghệ cao tổng vốn ~11,6 tỷ USD; tăng lương 5–10% (Michael Page) / 15–25% (Robert Walters).
**Thách thức:** AI tự động hóa các vị trí **junior, QA thủ công, test regression, support cơ bản**; thiếu kỹ sư full-stack và kiến trúc sư trưởng; nút thắt là **ngoại ngữ, kỹ năng thực hành, kinh nghiệm dự án**; hạ tầng phòng thí nghiệm còn thiếu.

### 2.5 Mục tiêu 2030
| Chỉ tiêu | Số liệu |
|---|---|
| Kỹ sư bán dẫn | **50.000** (15.000 thiết kế + 35.000 chế tạo/đóng gói/kiểm thử) — hiện ~15.000 |
| Nhà máy đóng gói/kiểm thử | 15–20 (có thể có 1 fab) |
| Phòng thí nghiệm | 4 quốc gia + 18 cơ sở |
| Việc làm gián tiếp/trực tiếp | ~204.000 |
| Thị trường bán dẫn toàn cầu | 1.000 tỷ USD (SIA) |

---

## PHẦN 3 — NƯỚC NGOÀI CÓ GÌ?

### 3.1 Bốn cụm nhu cầu chính
1. **Chip/bán dẫn & AI hardware** — Mỹ (Silicon Valley, Austin, Phoenix), Đài Loan, Hàn Quốc, Hà Lan (ASML), Đức (Infineon, TSMC Dresden).
2. **Embedded & IoT/firmware** — Mỹ, Canada, Đức.
3. **Mạng 5G–6G** — Thụy Điển (Ericsson), Phần Lan (Nokia), Mỹ, Hàn.
4. **Điện tử công nghiệp/ô tô** — Đức, Nhật, Hàn, Pháp.

Mỹ: **295.650** kỹ sư điện/điện tử, lương trung bình **$129.100/năm** (5/2025, BLS); kỹ sư phần cứng máy tính trung vị **$161.740**; dự báo **19.700** cơ hội mới giai đoạn 2024–2034.

### 3.2 So sánh quốc gia

| Quốc gia | Lương (USD/năm) | Visa chính | Ngôn ngữ | Độ khó | Thời gian tới PR |
|---|---|---|---|---|---|
| **Mỹ** | 125k EE; 162k hardware; 166k bán dẫn | F-1 → OPT/STEM OPT (36 tháng) → H-1B → EB-2/3 | Anh | ⭐⭐⭐⭐⭐ | 6–12+ năm, rủi ro xổ số |
| **Đức** | €60k–83k (~70–97k) | EU Blue Card (ngưỡng €50.700; thiếu hụt €45.934 từ 1/1/2026) | Đức B1–B2 | ⭐⭐⭐ | 27 tháng (B1) / 5 năm |
| **Hà Lan** | €55–75k **[Ước lượng]** | HSM (ngưỡng €5.942/tháng ≥30 tuổi; €3.122 mới tốt nghiệp) | Anh phổ biến | ⭐⭐⭐ | 5 năm |
| **Pháp** | €42,9k–79,5k | Blue Card / talents | Pháp | ⭐⭐⭐⭐ | 5 năm |
| **Thụy Sĩ** | CHF 97,5k–143k (~122–179k) | Permit theo hạn ngạch | Đức/Pháp/Anh | ⭐⭐⭐⭐⭐ | 5–10 năm |
| **Nhật** | ¥5,72M–8,22M (~39–72k) | Gijin-koku (kỹ sư/học thuật) / HSP / SSW | JLPT N2–N3 | ⭐⭐⭐ | ~10 năm |
| **Hàn Quốc** | ~59k; Samsung ₩158M (~103k), SK Hynix ₩185M (~121k) | E-7-1 (sàn ₩31,12M/năm từ 1/2/2026); E-7-4 đạt 200/300 | TOPIK | ⭐⭐⭐⭐ | F-5 sau 5 năm |
| **Singapore** | EP tối thiểu S$5.600/tháng (S$6.000 từ 1/1/2027); chip S$70–140k **[Ước lượng]** | EP + COMPASS 40 điểm | Anh | ⭐⭐⭐ | PR qua PTS |
| **Đài Loan** | Trung vị NT$1,42M; TSMC ~$136k | Work permit + ARC | Trung cơ bản | ⭐⭐⭐ | 5 năm |
| **Úc** | A$90–140k (~60–92k) | 482 CSIT (A$79.423 từ 1/7/2026) → 186 | Anh IELTS 6–7 | ⭐⭐⭐ | 3–5 năm |
| **Canada** | Trung vị C$55/giờ (~C$114k ≈ 83k) | Express Entry + PGWP | Anh CLB 7+ | ⭐⭐ | **1–3 năm** (nhanh nhất) |

### 3.3 Công ty lớn
Intel (trung vị hardware engineer $150k), Nvidia ($326k — tự báo cáo trên Levels.fyi), Qualcomm (~$201k), TI/ADI, Infineon/Siemens, ASML (~765 vị trí mở), Ericsson/Nokia, Samsung/SK Hynix, TSMC, Huawei (⚠️ rủi ro export control), Apple.
**Vị trí dễ tiếp cận với kỹ sư VN (2–5 năm):** validation/test, applications/FAE, embedded firmware, PCB/signal integrity, equipment/process engineer. IC design cao cấp thường cần MS/PhD + Verilog/SystemVerilog + Cadence/Synopsys.

### 3.4 Du học
- **Mỹ:** MS ECE 1,5–2 năm, đa số có **STEM** → OPT 12 + gia hạn 24 = **36 tháng**. UT Austin MS ECE học phí năm đầu ~$27.370; tổng 2 năm $70–150k **[Ước lượng]**. Co-op là lợi thế (Northeastern: >1.000 cao học được tuyển co-op năm 2025–26).
- **Đức:** học phí thấp, DAAD cấp **€992/tháng cho thạc sĩ, €1.300/tháng cho nghiên cứu sinh**; tra cứu bằng cấp trong **anabin** (mã H+) hoặc ZAB.
- **Châu Á:** MEXT (Nhật), KGP/GKS (Hàn), NUS/NTU research scholarship (Singapore). **[Ước lượng]** trợ cấp ¥140k–250k/tháng.
- ⚠️ **H-1B 2026:** phí $100k cho một số đơn (từ 19/9/2025), gia hạn đến 21/9/2027 nhưng **bị tòa án liên bang đình chỉ** — tình trạng có thể đảo ngược, không lên kế hoạch 5 năm dựa trên giả định phí biến mất.

### 3.5 Lộ trình định cư phổ biến
1. **Mỹ:** MS STEM → OPT → H-1B xổ số → EB-2/3 (lương cao nhất, rủi ro cao nhất).
2. **Canada:** du học → PGWP → Express Entry. Từ 3/11/2026 CRS cộng tối đa **150 điểm** "Labour Market Integration"; job offer không cần LMIA để được điểm → đang là lộ trình PR thuận lợi nhất.
3. **EU/Blue Card:** sau 12 tháng ở nước đầu có thể chuyển nước khác; Đức là cửa ngõ thực tế nhất cho người VN.
4. **Nhật:** phân biệt **kỹ sư/học thuật** (đúng bằng kỹ sư ĐTVT) với **SSW** (lắp ráp linh kiện, hạn ngạch 173.300 người 2024–2029).
5. **Hàn:** E-7-1/E-7-4; yêu cầu tiếng Hàn tạm hoãn đến hết 31/12/2026.
6. **Singapore:** EP 2 bước — đạt lương tối thiểu rồi đạt 40 COMPASS; nghề trong Shortage Occupation List +20 điểm.

### 3.6 Lưu ý thực tế
Export control/ITAR-EAR: kỹ sư VN gần như không đủ điều kiện cho dự án chip/quốc phòng nhạy cảm tại Mỹ **[Ước lượng]**; chi phí sinh hoạt cao ở Zurich, SF, Singapore, Tokyo, Seoul; sàn lương visa chỉ là điều kiện cần; phân biệt rõ "lắp ráp" và "thiết kế" trước khi ký hợp đồng SSW.

---

## PHẦN 4 — MÔN ĐIỆN TỬ TƯƠNG TỰ (liên quan trực tiếp tới cuốn sách của bạn)

### 4.1 Vì sao vẫn quan trọng năm 2026
- Thế giới vật lý luôn analog: cảm biến, anten, loa, motor đều liên tục. ADC/DAC là cầu nối — và **bản thân cầu nối đó là mạch analog**.
- Ở "biên" hệ thống analog không thể thay thế: RF front-end, analog front-end (AFE), power stage, bảo vệ zero-latency.
- Hiệu suất năng lượng: mạch analog thực hiện phép toán (log/exp, nhân, lọc) trực tiếp bằng vật lý của dòng/áp với công suất cực thấp — hợp IoT, thiết bị đeo.
- Nhu cầu tăng nhờ 5G–6G, xe điện, AI edge, chip mixed-signal; analog design là chuyên môn **khó tự động hóa** nên khan hiếm.

### 4.2 Chủ đề cốt lõi cần nắm
```
Nền tảng: Ohm/KCL/KVL, Thevenin–Norton, đáp án tần số, mốc 3 dB
Linh kiện: diode → chỉnh lưu/kẹp/giới hạn; BJT; MOSFET
Khuếch đại: CE/CS/CB/CG/CC → cascode → vi sai + current mirror → op-amp
Feedback âm/dương, stability, phase margin, bù Miller/feedforward
Lọc: RC/RLC thụ động; Sallen–Key/MFB; Butterworth/Chebyshev/Bessel
Dao động: Barkhausen; Wien/Colpitts/Hartley/Clapp; 555; PLL
Nguồn: linear (78xx/79xx/LM317/LDO) & SMPS (buck/boost/flyback)
ADC/DAC: R–2R, flash/SAR/σ-Δ, sample & hold, Nyquist, ENOB/SFDR
Nhiễu: thermal (kT/C), shot, 1/f, SNR/NF; matching, VSWR, Smith chart
Mô phỏng: LTspice/PSpice/Multisim; AC/DC/transient/noise/Monte Carlo/corner
```

### 4.3 Sách & tài liệu tham khảo
| Tài liệu | Đặc điểm |
|---|---|
| **Sedra & Smith – Microelectronic Circuits** (8th ed., 2022) | "Kim chỉ nam" đại học, nhiều bài tập |
| **Horowitz & Hill – The Art of Electronics** (3rd ed., 2015) | Thực hành, trực quan, hợp dự án lab |
| **Razavi – Fundamentals of Microelectronics / Design of Analog CMOS IC** | Tư duy IC design hiện đại |
| **MIT OCW 6.002 Circuits and Electronics** | Bài giảng + lab + exam miễn phí |
| **iic-jku/analog-circuit-design** (GitHub) | Slide khóa học hands-on |

> ⚠️ Bản PDF vollständig của sách có bản quyền — dùng bản chính hoặc tài liệu mở. (Cuốn *Analog Fundamentals* bạn đang học là bản Z-Library; sử dụng cho mục đích học tập cá nhân.)

### 4.4 Lộ trình học 4 giai đoạn
1. **Nền tảng (2–4 tuần):** KCL/KVL, Thevenin, tụ/cuộn trong AC, Bode, op-amp lý tưởng + LTspice.
2. **Lõi (6–10 tuần):** diode → BJT/MOSFET & điểm Q → CE/CS/CB/cascode → vi sai & mirror → feedback → op-amp thực tế. Mỗi chủ đề: **tính tay 1 bài + simulate 1 bài + lắp 1 bài thật**.
3. **Nâng cao (2–3 tháng):** noise, stability, active filter, oscillator, LDO/SMPS, ADC/DAC, Smith chart.
4. **Chuyên môn (6–12 tháng):** chọn IC analog (Cadence + SKY130, layout, tape-out), RF (ADS, S-parameter), power (SMPS, EMI/EMC, PCB 4 lớp), hoặc instrumentation/audio.

**Dự án portfolio gợi ý:** nguồn ±12 V; mic preamp + active band-pass; function generator (Wien hoặc DDS+DAC); class-AB audio amp; sensor node (instrumentation amp + ADC + UART); op-amp 180 nm trong SKY130 kèm layout.

### 4.5 Nghề & lương (thị trường Mỹ, 2026)
BLS: kỹ sư điện/điện tử trung vị **$125.040** (2025); electronics engineers **$130.220**; bán dẫn **$146.700**; R&D **$168.110**; tăng trưởng **8% (2025–2035)**, ~16.300 vị trí/năm. Analog IC design **$170k–$245k**; power electronics $130k–$190k; Senior Analog Design ~$192k; RF Analog IC ~$186k. Tại VN mức thấp hơn nhưng nhóm analog/mixed-signal được trả cao hơn mặt bằng phần cứng (FPT Silicon, VNG, Renesas VN, Samsung R&D, ADI, TI…).

---

## PHẦN 5 — SKILL RESEARCH ĐÃ CLONE VỀ MÁY

**Vị trí:** `C:\Users\ADMIN\Desktop\study\research-skills` — clone **9/9 repo thành công**, tổng **1.630 file SKILL.md**.

| Repo | Stars | License | Số SKILL.md |
|---|---:|---|---:|
| `anthropics-skills` | 202.206 | có LICENSE riêng từng skill | 20 |
| `anthropics-knowledge-work-plugins` | 37.316 | Apache-2.0 | 252 |
| `awesome-claude-skills` | 80.569 | không có LICENSE root | 864 |
| `AI-research-SKILLs` | 14.907 | MIT | 98 |
| `awesome-ai-agent-skills` | 263 | MIT | 103 |
| `awesome-opencode-skills` | 33 | MIT | 176 |
| `opencode-skills-composio` | 19 | không có LICENSE root | 27 |
| `opencode-seo` | 7 | MIT | 89 |
| `opencode-deep-research` | 0 | MIT | 1 |

**Skill đáng chú ý:**
- `opencode-deep-research\SKILL.md` — **`web-search-deep`**: research đa pha (Planning → Parallel Search → Synthesis → Feedback → Report), tự-contained trong OpenCode ⭐.
- `awesome-ai-agent-skills\research-and-knowledge\deep-research`, `fact-checking`, `literature-review`.
- `awesome-opencode-skills\skills\` — `research-analyst`, `search-specialist`, `data-researcher`, `docs-researcher`, `scientific-literature-researcher`, `knowledge-synthesizer`, `market-researcher`, `trend-analyst`.
- `anthropics-knowledge-work-plugins\enterprise-search\skills\` — `search-strategy`, `knowledge-synthesis`.
- SEO: `opencode-seo\.opencode\skills\seo-suite` + `keyword-research`, `competitor-audit`, `content-gap-analysis`, `fact-verification`, `serp-analysis`, `llm-citation-readiness`, `ai-overviews-optimization`.
- `AI-research-SKILLs\0-autoresearch-skill`, `anthropics-skills\skills\skill-creator`.

**Không clone:** Scout/LastSearch/deep-research-skill (phụ thuộc MCP riêng), FrancoStino collection (~50 MB plugin auto-download).

**14 skill đã copy sẵn vào `research-skills\quick-skills\`:** `web-search-deep`, `deep-research`, `fact-checking`, `literature-review`, `keyword-research`, `seo-optimization`, `search-strategy`, `knowledge-synthesis`, `customer-research`, `seo-audit`, `account-research`, `seo-suite`, `seo-competitor-audit`, `content-research-writer`.

**Cách bật trong OpenCode** — thêm vào `opencode.jsonc` của workspace:
```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["./research-skills/quick-skills"]
}
```
> OpenCode bỏ qua thư mục ẩn: với `opencode-seo` phải trỏ thẳng vào `.opencode\skills`, không trỏ vào gốc repo. Skill ID lấy theo **tên thư mục**. Các repo không có LICENSE root chỉ dùng cá nhân, cẩn thận khi redistribute.

---

## TÓM TẮT CHO BẠN (người đang học Chương 1)

- Cuốn sách này là **nền tảng đúng** cho ngành: Chương 1 → 2 → 3 → 6 → 8 là phần thi hay nhất.
- Ngành tại VN đang **thiếu kỹ sư** (đặc biệt bán dẫn: 15.000 → mục tiêu 50.000 năm 2030), lương khởi điểm 8–15 triệu.
- Nước ngoài: **Mỹ lương cao nhất nhưng visa rủi ro nhất; Canada đang dễ định cư nhất (2026); Đức/Hà Lan là cửa ngõ EU thực tế**.
- Điện tử tương tự **không lỗi thời** — chính là phần "khó tự động hóa" nên giữ giá trị lâu dài.
- Tiếng Anh chưa tốt không sao: học **theo thứ tự Summary → Key Terms → Key Formulas → ví dụ**, và dùng bộ file tiếng Việt này làm cầu nối.

# 🔹 Bài 10 (Lớp 12) – Dạng 04: Thực tế SGK (`Bài 3.6`), Độ nhạy ngoại lệ & Tổng hợp Chương III

> **Mục tiêu:** Giải quyết bài toán đo đạc sinh học (`Bài 3.6` SGK), ghép nhóm dãy số liệu thô để tính $S^2$, thấy rõ **sự nhạy cảm của $S^2$ trước giá trị ngoại lệ** (so với sự ổn định của $\Delta_Q$), và tổng hợp tính trọn vẹn cả $4$ số đặc trưng Chương III ($R,\; \Delta_Q,\; S^2,\; S$) trên cùng một bảng.

---

## 1. Bảng tổng kết 4 Số đặc trưng Chương III (Toán 12 KNTT)

| Số đặc trưng | Ký hiệu | Bản chất đo lường | Bị ảnh hưởng bởi ngoại lệ? |
|---|---|---|---|
| **Khoảng biến thiên** | $R = a_{k+1} - a_1$ | Độ trải rộng từ đầu mút trái tới đầu mút phải | **Rất mạnh** (nhảy vọt theo ngoại lệ). |
| **Khoảng tứ phân vị** | $\Delta_Q = Q_3 - Q_1$ | Độ trải rộng của **$50\%$ số liệu ở giữa** | **Không bị ảnh hưởng** (tốt nhất khi có ngoại lệ!). |
| **Phương sai & Độ lệch chuẩn** | $S^2,\; S = \sqrt{S^2}$ | Độ lệch trung bình bình phương quanh $\bar{x}$ | **Có** (bị kéo lệch mạnh vì bình phương khoảng lệch $(c_i - \bar{x})^2$!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Khi thêm/bớt $1$ giá trị ngoại lệ ở xa trung bình:** Quên rằng $\bar{x}$ cũng bị dịch chuyển theo giá trị ngoại lệ đó trước khi tính $S^2$ mới!
2. **Đọc nhầm đề ghép nhóm từ số liệu thô:** Quên kiểm tra tổng tần số các nhóm khớp với cỡ mẫu $n$ ban đầu.
3. **Ở bài tổng hợp tính cả $R, \Delta_Q, S$:** Nhầm vị trí chia trong công thức $Q_1, Q_3$ (dùng tần số tích lũy) với công thức $S^2$ (dùng giá trị đại diện $c_i$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế Sinh học / Đo đường kính nhân tế bào — Bài 3.6 SGK)
Một nhóm $20$ học sinh dùng kính hiển vi đo đường kính của một nhân tế bào (đơn vị micromet $\mu\text{m}$) thu được kết quả ghép nhóm như sau:

| Đường kính ($\mu\text{m}$) | $[4{,}5; 5{,}0)$ | $[5{,}0; 5{,}5)$ | $[5{,}5; 6{,}0)$ | $[6{,}0; 6{,}5)$ |
|---|---|---|---|---|
| **Số lần đo** | $3$ | $7$ | $8$ | $2$ |

Tính độ lệch chuẩn $S$ của mẫu số liệu ghép nhóm trên *(làm tròn kết quả đến hàng phần trăm)*.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Giá trị đại diện của $4$ nhóm: $4{,}75;\; 5{,}25;\; 5{,}75;\; 6{,}25$. Cỡ mẫu $n = 20$.
- Số trung bình:
  $$\bar{x} = \frac{3\cdot 4{,}75 + 7\cdot 5{,}25 + 8\cdot 5{,}75 + 2\cdot 6{,}25}{20} = \frac{109{,}5}{20} = 5{,}475\text{ (}\mu\text{m)}$$
- Phương sai:
  $$S^2 = \frac{3(4{,}75 - 5{,}475)^2 + 7(5{,}25 - 5{,}475)^2 + 8(5{,}75 - 5{,}475)^2 + 2(6{,}25 - 5{,}475)^2}{20}$$
  $$= \frac{3(0{,}525625) + 7(0{,}050625) + 8(0{,}075625) + 2(0{,}600625)}{20} = \frac{3{,}7375}{20} = 0{,}186875$$
- Độ lệch chuẩn: $S = \sqrt{0{,}186875} \approx 0{,}4323 \approx 0{,}43$ ($\mu\text{m}$).
- **Đáp số:** `0,43`

</details>

---

### 🟡 Câu 2 (Mức 2 — Ghép nhóm $20$ số liệu thô rồi tính Phương sai $S^2$)
Cho mẫu số liệu về thời gian hoàn thành một nhiệm vụ (đơn vị phút) của $20$ người như sau:
$$3;\; 8;\; 11;\; 13;\; 15;\; 16;\; 18;\; 19;\; 20;\; 21;\; 22;\; 24;\; 25;\; 26;\; 28;\; 29;\; 31;\; 33;\; 35;\; 38$$
Ghép nhóm dãy số liệu trên thành $4$ nhóm $[0; 10),\; [10; 20),\; [20; 30),\; [30; 40)$ rồi tính phương sai $S^2$ của mẫu ghép nhóm đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đếm tần số vào các nửa khoảng $[a; b)$ (nhớ số $20$ thuộc $[20; 30)$!):
  + $[0; 10)$: $\{3; 8\} \rightarrow 2$.
  + $[10; 20)$: $\{11; 13; 15; 16; 18; 19\} \rightarrow 6$.
  + $[20; 30)$: $\{20; 21; 22; 24; 25; 26; 28; 29\} \rightarrow 8$.
  + $[30; 40)$: $\{31; 33; 35; 38\} \rightarrow 4$.
- Giá trị đại diện: $5;\; 15;\; 25;\; 35$.
- Số trung bình: $\bar{x} = \dfrac{2\cdot 5 + 6\cdot 15 + 8\cdot 25 + 4\cdot 35}{20} = \dfrac{440}{20} = 22$.
- Phương sai:
  $$S^2 = \frac{2(5 - 22)^2 + 6(15 - 22)^2 + 8(25 - 22)^2 + 4(35 - 22)^2}{20} = \frac{578 + 294 + 72 + 676}{20} = \frac{1620}{20} = 81$$
- **Đáp số:** `81`

</details>

---

### 🟠 Câu 3 (Mức 3 — So sánh độ nhạy với giá trị ngoại lệ giữa $S^2$ và $\Delta_Q$)
Cho mẫu số liệu ghép nhóm ban đầu (Mẫu $1$, cỡ mẫu $n = 20$):
- $[10; 20): 2$;\qquad $[20; 30): 16$;\qquad $[30; 40): 2$.
Giả sử có $1$ số liệu trong nhóm $[30; 40)$ bị ghi nhầm và chuyển thành một **giá trị ngoại lệ** nằm ở nhóm $[80; 90)$, tạo thành Mẫu $2$:
- $[10; 20): 2$;\qquad $[20; 30): 16$;\qquad $[30; 40): 1$;\qquad $[80; 90): 1$.
Biết khoảng tứ phân vị ở cả hai mẫu vẫn giữ nguyên không đổi bằng $\Delta_Q = 6{,}25$, nhưng phương sai lại biến động rất mạnh. Tính độ tăng của phương sai $S_2^2 - S_1^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- **Mẫu $1$ ($n = 20$, giá trị đại diện $15;\; 25;\; 35$):**
  + $\bar{x}_1 = \dfrac{2\cdot 15 + 16\cdot 25 + 2\cdot 35}{20} = 25$.
  + $S_1^2 = \dfrac{2(15 - 25)^2 + 16(25 - 25)^2 + 2(35 - 25)^2}{20} = \dfrac{200 + 0 + 200}{20} = 20$.
- **Mẫu $2$ ($n = 20$, giá trị đại diện $15;\; 25;\; 35;\; 85$):**
  + $\bar{x}_2 = \dfrac{2\cdot 15 + 16\cdot 25 + 1\cdot 35 + 1\cdot 85}{20} = \dfrac{550}{20} = 27{,}5$.
  + $S_2^2 = \dfrac{2(15 - 27{,}5)^2 + 16(25 - 27{,}5)^2 + 1(35 - 27{,}5)^2 + 1(85 - 27{,}5)^2}{20}$
    $= \dfrac{312{,}5 + 100 + 56{,}25 + 3306{,}25}{20} = \dfrac{3775}{20} = 188{,}75$.
- Độ tăng phương sai: $S_2^2 - S_1^2 = 188{,}75 - 20 = 168{,}75$ *(trong khi $\Delta_Q$ vẫn không thay đổi chút nào!)*.
- **Đáp số:** `168,75`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tổng hợp trọn vẹn Chương III: $R + \Delta_Q + S$)
Cho bảng phân bố ghép nhóm cỡ mẫu $n = 40$ như sau:

| Nhóm giá trị | $[10; 20)$ | $[20; 30)$ | $[30; 40)$ | $[40; 50)$ |
|---|---|---|---|---|
| **Tần số** | $4$ | $8$ | $12$ | $16$ |

Gọi $R,\; \Delta_Q$ và $S$ lần lượt là khoảng biến thiên, khoảng tứ phân vị và độ lệch chuẩn của mẫu số liệu ghép nhóm trên. Tính tổng $T = R + \Delta_Q + S$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **1. Khoảng biến thiên $R$:** $R = 50 - 10 = 40$.
- **2. Khoảng tứ phân vị $\Delta_Q$** (tần số tích lũy: $4;\; 12;\; 24;\; 40$):
  + $\dfrac{n}{4} = 10 \in [20; 30) \Rightarrow Q_1 = 20 + \dfrac{10 - 4}{8}\cdot 10 = 27{,}5$.
  + $\dfrac{3n}{4} = 30 \in [40; 50) \Rightarrow Q_3 = 40 + \dfrac{30 - 24}{16}\cdot 10 = 43{,}75$.
  + Suy ra $\Delta_Q = 43{,}75 - 27{,}5 = 16{,}25$.
- **3. Độ lệch chuẩn $S$** (giá trị đại diện: $15;\; 25;\; 35;\; 45$):
  + $\bar{x} = \dfrac{4\cdot 15 + 8\cdot 25 + 12\cdot 35 + 16\cdot 45}{40} = \dfrac{60 + 200 + 420 + 720}{40} = \dfrac{1400}{40} = 35$.
  + $S^2 = \dfrac{4(15-35)^2 + 8(25-35)^2 + 12(35-35)^2 + 16(45-35)^2}{40} = \dfrac{1600 + 800 + 0 + 1600}{40} = 100$.
  + Suy ra $S = \sqrt{100} = 10$.
- Vậy $T = R + \Delta_Q + S = 40 + 16{,}25 + 10 = 66{,}25$.
- **Đáp số:** `66,25`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 10 – Dạng 04: Thực tế & Tổng hợp Chương III (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có tính lại số trung bình x̄₂ = 27,5 của Mẫu 2 trước khi tính S₂² không, và ở Câu 4 có tính đúng từng loại đặc trưng (Q₁, Q₃ dùng tần số tích lũy; S dùng giá trị đại diện) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: dựa vào kết quả Câu 3, tại sao trong các báo cáo thu nhập dân cư người ta thường ưu tiên dùng trung vị và khoảng tứ phân vị ΔQ thay vì số trung bình và độ lệch chuẩn S?
```

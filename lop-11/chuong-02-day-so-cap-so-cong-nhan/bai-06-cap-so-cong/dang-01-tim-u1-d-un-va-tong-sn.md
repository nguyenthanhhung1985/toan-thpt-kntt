# 🔹 Bài 06 (Lớp 11) – Dạng 01: Tìm $u_1, d, u_n$, Tổng $S_n$ & Lập hệ phương trình

> **Mục tiêu:** Thành thạo hai công thức cốt lõi $u_n$ và $S_n$ của cấp số cộng, biết cách chọn ẩn đối xứng khi biết tổng $4$ số hạng liên tiếp, tìm cực trị của $S_n$ khi công sai $d < 0$ và rút được $u_n = S_n - S_{n-1}$.

---

## 1. Bộ công thức nền tảng & Quy trình giải nhanh
Cho cấp số cộng $(u_n)$ có số hạng đầu $u_1$ và công sai $d$:
- **Số hạng tổng quát ($n \ge 1$):** $u_n = u_1 + (n - 1)d$ *(mở rộng: $u_m - u_k = (m - k)d$)*.
- **Tính chất đặc trưng:** Ba số $a, b, c$ theo thứ tự lập thành cấp số cộng $\Longleftrightarrow a + c = 2b$.
- **Tổng $n$ số hạng đầu tiên ($S_n = u_1 + u_2 + \dots + u_n$):**
  $$S_n = \frac{n(u_1 + u_n)}{2} = \frac{n\left[2u_1 + (n - 1)d\right]}{2}$$
- **Mẹo hay dùng ở mức độ vận dụng:**
  1. **Tìm $u_n$ khi đề cho công thức tổng $S_n$:** Với $n = 1$ thì $u_1 = S_1$; với $n \ge 2$ thì **$u_n = S_n - S_{n-1}$**. *(Nếu $S_n = An^2 + Bn$ thì công sai luôn là $d = 2A$!).*
  2. **Tìm GTLN của $S_n$ khi $u_1 > 0, d < 0$:** Tổng $S_n$ đạt lớn nhất khi ta cộng **tất cả các số hạng dương** ($u_n \ge 0$) và dừng ngay trước khi xuất hiện số hạng âm!
  3. **Khi biết tổng $4$ số hạng liên tiếp:** Đặt đối xứng $u_1 = m - 3k,\; u_2 = m - k,\; u_3 = m + k,\; u_4 = m + 3k$ (công sai $d = 2k$) để triệt tiêu nhanh ẩn khi cộng hoặc bình phương!

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm công thức $u_n = u_1 + nd$ hoặc $S_n = \dfrac{n(2u_1 + nd)}{2}$:** Luôn phải là **$(n - 1)d$**, không phải $nd$!
2. **Làm tròn xuống sai tại đỉnh parabol khi tìm GTLN của $S_n$:** Khi giải $u_n > 0 \Leftrightarrow n < 9{,}33$ thì $u_9 > 0$ vẫn dương nên GTLN đạt tại $n = 9$; nếu lấy đỉnh parabol $n_I = 8{,}83$ rồi làm tròn xuống $n = 8$ là bị thiếu mất $u_9 > 0$!
3. **Thay thẳng $n = 10$ vào công thức $S_n$ khi đề hỏi $u_{10}$:** Phải tính $u_{10} = S_{10} - S_9$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho cấp số cộng $(u_n)$ có $u_3 = 7$ và $u_7 = 19$. Tính tổng $10$ số hạng đầu tiên $S_{10}$ của cấp số cộng đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Từ $u_3 = u_1 + 2d = 7$ và $u_7 = u_1 + 6d = 19$, trừ hai phương trình cho nhau ta được:
  $$4d = 19 - 7 = 12 \Leftrightarrow d = 3$$
- Thay $d = 3$ vào $u_1 + 2d = 7 \Rightarrow u_1 = 7 - 6 = 1$.
- Tính tổng $10$ số hạng đầu tiên:
  $$S_{10} = \frac{10\left[2u_1 + (10 - 1)d\right]}{2} = 5\cdot (2\cdot 1 + 9\cdot 3) = 5\cdot 29 = 145$$
- **Đáp số:** `145`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy GTLN của tổng $S_n$ khi $d < 0$)
Cho cấp số cộng $(u_n)$ có số hạng đầu $u_1 = 25$ và công sai $d = -3$. Tìm giá trị **lớn nhất** của tổng $S_n = u_1 + u_2 + \dots + u_n$ ($n \in \mathbb{N}^*$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Số hạng tổng quát của cấp số cộng là: $u_n = 25 + (n - 1)(-3) = 28 - 3n$.
- Xét dấu các số hạng:
  $$u_n > 0 \Leftrightarrow 28 - 3n > 0 \Leftrightarrow n < \frac{28}{3} \approx 9{,}33$$
- Vậy $9$ số hạng đầu tiên ($u_1, u_2, \dots, u_9$) đều dương (cụ thể $u_9 = 28 - 27 = 1 > 0$), còn từ số hạng thứ $10$ trở đi ($u_{10} = -2, u_{11} = -5, \dots$) đều âm.
- Do đó $S_n$ đạt giá trị lớn nhất khi $n = 9$:
  $$S_9 = \frac{9(u_1 + u_9)}{2} = \frac{9(25 + 1)}{2} = 9 \cdot 13 = 117$$
- **Đáp số:** `117` *(Bẫy: xét đỉnh parabol $S_n = \frac{n(53 - 3n)}{2}$ có $n_I = 8{,}83$ rồi làm tròn xuống $n = 8$ sẽ tính thiếu mất $u_9 = 1$, ra sai thành `116`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Vận dụng / Rút số hạng từ công thức $S_n$)
Cho dãy số $(u_n)$ có tổng $n$ số hạng đầu tiên được cho bởi công thức $S_n = 2n^2 + 3n$ với mọi $n \in \mathbb{N}^*$. Biết $(u_n)$ là một cấp số cộng có công sai $d$. Tính giá trị biểu thức $T = u_{10} + d$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Với $n = 1$: $u_1 = S_1 = 2\cdot 1^2 + 3\cdot 1 = 5$.
- Với $n \ge 2$:
  $$u_n = S_n - S_{n-1} = (2n^2 + 3n) - \left[2(n - 1)^2 + 3(n - 1)\right] = (2n^2 + 3n) - (2n^2 - n - 1) = 4n + 1$$
  *(Kiểm tra tại $n = 1$: $4\cdot 1 + 1 = 5 = u_1$, nên công thức $u_n = 4n + 1$ đúng với mọi $n \ge 1$).*
- Ta có $u_{n+1} - u_n = [4(n + 1) + 1] - (4n + 1) = 4$, nên công sai $d = 4$, và $u_{10} = 4\cdot 10 + 1 = 41$.
  *(Cách nhanh tính $u_{10}$: $u_{10} = S_{10} - S_9 = (2\cdot 100 + 30) - (2\cdot 81 + 27) = 230 - 189 = 41$; và $d = u_2 - u_1 = (S_2 - S_1) - S_1 = (14 - 5) - 5 = 4$).*
- Vậy $T = 41 + 4 = 45$.
- **Đáp số:** `45` *(Bẫy: lấy nhầm $S_{10} = 230$ thay vì $u_{10} = 41$, hoặc đọc nhầm $d = 2$ từ hệ số $2n^2$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tổng và Tổng bình phương $4$ số hạng đầu)
Cho cấp số cộng $(u_n)$ là dãy số **tăng** ($d > 0$), biết tổng $4$ số hạng đầu tiên của cấp số cộng bằng $24$ và tổng bình phương của chúng bằng $164$. Tính giá trị của số hạng thứ $25$ ($u_{25}$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt $4$ số hạng đầu đối xứng: $u_1 = m - 3k$, $u_2 = m - k$, $u_3 = m + k$, $u_4 = m + 3k$ (với công sai $d = 2k > 0 \Rightarrow k > 0$).
- Theo giả thiết tổng $4$ số hạng đầu bằng $24$:
  $$(m - 3k) + (m - k) + (m + k) + (m + 3k) = 24 \Leftrightarrow 4m = 24 \Leftrightarrow m = 6$$
- Theo giả thiết tổng bình phương của $4$ số bằng $164$:
  $$(6 - 3k)^2 + (6 - k)^2 + (6 + k)^2 + (6 + 3k)^2 = 164$$
  $$\Leftrightarrow 2(36 + 9k^2) + 2(36 + k^2) = 164 \Leftrightarrow 144 + 20k^2 = 164 \Leftrightarrow 20k^2 = 20 \Leftrightarrow k^2 = 1$$
- Vì $k > 0$ nên $k = 1$. Khi đó $d = 2k = 2$ và $u_1 = 6 - 3\cdot 1 = 3$ *(bốn số đầu là $3;\; 5;\; 7;\; 9$)*.
- Số hạng thứ $25$ là: $u_{25} = u_1 + 24d = 3 + 24\cdot 2 = 51$.
- **Đáp số:** `51`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 06 – Dạng 01: Tìm u1, d, un & Tổng Sn của CSC (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có dùng đúng (n - 1)d thay vì nd không, ở Câu 2 có dừng đúng ở số hạng dương cuối cùng u_n > 0 không, ở Câu 3 có nhớ dùng u_n = S_n - S_{n-1} không, hay ở Câu 4 có đặt ẩn đối xứng hợp lý không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm x để ba số 2x + 1, x + 5, 4x - 3 lập thành một cấp số cộng để tôi luyện tiếp.
```

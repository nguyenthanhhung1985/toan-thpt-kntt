# 🔹 Bài 11 (Lớp 12) – Dạng 04: Ứng dụng thực tế của Nguyên hàm (`Bài 4.6, 4.7` SGK)

> **Mục tiêu:** Dùng nguyên hàm để đi ngược từ **tốc độ thay đổi** về **đại lượng gốc** trong các bài toán thực tế chuẩn SGK Kết nối tri thức: từ chi phí biên $C'(x) \rightarrow$ tổng chi phí $C(x)$, từ gia tốc $a(t) \rightarrow v(t) \rightarrow$ vị trí $s(t)$ (`Bài 4.6`), và từ tốc độ tăng trưởng vi khuẩn $N'(t) \rightarrow N(t)$ (`Bài 4.7`).

---

## 1. Bảng sơ đồ Đi ngược từ Tốc độ về Đại lượng gốc

| Bài toán thực tế (SGK KNTT) | Phép lấy nguyên hàm | Dữ kiện tìm hằng số $C$ |
|---|---|---|
| **Kinh tế:** Biết chi phí biên $C'(x)$ | $C(x) = \int C'(x)\,dx$ | Chi phí cố định ban đầu $C(0)$ (khi chưa sản xuất sản phẩm nào). |
| **Chuyển động:** Biết gia tốc $a(t)$ (`Bài 4.6`) | 1. $v(t) = \int a(t)\,dt$<br>2. $s(t) = \int v(t)\,dt$ | • Vận tốc ban đầu $v(0)$ $\rightarrow$ tìm $C_1$.<br>• Dừng hẳn khi $v(t) = 0$; vị trí ban đầu $s(0) = 0 \rightarrow C_2$. |
| **Sinh học:** Biết tốc độ tăng trưởng $N'(t)$ (`Bài 4.7`) | $N(t) = \int N'(t)\,dt$ | Số cá thể ban đầu tại $t = 0$: $N(0)$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên xác định thời điểm dừng hẳn ($v(t) = 0$)** trước khi thay vào $s(t)$ ở bài toán phanh xe (`Bài 4.6`).
2. **Nhầm $C(0)$ là bằng $0$ trong bài toán chi phí:** Trong thực tế sản xuất, khi chưa làm sản phẩm nào ($x = 0$) doanh nghiệp vẫn tốn **chi phí cố định** $C(0) > 0$ (thuê mặt bằng, máy móc)!
3. **Đọc nhầm giữa "tọa độ vị trí $s(t)$" và "quãng đường đi được"** khi vận tốc $v(t)$ có đổi dấu âm trên khoảng thời gian xét.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế Kinh tế / Tổng chi phí từ Chi phí biên — Bài 4.7 SGK)
Một xưởng sản xuất nhận thấy chi phí biên (nghìn đồng/sản phẩm) khi sản xuất sản phẩm thứ $x$ ($x \ge 0$) được mô hình hóa bởi hàm số $C'(x) = 3x^2 - 12x + 50$. Biết chi phí cố định ban đầu (khi chưa sản xuất sản phẩm nào, $C(0)$) bằng $200$ nghìn đồng. Tính tổng chi phí để sản xuất $10$ sản phẩm (đơn vị nghìn đồng).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Hàm tổng chi phí $C(x)$ là một nguyên hàm của chi phí biên $C'(x)$:
  $$C(x) = \int (3x^2 - 12x + 50)\,dx = x^3 - 6x^2 + 50x + C_0$$
- Vì chi phí cố định ban đầu $C(0) = 200 \Rightarrow C_0 = 200$.
- Tổng chi phí để sản xuất $10$ sản phẩm là:
  $$C(10) = 10^3 - 6\cdot 10^2 + 50\cdot 10 + 200 = 1000 - 600 + 500 + 200 = 1100\text{ (nghìn đồng)}$$
- **Đáp số:** `1100`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế Vật lý / Ô tô đạp phanh dừng hẳn — Bài 4.6 SGK)
Một ô tô đang chạy với vận tốc $20\text{ m/s}$ thì người lái đạp phanh; kể từ thời điểm đó ($t = 0$), ô tô chuyển động chậm dần đều với gia tốc $a(t) = -4\text{ m/s}^2$. Tính quãng đường ô tô di chuyển được từ lúc đạp phanh đến khi **dừng hẳn** (đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tìm hàm vận tốc $v(t)$:
  $$v(t) = \int (-4)\,dt = -4t + C_1$$
  Vì lúc bắt đầu đạp phanh ($t = 0$) vận tốc là $v(0) = 20\text{ m/s} \Rightarrow C_1 = 20 \Rightarrow v(t) = -4t + 20$.
- Thời điểm ô tô dừng hẳn là khi $v(t) = 0 \Leftrightarrow -4t + 20 = 0 \Leftrightarrow t = 5\text{ (giây)}$.
- Quãng đường đi được từ $t = 0$ đến $t = 5$ giây (chọn mốc $s(0) = 0$, vì trên $[0; 5]$ vận tốc $v(t) \ge 0$):
  $$s(t) = \int (-4t + 20)\,dt = -2t^2 + 20t \Rightarrow s(5) = -2\cdot 5^2 + 20\cdot 5 = -50 + 100 = 50\text{ (m)}$$
- **Đáp số:** `50`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế Sinh học / Số lượng vi khuẩn từ tốc độ tăng trưởng)
Một quần thể vi khuẩn ban đầu có $500$ con ($N(0) = 500$). Tốc độ tăng trưởng của quần thể tại thời điểm $t$ giờ ($t \ge 0$) là $N'(t) = \dfrac{1200}{t + 1}$ (con/giờ). Hỏi tại thời điểm $t = e^2 - 1$ giờ, số lượng vi khuẩn trong quần thể là bao nhiêu con?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Số lượng vi khuẩn $N(t)$ là nguyên hàm của $N'(t)$ (do $t \ge 0 \Rightarrow t + 1 > 0$):
  $$N(t) = \int \frac{1200}{t + 1}\,dt = 1200\ln(t + 1) + C$$
- Tại thời điểm ban đầu $t = 0$: $N(0) = 1200\ln 1 + C = 500 \Rightarrow C = 500$.
- Thay $t = e^2 - 1$ (khi đó $t + 1 = e^2$):
  $$N(e^2 - 1) = 1200\ln(e^2) + 500 = 1200\cdot 2 + 500 = 2900\text{ (con)}$$
- **Đáp số:** `2900`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Chuyển động $2$ lần nguyên hàm từ gia tốc biến thiên)
Một chất điểm chuyển động trên trục $Os$ với gia tốc biến thiên theo thời gian là $a(t) = 6t - 12$ ($\text{m/s}^2$, $t \ge 0$). Biết tại thời điểm $t = 0$, chất điểm ở gốc tọa độ $s(0) = 0$ và có vận tốc ban đầu $v(0) = 9\text{ m/s}$. Tính tọa độ $s(4)$ của chất điểm tại thời điểm $t = 4$ giây (đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Bước 1 — Tìm hàm vận tốc $v(t)$ từ gia tốc $a(t)$:**
  $$v(t) = \int (6t - 12)\,dt = 3t^2 - 12t + C_1$$
  Từ $v(0) = 9 \Rightarrow C_1 = 9 \Rightarrow v(t) = 3t^2 - 12t + 9$.
- **Bước 2 — Tìm hàm tọa độ $s(t)$ từ vận tốc $v(t)$:**
  $$s(t) = \int (3t^2 - 12t + 9)\,dt = t^3 - 6t^2 + 9t + C_2$$
  Từ $s(0) = 0 \Rightarrow C_2 = 0 \Rightarrow s(t) = t^3 - 6t^2 + 9t$.
- Thay $t = 4$ giây:
  $$s(4) = 4^3 - 6\cdot 4^2 + 9\cdot 4 = 64 - 96 + 36 = 4\text{ (m)}$$
- **Đáp số:** `4`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 11 – Dạng 04: Ứng dụng thực tế Nguyên hàm (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có giải đúng thời điểm xe dừng hẳn (v(t) = 0) trước khi tính quãng đường không, và ở Câu 4 có tìm đúng hai hằng số C₁, C₂ qua hai bước nguyên hàm liên tiếp không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu hỏi "tổng quãng đường chất điểm đã đi được trong 4 giây đầu tiên" (biết rằng trên khoảng thời gian t ∈ (1; 3) vận tốc v(t) âm — chất điểm đi lùi lại) thì tổng quãng đường đó bằng bao nhiêu mét (khác gì với tọa độ s(4) = 4 m)?
```

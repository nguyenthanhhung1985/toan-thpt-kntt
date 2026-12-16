# 🔹 Bài 20 (Lớp 11) – Dạng 01: Tập xác định, Chiều biến thiên & Đồ thị Mũ – Lôgarit

> **Mục tiêu:** Đặt chuẩn điều kiện xác định của hàm lôgarit (kể cả khi cơ số chứa ẩn), nhận diện nhanh tính đồng biến/nghịch biến theo cơ số $a > 1$ hay $0 < a < 1$, giải đúng bài toán chu kỳ bán rã thực tế và tìm GTLN–GTNN trên đoạn bằng đặt ẩn phụ.

---

## 1. Bảng so sánh chuẩn Hàm số mũ & Hàm số lôgarit ($a > 0,\; a \ne 1$)
| Tính chất | **Hàm số mũ $y = a^x$** | **Hàm số lôgarit $y = \log_a x$** |
|---|---|---|
| **Tập xác định** | $\mathbb{R}$ | $(0; +\infty)$ |
| **Tập giá trị** | $(0; +\infty)$ *(luôn $> 0$)* | $\mathbb{R}$ |
| **Chiều biến thiên ($a > 1$)** | **Đồng biến** trên $\mathbb{R}$ | **Đồng biến** trên $(0; +\infty)$ |
| **Chiều biến thiên ($0 < a < 1$)** | **Nghịch biến** trên $\mathbb{R}$ | **Nghịch biến** trên $(0; +\infty)$ |
| **Điểm đi qua đặc trưng** | $(0; 1)$ và $(1; a)$ | $(1; 0)$ và $(a; 1)$ |
| **Đường tiệm cận** | Trục hoành $Ox$ ($y = 0$) | Trục tung $Oy$ ($x = 0$) |

**Quy trình đặt điều kiện & Tìm GTLN/GTNN:**
- Với $y = \log_{f(x)} u(x)$: điều kiện là **$u(x) > 0$**, **$f(x) > 0$** và **$f(x) \ne 1$** *(dấu `>` chặt, không lấy `=`!)*.
- Khi tìm GTLN/GTNN trên $[m; n]$ bằng cách đặt ẩn phụ $t = a^x$ hoặc $t = \log_a x$: kiểm tra tính đồng biến/nghịch biến của $t$ để đổi đúng miền $t \in [\min t;\; \max t]$, rồi khảo sát hàm bậc hai $f(t)$ trên đoạn đó!

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên điều kiện cơ số $f(x) \ne 1$ trong hàm số $y = \log_{f(x)} u(x)$** (hoặc đặt nhầm $u(x) \ge 0$ thay vì **$u(x) > 0$**).
2. **Không đổi chiều đầu mút khi đặt $t = \left(\dfrac{1}{3}\right)^x$ trên đoạn $[-2; 0]$:** Vì cơ số $\dfrac{1}{3} \in (0; 1)$ là hàm nghịch biến, nên khi $x \in [-2; 0]$ thì $t$ chạy từ $\left(\dfrac{1}{3}\right)^0 = 1$ đến $\left(\dfrac{1}{3}\right)^{-2} = 9$ (tức $t \in [1; 9]$!).
3. **Đọc nhầm đề bài toán bán rã phóng xạ:** Đề hỏi lượng chất **đã bị phân rã (mất đi)** là $m_0 - m(t)$, nhưng nhiều bạn dừng lại ngay ở khối lượng **còn lại** $m(t)$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tập xác định hàm lôgarit)
Có bao nhiêu giá trị **nguyên** của $x$ thuộc đoạn $[-5; 5]$ nằm trong tập xác định của hàm số:
$$y = \log_2(4 - x) + \ln(x^2 - 1)$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Điều kiện xác định của hàm số là biểu thức bên trong các lôgarit phải dương chặt:
  $$\begin{cases} 4 - x > 0 \\ x^2 - 1 > 0 \end{cases} \Leftrightarrow \begin{cases} x < 4 \\ x < -1 \text{ hoặc } x > 1 \end{cases} \Leftrightarrow x < -1 \text{ hoặc } 1 < x < 4$$
- Các số nguyên $x \in [-5; 5]$ thỏa mãn điều kiện trên là: $x \in \{-5; -4; -3; -2; 2; 3\}$.
- **Đáp số:** `6` *(Bẫy: đặt $\ge 0$ sẽ lấy thêm $-1, 1, 4$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy cơ số chứa biến & tính chất đồ thị)
Xét $4$ khẳng định sau đây:
(1) Đồ thị hàm số $y = 2^x$ luôn đi qua điểm $(0; 1)$ và nằm hoàn toàn phía trên trục hoành.
(2) Hàm số $y = \log_{\frac{\pi}{4}} x$ đồng biến trên khoảng $(0; +\infty)$.
(3) Tập xác định của hàm số $y = \log_{x - 1}(5 - x)$ chứa đúng $2$ số nguyên.
(4) Giá trị lớn nhất của hàm số $y = \left(\dfrac{1}{2}\right)^x$ trên đoạn $[-1; 2]$ bằng $2$.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) Vì $2^0 = 1$ và $2^x > 0,\; \forall x \in \mathbb{R}$ nên đồ thị qua $(0; 1)$ và nằm trên $Ox$ $\rightarrow$ **Đúng**.
- (2) Cơ số $\dfrac{\pi}{4} \approx 0{,}785 \in (0; 1)$ nên hàm số **nghịch biến** trên $(0; +\infty)$ $\rightarrow$ **Sai**.
- (3) Điều kiện xác định:
  $$\begin{cases} 5 - x > 0 \\ x - 1 > 0 \\ x - 1 \ne 1 \end{cases} \Leftrightarrow \begin{cases} x < 5 \\ x > 1 \\ x \ne 2 \end{cases} \Leftrightarrow x \in (1; 5) \setminus \{2\}$$
  Các số nguyên thuộc tập xác định là $\{3; 4\}$ (đúng $2$ số nguyên) $\rightarrow$ **Đúng**.
- (4) Do cơ số $\dfrac{1}{2} \in (0; 1)$, hàm nghịch biến trên $[-1; 2]$, nên đạt GTLN tại đầu mút trái $x = -1$: $\left(\dfrac{1}{2}\right)^{-1} = 2$ $\rightarrow$ **Đúng**.
- Có $3$ khẳng định đúng là (1), (3), (4).
- **Đáp số:** `3`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Phóng xạ & Chu kỳ bán rã)
Một chất phóng xạ có chu kỳ bán rã là $T = 10$ năm. Khối lượng chất phóng xạ còn lại $m$ (gam) sau thời gian $t$ năm ($t \ge 0$) được cho bởi công thức:
$$m(t) = m_0 \cdot \left(\frac{1}{2}\right)^{\frac{t}{10}}$$
Biết khối lượng ban đầu là $m_0 = 640\text{ g}$. Hỏi sau $30$ năm, khối lượng chất phóng xạ **đã bị phân rã** (mất đi) là bao nhiêu gam?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Khối lượng chất phóng xạ **còn lại** sau $t = 30$ năm là:
  $$m(30) = 640 \cdot \left(\frac{1}{2}\right)^{\frac{30}{10}} = 640 \cdot \left(\frac{1}{2}\right)^3 = 640 \cdot \frac{1}{8} = 80\text{ (g)}$$
- Khối lượng chất phóng xạ **đã bị phân rã** sau $30$ năm là:
  $$m_{\text{phân rã}} = m_0 - m(30) = 640 - 80 = 560\text{ (g)}$$
- **Đáp số:** `560` *(Bẫy: vội điền khối lượng còn lại là `80`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / GTLN–GTNN hàm mũ cơ số nghịch biến)
Gọi $M$ và $m$ lần lượt là giá trị lớn nhất và giá trị nhỏ nhất của hàm số:
$$y = \left(\frac{1}{9}\right)^x - 4\cdot \left(\frac{1}{3}\right)^x + 7$$
trên đoạn $[-2; 0]$. Tính hiệu $M - m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt $t = \left(\dfrac{1}{3}\right)^x$. Vì $0 < \dfrac{1}{3} < 1$ nên $t(x)$ **nghịch biến** trên đoạn $[-2; 0]$:
  + Tại $x = 0$: $t = \left(\dfrac{1}{3}\right)^0 = 1$.
  + Tại $x = -2$: $t = \left(\dfrac{1}{3}\right)^{-2} = 3^2 = 9$.
  Suy ra khi $x \in [-2; 0]$ thì $t \in [1; 9]$.
- Khi đó $y$ trở thành hàm bậc hai $f(t) = t^2 - 4t + 7$ xét trên đoạn $[1; 9]$.
- Hoành độ đỉnh parabol là $t_I = -\dfrac{-4}{2\cdot 1} = 2 \in [1; 9]$. Tính giá trị tại hai đầu mút và tại đỉnh:
  + $f(1) = 1^2 - 4\cdot 1 + 7 = 4$
  + $f(2) = 2^2 - 4\cdot 2 + 7 = 3$
  + $f(9) = 9^2 - 4\cdot 9 + 7 = 52$
- Do đó $M = 52$ và $m = 3$. Vậy $M - m = 52 - 3 = 49$.
- **Đáp số:** `49`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 20 – Dạng 01: Hàm số mũ & Hàm số lôgarit (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có đặt đủ điều kiện cơ số (> 0 và ≠ 1) khi cơ số chứa biến không, có đổi đúng chiều khi cơ số nằm trong (0; 1) không, hay ở Câu 4 có tìm đúng miền giá trị t ∈ [1; 9] trước khi khảo sát parabol không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm GTLN–GTNN của hàm số y = log_2^2(x) - 4 log_2(x) + 1 trên đoạn [1; 8] để tôi luyện tiếp.
```

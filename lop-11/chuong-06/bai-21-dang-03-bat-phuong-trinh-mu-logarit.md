# 🔹 Bài 21 (Lớp 11) – Dạng 03: Bất phương trình mũ & Bất phương trình lôgarit

> **Mục tiêu:** Phân biệt chính xác khi nào **giữ nguyên chiều** ($a > 1$) và khi nào **đổi chiều** ($0 < a < 1$) bất đẳng thức, kết hợp đúng điều kiện xác định của lôgarit và giải được bất phương trình tích.

---

## 1. Bảng quy tắc xét chiều Bất phương trình ($a > 0,\; a \ne 1$)

| Loại BPT | Trường hợp $a > 1$ *(Đồng biến — Giữ chiều)* | Trường hợp $0 < a < 1$ *(Nghịch biến — Đổi chiều)* |
|---|---|---|
| **$a^{f(x)} > a^{g(x)}$** | $\Leftrightarrow f(x) > g(x)$ | $\Leftrightarrow f(x) < g(x)$ |
| **$a^x > b$ ($b > 0$)** | $\Leftrightarrow x > \log_a b$ | $\Leftrightarrow x < \log_a b$ |
| **$\log_a f(x) > b$** | $\Leftrightarrow f(x) > a^b$ *(luôn $> 0$)* | $\Leftrightarrow 0 < f(x) < a^b$ *(kẹp dưới $> 0$!)* |
| **$\log_a f(x) > \log_a g(x)$** | $\Leftrightarrow \begin{cases} g(x) > 0 \\ f(x) > g(x) \end{cases}$ | $\Leftrightarrow \begin{cases} f(x) > 0 \\ f(x) < g(x) \end{cases}$ |

**Mẹo nhớ không bao giờ sai:**
- Nhìn thấy cơ số **$0 < a < 1$** (như $\frac{1}{2}, \frac{1}{3}, 0{,}5, \frac{\pi}{4}, \sqrt{2}-1$): lập tức khoanh tròn chữ **"ĐỔI CHIỀU"** trước khi làm bước tiếp theo!
- Với $\log_a f(x) < b$ (khi $a > 1$) hoặc $\log_a f(x) > b$ (khi $0 < a < 1$): biểu thức $f(x)$ bị chặn trên bởi $a^b$, nên **bắt buộc phải viết thêm chặn dưới $f(x) > 0$**!

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên chặn dưới $f(x) > 0$ khi giải $\log_2(x - 1) < 3$ hoặc $\log_{0{,}5}(x - 2) \ge -3$:** Giải ra $x \le 10$ rồi kết luận luôn $(-\infty; 10]$ mà quên $x > 2$.
2. **Thấy cơ số viết dạng $\left(\frac{1}{2}\right)$, $0{,}2$, $2^{-x}$ nhưng quên đổi chiều** (hoặc đổi nhầm $a = \frac{5}{4} > 1$).
3. **Bất phương trình mũ $a^x < b$ với $b \le 0$:** Kết luận ngay là **vô nghiệm** (vì $a^x$ luôn dương); còn $a^x > b$ với $b \le 0$ thì nghiệm đúng với **mọi $x \in \mathbb{R}$**.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Bất phương trình mũ cơ số $0 < a < 1$)
Tìm số nghiệm **nguyên dương** của bất phương trình:
$$\left(\frac{1}{2}\right)^{x - 1} \ge \frac{1}{16}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Viết $\dfrac{1}{16} = \left(\dfrac{1}{2}\right)^4$. Bất phương trình trở thành:
  $$\left(\frac{1}{2}\right)^{x - 1} \ge \left(\frac{1}{2}\right)^4$$
- Vì cơ số $0 < \dfrac{1}{2} < 1$ nên ta **đổi chiều** bất phương trình:
  $$x - 1 \le 4 \Leftrightarrow x \le 5$$
- Các nghiệm nguyên dương ($x \in \mathbb{Z}^+$) là: $x \in \{1; 2; 3; 4; 5\}$. Có $5$ nghiệm.
- **Đáp số:** `5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy điều kiện xác định của BPT lôgarit)
Có bao nhiêu số **nguyên** $x$ thỏa mãn bất phương trình:
$$\log_{0{,}5}(x - 2) \ge -3$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Điều kiện xác định: $x - 2 > 0 \Leftrightarrow x > 2$.
- Vì cơ số $0 < 0{,}5 < 1$ nên khi bỏ $\log_{0{,}5}$ phải **đổi chiều**:
  $$x - 2 \le (0{,}5)^{-3} \Leftrightarrow x - 2 \le \left(\frac{1}{2}\right)^{-3} = 8 \Leftrightarrow x \le 10$$
- Kết hợp với điều kiện $x > 2$, ta được: $2 < x \le 10$.
- Các số nguyên $x$ thỏa mãn là $\{3; 4; 5; 6; 7; 8; 9; 10\}$. Có $8$ số nguyên.
- **Đáp số:** `8` *(Bẫy: quên điều kiện $x > 2$ hoặc quên đổi chiều dấu $\ge$ thành $\le$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — BPT lôgarit hai vế cùng cơ số nghịch biến)
Có bao nhiêu số **nguyên** $x \in [-10; 10]$ thỏa mãn bất phương trình:
$$\log_{\frac{1}{3}}(2x - 1) > \log_{\frac{1}{3}}(x + 4)$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Điều kiện xác định:
  $$\begin{cases} 2x - 1 > 0 \\ x + 4 > 0 \end{cases} \Leftrightarrow \begin{cases} x > \dfrac{1}{2} \\ x > -4 \end{cases} \Leftrightarrow x > \frac{1}{2}$$
- Vì cơ số $0 < \dfrac{1}{3} < 1$ nên khi bỏ $\log_{\frac{1}{3}}$ ta **đổi chiều**:
  $$2x - 1 < x + 4 \Leftrightarrow x < 5$$
- Kết hợp điều kiện: $\dfrac{1}{2} < x < 5$. Các số nguyên thỏa mãn là $x \in \{1; 2; 3; 4\}$. Có $4$ số nguyên.
- **Đáp số:** `4`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / BPT tích kết hợp mũ và lôgarit)
Có bao nhiêu số **nguyên không âm** $x$ thỏa mãn bất phương trình:
$$\left(2^{x^2 - 4} - 1\right)\cdot \log_2(5 - x) \le 0$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Điều kiện xác định: $5 - x > 0 \Leftrightarrow x < 5$.
- Vì $x$ là **số nguyên không âm** và $x < 5$ nên $x$ chỉ có thể thuộc tập $\{0; 1; 2; 3; 4\}$.
- Ta tìm nghiệm của từng nhân tử hoặc xét dấu trực tiếp:
  + $2^{x^2 - 4} - 1 = 0 \Leftrightarrow x^2 - 4 = 0 \Leftrightarrow x = \pm 2$ (với $x \ge 0$ thì $x = 2$).
  + $\log_2(5 - x) = 0 \Leftrightarrow 5 - x = 1 \Leftrightarrow x = 4$.
- Lập bảng xét dấu trên $[0; 5)$:
  + Với $x \in [0; 2)$: $2^{x^2 - 4} - 1 < 0$ và $\log_2(5 - x) > 0 \Rightarrow$ Tích $< 0$ (nhận $x = 0, 1$).
  + Tại $x = 2$: Tích $= 0 \le 0$ (nhận $x = 2$).
  + Với $x \in (2; 4)$: $2^{x^2 - 4} - 1 > 0$ và $\log_2(5 - x) > 0 \Rightarrow$ Tích $> 0$ (loại $x = 3$).
  + Tại $x = 4$: $\log_2(5 - 4) = \log_2 1 = 0 \Rightarrow$ Tích $= 0 \le 0$ (nhận $x = 4$).
- Vậy các giá trị nguyên không âm thỏa mãn là $x \in \{0; 1; 2; 4\}$. Có $4$ giá trị.
- **Đáp số:** `4` *(Bẫy: quên xét dấu `=` làm sót nghiệm biên $x = 4$, hoặc quên điều kiện $x < 5$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 21 – Dạng 03: Bất phương trình mũ & lôgarit (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi đã xét đúng chiều bất đẳng thức theo cơ số (> 1 hay trong (0; 1)) chưa, đã chặn điều kiện > 0 ở biểu thức dưới dấu log chưa, và ở Câu 4 có sót điểm x = 4 làm vế trái bằng 0 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bất phương trình mũ đặt ẩn phụ 9^x - 4·3^x + 3 ≤ 0 để tôi luyện tiếp.
```

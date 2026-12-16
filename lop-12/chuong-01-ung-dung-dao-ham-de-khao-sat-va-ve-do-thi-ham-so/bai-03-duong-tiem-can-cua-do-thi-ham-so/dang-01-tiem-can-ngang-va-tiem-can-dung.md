# 🔹 Bài 3 (Lớp 12) – Dạng 01: Đường tiệm cận ngang (TCN) & Đường tiệm cận đứng (TCĐ)

> **Mục tiêu:** Xác định chính xác tiệm cận ngang và tiệm cận đứng của hàm phân thức, hàm chứa căn thức bằng định nghĩa giới hạn; biết **loại bỏ nghiệm chung của tử – mẫu** và **kiểm tra tập xác định bị chặn** để không đếm thừa đường tiệm cận.

---

## 1. Bảng quy tắc chuẩn tìm TCN & TCĐ

| Loại tiệm cận | Điều kiện định nghĩa chuẩn | Mẹo giải nhanh & Điều kiện cần |
|---|---|---|
| **Tiệm cận ngang (TCN):** $y = y_0$ | $\lim_{x \to +\infty} f(x) = y_0$ **HOẶC** $\lim_{x \to -\infty} f(x) = y_0$ | • Nếu TXĐ **bị chặn** (ví dụ $[-3; 3]$) $\Rightarrow$ **0 TCN**!<br>• Hàm chứa $\sqrt{x^2 + k}$ chia cả hai chiều $+\infty$ và $-\infty$ (vì $\sqrt{x^2} = |x|$) có thể ra **$2$ TCN khác nhau**! |
| **Tiệm cận đứng (TCĐ):** $x = x_0$ | Ít nhất $1$ trong các giới hạn $\lim_{x \to x_0^+} f(x)$ hoặc $\lim_{x \to x_0^-} f(x)$ bằng $\pm\infty$ | • Tìm nghiệm của mẫu $x_0$.<br>• **Loại $x_0$** nếu nằm ngoài TXĐ hoặc bị rút gọn hết nhân tử $(x - x_0)$ làm giới hạn hữu hạn! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Thấy mẫu bằng $0$ tại $x_0$ là kết luận ngay TCĐ:** Quên rút gọn nhân tử chung ở tử và mẫu (hoặc quên kiểm tra xem $x_0$ có thuộc lân cận của tập xác định chứa căn hay không!).
2. **Với $\sqrt{x^2 + 4}$ ở mẫu khi $x \to -\infty$:** Đặt $x$ ra ngoài dấu căn bị sai dấu! Đúng phải là $\sqrt{x^2 + 4} = |x|\sqrt{1 + \frac{4}{x^2}} = \mathbf{-x}\sqrt{1 + \frac{4}{x^2}}$ khi $x < 0$.
3. **Tính $\lim_{x \to +\infty}$ khi hàm chứa $\sqrt{9 - x^2}$:** Vì tập xác định nằm gọn trong $[-3; 3]$, không tồn tại giới hạn khi $x \to \pm\infty$, nên **không có TCN**.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Hàm phân thức $1/1$ — Bài 1.16a SGK)
Cho hàm số $y = \dfrac{3x - 5}{x + 2}$. Đồ thị hàm số đã cho có đường tiệm cận đứng là $x = x_0$ và đường tiệm cận ngang là $y = y_0$. Tính giá trị biểu thức $x_0 + 2y_0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tập xác định: $D = \mathbb{R} \setminus \{-2\}$.
- Tiệm cận đứng: Tại $x = -2$, tử $3(-2) - 5 = -11 \ne 0$ nên $\lim_{x \to -2^+} y = -\infty \Rightarrow x_0 = -2$.
- Tiệm cận ngang: $\lim_{x \to \pm\infty} \dfrac{3x - 5}{x + 2} = 3 \Rightarrow y_0 = 3$.
- Vậy $x_0 + 2y_0 = -2 + 2\cdot 3 = 4$.
- **Đáp số:** `4`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy rút gọn nhân tử chung tử và mẫu)
Cho hàm số $y = \dfrac{x - 2}{x^2 - 5x + 6}$. Hỏi đồ thị hàm số đã cho có tất cả bao nhiêu đường tiệm cận (tính cả tiệm cận đứng và tiệm cận ngang)?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Phân tích mẫu: $x^2 - 5x + 6 = (x - 2)(x - 3) \Rightarrow$ tập xác định $D = \mathbb{R} \setminus \{2; 3\}$.
- Rút gọn với $x \in D$: $y = \dfrac{1}{x - 3}$.
- Kiểm tra $2$ nghiệm của mẫu:
  + Tại $x = 2$: $\lim_{x \to 2} y = \lim_{x \to 2} \dfrac{1}{x - 3} = -1$ (hữu hạn) $\Rightarrow x = 2$ **không** phải TCĐ!
  + Tại $x = 3$: $\lim_{x \to 3^+} y = +\infty \Rightarrow x = 3$ là TCĐ ($1$ đường).
- Kiểm tra TCN: $\lim_{x \to \pm\infty} \dfrac{1}{x - 3} = 0 \Rightarrow y = 0$ là TCN ($1$ đường).
- Tổng cộng đồ thị có $2$ đường tiệm cận ($x = 3$ và $y = 0$).
- **Đáp số:** `2` *(Bẫy: không rút gọn tử-mẫu nên đếm cả $x = 2$ thành `3`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Hàm chứa căn có $2$ TCN khác nhau — Bài 1.17 SGK)
Cho hàm số $y = \dfrac{3x - 1}{\sqrt{x^2 + 4}}$. Đồ thị hàm số có hai đường tiệm cận ngang là $y = a$ và $y = b$ ($a < b$). Tính hiệu $b - a$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tập xác định: $D = \mathbb{R}$ (vì $x^2 + 4 > 0,\; \forall x \in \mathbb{R}$, nên không có TCĐ).
- Tính giới hạn khi $x \to +\infty$ ($x > 0 \Rightarrow \sqrt{x^2} = x$):
  $$b = \lim_{x \to +\infty} \frac{3x - 1}{x\sqrt{1 + \dfrac{4}{x^2}}} = \lim_{x \to +\infty} \frac{3 - \dfrac{1}{x}}{\sqrt{1 + \dfrac{4}{x^2}}} = 3$$
- Tính giới hạn khi $x \to -\infty$ ($x < 0 \Rightarrow \sqrt{x^2} = -x$):
  $$a = \lim_{x \to -\infty} \frac{3x - 1}{-x\sqrt{1 + \dfrac{4}{x^2}}} = \lim_{x \to -\infty} \frac{3 - \dfrac{1}{x}}{-\sqrt{1 + \dfrac{4}{x^2}}} = -3$$
- Do đó $b - a = 3 - (-3) = 6$.
- **Đáp số:** `6` *(Bẫy: quên dấu trừ khi $x \to -\infty$ nên tưởng chỉ có 1 TCN $y = 3$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Hàm chứa căn có TXĐ bị chặn)
Cho hàm số $y = \dfrac{\sqrt{9 - x^2}}{x^2 - 5x + 4}$. Hỏi đồ thị hàm số đã cho có tất cả bao nhiêu đường tiệm cận (gồm tiệm cận đứng và tiệm cận ngang)?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tìm tập xác định:
  $$\begin{cases} 9 - x^2 \ge 0 \\ x^2 - 5x + 4 \ne 0 \end{cases} \Leftrightarrow \begin{cases} -3 \le x \le 3 \\ x \ne 1,\; x \ne 4 \end{cases} \Leftrightarrow D = [-3; 3] \setminus \{1\}$$
- **Xét TCN:** Vì tập xác định nằm gọn trong $[-3; 3]$, $x$ không thể tiến ra $+\infty$ hay $-\infty$, nên đồ thị **không có tiệm cận ngang**.
- **Xét TCĐ:** Mẫu có $2$ nghiệm $x = 1$ và $x = 4$.
  + Tại $x = 1 \in (-3; 3)$: tử bằng $\sqrt{9 - 1} = 2\sqrt{2} \ne 0$, mẫu tiến về $0$ nên $\lim_{x \to 1^+} y = -\infty \Rightarrow x = 1$ **là TCĐ**.
  + Tại $x = 4$: nằm hoàn toàn ngoài $[-3; 3]$ (không tồn tại giới hạn một bên nào trong $D$) $\Rightarrow x = 4$ **không phải TCĐ**.
- Vậy đồ thị có đúng $1$ đường tiệm cận ($x = 1$).
- **Đáp số:** `1` *(Bẫy: vội đếm cả $x = 4$ và $y = 0$ thành `2` hoặc `3`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 3 – Dạng 01: Tiệm cận ngang & Tiệm cận đứng (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có rút gọn nhân tử chung trước khi kết luận TCĐ không, ở Câu 3 có đổi dấu |x| = -x khi x → -∞ không, và ở Câu 4 có kiểm tra xem x = 4 và ±∞ có thuộc miền xác định [-3; 3] không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: hàm số y = √(x - 1) / (x² - 1) có bao nhiêu đường tiệm cận đứng và vì sao?
```

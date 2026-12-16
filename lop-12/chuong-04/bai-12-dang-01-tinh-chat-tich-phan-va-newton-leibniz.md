# 🔹 Bài 12 (Lớp 12) – Dạng 01: Tính chất của tích phân & Công thức Newton–Leibniz

> **Mục tiêu:** Sử dụng thành thạo $4$ tính chất cơ bản của tích phân (đổi cận, tuyến tính, chèn cận, tích phân hằng số) và áp dụng chuẩn xác công thức Newton–Leibniz $\int_a^b f(x)\,dx = F(b) - F(a)$ mà không bị bẫy ở cận dưới ($x = 0$).

---

## 1. Bảng công thức chuẩn Tính chất & Newton–Leibniz

| Tính chất / Công thức | Biểu thức chuẩn | Lưu ý chống nhầm lẫn |
|---|---|---|
| **Công thức Newton–Leibniz** | $\displaystyle\int_a^b f(x)\,dx = \Big.F(x)\Big|_a^b = F(b) - F(a)$ | Tích phân **không phụ thuộc vào tên biến**: $\int_a^b f(x)\,dx = \int_a^b f(t)\,dt$. |
| **Đổi cận** | $\displaystyle\int_a^b f(x)\,dx = -\int_b^a f(x)\,dx$ | Luôn đưa về đúng thứ tự cận từ **nhỏ đến lớn** trước khi thế số! |
| **Tích phân hằng số $k$** | $\displaystyle\int_a^b k\,dx = k(b - a)$ | Đừng quên nhân $k$ với hiệu hai cận $(b - a)$! |
| **Chèn cận** | $\displaystyle\int_a^b f(x)\,dx = \int_a^c f(x)\,dx + \int_c^b f(x)\,dx$ | Từ đó suy ra $\int_a^c f = \int_a^b f - \int_c^b f$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên đổi dấu khi đề bài cho ngược cận $\int_4^1 g(x)\,dx = 3$:** Khi tính trên $[1; 4]$, phải đổi $\int_1^4 g(x)\,dx = -3$!
2. **Tách $\int_1^4 \big[2f(x) + 5\big]\,dx$ lại chỉ cộng $+5$ thay vì $+\int_1^4 5\,dx = 5(4 - 1) = 15$.**
3. **Thấy cận dưới $x = 0$ liền tự động cho $F(0) = 0$:** Sai chết người với các hàm $\cos x$, $e^{kx}$, $2^x$! Vì $\cos 0 = 1$ và $e^0 = 1 \ne 0$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Gài bẫy ngược cận và tích phân hằng số)
Biết $\displaystyle\int_1^4 f(x)\,dx = 10$ và $\displaystyle\int_4^1 g(x)\,dx = 3$. Tính giá trị của tích phân $I = \displaystyle\int_1^4 \big[2f(x) - g(x) + 5\big]\,dx$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Đổi lại đúng thứ tự cận cho $g(x)$:
  $$\int_1^4 g(x)\,dx = -\int_4^1 g(x)\,dx = -3$$
- Tách tích phân theo tính chất tuyến tính:
  $$I = 2\int_1^4 f(x)\,dx - \int_1^4 g(x)\,dx + \int_1^4 5\,dx = 2\cdot 10 - (-3) + 5(4 - 1) = 20 + 3 + 15 = 38$$
- **Đáp số:** `38` *(Bẫy: không đổi dấu $g(x)$ hoặc quên nhân $5$ với $(4 - 1)$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Tính chất chèn cận)
Biết $\displaystyle\int_{-1}^5 f(x)\,dx = 18$ và $\displaystyle\int_2^5 f(x)\,dx = 7$. Tính giá trị của tích phân $J = \displaystyle\int_{-1}^2 \big[3f(x) + 2x\big]\,dx$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Dùng tính chất chèn cận $2$ vào $[-1; 5]$:
  $$\int_{-1}^5 f(x)\,dx = \int_{-1}^2 f(x)\,dx + \int_2^5 f(x)\,dx \Rightarrow \int_{-1}^2 f(x)\,dx = 18 - 7 = 11$$
- Tính tích phân đa thức còn lại: $\displaystyle\int_{-1}^2 2x\,dx = \Big.x^2\Big|_{-1}^2 = 2^2 - (-1)^2 = 4 - 1 = 3$.
- Suy ra:
  $$J = 3\int_{-1}^2 f(x)\,dx + \int_{-1}^2 2x\,dx = 3\cdot 11 + 3 = 36$$
- **Đáp số:** `36`

</details>

---

### 🟠 Câu 3 (Mức 3 — Newton–Leibniz hàm mũ)
Tính giá trị của tích phân $K = \displaystyle\int_0^{\ln 2} \left(4e^{2x} + \frac{3}{e^{-x}}\right)\,dx$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Đổi $\dfrac{3}{e^{-x}} = 3e^x$. Hàm dưới dấu tích phân là $4e^{2x} + 3e^x$.
- Áp dụng công thức Newton–Leibniz:
  $$K = \Big.\left(2e^{2x} + 3e^x\right)\Big|_0^{\ln 2} = \left(2e^{2\ln 2} + 3e^{\ln 2}\right) - \left(2e^0 + 3e^0\right)$$
- Tính từng cận (chú ý $e^{2\ln 2} = (e^{\ln 2})^2 = 2^2 = 4$ và $e^0 = 1$):
  $$K = (2\cdot 4 + 3\cdot 2) - (2 + 3) = 14 - 5 = 9$$
- **Đáp số:** `9`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Newton–Leibniz hàm lượng giác)
Tính giá trị của tích phân $I = \displaystyle\int_0^{\frac{\pi}{4}} \left(\frac{2}{\cos^2 x} + 4\sin 2x\right)\,dx$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tìm nguyên hàm (chú ý dấu trừ và hệ số $\dfrac{1}{2}$ của $\sin 2x$):
  $$I = \Big.\left(2\tan x - 2\cos 2x\right)\Big|_0^{\frac{\pi}{4}}$$
- Thay cận trên $x = \dfrac{\pi}{4}$ và cận dưới $x = 0$ (đặc biệt cẩn thận $\cos 0 = 1 \ne 0$!):
  $$I = \left(2\tan\frac{\pi}{4} - 2\cos\frac{\pi}{2}\right) - \left(2\tan 0 - 2\cos 0\right) = (2\cdot 1 - 2\cdot 0) - (0 - 2\cdot 1) = 2 - (-2) = 4$$
- **Đáp số:** `4` *(Bẫy: cho luôn giá trị tại cận dưới $x = 0$ bằng $0$ nên ra `2`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 12 – Dạng 01: Tính chất & Công thức Newton-Leibniz (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có đổi đúng dấu của tích phân ngược cận và nhân đúng hằng số 5 với (4 - 1) không, và ở Câu 3, 4 có tính đúng giá trị tại cận dưới x = 0 (nơi e⁰ = 1 và cos 0 = 1) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: nếu biết ∫₀² f(x)dx = 6 và f(x) là hàm chẵn liên tục trên [-2; 2] thì giá trị của ∫₋₂² f(x)dx bằng bao nhiêu?
```

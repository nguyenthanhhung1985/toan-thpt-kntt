# 🔹 Bài 11 (Lớp 12) – Dạng 01: Nguyên hàm đa thức, căn thức, phân thức & Tìm hằng số $C$

> **Mục tiêu:** Thành thạo bảng nguyên hàm hàm lũy thừa ($x^\alpha$, căn thức $\sqrt{x}$, $\dfrac{1}{x}$), biết **tách tử chia mẫu** cho phân thức hữu tỉ và nhớ chính xác quy tắc bỏ trị tuyệt đối trong **$\ln|x|$** theo từng khoảng xác định để tìm hằng số $C$.

---

## 1. Bảng công thức chuẩn Nguyên hàm sơ cấp (Phần I)

| Hàm số | Họ nguyên hàm $\int f(x)\,dx$ | Lưu ý bắt buộc |
|---|---|---|
| **Hàm hằng:** $k$ | $kx + C$ | Không được quên $+ C$ ở họ nguyên hàm! |
| **Lũy thừa:** $x^\alpha$ ($\alpha \ne -1$) | $\dfrac{x^{\alpha + 1}}{\alpha + 1} + C$ | • $\sqrt{x} = x^{\frac{1}{2}} \Rightarrow \int \sqrt{x}\,dx = \dfrac{2}{3}x\sqrt{x} + C$.<br>• $\dfrac{1}{\sqrt{x}} = x^{-\frac{1}{2}} \Rightarrow \int \dfrac{1}{\sqrt{x}}\,dx = 2\sqrt{x} + C$. |
| **Nghịch đảo:** $\dfrac{1}{x}$ | **$\ln|x| + C$** | • Trên $(0; +\infty)$: viết $\ln x$.<br>• Trên **$(-\infty; 0)$**: viết **$\ln(-x)$**! |
| **Phân thức $\dfrac{ax^2 + bx + c}{x - x_0}$** | Chia đa thức thành $Ax + B + \dfrac{r}{x - x_0}$ | Lấy nguyên hàm từng số hạng, với $\int \dfrac{1}{x - x_0}dx = \ln|x - x_0| + C$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu giá trị tuyệt đối trong $\ln|x|$ khi xét trên khoảng âm $(-\infty; 0)$:** Nếu ghi $\ln x$ rồi thay $x = -e$ sẽ không tính được (hoặc bị sai dấu!). Trên $(-\infty; 0)$ phải ghi $\ln(-x)$.
2. **Đổi sai số mũ âm của $\dfrac{1}{\sqrt{x}}$ hoặc $\dfrac{1}{x^2}$:**
   - $\dfrac{1}{\sqrt{x}} = x^{-\frac{1}{2}}$ (nguyên hàm là $2\sqrt{x}$, **không phải** $\ln\sqrt{x}$!).
   - $\dfrac{1}{x^2} = x^{-2}$ (nguyên hàm là $-\dfrac{1}{x}$, **không phải** $\ln(x^2)$!).
3. **Quên cộng hằng số $C$ rồi lấy $F(x_0)$ tính sai** khi đề cho điều kiện ban đầu $F(x_0) = y_0$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đa thức và tìm hằng số $C$)
Biết $F(x)$ là một nguyên hàm của hàm số $f(x) = 3x^2 - 4x + 5$ thỏa mãn $F(0) = 2$. Tính giá trị $F(2)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tìm họ nguyên hàm của $f(x)$:
  $$F(x) = \int (3x^2 - 4x + 5)\,dx = x^3 - 2x^2 + 5x + C$$
- Từ giả thiết $F(0) = 2 \Rightarrow 0 - 0 + 0 + C = 2 \Rightarrow C = 2$.
- Suy ra $F(x) = x^3 - 2x^2 + 5x + 2$, nên:
  $$F(2) = 2^3 - 2\cdot 2^2 + 5\cdot 2 + 2 = 8 - 8 + 10 + 2 = 12$$
- **Đáp số:** `12`

</details>

---

### 🟡 Câu 2 (Mức 2 — Hàm căn thức đưa về lũy thừa — Bài 4.2 SGK)
Biết $F(x)$ là một nguyên hàm của hàm số $f(x) = 3\sqrt{x} - \dfrac{2}{\sqrt{x}}$ trên khoảng $(0; +\infty)$ thỏa mãn $F(1) = 4$. Tính giá trị $F(4)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đổi căn về lũy thừa: $f(x) = 3x^{\frac{1}{2}} - 2x^{-\frac{1}{2}}$.
- Lấy nguyên hàm từng số hạng:
  $$F(x) = 3\cdot \frac{x^{\frac{3}{2}}}{\dfrac{3}{2}} - 2\cdot \frac{x^{\frac{1}{2}}}{\dfrac{1}{2}} + C = 2x\sqrt{x} - 4\sqrt{x} + C$$
- Từ $F(1) = 4 \Rightarrow 2\cdot 1 - 4\cdot 1 + C = 4 \Leftrightarrow -2 + C = 4 \Leftrightarrow C = 6$.
- Thay $x = 4$:
  $$F(4) = 2\cdot 4\cdot \sqrt{4} - 4\sqrt{4} + 6 = 16 - 8 + 6 = 14$$
- **Đáp số:** `14`

</details>

---

### 🟠 Câu 3 (Mức 3 — Gài bẫy $\ln|x|$ trên khoảng âm $(-\infty; 0)$)
Cho hàm số $f(x) = 2x + \dfrac{3}{x}$ xác định trên khoảng $(-\infty; 0)$. Biết $F(x)$ là một nguyên hàm của $f(x)$ trên $(-\infty; 0)$ thỏa mãn $F(-1) = 5$. Biết rằng $F(-e) = ae^2 + b$ (với $a, b$ là các số nguyên). Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Họ nguyên hàm trên khoảng $(-\infty; 0)$ (vì $x < 0$ nên $|x| = -x$):
  $$F(x) = \int \left(2x + \frac{3}{x}\right)\,dx = x^2 + 3\ln|x| + C = x^2 + 3\ln(-x) + C$$
- Từ $F(-1) = 5 \Rightarrow (-1)^2 + 3\ln(1) + C = 5 \Leftrightarrow 1 + 0 + C = 5 \Leftrightarrow C = 4$.
- Thay $x = -e$ (chú ý $-x = e$):
  $$F(-e) = (-e)^2 + 3\ln(e) + 4 = e^2 + 3 + 4 = e^2 + 7$$
- Suy ra $a = 1$ và $b = 7$, nên $a + b = 1 + 7 = 8$.
- **Đáp số:** `8` *(Bẫy: quên dấu trị tuyệt đối viết thành $\ln x$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Chia đa thức phân thức $2/1$ rồi tìm nguyên hàm)
Cho hàm số $f(x) = \dfrac{2x^2 - x + 3}{x - 1}$ xác định trên khoảng $(1; +\infty)$. Biết $F(x)$ là một nguyên hàm của $f(x)$ trên khoảng $(1; +\infty)$ thỏa mãn $F(2) = 5$. Khi viết $F(e + 1) = e^2 + ae + b$ ($a, b \in \mathbb{Z}$), tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Chia đa thức tử cho mẫu:
  $$2x^2 - x + 3 = (x - 1)(2x + 1) + 4 \Rightarrow f(x) = 2x + 1 + \frac{4}{x - 1}$$
- Vì $x \in (1; +\infty)$ nên $x - 1 > 0$, họ nguyên hàm là:
  $$F(x) = x^2 + x + 4\ln(x - 1) + C$$
- Từ $F(2) = 5 \Rightarrow 2^2 + 2 + 4\ln 1 + C = 5 \Leftrightarrow 6 + C = 5 \Leftrightarrow C = -1$.
- Thay $x = e + 1$ (khi đó $x - 1 = e$):
  $$F(e + 1) = (e + 1)^2 + (e + 1) + 4\ln(e) - 1 = (e^2 + 2e + 1) + e + 1 + 4 - 1 = e^2 + 3e + 5$$
- Suy ra $a = 3,\; b = 5 \Rightarrow a + b = 3 + 5 = 8$.
- **Đáp số:** `8`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 11 – Dạng 01: Nguyên hàm đa thức, căn thức, phân thức (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có đổi đúng 1/√x = x^(-1/2) không, và ở Câu 3 có nhớ viết ln(-x) trên khoảng (-∞; 0) thay vì ln(x) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: nếu cho F(x) là một nguyên hàm của 1/x trên (-∞; 0) ∪ (0; +∞) thì hằng số C ở hai nhánh có bắt buộc phải bằng nhau không và vì sao?
```

# 🔹 Bài 11 (Lớp 12) – Dạng 03: Nguyên hàm hàm mũ ($e^x, a^x$) & Quy tắc $\dfrac{1}{a}F(ax + b)$

> **Mục tiêu:** Ghi nhớ chính xác nguyên hàm hàm mũ cơ bản $\int a^x dx = \dfrac{a^x}{\ln a} + C$ (chia cho $\ln a$, không nhân!), thành thạo biến đổi các biểu thức mũ ($2^{3x}$, chia $e^x$) và áp dụng chuẩn quy tắc chia hệ số $\dfrac{1}{a}$ cho hàm hợp bậc nhất $ax + b$.

---

## 1. Bảng công thức chuẩn Nguyên hàm Hàm mũ & Mở rộng $ax + b$

| Hàm số | Họ nguyên hàm chuẩn | Lưu ý chống nhầm lẫn |
|---|---|---|
| **$\int e^x\, dx$** | $e^x + C$ | Nguyên hàm và đạo hàm của $e^x$ đều là chính nó. |
| **$\int a^x\, dx$** ($a > 0,\; a \ne 1$) | **$\dfrac{a^x}{\ln a} + C$** | **Chia** cho $\ln a$ (khác với đạo hàm là nhân $\ln a$!). |
| **Mở rộng bậc nhất $ax + b$** ($a \ne 0$) | Nếu $\int f(x)\,dx = F(x) + C$ thì:<br>**$\int f(ax + b)\,dx = \dfrac{1}{a}F(ax + b) + C$** | • $\int e^{kx}\,dx = \dfrac{1}{k}e^{kx} + C$<br>• $\int \dfrac{1}{ax + b}\,dx = \dfrac{1}{a}\ln|ax + b| + C$ |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm $\int a^x dx = a^x \ln a + C$** (bị lẫn sang công thức đạo hàm!).
2. **Gặp $2^{3x}$ lại viết nguyên hàm thành $\dfrac{2^{3x}}{\ln 2}$:** Sai! Phải đưa về cơ số chung $2^{3x} = (2^3)^x = 8^x$ (nên mẫu là $\ln 8 = 3\ln 2$), hoặc dùng quy tắc chia hệ số $a = 3$.
3. **Quên chia hệ số $2$ ở $\int \dfrac{1}{2x - 1}\,dx = \dfrac{1}{2}\ln|2x - 1| + C$.**

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Nguyên hàm hàm mũ $e^{ax}$)
Biết $F(x)$ là một nguyên hàm của hàm số $f(x) = 4e^{2x} + 3$ thỏa mãn $F(0) = 5$. Khi viết $F(1) = ae^2 + b$ (với $a, b$ là các số nguyên), tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng $\int e^{2x}\,dx = \dfrac{1}{2}e^{2x} + C$:
  $$F(x) = 4\cdot \frac{1}{2}e^{2x} + 3x + C = 2e^{2x} + 3x + C$$
- Từ $F(0) = 5 \Rightarrow 2e^0 + 0 + C = 5 \Leftrightarrow 2 + C = 5 \Leftrightarrow C = 3$.
- Thay $x = 1$: $F(1) = 2e^2 + 3\cdot 1 + 3 = 2e^2 + 6$.
- Suy ra $a = 2,\; b = 6 \Rightarrow a + b = 2 + 6 = 8$.
- **Đáp số:** `8`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy nguyên hàm $a^x$ chia $\ln a$ vs nhân $\ln a$)
Biết $F(x)$ là một nguyên hàm của hàm số $f(x) = 2^{3x}\cdot \ln 8 + 1$ thỏa mãn $F(0) = 2$. Tính giá trị $F(1)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Nhận xét: $2^{3x} = (2^3)^x = 8^x$, nên $f(x) = 8^x \cdot \ln 8 + 1$ ($\ln 8$ là hằng số!).
- Áp dụng công thức $\int 8^x\,dx = \dfrac{8^x}{\ln 8} + C$:
  $$F(x) = \left(\frac{8^x}{\ln 8}\right)\cdot \ln 8 + x + C = 8^x + x + C$$
- Từ $F(0) = 2 \Rightarrow 8^0 + 0 + C = 2 \Leftrightarrow 1 + C = 2 \Leftrightarrow C = 1$.
- Thay $x = 1$: $F(1) = 8^1 + 1 + 1 = 10$.
- **Đáp số:** `10`

</details>

---

### 🟠 Câu 3 (Mức 3 — Biến đổi phân thức mũ đưa về $e^x, e^{-x}$ — Bài 4.4 SGK)
Biết $F(x)$ là một nguyên hàm của hàm số $f(x) = \dfrac{2e^{2x} + 3}{e^x}$ thỏa mãn $F(0) = 4$. Tính giá trị $F(\ln 3)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tách tử chia cho $e^x$:
  $$f(x) = \frac{2e^{2x}}{e^x} + \frac{3}{e^x} = 2e^x + 3e^{-x}$$
- Lấy nguyên hàm từng số hạng (nhớ $\int e^{-x}\,dx = -e^{-x} + C$):
  $$F(x) = 2e^x - 3e^{-x} + C$$
- Từ $F(0) = 4 \Rightarrow 2e^0 - 3e^0 + C = 4 \Leftrightarrow 2 - 3 + C = 4 \Leftrightarrow C = 5$.
- Thay $x = \ln 3$ (chú ý $e^{\ln 3} = 3$ và $e^{-\ln 3} = \dfrac{1}{3}$):
  $$F(\ln 3) = 2\cdot 3 - 3\cdot \frac{1}{3} + 5 = 6 - 1 + 5 = 10$$
- **Đáp số:** `10`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Quy tắc $\dfrac{1}{a}\ln|ax + b|$)
Cho hàm số $f(x) = \dfrac{6}{2x - 1} + 4x$ xác định trên khoảng $\left(\dfrac{1}{2}; +\infty\right)$. Biết $F(x)$ là một nguyên hàm của $f(x)$ trên khoảng đó thỏa mãn $F(1) = 5$. Khi viết $F(2) = a + b\ln 3$ (với $a, b$ là các số nguyên), tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Áp dụng $\int \dfrac{1}{2x - 1}\,dx = \dfrac{1}{2}\ln|2x - 1| + C$. Vì $x > \dfrac{1}{2}$ nên $2x - 1 > 0$:
  $$F(x) = 6\cdot \frac{1}{2}\ln(2x - 1) + 2x^2 + C = 3\ln(2x - 1) + 2x^2 + C$$
- Từ $F(1) = 5 \Rightarrow 3\ln 1 + 2\cdot 1^2 + C = 5 \Leftrightarrow 0 + 2 + C = 5 \Leftrightarrow C = 3$.
- Thay $x = 2$:
  $$F(2) = 3\ln(2\cdot 2 - 1) + 2\cdot 2^2 + 3 = 3\ln 3 + 8 + 3 = 11 + 3\ln 3$$
- Suy ra $a = 11,\; b = 3 \Rightarrow a + b = 11 + 3 = 14$.
- **Đáp số:** `14` *(Bẫy: quên chia $2$ ở mẫu $2x - 1$ ra $b = 6$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 11 – Dạng 03: Nguyên hàm hàm mũ & Quy tắc 1/a (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có chia đúng cho ln 8 (hoặc rút gọn thành 8^x) không, và ở Câu 3, 4 có nhớ nhân đúng dấu -1 của e^(-x) và hệ số 1/2 của 1/(2x-1) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: làm thế nào để tìm một nguyên hàm của hàm số f(x) = (e^x + e^(-x))²?
```

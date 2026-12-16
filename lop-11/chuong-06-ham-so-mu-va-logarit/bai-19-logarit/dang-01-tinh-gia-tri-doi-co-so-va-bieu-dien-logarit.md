# 🔹 Bài 19 (Lớp 11) – Dạng 01: Quy tắc tính Lôgarit, Đổi cơ số & Ứng dụng thực tế

> **Mục tiêu:** Thành thạo định nghĩa và $5$ quy tắc tính lôgarit, xử lý chuẩn công thức đổi cơ số (đặc biệt $\log_a b = \dfrac{1}{\log_b a}$), tránh bẫy trị tuyệt đối $\log(x^2) = 2\log|x|$ và giải đúng bài toán mức cường độ âm (dB), độ pH.

---

## 1. Bộ công thức chuẩn SGK Toán 11 KNTT
Với $a, b > 0;\; a, b \ne 1$ và $M, N > 0$:
- **Định nghĩa & Hằng đẳng thức cơ bản:**
  $$\log_a M = \alpha \Leftrightarrow a^\alpha = M; \qquad \log_a 1 = 0; \qquad \log_a a = 1; \qquad a^{\log_a M} = M; \qquad \log_a(a^\alpha) = \alpha$$
  *(Ký hiệu: $\log M = \log_{10} M$ và $\ln M = \log_e M$)*.
- **Quy tắc tính Lôgarit:**
  + $\log_a(MN) = \log_a M + \log_a N$; $\qquad \log_a\left(\dfrac{M}{N}\right) = \log_a M - \log_a N$.
  + **Đưa số mũ ra ngoài:** $\log_a(M^\alpha) = \alpha\log_a M$ *(còn với số mũ ở cơ số:* **$\log_{a^\beta} M = \dfrac{1}{\beta}\log_a M$** *)*.
  + **Bẫy số mũ chẵn của biến:** Khi $x \ne 0$ (chưa biết âm hay dương), **$\log_a(x^2) = 2\log_a |x|$** *(tuyệt đối không bỏ trị tuyệt đối!)*.
- **Công thức đổi cơ số:**
  $$\log_a M = \frac{\log_b M}{\log_b a}; \qquad \log_a b \cdot \log_b c = \log_a c; \qquad \log_a b = \frac{1}{\log_b a}$$
- **So sánh hai lôgarit cùng cơ số:**
  + Nếu **$a > 1$**: $\log_a M > \log_a N \Leftrightarrow M > N > 0$ *(cùng chiều)*.
  + Nếu **$0 < a < 1$**: $\log_a M > \log_a N \Leftrightarrow 0 < M < N$ *(đảo chiều!)*.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Viết nhầm $\log_a(x^2) = 2\log_a x$ với mọi $x \ne 0$:** Nếu $x < 0$ (ví dụ $x = -2$), $\log_a(x^2)$ có nghĩa nhưng $\log_a x$ **vô nghĩa**! Phải viết $\log_a(x^2) = 2\log_a|x|$.
2. **Tách sai $\log(a + b) = \log a + \log b$:** Lôgarit chỉ biến **tích thành tổng** ($\log(ab) = \log a + \log b$), không tách được phép cộng!
3. **Đưa số mũ $\beta$ ở cơ số $\log_{a^\beta} M$ ra ngoài mà quên nghịch đảo thành $\dfrac{1}{\beta}$:** Ví dụ $\log_{\sqrt{3}} 9 = \log_{3^{1/2}}(3^2) = \dfrac{2}{1/2} = 4$ (nhiều bạn nhân nhầm thành $2\cdot \dfrac{1}{2} = 1$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Tính giá trị của biểu thức:
$$A = \log_2 12 + \log_2 \frac{4}{3} - \log_{\sqrt{3}} 9 + 5^{\log_5 3}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng quy tắc tổng lôgarit cùng cơ số cho hai số hạng đầu:
  $$\log_2 12 + \log_2 \frac{4}{3} = \log_2\left(12 \cdot \frac{4}{3}\right) = \log_2 16 = \log_2(2^4) = 4$$
- Tính số hạng thứ ba ($\sqrt{3} = 3^{\frac{1}{2}}$ và $9 = 3^2$):
  $$\log_{\sqrt{3}} 9 = \log_{3^{1/2}}(3^2) = \frac{2}{1/2} = 4$$
- Áp dụng $a^{\log_a M} = M$ cho số hạng cuối: $5^{\log_5 3} = 3$.
- Thay vào biểu thức $A$: $A = 4 - 4 + 3 = 3$.
- **Đáp số:** `3` *(Bẫy: quên nghịch đảo số mũ $\dfrac{1}{2}$ ở cơ số $\sqrt{3}$ sẽ tính nhầm $\log_{\sqrt{3}} 9 = 1$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy trị tuyệt đối & quy tắc lôgarit)
Cho hai số thực $a, b$ thỏa mãn $a > 1,\; b > 1$ và $\log_a b = 2$. Xét $4$ khẳng định sau:
(1) Với mọi số thực $x \ne 0$, ta luôn có $\log_2(x^2) = 2\log_2 x$.
(2) Với mọi số thực dương $x, y$, ta có $\log(x + y) = \log x + \log y$.
(3) $\log_{a^2}(a b^3) = \dfrac{7}{2}$.
(4) Với mọi số thực dương $x, y$, nếu $x < y$ thì $\log_{\frac{1}{2}} x > \log_{\frac{1}{2}} y$.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) Với $x < 0$ (ví dụ $x = -2$), $\log_2(x^2) = 2$ còn $\log_2 x$ không xác định; công thức đúng phải là $\log_2(x^2) = 2\log_2 |x|$ $\rightarrow$ **Sai**.
- (2) Công thức đúng là $\log(xy) = \log x + \log y$ (không có quy tắc tách tổng $\log(x + y)$) $\rightarrow$ **Sai**.
- (3) Biến đổi: $\log_{a^2}(ab^3) = \dfrac{1}{2}\log_a(a b^3) = \dfrac{1}{2}(\log_a a + 3\log_a b) = \dfrac{1}{2}(1 + 3\cdot 2) = \dfrac{7}{2}$ $\rightarrow$ **Đúng**.
- (4) Vì cơ số $\dfrac{1}{2} \in (0; 1)$ nên hàm lôgarit nghịch biến: $0 < x < y \Rightarrow \log_{\frac{1}{2}} x > \log_{\frac{1}{2}} y$ $\rightarrow$ **Đúng**.
- Có $2$ khẳng định đúng là (3) và (4).
- **Đáp số:** `2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Mức cường độ âm dB)
Mức cường độ âm $L$ (đơn vị: dB) được tính theo công thức $L = 10\log\left(\dfrac{I}{I_0}\right)$, trong đó $I$ là cường độ âm ($\text{W/m}^2$) và $I_0 = 10^{-12}\text{ W/m}^2$ là cường độ âm chuẩn. Khi một chiếc loa hoạt động đơn lẻ thì đo được mức cường độ âm tại vị trí nghe là $70\text{ dB}$. Nếu bật đồng thời $100$ chiếc loa giống hệt nhau (làm cường độ âm tại vị trí nghe tăng gấp $100$ lần) thì mức cường độ âm đo được là bao nhiêu $\text{dB}$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $I_1$ là cường độ âm của $1$ chiếc loa, theo giả thiết:
  $$L_1 = 10\log\left(\frac{I_1}{I_0}\right) = 70\text{ (dB)}$$
- Khi bật $100$ chiếc loa giống nhau, cường độ âm tổng cộng là $I_2 = 100\,I_1$. Mức cường độ âm mới là:
  $$L_2 = 10\log\left(\frac{100\,I_1}{I_0}\right) = 10\left[\log 100 + \log\left(\frac{I_1}{I_0}\right)\right] = 10\log(10^2) + 10\log\left(\frac{I_1}{I_0}\right)$$
  $$= 10\cdot 2 + 70 = 20 + 70 = 90\text{ (dB)}$$
- **Đáp số:** `90` *(Bẫy: nhân nhầm mức cường độ âm $70 \cdot 100 = 7000\text{ dB}$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Đổi cơ số & Giải điều kiện $1 < a^2 < b$)
Cho hai số thực $a, b$ thỏa mãn $1 < a^2 < b$ và đẳng thức $\log_a b + 6\log_b a = 5$. Tính giá trị của biểu thức $P = \log_{ab}(a^3 b^2)$ (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt $t = \log_a b$. Vì $a > 1$ và $b > a^2 > 1$ nên $t = \log_a b > \log_a(a^2) = 2$.
- Áp dụng công thức $\log_b a = \dfrac{1}{\log_a b} = \dfrac{1}{t}$, phương trình giả thiết trở thành:
  $$t + \frac{6}{t} = 5 \Leftrightarrow t^2 - 5t + 6 = 0 \Leftrightarrow t = 2 \text{ hoặc } t = 3$$
- Kết hợp điều kiện $t > 2$, ta loại $t = 2$ và nhận **$t = 3$** (tức $\log_a b = 3$).
- Đổi cơ số của biểu thức $P = \log_{ab}(a^3 b^2)$ về cơ số $a$:
  $$P = \frac{\log_a(a^3 b^2)}{\log_a(ab)} = \frac{3\log_a a + 2\log_a b}{\log_a a + \log_a b} = \frac{3 + 2\cdot 3}{1 + 3} = \frac{9}{4} = 2{,}25$$
- **Đáp số:** `2,25` *(Bẫy: quên sử dụng điều kiện $a^2 < b \Rightarrow \log_a b > 2$ sẽ băn khoăn thêm nhánh $t = 2$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 19 – Dạng 01: Lôgarit & Đổi cơ số (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhớ đặt trị tuyệt đối trong log_a(x^2) = 2 log_a|x| không, có nghịch đảo đúng số mũ của cơ số khi đưa ra ngoài không, hay ở Câu 4 có đổi điều kiện 1 < a^2 < b thành log_a(b) > 2 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán biểu diễn log_{12}(90) theo a = log_2(3) và b = log_3(5) để tôi luyện tiếp.
```

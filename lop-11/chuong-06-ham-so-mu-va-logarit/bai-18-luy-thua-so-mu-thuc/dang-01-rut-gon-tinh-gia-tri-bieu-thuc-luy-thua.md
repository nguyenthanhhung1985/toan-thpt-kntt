# 🔹 Bài 18 (Lớp 11) – Dạng 01: Lũy thừa với số mũ thực & Biến đổi căn–mũ

> **Mục tiêu:** Nắm chắc điều kiện xác định của cơ số $a$ theo từng loại số mũ $\alpha$, quy tắc $\sqrt[n]{a^n} = |a|$ khi $n$ chẵn, kỹ thuật đổi chiều bất đẳng thức khi cơ số $0 < a < 1$, giải bài toán thực tế Định luật Kepler và xử lý biểu thức đối xứng $a^x + a^{-x}$.

---

## 1. Bảng điều kiện xác định & Công thức chuẩn SGK Toán 11 KNTT
- **Điều kiện xác định của lũy thừa $a^\alpha$:**
  + $\alpha \in \mathbb{N}^*$ (nguyên dương): $a \in \mathbb{R}$.
  + $\alpha = 0$ hoặc $\alpha \in \mathbb{Z}^-$ (số mũ $0$ hoặc nguyên âm): **$a \ne 0$**.
  + $\alpha \notin \mathbb{Z}$ (số mũ phân số không nguyên hoặc vô tỉ, ví dụ $a^{\frac{1}{3}},\; a^{\pi}$): **$a > 0$**.
- **Căn bậc $n$ và Liên hệ căn–mũ:**
  + Với $n$ **lẻ**: $\sqrt[n]{a^n} = a,\; \forall a \in \mathbb{R}$.
  + Với $n$ **chẵn**: **$\sqrt[n]{a^n} = |a|$** (chú ý dấu giá trị tuyệt đối!).
  + Với $a > 0,\; m \in \mathbb{Z},\; n \in \mathbb{N}^*,\; n \ge 2$: $\quad a^{\frac{m}{n}} = \sqrt[n]{a^m}$.
- **Quy tắc tính toán & So sánh ($a, b > 0; \alpha, \beta \in \mathbb{R}$):**
  + $a^\alpha \cdot a^\beta = a^{\alpha + \beta}$; $\quad \dfrac{a^\alpha}{a^\beta} = a^{\alpha - \beta}$; $\quad (a^\alpha)^\beta = a^{\alpha\beta}$; $\quad a^{-\alpha} = \dfrac{1}{a^\alpha}$.
  + Nếu **$a > 1$**: $a^\alpha > a^\beta \Leftrightarrow \alpha > \beta$ *(cùng chiều)*.
  + Nếu **$0 < a < 1$**: $a^\alpha > a^\beta \Leftrightarrow \alpha < \beta$ *(đảo chiều!)*.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm điều kiện xác định của $(x - 1)^{\frac{1}{3}}$ giống với $\sqrt[3]{x - 1}$:** Biểu thức $\sqrt[3]{x - 1}$ xác định với mọi $x \in \mathbb{R}$, nhưng theo quy ước lũy thừa với số mũ không nguyên $\dfrac{1}{3}$, biểu thức $(x - 1)^{\frac{1}{3}}$ **chỉ xác định khi $x - 1 > 0 \Leftrightarrow x > 1$**!
2. **Quên đảo chiều khi so sánh hai lũy thừa có cơ số nằm trong $(0; 1)$:** Ví dụ cơ số $\dfrac{e}{3} \approx 0{,}906 \in (0; 1)$ nên số mũ càng lớn thì giá trị lũy thừa càng nhỏ!
3. **Quên điều kiện $a^x + a^{-x} > 0$ khi lấy căn ở biểu thức đối xứng** (hoặc quên cộng thêm $+2$ lúc bình phương $(a^x + a^{-x})^2 = a^{2x} + a^{-2x} + 2$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tính giá trị lũy thừa)
Tính giá trị của biểu thức:
$$A = 27^{\frac{2}{3}} + \left(\frac{1}{16}\right)^{-0{,}75} - 25^{0{,}5}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Đưa các cơ số về lũy thừa gọn và đổi số mũ thập phân sang phân số:
  + $27^{\frac{2}{3}} = (3^3)^{\frac{2}{3}} = 3^2 = 9$
  + $\left(\dfrac{1}{16}\right)^{-0{,}75} = \left(2^{-4}\right)^{-\frac{3}{4}} = 2^{(-4)\cdot \left(-\frac{3}{4}\right)} = 2^3 = 8$
  + $25^{0{,}5} = 25^{\frac{1}{2}} = \sqrt{25} = 5$
- Cộng trừ các giá trị: $A = 9 + 8 - 5 = 12$.
- **Đáp số:** `12` *(Bẫy: xử lý nhầm dấu âm ở số mũ $-0{,}75$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy điều kiện cơ số & so sánh lũy thừa)
Xét $4$ khẳng định sau:
(1) Điều kiện xác định của biểu thức $(x^2 - 4)^{-3}$ là $x \ne 2$ và $x \ne -2$.
(2) Điều kiện xác định của biểu thức $(x - 1)^{\frac{1}{3}}$ là mọi số thực $x \in \mathbb{R}$.
(3) Với mọi số thực $a$, ta luôn có $\sqrt[4]{(a - 2)^4} = |a - 2|$.
(4) Vì $0 < \dfrac{e}{3} < 1$ và $-2 > -3$ nên $\left(\dfrac{e}{3}\right)^{-2} > \left(\dfrac{e}{3}\right)^{-3}$.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) Số mũ $-3$ là số nguyên âm nên chỉ cần cơ số khác $0$: $x^2 - 4 \ne 0 \Leftrightarrow x \ne \pm 2$ $\rightarrow$ **Đúng**.
- (2) Số mũ $\dfrac{1}{3}$ là số hữu tỉ không nguyên nên cơ số bắt buộc phải dương: $x - 1 > 0 \Leftrightarrow x > 1$ $\rightarrow$ **Sai**.
- (3) Căn bậc $4$ (bậc chẵn) của lũy thừa bậc $4$ luôn bằng giá trị tuyệt đối $|a - 2|$ $\rightarrow$ **Đúng**.
- (4) Vì cơ số $\dfrac{e}{3} \in (0; 1)$ nên bất đẳng thức phải **đảo chiều**: từ $-2 > -3$ suy ra $\left(\dfrac{e}{3}\right)^{-2} < \left(\dfrac{e}{3}\right)^{-3}$ $\rightarrow$ **Sai**.
- Có $2$ khẳng định đúng là (1) và (3).
- **Đáp số:** `2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Định luật III Kepler)
Theo Định luật III Kepler, chu kỳ quay $T$ (tính theo năm Trái Đất) của một hành tinh quanh Mặt Trời liên hệ với bán kính quỹ đạo trung bình $R$ (tính theo đơn vị thiên văn $\text{AU}$) bởi công thức $T = R^{\frac{3}{2}}$. Biết một hành tinh $X$ có bán kính quỹ đạo $R_1 = 4\text{ AU}$, và một tiểu hành tinh $Y$ có chu kỳ quay $T_2 = 27\text{ năm}$. Tính tổng của **chu kỳ quay $T_1$** của hành tinh $X$ và **bán kính quỹ đạo $R_2$** của tiểu hành tinh $Y$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính chu kỳ quay $T_1$ của hành tinh $X$ khi $R_1 = 4$:
  $$T_1 = 4^{\frac{3}{2}} = (2^2)^{\frac{3}{2}} = 2^3 = 8\text{ (năm)}$$
- Tính bán kính quỹ đạo $R_2$ của tiểu hành tinh $Y$ khi $T_2 = 27$:
  $$R_2^{\frac{3}{2}} = 27 \Leftrightarrow R_2 = 27^{\frac{2}{3}} = (3^3)^{\frac{2}{3}} = 3^2 = 9\text{ (AU)}$$
- Tổng cần tìm là $T_1 + R_2 = 8 + 9 = 17$.
- **Đáp số:** `17`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Biểu thức đối xứng bậc hai và bậc ba)
Cho số thực $x$ thỏa mãn $9^x + 9^{-x} = 7$. Tính giá trị của biểu thức:
$$Q = \frac{27^x + 27^{-x} + 2}{3^x + 3^{-x} + 2}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt $t = 3^x + 3^{-x}$. Vì $3^x > 0$ và $3^{-x} > 0$ với mọi $x \in \mathbb{R}$ nên $t > 0$.
- Bình phương $t$ để liên hệ với $9^x + 9^{-x}$:
  $$t^2 = (3^x + 3^{-x})^2 = (3^x)^2 + 2\cdot 3^x\cdot 3^{-x} + (3^{-x})^2 = 9^x + 9^{-x} + 2 = 7 + 2 = 9$$
  Vì $t > 0$ nên $t = 3$ (tức $3^x + 3^{-x} = 3$).
- Tính $27^x + 27^{-x}$ bằng hằng đẳng thức $A^3 + B^3 = (A + B)^3 - 3AB(A + B)$ với $A = 3^x,\; B = 3^{-x}$ ($AB = 1$):
  $$27^x + 27^{-x} = (3^x)^3 + (3^{-x})^3 = (3^x + 3^{-x})^3 - 3(3^x + 3^{-x}) = 3^3 - 3\cdot 3 = 27 - 9 = 18$$
- Thay vào biểu thức $Q$:
  $$Q = \frac{18 + 2}{3 + 2} = \frac{20}{5} = 4$$
- **Đáp số:** `4`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 18 – Dạng 01: Lũy thừa với số mũ thực (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nắm đúng điều kiện xác định của số mũ không nguyên (a > 0) khác với số mũ nguyên âm (a ≠ 0) không, có nhớ đảo chiều khi cơ số 0 < a < 1 không, hay ở Câu 4 có cộng đủ +2 và dùng đúng hằng đẳng thức lập phương không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính (a^(1/2) - a^(-1/2)) khi biết a + a^(-1) = 6 để tôi luyện tiếp.
```

# 🔹 Bài 13 (Lớp 12) – Dạng 02: Thể tích vật thể theo thiết diện $S(x)$ & Khối tròn xoay quay quanh $Ox$

> **Mục tiêu:** Phân biệt tuyệt đối công thức **thể tích vật thể bất kỳ** ($V = \int_a^b S(x)\,dx$ — không nhân $\pi$!) với **thể tích khối tròn xoay** quanh trục $Ox$ ($V = \pi\int_a^b f^2(x)\,dx$), và nắm chuẩn công thức quay miền giới hạn bởi $2$ đường cong.

---

## 1. Bảng công thức chuẩn Thể tích Vật thể & Khối tròn xoay

| Mô hình hình học | Công thức chuẩn | Lưu ý chống nhầm lẫn |
|---|---|---|
| **Vật thể có thiết diện $S(x)$** vuông góc $Ox$ ($x \in [a; b]$) | $$V = \int_a^b S(x)\,dx$$ | • Thiết diện là hình vuông cạnh $a$: $S = a^2$.<br>• Tam giác đều cạnh $a$: $S = \dfrac{a^2\sqrt{3}}{4}$.<br>• Tam giác vuông cân cạnh huyền $c$: **$S = \dfrac{c^2}{4}$**! |
| **Khối tròn xoay** quay quanh $Ox$ *(giới hạn bởi $y = f(x), Ox, x=a, x=b$)* | $$V = \pi \int_a^b \big[f(x)\big]^2\,dx$$ | Phải có **$\pi$** ở ngoài và **$f^2(x)$** bên trong! |
| **Khối tròn xoay bởi $2$ đồ thị** $y = f(x), y = g(x)$ cùng phía $Ox$ | $$V = \pi \int_a^b \left|f^2(x) - g^2(x)\right|\,dx$$ | **TUYỆT ĐỐI KHÔNG** viết nhầm thành $\pi \int_a^b [f(x) - g(x)]^2\,dx$! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhân thừa $\pi$ vào công thức $V = \int_a^b S(x)\,dx$** khi thiết diện là hình vuông hoặc tam giác.
2. **Viết nhầm $\pi \int_a^b \big(f(x) - g(x)\big)^2\,dx$** thay vì **$\pi \int_a^b \big|f^2(x) - g^2(x)\big|\,dx$** khi quay hình phẳng giới hạn bởi $2$ đường cong quanh $Ox$!
3. **Ở Câu 3 (tam giác vuông cân có cạnh huyền $c$):** Dùng nhầm $S = \dfrac{c^2}{2}$ (đó là cạnh góc vuông!) thay vì **$S = \dfrac{c^2}{4}$**.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Thể tích vật thể có thiết diện hình vuông — Bài 4.16 SGK)
Một vật thể nằm giữa hai mặt phẳng $x = 0$ và $x = 3$. Thiết diện của vật thể bị cắt bởi mặt phẳng vuông góc với trục $Ox$ tại điểm có hoành độ $x$ ($0 \le x \le 3$) là một **hình vuông** có cạnh bằng $\sqrt{x^2 + 1}$. Tính thể tích của vật thể đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Diện tích thiết diện hình vuông cạnh $\sqrt{x^2 + 1}$ là:
  $$S(x) = \left(\sqrt{x^2 + 1}\right)^2 = x^2 + 1$$
- Thể tích vật thể (chú ý **không** có $\pi$!):
  $$V = \int_0^3 (x^2 + 1)\,dx = \left.\left(\frac{x^3}{3} + x\right)\right|_0^3 = \left(\frac{27}{3} + 3\right) - 0 = 9 + 3 = 12$$
- **Đáp số:** `12` *(Bẫy: nhân thêm $\pi$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Thể tích khối tròn xoay quay quanh $Ox$ — Bài 4.17 SGK)
Cho hình phẳng $(H)$ giới hạn bởi đồ thị hàm số $y = \sqrt{4 - x^2}$, trục hoành $Ox$ và hai đường thẳng $x = -1,\; x = 2$. Khi quay $(H)$ quanh trục $Ox$, thể tích khối tròn xoay tạo thành bằng $k\pi$ (với $k \in \mathbb{Z}$). Tìm giá trị $k$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Áp dụng công thức thể tích khối tròn xoay quanh $Ox$:
  $$V = \pi \int_{-1}^2 \left(\sqrt{4 - x^2}\right)^2\,dx = \pi \int_{-1}^2 (4 - x^2)\,dx$$
- Tính tích phân:
  $$V = \pi \left.\left(4x - \frac{x^3}{3}\right)\right|_{-1}^2 = \pi\left[\left(8 - \frac{8}{3}\right) - \left(-4 + \frac{1}{3}\right)\right] = \pi\left(\frac{16}{3} + \frac{11}{3}\right) = 9\pi$$
- Vậy $k = 9$.
- **Đáp số:** `9`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thiết diện là tam giác vuông cân biết cạnh huyền)
Một vật thể nằm giữa hai mặt phẳng $x = 0$ và $x = 2$. Thiết diện của vật thể bị cắt bởi mặt phẳng vuông góc với trục $Ox$ tại điểm có hoành độ $x$ ($0 \le x \le 2$) là một **tam giác vuông cân** có độ dài cạnh huyền bằng $2\sqrt{3x}$. Tính thể tích của vật thể đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Trong tam giác vuông cân có cạnh huyền $c$, độ dài mỗi cạnh góc vuông là $\dfrac{c}{\sqrt{2}}$, nên diện tích là:
  $$S(x) = \frac{1}{2}\left(\frac{c}{\sqrt{2}}\right)^2 = \frac{c^2}{4}$$
- Thay $c = 2\sqrt{3x}$:
  $$S(x) = \frac{\left(2\sqrt{3x}\right)^2}{4} = \frac{4\cdot 3x}{4} = 3x$$
- Thể tích của vật thể:
  $$V = \int_0^2 3x\,dx = \left.\frac{3}{2}x^2\right|_0^2 = \frac{3}{2}\cdot 4 = 6$$
- **Đáp số:** `6` *(Bẫy: dùng nhầm $S = \dfrac{c^2}{2} = 6x$ ra `12`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Khối tròn xoay giới hạn bởi $2$ đường cong quay quanh $Ox$)
Cho hình phẳng $(H)$ giới hạn bởi đồ thị hai hàm số $y = x^2$ và $y = 2x$. Khi quay hình phẳng $(H)$ quanh trục $Ox$, thể tích khối tròn xoay tạo thành viết được dưới dạng $\dfrac{a\pi}{b}$ (với $\dfrac{a}{b}$ là phân số tối giản, $a, b \in \mathbb{Z}^+$). Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Giải phương trình hoành độ giao điểm tìm hai cận: $x^2 = 2x \Leftrightarrow x = 0$ hoặc $x = 2$.
- Trên đoạn $[0; 2]$, hai đồ thị đều nằm phía trên $Ox$ ($2x \ge x^2 \ge 0$).
- Áp dụng đúng công thức $V = \pi\displaystyle\int_0^2 \big|(2x)^2 - (x^2)^2\big|\,dx$:
  $$V = \pi \int_0^2 (4x^2 - x^4)\,dx = \pi \left.\left(\frac{4}{3}x^3 - \frac{1}{5}x^5\right)\right|_0^2 = \pi\left(\frac{32}{3} - \frac{32}{5}\right) = \frac{64\pi}{15}$$
- Suy ra $a = 64$ và $b = 15$ (tối giản), nên $a + b = 64 + 15 = 79$.
- **Đáp số:** `79` *(Bẫy: tính nhầm $\pi \int_0^2 (2x - x^2)^2\,dx = \dfrac{16\pi}{15}$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 13 – Dạng 02: Thể tích vật thể & Khối tròn xoay (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1, 3 tôi có bỏ π ra khỏi công thức thiết diện S(x) không, và ở Câu 4 có dùng đúng f²(x) - g²(x) thay vì (f(x) - g(x))² không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: bằng công thức quay quanh Ox, chứng minh nhanh thể tích khối cầu bán kính R bằng (4/3)πR³ khi quay nửa hình tròn y = √(R² - x²) quanh Ox.
```

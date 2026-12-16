# 🔹 Bài 7 (Lớp 12) – Dạng 02: Hình chiếu vuông góc & Điểm đối xứng trong $Oxyz$

> **Mục tiêu:** Đọc ngay lập tức tọa độ **hình chiếu vuông góc** và **điểm đối xứng** của $M(x; y; z)$ qua các trục tọa độ, các mặt phẳng tọa độ và gốc $O$; tính chính xác khoảng cách từ $M$ đến mặt phẳng tọa độ, trục tọa độ và giải bài toán cực trị đối xứng qua $(Oxy)$.

---

## 1. Bảng quy tắc vàng Hình chiếu & Đối xứng của $M(a; b; c)$

| Phép biến đổi | Quy tắc nhớ siêu nhanh | Tọa độ thu được |
|---|---|---|
| **Chiếu lên mặt $(Oxy)$, $(Oyz)$, $(Oxz)$** | **Có tên nào GIỮ nguyên tên đó, thiếu cho bằng $0$** | • Lên $(Oxy)$: $(a; b; 0)$<br>• Lên $(Oyz)$: $(0; b; c)$ |
| **Chiếu lên trục $Ox$, $Oy$, $Oz$** | **Có tên trục nào GIỮ nguyên, $2$ cái kia bằng $0$** | • Lên $Ox$: $(a; 0; 0)$<br>• Lên $Oz$: $(0; 0; c)$ |
| **Đối xứng qua mặt / trục / gốc $O$** | **Có tên nào GIỮ nguyên, cái còn lại ĐỔI DẤU** | • Qua $(Oyz)$: $(-a; b; c)$<br>• Qua $Ox$: $(a; -b; -c)$<br>• Qua $O$: $(-a; -b; -c)$ |
| **Khoảng cách từ $M(a; b; c)$** | Tính độ dài đoạn nối $M$ tới hình chiếu của nó | • Tới $(Oxy)$: **$|c|$**<br>• Tới trục $Oz$: **$\sqrt{a^2 + b^2}$** |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lẫn lộn giữa "Hình chiếu" (cho bằng $0$) và "Đối xứng" (đổi dấu):** Chiếu qua mặt phẳng làm mất thành phần thiếu (về $0$); đối xứng qua mặt phẳng chỉ **đổi dấu** thành phần thiếu!
2. **Đảo ngược công thức khoảng cách tới mặt $(Oxy)$ và tới trục $Oz$:**
   - Khoảng cách tới mặt $(Oxy)$ chỉ có $1$ thành phần: $|z_M|$.
   - Khoảng cách tới trục $Oz$ phải dùng Pytago với $2$ thành phần còn lại: $\sqrt{x_M^2 + y_M^2}$.
3. **Ở bài toán tìm $M \in (Oxy)$ để $MA + MB$ nhỏ nhất:** Quên kiểm tra xem $A, B$ nằm **cùng phía** ($z_A \cdot z_B > 0$) hay **khác phía** ($z_A \cdot z_B < 0$) đối với $(Oxy)$ trước khi lấy đối xứng!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Hình chiếu lên mặt phẳng và trục tọa độ)
Trong không gian $Oxyz$, cho điểm $M(3; -5; 4)$. Gọi $H(a; b; c)$ là hình chiếu vuông góc của $M$ lên mặt phẳng $(Oxy)$ và $K(x; y; z)$ là hình chiếu vuông góc của $M$ lên trục $Oz$. Tính giá trị biểu thức $T = a + 2b + 3z$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Hình chiếu của $M(3; -5; 4)$ lên $(Oxy)$ (giữ $x, y$, cho $z = 0$): $H(3; -5; 0) \Rightarrow a = 3,\; b = -5$.
- Hình chiếu của $M(3; -5; 4)$ lên trục $Oz$ (giữ $z$, cho $x = y = 0$): $K(0; 0; 4) \Rightarrow z = 4$.
- Thay vào biểu thức: $T = 3 + 2(-5) + 3(4) = 3 - 10 + 12 = 5$.
- **Đáp số:** `5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Điểm đối xứng qua mặt phẳng và qua trục tọa độ)
Trong không gian $Oxyz$, cho điểm $A(2; -3; 6)$. Gọi $A_1(x_1; y_1; z_1)$ là điểm đối xứng với $A$ qua mặt phẳng $(Oyz)$, và $A_2(x_2; y_2; z_2)$ là điểm đối xứng với $A$ qua trục $Ox$. Tính giá trị biểu thức $P = x_1 + y_2 - z_1$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đối xứng qua mặt phẳng $(Oyz)$: giữ nguyên $y, z$, đổi dấu $x \Rightarrow A_1(-2; -3; 6)$, nên $x_1 = -2,\; z_1 = 6$.
- Đối xứng qua trục $Ox$: giữ nguyên $x$, đổi dấu cả $y$ và $z \Rightarrow A_2(2; 3; -6)$, nên $y_2 = 3$.
- Tính giá trị $P$:
  $$P = x_1 + y_2 - z_1 = -2 + 3 - 6 = -5$$
- **Đáp số:** `-5`

</details>

---

### 🟠 Câu 3 (Mức 3 — Khoảng cách tới mặt phẳng tọa độ & trục tọa độ)
Trong không gian $Oxyz$, cho điểm $M(3; -4; 12)$. Gọi $d_1$ là khoảng cách từ $M$ đến mặt phẳng $(Oxy)$ và $d_2$ là khoảng cách từ $M$ đến trục $Oz$. Tính tổng $d_1 + d_2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Hình chiếu của $M(3; -4; 12)$ lên $(Oxy)$ là $H(3; -4; 0)$. Khoảng cách từ $M$ đến $(Oxy)$ là độ dài đoạn $MH$:
  $$d_1 = |z_M| = |12| = 12$$
- Hình chiếu của $M(3; -4; 12)$ lên trục $Oz$ là $K(0; 0; 12)$. Khoảng cách từ $M$ đến trục $Oz$ là độ dài đoạn $MK$:
  $$d_2 = \sqrt{x_M^2 + y_M^2} = \sqrt{3^2 + (-4)^2} = \sqrt{9 + 16} = 5$$
- Vậy $d_1 + d_2 = 12 + 5 = 17$.
- **Đáp số:** `17` *(Bẫy: đảo ngược hai công thức hoặc quên lấy căn).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Dùng đối xứng qua $(Oxy)$ tìm $M$ để $MA + MB$ nhỏ nhất)
Trong không gian $Oxyz$, cho hai điểm $A(1; 2; 2)$ và $B(7; 8; 4)$. Điểm $M(a; b; 0)$ di động trên mặt phẳng $(Oxy)$ sao cho tổng độ dài $MA + MB$ đạt **giá trị nhỏ nhất**. Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Kiểm tra vị trí $A, B$ so với $(Oxy)$: vì $z_A = 2 > 0$ và $z_B = 4 > 0$ (cùng dấu) nên $A$ và $B$ nằm **cùng một phía** đối với mặt phẳng $(Oxy)$.
- Lấy điểm $A'$ đối xứng với $A(1; 2; 2)$ qua $(Oxy)$: $A'(1; 2; -2)$.
- Với mọi $M \in (Oxy)$ ta có $MA = MA'$, nên $MA + MB = MA' + MB \ge A'B$.
- Dấu bằng đạt được khi $M$ là giao điểm của đoạn thẳng $A'B$ với mặt phẳng $(Oxy)$, tức là $A', M, B$ thẳng hàng với $z_M = 0$.
- Ta có $\overrightarrow{A'M} = (a - 1;\; b - 2;\; 2)$ và $\overrightarrow{A'B} = (6;\; 6;\; 6)$.
- Hai vectơ cùng phương $\overrightarrow{A'M} = t \overrightarrow{A'B}$: nhìn vào cao độ $z$ ta có $2 = 6t \Rightarrow t = \dfrac{1}{3}$.
- Suy ra:
  $$\begin{cases} a - 1 = \dfrac{1}{3}\cdot 6 = 2 \Rightarrow a = 3 \\ b - 2 = \dfrac{1}{3}\cdot 6 = 2 \Rightarrow b = 4 \end{cases} \Rightarrow M(3; 4; 0)$$
- Vậy $a + b = 3 + 4 = 7$.
- **Đáp số:** `7`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 7 – Dạng 02: Hình chiếu & Đối xứng Oxyz (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1, 2 tôi có phân biệt đúng giữa phép chiếu (gán 0) và đối xứng (đổi dấu) không, và ở Câu 4 có kiểm tra hai điểm A, B nằm cùng phía với (Oxy) trước khi lấy đối xứng A' không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, giá trị nhỏ nhất của tổng MA + MB đạt được bằng bao nhiêu?
```

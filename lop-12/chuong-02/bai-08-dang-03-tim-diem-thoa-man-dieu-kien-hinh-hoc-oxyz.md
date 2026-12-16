# 🔹 Bài 8 (Lớp 12) – Dạng 03: Tìm điểm thỏa mãn điều kiện Hình học & Cực trị độ dài vectơ

> **Mục tiêu:** Giải thuần thạo $3$ bài toán tọa độ $Oxyz$ trọng tâm hay gặp trong đề thi: tìm điểm nằm trên trục/mặt tọa độ thỏa mãn $MA = MB$ hoặc $\widehat{AMB} = 90^\circ$, tìm **chân đường cao $H$ của tam giác**, và tìm **cực trị độ dài tổng vectơ** bằng phương pháp chèn tâm tỉ cự $I$.

---

## 1. Bảng kỹ thuật chuẩn Tham số hóa điểm & Cực trị vectơ

| Bài toán tìm điểm $M$ | Tham số hóa tọa độ $M$ & Điều kiện giải | Lưu ý chống sai sót |
|---|---|---|
| **$M \in Ox$** *(hoặc $Oy, Oz$)* | $M(a; 0; 0)$ (chỉ có $1$ ẩn $a$!) | Giải $MA^2 = MB^2$ (bình phương cho mất căn) hoặc $\overrightarrow{MA}\cdot\overrightarrow{MB} = 0$. |
| **$M \in (Oxy)$** *(hoặc $(Oyz), (Oxz)$)* | $M(a; b; 0)$ ($2$ ẩn $a, b$) | Cần lập $2$ phương trình (ví dụ $MA = MB$ và $MA = MC$, hoặc $\dots$). |
| **Chân đường cao $H$** hạ từ $A$ xuống $BC$ | Đặt $\overrightarrow{BH} = t\overrightarrow{BC} \Rightarrow H = B + t\overrightarrow{BC}$, giải **$\overrightarrow{AH}\cdot\overrightarrow{BC} = 0$** | Công thức tính nhanh $t$: **$t = \dfrac{\overrightarrow{BA}\cdot\overrightarrow{BC}}{|\overrightarrow{BC}|^2}$**! |
| **Cực trị $\min \left\|\alpha\overrightarrow{MA} + \beta\overrightarrow{MB} + \gamma\overrightarrow{MC}\right\|$** | Tìm điểm $I$ thỏa $\alpha\overrightarrow{IA} + \beta\overrightarrow{IB} + \gamma\overrightarrow{IC} = \vec{0}$ $\Rightarrow I = \dfrac{\alpha A + \beta B + \gamma C}{\alpha + \beta + \gamma}$ | Khi đó biểu thức rút gọn thành **$|\alpha + \beta + \gamma|\cdot MI$**! ($MI$ nhỏ nhất khi $M$ là **hình chiếu** của $I$!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Ở bài toán cực trị $P = |\overrightarrow{MA} + 2\overrightarrow{MB} + \overrightarrow{MC}|$, quên nhân hệ số $4$ ở ngoài $MI$:** Sau khi chèn $I$, biểu thức bằng $|4\overrightarrow{MI}| = 4MI$, nên $P_{\min} = \mathbf{4} \cdot d(I, (Oxy))$ chứ không phải $d(I, (Oxy))$!
2. **Tìm chân đường cao $H$ trên $BC$ lại giải nhầm $\overrightarrow{AH}\cdot\overrightarrow{BH} = 0$ theo kiểu đặt $3$ ẩn $(x; y; z)$:** Đặt thẳng $\overrightarrow{BH} = t\overrightarrow{BC}$ chỉ còn đúng **$1$ ẩn $t$**, giải cực nhanh không bao giờ nhầm!
3. **Khi viết $MA = MB$, quên bình phương hai vế** hoặc khai triển nhầm $(a - 3)^2 = a^2 - 3a + 9$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Điểm trên trục $Ox$ cách đều $A$ và $B$)
Trong không gian $Oxyz$, cho hai điểm $A(1; 2; -1)$ và $B(3; 4; 3)$. Biết điểm $M(a; 0; 0)$ nằm trên trục $Ox$ và cách đều hai điểm $A, B$ ($MA = MB$). Tìm giá trị của $a$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính $MA^2$ và $MB^2$:
  + $MA^2 = (a - 1)^2 + (0 - 2)^2 + (0 - (-1))^2 = (a - 1)^2 + 4 + 1 = a^2 - 2a + 6$.
  + $MB^2 = (a - 3)^2 + (0 - 4)^2 + (0 - 3)^2 = (a - 3)^2 + 16 + 9 = a^2 - 6a + 34$.
- Điều kiện $MA = MB \Leftrightarrow MA^2 = MB^2$:
  $$a^2 - 2a + 6 = a^2 - 6a + 34 \Leftrightarrow 4a = 28 \Leftrightarrow a = 7$$
- **Đáp số:** `7`

</details>

---

### 🟡 Câu 2 (Mức 2 — Chân đường cao $H$ của tam giác trong $Oxyz$)
Trong không gian $Oxyz$, cho tam giác $ABC$ có $A(2; 4; 0)$, $B(1; 0; 1)$ và $C(7; 6; 4)$. Gọi $H(x; y; z)$ là chân đường cao hạ từ đỉnh $A$ xuống cạnh $BC$. Tính tổng $x + y + z$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tính $\overrightarrow{BC} = (7 - 1;\; 6 - 0;\; 4 - 1) = (6; 6; 3)$ (có $|\overrightarrow{BC}|^2 = 36 + 36 + 9 = 81$).
- Vì $H$ nằm trên đường thẳng $BC$ nên đặt $\overrightarrow{BH} = t\overrightarrow{BC} = (6t;\; 6t;\; 3t)$, suy ra tọa độ $H(1 + 6t;\; 6t;\; 1 + 3t)$.
- Khi đó $\overrightarrow{AH} = (1 + 6t - 2;\; 6t - 4;\; 1 + 3t - 0) = (6t - 1;\; 6t - 4;\; 3t + 1)$.
- Do $AH \perp BC \Leftrightarrow \overrightarrow{AH} \cdot \overrightarrow{BC} = 0$:
  $$6(6t - 1) + 6(6t - 4) + 3(3t + 1) = 0 \Leftrightarrow 81t - 27 = 0 \Leftrightarrow t = \frac{1}{3}$$
- Thay $t = \dfrac{1}{3}$ vào tọa độ $H$:
  $$H\left(1 + 2;\; 2;\; 1 + 1\right) = (3; 2; 2)$$
- Vậy $x + y + z = 3 + 2 + 2 = 7$.
- **Đáp số:** `7`

</details>

---

### 🟠 Câu 3 (Mức 3 — Cực trị độ dài tổng vectơ trên mặt phẳng $(Oxy)$)
Trong không gian $Oxyz$, cho ba điểm $A(1; -2; 3)$, $B(2; 3; -1)$ và $C(-1; 0; 7)$. Khi điểm $M$ di động trên mặt phẳng $(Oxy)$, hãy tìm giá trị nhỏ nhất của biểu thức $P = \left|\overrightarrow{MA} + 2\overrightarrow{MB} + \overrightarrow{MC}\right|$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tìm điểm cố định $I(x_I; y_I; z_I)$ thỏa mãn $\overrightarrow{IA} + 2\overrightarrow{IB} + \overrightarrow{IC} = \vec{0}$:
  $$\begin{cases} x_I = \dfrac{1 + 2\cdot 2 + (-1)}{1 + 2 + 1} = \dfrac{4}{4} = 1 \\ y_I = \dfrac{-2 + 2\cdot 3 + 0}{4} = \dfrac{4}{4} = 1 \\ z_I = \dfrac{3 + 2\cdot (-1) + 7}{4} = \dfrac{8}{4} = 2 \end{cases} \Rightarrow I(1; 1; 2)$$
- Chèn điểm $I$ vào biểu thức $P$:
  $$\overrightarrow{MA} + 2\overrightarrow{MB} + \overrightarrow{MC} = 4\overrightarrow{MI} + \underbrace{\left(\overrightarrow{IA} + 2\overrightarrow{IB} + \overrightarrow{IC}\right)}_{\vec{0}} = 4\overrightarrow{MI}$$
  $$\Rightarrow P = \left|4\overrightarrow{MI}\right| = 4MI$$
- Vì $M$ di động trên $(Oxy)$ và $I$ cố định, $MI$ nhỏ nhất khi $M$ là hình chiếu vuông góc của $I$ lên $(Oxy)$, khi đó $MI_{\min} = d(I, (Oxy)) = |z_I| = 2$.
- Vậy giá trị nhỏ nhất của $P$ là $P_{\min} = 4 \cdot 2 = 8$.
- **Đáp số:** `8` *(Bẫy: quên hệ số $4$ ở ngoài nên trả lời `2`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Điểm trên trục $Oz$ nhìn đoạn $AB$ dưới góc vuông)
Trong không gian $Oxyz$, cho hai điểm $A(1; 2; 1)$ và $B(1; 1; 5)$. Tìm **tổng** tất cả các cao độ $c$ của những điểm $M(0; 0; c)$ nằm trên trục $Oz$ sao cho tam giác $AMB$ vuông tại $M$ (tức $\widehat{AMB} = 90^\circ$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Với $M(0; 0; c) \in Oz$, tính hai vectơ:
  + $\overrightarrow{MA} = (1;\; 2;\; 1 - c)$
  + $\overrightarrow{MB} = (1;\; 1;\; 5 - c)$
- Điều kiện tam giác $AMB$ vuông tại $M$ là $\overrightarrow{MA}\cdot \overrightarrow{MB} = 0$ (kiểm tra rõ $M \not\equiv A, B$ vì $A, B \notin Oz$):
  $$1\cdot 1 + 2\cdot 1 + (1 - c)(5 - c) = 0 \Leftrightarrow 3 + (c^2 - 6c + 5) = 0 \Leftrightarrow c^2 - 6c + 8 = 0$$
- Giải phương trình được $c = 2$ hoặc $c = 4$.
- Tổng các giá trị cao độ $c$ thỏa mãn là $2 + 4 = 6$.
- **Đáp số:** `6`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 8 – Dạng 03: Tìm điểm & Cực trị Oxyz (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có đặt BH = t·BC để đưa về 1 ẩn duy nhất không, và ở Câu 3 có nhớ nhân hệ số tổng (1 + 2 + 1 = 4) sau khi tìm điểm I không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, tọa độ điểm M trên (Oxy) để P đạt giá trị nhỏ nhất bằng 8 là điểm nào?
```

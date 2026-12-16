# 🔹 Bài 11 – Dạng 02: Ứng dụng Tích vô hướng (Công cơ học, Tìm điểm & Trực tâm)

> **Mục tiêu:** Áp dụng công thức công cơ học $A = \vec{F}\cdot\vec{d}$, tìm điểm nằm trên trục tọa độ thỏa mãn tam giác vuông hoặc cực trị độ dài $MA^2 + MB^2$, và tìm chính xác trực tâm $H$ của tam giác trong $Oxy$.

---

## 1. Quy trình giải chuẩn cho các bài toán ứng dụng
- **Tính công cơ học:** Khi lực $\vec{F}$ không đổi làm vật dịch chuyển theo vectơ $\vec{d}$ hợp với $\vec{F}$ một góc $\alpha$:
  $$A = \vec{F} \cdot \vec{d} = |\vec{F}|\cdot |\vec{d}|\cdot \cos\alpha \quad \text{(đơn vị: Jun, ký hiệu J)}$$
- **Tìm điểm $M$ thuộc trục tọa độ thỏa điều kiện vuông góc:**
  + $M \in Ox \Rightarrow$ đặt **$M(x; 0)$**; $\quad M \in Oy \Rightarrow$ đặt **$M(0; y)$**.
  + $\triangle ABM$ vuông tại $M \Leftrightarrow \overrightarrow{MA} \cdot \overrightarrow{MB} = 0$ *(và $M, A, B$ không thẳng hàng)*.
- **Tìm $M$ trên đường thẳng để $MA^2 + MB^2$ nhỏ nhất:** Chèn trung điểm $I$ của $AB$ ($\overrightarrow{IA} + \overrightarrow{IB} = \vec{0}$):
  $$MA^2 + MB^2 = 2MI^2 + \frac{AB^2}{2}$$
  Do đó $MA^2 + MB^2$ nhỏ nhất khi và chỉ khi $MI$ nhỏ nhất (tức $M$ là **hình chiếu vuông góc** của trung điểm $I$ lên đường thẳng đó).
- **Tìm trực tâm $H(x_H; y_H)$ của $\triangle ABC$:** Giải hệ phương trình tích vô hướng bằng $0$ từ hai đường cao:
  $$\begin{cases} \overrightarrow{AH} \cdot \overrightarrow{BC} = 0 \\ \overrightarrow{BH} \cdot \overrightarrow{AC} = 0 \end{cases}$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Đặt nhầm tọa độ điểm nằm trên trục $Ox$ và trục $Oy$:** Đề cho $M \in Oy$ phải là $(0; y)$, nhiều bạn theo thói quen viết nhầm thành $(x; 0)$!
2. **Nhầm phương trình độ dài trong $MA^2 + MB^2$:** Quên mất hằng số $\dfrac{AB^2}{2}$ hoặc quên hệ số $2$ trước $MI^2$.
3. **Tính sai tọa độ vectơ khi giải hệ trực tâm $H$:** Viết $\overrightarrow{AH} = (x_A - x_H;\; y_A - y_H)$ không sai với phép $= 0$, nhưng rất dễ nhầm dấu hoặc nhầm cạnh đối diện ($\overrightarrow{AH}$ phải vuông góc với **$\overrightarrow{BC}$**, chứ không phải $\overrightarrow{AB}$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tính công cơ học)
Một người đẩy một chiếc xe hàng trên mặt phẳng nằm ngang đi một đoạn đường thẳng dài $15\text{ m}$ bằng một lực $\vec{F}$ không đổi có độ lớn $60\text{ N}$. Biết hướng của lực $\vec{F}$ hợp với hướng chuyển dời một góc $60^\circ$. Tính công cơ học $A$ do lực $\vec{F}$ sinh ra (đơn vị: Jun).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức công cơ học của lực $\vec{F}$ theo vectơ dịch chuyển $\vec{d}$:
  $$A = \vec{F} \cdot \vec{d} = |\vec{F}| \cdot |\vec{d}| \cdot \cos 60^\circ = 60 \cdot 15 \cdot \frac{1}{2} = 450\text{ (J)}$$
- **Đáp số:** `450`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy điểm thuộc trục $Oy$ & Tam giác vuông)
Trong mặt phẳng tọa độ $Oxy$, cho hai điểm $A(-5; 2)$ và $B(1; 6)$. Tìm **tổng các tung độ** của tất cả các điểm $M$ nằm trên trục **$Oy$** sao cho tam giác $ABM$ vuông tại $M$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì điểm $M$ nằm trên trục tung $Oy$ nên $M$ có tọa độ dạng $M(0; y)$.
- Ta có $\overrightarrow{MA} = (-5 - 0;\; 2 - y) = (-5;\; 2 - y)$ và $\overrightarrow{MB} = (1 - 0;\; 6 - y) = (1;\; 6 - y)$.
- Tam giác $ABM$ vuông tại $M$ khi và chỉ khi $\overrightarrow{MA} \cdot \overrightarrow{MB} = 0$ (và $M$ không trùng $A, B$, điều này hiển nhiên do $x_M = 0 \ne x_A, x_B$):
  $$(-5)\cdot 1 + (2 - y)(6 - y) = 0 \Leftrightarrow -5 + 12 - 8y + y^2 = 0 \Leftrightarrow y^2 - 8y + 7 = 0 \Leftrightarrow y = 1 \text{ hoặc } y = 7$$
- Có hai điểm thỏa mãn là $M_1(0; 1)$ và $M_2(0; 7)$. Tổng các tung độ là $1 + 7 = 8$.
- **Đáp số:** `8` *(Bẫy: đặt nhầm $M(x; 0) \in Ox$ sẽ giải ra phương trình $x^2 + 4x + 7 = 0$ vô nghiệm).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Cực trị độ dài đặt trạm trung chuyển)
Trên mặt phẳng tọa độ $Oxy$ (đơn vị: km), hai kho hàng đặt tại $A(1; 2)$ và $B(5; 4)$. Người ta dự định xây một trạm trung chuyển $M$ nằm dọc theo tuyến đường thẳng trùng với trục hoành $Ox$ sao cho biểu thức $T = MA^2 + MB^2$ đạt giá trị **nhỏ nhất**. Tính giá trị nhỏ nhất của $T$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- **Cách 1 (Dùng tích vô hướng chèn trung điểm):**
  + Gọi $I$ là trung điểm $AB \Rightarrow I\left(\dfrac{1 + 5}{2};\; \dfrac{2 + 4}{2}\right) = (3; 3)$, và $AB^2 = (5 - 1)^2 + (4 - 2)^2 = 20$.
  + Với mọi điểm $M$, vì $\overrightarrow{IA} + \overrightarrow{IB} = \vec{0}$ nên:
    $$MA^2 + MB^2 = (\overrightarrow{MI} + \overrightarrow{IA})^2 + (\overrightarrow{MI} + \overrightarrow{IB})^2 = 2MI^2 + IA^2 + IB^2 = 2MI^2 + \frac{AB^2}{2} = 2MI^2 + 10$$
  + Do $M \in Ox$ và $I(3; 3)$, độ dài $MI$ nhỏ nhất khi $M$ là hình chiếu của $I$ lên $Ox$, tức $M(3; 0)$, khi đó $MI_{\min} = 3$.
  + Suy ra $T_{\min} = 2\cdot 3^2 + 10 = 28$.
- **Cách 2 (Tọa độ trực tiếp):** Đặt $M(x; 0)$, tính $T = (x - 1)^2 + 4 + (x - 5)^2 + 16 = 2x^2 - 12x + 46 = 2(x - 3)^2 + 28 \ge 28$.
- **Đáp số:** `28`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm tọa độ trực tâm $H$)
Trong mặt phẳng tọa độ $Oxy$, cho tam giác $ABC$ có $A(0; 1)$, $B(1; 2)$ và $C(4; 3)$. Gọi $H(x_H; y_H)$ là trực tâm của tam giác $ABC$. Tính giá trị biểu thức $P = x_H + y_H$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tính tọa độ các vectơ cạnh đối diện:
  + $\overrightarrow{BC} = (4 - 1;\; 3 - 2) = (3; 1)$.
  + $\overrightarrow{AC} = (4 - 0;\; 3 - 1) = (4; 2)$.
- Gọi $H(x; y)$ là trực tâm $\triangle ABC$. Ta có $\overrightarrow{AH} = (x;\; y - 1)$ và $\overrightarrow{BH} = (x - 1;\; y - 2)$.
- Vì $AH \perp BC$ và $BH \perp AC$, ta lập hệ phương trình từ tích vô hướng bằng $0$:
  $$\begin{cases} \overrightarrow{AH} \cdot \overrightarrow{BC} = 0 \\ \overrightarrow{BH} \cdot \overrightarrow{AC} = 0 \end{cases} \Leftrightarrow \begin{cases} 3x + 1(y - 1) = 0 \\ 4(x - 1) + 2(y - 2) = 0 \end{cases} \Leftrightarrow \begin{cases} 3x + y = 1 \\ 2x + y = 4 \end{cases}$$
- Trừ vế theo vế hai phương trình: $x = -3$, suy ra $y = 4 - 2(-3) = 10$. Vậy $H(-3; 10)$.
- Do đó $P = x_H + y_H = -3 + 10 = 7$.
- **Đáp số:** `7` *(Bẫy: ghép nhầm $AH \perp AB$ thay vì $AH \perp BC$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 11 – Dạng 02: Ứng dụng Tích vô hướng (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có đặt đúng tọa độ điểm trên trục Ox (x; 0) hay Oy (0; y) không, có áp dụng đúng công thức chèn trung điểm vào MA^2 + MB^2 không, hay ở bài trực tâm H có ghép đúng cặp đường cao – cạnh đối diện không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm tâm đường tròn ngoại tiếp I (từ IA^2 = IB^2 = IC^2) hoặc tìm điểm M thuộc Ox sao cho MA^2 + MB^2 + MC^2 nhỏ nhất để tôi luyện tiếp.
```

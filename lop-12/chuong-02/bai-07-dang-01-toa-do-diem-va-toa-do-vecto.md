# 🔹 Bài 7 (Lớp 12) – Dạng 01: Tọa độ điểm, Tọa độ vectơ & Hai vectơ bằng nhau

> **Mục tiêu:** Đọc đúng tọa độ điểm và vectơ từ tổ hợp $(\vec{i};\; \vec{j};\; \vec{k})$ (không bị lừa khi đổi thứ tự hoặc khuyết thành phần), sử dụng thành thạo công thức $\overrightarrow{AB} = (x_B - x_A;\; y_B - y_A;\; z_B - z_A)$ và điều kiện hai vectơ bằng nhau để tìm đỉnh hình bình hành, điểm chia đoạn thẳng.

---

## 1. Bảng công thức chuẩn Tọa độ trong $Oxyz$

| Quy tắc | Công thức chuẩn | Lưu ý chống nhầm lẫn |
|---|---|---|
| **Tọa độ điểm $M$** | $\overrightarrow{OM} = x\vec{i} + y\vec{j} + z\vec{k} \Leftrightarrow M(x; y; z)$ | Luôn sắp lại đúng thứ tự **($\vec{i}$ trước, $\vec{j}$ giữa, $\vec{k}$ cuối)**; thành phần nào khuyết thì ghi **$0$**! |
| **Tọa độ vectơ $\overrightarrow{AB}$** | $\overrightarrow{AB} = (x_B - x_A;\; y_B - y_A;\; z_B - z_A)$ | Lấy **Điểm cuối $B$ trừ Điểm đầu $A$**! |
| **Hai vectơ bằng nhau** | $\vec{u} = \vec{v} \Leftrightarrow \begin{cases} x_u = x_v \\ y_u = y_v \\ z_u = z_v \end{cases}$ | • Hình bình hành **$ABCD$**: $\overrightarrow{AB} = \overrightarrow{DC}$ *(chú ý thứ tự đỉnh $D \rightarrow C$, không phải $C \rightarrow D$!)*. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Đọc thứ tự tọa độ theo đúng vị trí xuất hiện trong đề thay vì theo $\vec{i}, \vec{j}, \vec{k}$:** Ví dụ $\vec{u} = 3\vec{k} - 2\vec{i} + 5\vec{j}$ phải viết lại thành $-2\vec{i} + 5\vec{j} + 3\vec{k} \Rightarrow (-2; 5; 3)$, không phải $(3; -2; 5)$!
2. **Đảo dấu khi tìm tọa độ điểm $B$ từ $\overrightarrow{AB}$ và $A$:** Từ $\overrightarrow{AB} = B - A \Rightarrow B = A + \overrightarrow{AB}$ (còn muốn tìm $A$ thì $A = B - \overrightarrow{AB}$).
3. **Viết nhầm $\overrightarrow{AB} = \overrightarrow{CD}$ cho hình bình hành $ABCD$:** Nếu đọc vòng quanh $A \rightarrow B \rightarrow C \rightarrow D$ thì $\overrightarrow{AB}$ phải cùng hướng với **$\overrightarrow{DC}$**, chứ không phải $\overrightarrow{CD}$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Gài bẫy thứ tự và khuyết thành phần $\vec{i}, \vec{j}, \vec{k}$)
Trong không gian $Oxyz$, cho vectơ $\vec{u} = 3\vec{k} - 2\vec{i} + 5\vec{j}$ và điểm $M$ thỏa mãn $\overrightarrow{OM} = 4\vec{i} - 7\vec{k}$. Biết $\vec{u} = (a; b; c)$ và $M(x; y; z)$. Tính giá trị biểu thức $T = a + 2b - c + y$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Sắp xếp lại đúng thứ tự $(\vec{i};\; \vec{j};\; \vec{k})$ (thành phần nào thiếu đặt hệ số $0$):
  + $\vec{u} = -2\vec{i} + 5\vec{j} + 3\vec{k} \Rightarrow a = -2,\; b = 5,\; c = 3$.
  + $\overrightarrow{OM} = 4\vec{i} + 0\vec{j} - 7\vec{k} \Rightarrow M(4; 0; -7)$, nên $y = 0$.
- Thay vào biểu thức $T$:
  $$T = -2 + 2\cdot 5 - 3 + 0 = -2 + 10 - 3 = 5$$
- **Đáp số:** `5` *(Bẫy: đọc nhầm $a = 3,\; b = -2,\; c = 5$ và $y = -7$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Tìm tọa độ điểm cuối $B$ từ điểm đầu $A$ và vectơ $\overrightarrow{AB}$)
Trong không gian $Oxyz$, cho điểm $A(2; -3; 5)$ và vectơ $\overrightarrow{AB} = (-4; 6; -2)$. Gọi tọa độ điểm $B$ là $(x_B; y_B; z_B)$. Tính tổng $x_B + y_B + z_B$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Áp dụng công thức $\overrightarrow{AB} = (x_B - x_A;\; y_B - y_A;\; z_B - z_A) \Rightarrow B = A + \overrightarrow{AB}$:
  $$\begin{cases} x_B = x_A + (-4) = 2 - 4 = -2 \\ y_B = y_A + 6 = -3 + 6 = 3 \\ z_B = z_A + (-2) = 5 - 2 = 3 \end{cases} \Rightarrow B(-2; 3; 3)$$
- Vậy $x_B + y_B + z_B = -2 + 3 + 3 = 4$.
- **Đáp số:** `4`

</details>

---

### 🟠 Câu 3 (Mức 3 — Tìm đỉnh thứ tư của hình bình hành $ABCD$)
Trong không gian $Oxyz$, cho ba điểm $A(1; 2; -1)$, $B(3; -1; 2)$ và $C(4; 1; 5)$. Tìm tọa độ điểm $D(a; b; c)$ sao cho tứ giác $ABCD$ là hình bình hành, rồi tính tổng $a + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính tọa độ vectơ $\overrightarrow{AB} = (3 - 1;\; -1 - 2;\; 2 - (-1)) = (2; -3; 3)$.
- Tính tọa độ vectơ $\overrightarrow{DC} = (4 - a;\; 1 - b;\; 5 - c)$.
- Để $ABCD$ là hình bình hành thì $\overrightarrow{AB} = \overrightarrow{DC}$:
  $$\begin{cases} 4 - a = 2 \\ 1 - b = -3 \\ 5 - c = 3 \end{cases} \Leftrightarrow \begin{cases} a = 2 \\ b = 4 \\ c = 2 \end{cases} \Rightarrow D(2; 4; 2)$$
- Vậy $a + b + c = 2 + 4 + 2 = 8$.
- **Đáp số:** `8` *(Bẫy: đặt nhầm $\overrightarrow{AB} = \overrightarrow{CD}$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Điểm $M$ chia đoạn $AB$ theo tỉ lệ)
Trong không gian $Oxyz$, cho hai điểm $A(-1; 4; 2)$ và $B(5; -2; 8)$. Điểm $M(x; y; z)$ nằm trên **đoạn thẳng** $AB$ sao cho $MA = 2MB$. Tính giá trị biểu thức $x + 2y + 3z$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $M$ nằm **trên đoạn thẳng** $AB$ (ở giữa $A$ và $B$) và $MA = 2MB$ nên hai vectơ $\overrightarrow{AM}$ và $\overrightarrow{MB}$ cùng hướng và có độ dài thỏa $\overrightarrow{AM} = 2\overrightarrow{MB}$.
- Biểu diễn tọa độ:
  + $\overrightarrow{AM} = (x + 1;\; y - 4;\; z - 2)$
  + $\overrightarrow{MB} = (5 - x;\; -2 - y;\; 8 - z)$
- Từ $\overrightarrow{AM} = 2\overrightarrow{MB}$ ta giải từng tọa độ:
  $$\begin{cases} x + 1 = 2(5 - x) \Leftrightarrow 3x = 9 \Leftrightarrow x = 3 \\ y - 4 = 2(-2 - y) \Leftrightarrow 3y = 0 \Leftrightarrow y = 0 \\ z - 2 = 2(8 - z) \Leftrightarrow 3z = 18 \Leftrightarrow z = 6 \end{cases} \Rightarrow M(3; 0; 6)$$
- Vậy $x + 2y + 3z = 3 + 2\cdot 0 + 3\cdot 6 = 21$.
- **Đáp số:** `21`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 7 – Dạng 01: Tọa độ điểm & Vectơ (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có sắp xếp đúng thứ tự (i; j; k) chưa, ở Câu 3 có viết đúng chiều vectơ AB = DC cho hình bình hành ABCD không, và ở Câu 4 có đặt đúng hướng AM = 2 MB không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu bỏ chữ "đoạn thẳng" và thay bằng "đường thẳng AB" thì còn thêm một điểm M' nào khác thỏa MA = 2MB không và tọa độ là gì?
```

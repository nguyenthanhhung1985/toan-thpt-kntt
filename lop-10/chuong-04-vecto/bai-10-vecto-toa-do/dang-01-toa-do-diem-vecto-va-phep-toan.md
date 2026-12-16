# 🔹 Bài 10 – Dạng 01: Tọa độ điểm, tọa độ vectơ & Phép toán tọa độ

> **Mục tiêu:** Thành thạo biểu diễn tọa độ qua $\vec{i}, \vec{j}$, tính nhanh tọa độ $\overrightarrow{AB}$, trung điểm, trọng tâm, đỉnh thứ tư của hình bình hành và điều kiện cùng phương bằng tích chéo.

---

## 1. Bộ công thức tọa độ chuẩn cần nhớ
Cho $\vec{u} = (x_1; y_1)$, $\vec{v} = (x_2; y_2)$, số thực $k$ và các điểm $A(x_A; y_A)$, $B(x_B; y_B)$, $C(x_C; y_C)$:
- **Biểu diễn qua cặp vectơ đơn vị $\vec{i}, \vec{j}$:** $\vec{u} = x_1\vec{i} + y_1\vec{j} \Leftrightarrow \vec{u} = (x_1; y_1)$.
- **Phép toán vectơ:**
  + $\vec{u} \pm \vec{v} = (x_1 \pm x_2;\; y_1 \pm y_2)$
  + $k\vec{u} = (kx_1;\; ky_1)$
  + $\vec{u}$ và $\vec{v}$ **cùng phương** $\Leftrightarrow x_1y_2 - x_2y_1 = 0$ *(tích chéo bằng nhau)*.
- **Liên hệ điểm và vectơ:**
  + **Tọa độ $\overrightarrow{AB}$ (lấy Sau trừ Trước):** $\overrightarrow{AB} = (x_B - x_A;\; y_B - y_A)$.
  + **Trung điểm $I$ của $AB$:** $I\left(\dfrac{x_A + x_B}{2};\; \dfrac{y_A + y_B}{2}\right)$.
  + **Trọng tâm $G$ của $\triangle ABC$:** $G\left(\dfrac{x_A + x_B + x_C}{3};\; \dfrac{y_A + y_B + y_C}{3}\right)$.
- **Quy trình tìm đỉnh $D$ của hình bình hành $ABCD$:** Vẽ nháp đúng vòng đỉnh $A \to B \to C \to D$, dùng ngay **$\overrightarrow{AB} = \overrightarrow{DC}$** (hoặc $D = A + C - B$).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Tính ngược tọa độ $\overrightarrow{AB}$ thành $A - B$:** Luôn phải lấy **tọa độ điểm cuối trừ tọa độ điểm đầu** ($x_B - x_A;\; y_B - y_A$).
2. **Nhầm thứ tự $\vec{i}, \vec{j}$ khi đề viết đảo:** Ví dụ $\vec{a} = 3\vec{j} - 2\vec{i}$ thì tọa độ là **$(-2; 3)$**, không phải $(3; -2)$!
3. **Đặt nhầm chiều vectơ khi tìm đỉnh $D$ của hình bình hành $ABCD$:** Phải dùng **$\overrightarrow{AB} = \overrightarrow{DC}$** (không được viết $\overrightarrow{AB} = \overrightarrow{CD}$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Trong mặt phẳng tọa độ $Oxy$, cho hai vectơ $\vec{a} = (3; -2)$ và $\vec{b} = (-1; 4)$. Biết $\vec{u} = 2\vec{a} - \vec{b} = x\vec{i} + y\vec{j}$. Tính giá trị biểu thức $T = x + y$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính tọa độ $2\vec{a} = (2\cdot 3;\; 2\cdot (-2)) = (6; -4)$.
- Tính $\vec{u} = 2\vec{a} - \vec{b} = (6 - (-1);\; -4 - 4) = (7; -8)$.
- Suy ra $\vec{u} = 7\vec{i} - 8\vec{j}$, tức $x = 7$ và $y = -8$.
- Vậy $T = 7 + (-8) = -1$.
- **Đáp số:** `-1` *(Bẫy: trừ nhầm $6 - (-1)$ thành $6 - 1 = 5$ sẽ ra kết quả sai).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy thứ tự đỉnh hình bình hành $ABCD$)
Trong mặt phẳng tọa độ $Oxy$, cho ba điểm $A(1; -2)$, $B(4; 3)$ và $C(2; 7)$. Biết điểm $D(x_D; y_D)$ thỏa mãn tứ giác $ABCD$ là hình bình hành. Tính giá trị biểu thức $S = x_D + 2y_D$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tứ giác $ABCD$ là hình bình hành $\Leftrightarrow \overrightarrow{AB} = \overrightarrow{DC}$.
- Ta có $\overrightarrow{AB} = (4 - 1;\; 3 - (-2)) = (3; 5)$ và $\overrightarrow{DC} = (2 - x_D;\; 7 - y_D)$.
- Cho hai vectơ bằng nhau:
  $$\begin{cases} 2 - x_D = 3 \\ 7 - y_D = 5 \end{cases} \Leftrightarrow \begin{cases} x_D = -1 \\ y_D = 2 \end{cases}$$
- Vậy $S = x_D + 2y_D = -1 + 2\cdot 2 = 3$.
- **Đáp số:** `3` *(Bẫy: viết nhầm $\overrightarrow{AB} = \overrightarrow{CD}$ sẽ ra $D(5; 12)$ và tính sai thành `29`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Định vị thẳng hàng trên bản đồ tọa độ)
Trên một bản đồ quy hoạch gắn hệ trục tọa độ $Oxy$ (đơn vị: km), hai trạm phát sóng đã được đặt cố định tại $A(1; 2)$ và $B(3; 6)$. Kỹ sư cần lắp đặt trạm thứ ba tại $C(m; 10)$ sao cho ba trạm $A, B, C$ **thẳng hàng** để truyền tín hiệu trực tiếp. Tìm giá trị của tham số $m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính tọa độ hai vectơ $\overrightarrow{AB}$ và $\overrightarrow{AC}$:
  + $\overrightarrow{AB} = (3 - 1;\; 6 - 2) = (2; 4)$.
  + $\overrightarrow{AC} = (m - 1;\; 10 - 2) = (m - 1;\; 8)$.
- Ba điểm $A, B, C$ thẳng hàng $\Leftrightarrow \overrightarrow{AB}$ và $\overrightarrow{AC}$ cùng phương:
  $$2 \cdot 8 - 4 \cdot (m - 1) = 0 \Leftrightarrow 16 - 4m + 4 = 0 \Leftrightarrow 4m = 20 \Leftrightarrow m = 5$$
- **Đáp số:** `5`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm giao điểm bằng vectơ tọa độ)
Trong mặt phẳng tọa độ $Oxy$, cho tam giác $ABC$ với $A(1; 2)$, $B(8; 3)$ và $C(4; 11)$. Gọi $M$ là trung điểm của cạnh $BC$, điểm $N$ thuộc cạnh $AC$ sao cho $\overrightarrow{AN} = 2\overrightarrow{NC}$. Đường thẳng $AM$ cắt đường thẳng $BN$ tại điểm $K(x_K; y_K)$. Tính giá trị biểu thức $P = x_K + y_K$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tìm tọa độ điểm $M$ (trung điểm $BC$):
  $$M\left(\frac{8 + 4}{2};\; \frac{3 + 11}{2}\right) = (6; 7)$$
- Tìm tọa độ điểm $N(x_N; y_N)$ từ $\overrightarrow{AN} = 2\overrightarrow{NC}$:
  $$\begin{cases} x_N - 1 = 2(4 - x_N) \\ y_N - 2 = 2(11 - y_N) \end{cases} \Leftrightarrow \begin{cases} 3x_N = 9 \\ 3y_N = 24 \end{cases} \Leftrightarrow N(3; 8)$$
- Vì $K$ thuộc đường thẳng $AM$ nên tồn tại số thực $t$ sao cho $\overrightarrow{AK} = t\overrightarrow{AM}$.
  Ta có $\overrightarrow{AM} = (6 - 1;\; 7 - 2) = (5; 5) \Rightarrow \overrightarrow{AK} = (5t; 5t) \Rightarrow K(1 + 5t;\; 2 + 5t)$.
- Tính $\overrightarrow{BN} = (3 - 8;\; 8 - 3) = (-5; 5)$ và $\overrightarrow{BK} = (1 + 5t - 8;\; 2 + 5t - 3) = (5t - 7;\; 5t - 1)$.
- Vì $B, K, N$ thẳng hàng nên $\overrightarrow{BK}$ và $\overrightarrow{BN}$ cùng phương (tức tích chéo bằng $0$):
  $$(5t - 7)\cdot 5 - (5t - 1)\cdot (-5) = 0 \Leftrightarrow 5(5t - 7 + 5t - 1) = 0 \Leftrightarrow 10t - 8 = 0 \Leftrightarrow t = \frac{4}{5}$$
- Thay $t = \dfrac{4}{5}$ vào tọa độ $K$: $x_K = 1 + 5\cdot\dfrac{4}{5} = 5$, $y_K = 2 + 5\cdot\dfrac{4}{5} = 6 \Rightarrow K(5; 6)$.
- Vậy $P = x_K + y_K = 5 + 6 = 11$.
- **Đáp số:** `11` *(Bẫy: gán nhầm $N$ là trung điểm $AC$ hoặc giải sai phương trình $\overrightarrow{AN} = 2\overrightarrow{NC}$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 10 – Dạng 01: Tọa độ điểm, tọa độ vectơ & Phép toán (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay giúp tôi: tôi có tính nhầm vectơ AB = A - B thay vì B - A không, có đổi dấu sai khi trừ hai vectơ không, có viết ngược AB = CD trong hình bình hành ABCD không, hay có áp dụng đúng điều kiện cùng phương x1.y2 - x2.y1 = 0 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm tọa độ điểm chia đoạn thẳng hoặc đỉnh thứ tư của hình bình hành để tôi luyện tiếp.
```

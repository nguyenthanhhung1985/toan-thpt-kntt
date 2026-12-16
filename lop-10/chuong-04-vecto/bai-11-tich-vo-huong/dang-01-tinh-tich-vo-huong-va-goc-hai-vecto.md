# 🔹 Bài 11 – Dạng 01: Tính tích vô hướng, Góc hai vectơ & Điều kiện vuông góc

> **Mục tiêu:** Tính chính xác tích vô hướng bằng cả hình học lẫn tọa độ, xác định đúng góc giữa hai vectơ khi chưa chung gốc và vận dụng bình phương vô hướng để tính độ dài tổ hợp vectơ.

---

## 1. Bộ công thức nền tảng & Quy trình tính chuẩn
- **Định nghĩa hình học:** $\vec{a} \cdot \vec{b} = |\vec{a}|\cdot |\vec{b}|\cdot \cos(\vec{a}, \vec{b})$ *(với $0^\circ \le (\vec{a}, \vec{b}) \le 180^\circ$)*.
  + Đặc biệt: $\vec{a}^2 = |\vec{a}|^2$ *(bình phương vô hướng bằng bình phương độ dài)*.
- **Công thức tọa độ:** Cho $\vec{u} = (x_1; y_1)$ và $\vec{v} = (x_2; y_2)$:
  + **Tích vô hướng:** $\vec{u} \cdot \vec{v} = x_1x_2 + y_1y_2$ *(kết quả là **một số thực**, không phải vectơ!)*.
  + **Độ dài:** $|\vec{u}| = \sqrt{x_1^2 + y_1^2}$; $\quad AB = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2}$.
  + **Góc giữa hai vectơ ($\vec{u}, \vec{v} \ne \vec{0}$):**
    $$\cos(\vec{u}, \vec{v}) = \frac{x_1x_2 + y_1y_2}{\sqrt{x_1^2 + y_1^2}\sqrt{x_2^2 + y_2^2}}$$
  + **Điều kiện vuông góc:** $\vec{u} \perp \vec{v} \Leftrightarrow x_1x_2 + y_1y_2 = 0$.
- **Quy trình tính $|p\vec{a} + q\vec{b}|$ khi biết độ dài và góc:** Bình phương lên theo hằng đẳng thức $|\vec{w}|^2 = (p\vec{a} + q\vec{b})^2 = p^2|\vec{a}|^2 + 2pq(\vec{a}\cdot\vec{b}) + q^2|\vec{b}|^2$, rồi lấy căn bậc hai.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm góc giữa hai vectơ chưa chung gốc:** Trong tam giác đều $ABC$, góc giữa $\overrightarrow{AB}$ và $\overrightarrow{BC}$ **không phải $60^\circ$**, mà phải đưa về chung gốc (hoặc đổi $\overrightarrow{AB} = -\overrightarrow{BA}$) để thấy góc là **$180^\circ - 60^\circ = 120^\circ$**!
2. **Đặt nhầm dấu giá trị tuyệt đối `|...|` vào tử số của $\cos(\vec{u}, \vec{v})$:** Khác với góc giữa hai *đường thẳng* (luôn $\le 90^\circ$), góc giữa hai *vectơ* có thể là **góc tù** ($90^\circ < \alpha \le 180^\circ$) nên tử số $x_1x_2 + y_1y_2$ **giữ nguyên dấu âm**!
3. **Nhầm điều kiện cùng phương với điều kiện vuông góc:** Cùng phương là $x_1y_2 - x_2y_1 = 0$ (tích chéo), còn vuông góc là $x_1x_2 + y_1y_2 = 0$ (tổng tích hoành và tung).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Trong mặt phẳng tọa độ $Oxy$, cho hai vectơ $\vec{u} = (2; -5)$ và $\vec{v} = (m; 2)$. Tìm giá trị của tham số $m$ để hai vectơ $\vec{u}$ và $\vec{v}$ vuông góc với nhau.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Hai vectơ $\vec{u} = (2; -5)$ và $\vec{v} = (m; 2)$ vuông góc với nhau khi và chỉ khi tích vô hướng bằng $0$:
  $$\vec{u} \cdot \vec{v} = 0 \Leftrightarrow 2\cdot m + (-5)\cdot 2 = 0 \Leftrightarrow 2m - 10 = 0 \Leftrightarrow m = 5$$
- **Đáp số:** `5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy góc giữa hai vectơ chưa chung gốc)
Cho tam giác đều $ABC$ có cạnh bằng $4$. Tính tích vô hướng $\overrightarrow{AB} \cdot \overrightarrow{BC}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Chú ý hai vectơ $\overrightarrow{AB}$ và $\overrightarrow{BC}$ chưa chung điểm đầu. Ta đưa về cùng điểm đầu $B$ bằng cách đổi $\overrightarrow{AB} = -\overrightarrow{BA}$ (hoặc tịnh tiến $\overrightarrow{AB}$ về góc $B$):
  $$(\overrightarrow{AB}, \overrightarrow{BC}) = 180^\circ - (\overrightarrow{BA}, \overrightarrow{BC}) = 180^\circ - \widehat{ABC} = 180^\circ - 60^\circ = 120^\circ$$
- Áp dụng công thức định nghĩa tích vô hướng:
  $$\overrightarrow{AB} \cdot \overrightarrow{BC} = |\overrightarrow{AB}|\cdot |\overrightarrow{BC}|\cdot \cos 120^\circ = 4 \cdot 4 \cdot \left(-\frac{1}{2}\right) = -8$$
- **Đáp số:** `-8` *(Bẫy: lấy nhầm góc $60^\circ$ sẽ tính sai thành `8`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tính góc giữa hai vectơ chuyển động)
Trên mặt phẳng tọa độ $Oxy$ gắn hệ định vị, hai thiết bị tự hành chuyển động theo hai hướng ứng với hai vectơ $\vec{a} = (1; -2)$ và $\vec{b} = (-3; 1)$. Tính số đo góc giữa hai vectơ $\vec{a}$ và $\vec{b}$ (đơn vị: độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Áp dụng công thức tính góc giữa hai vectơ (**không** lấy trị tuyệt đối ở tử số):
  $$\cos(\vec{a}, \vec{b}) = \frac{\vec{a}\cdot \vec{b}}{|\vec{a}|\cdot |\vec{b}|} = \frac{1\cdot (-3) + (-2)\cdot 1}{\sqrt{1^2 + (-2)^2}\cdot \sqrt{(-3)^2 + 1^2}} = \frac{-5}{\sqrt{5}\cdot \sqrt{10}} = \frac{-5}{5\sqrt{2}} = -\frac{\sqrt{2}}{2}$$
- Vì $0^\circ \le (\vec{a}, \vec{b}) \le 180^\circ$ nên $(\vec{a}, \vec{b}) = 135^\circ$.
- **Đáp số:** `135` *(Bẫy: lấy nhầm trị tuyệt đối `|-5|` ở tử số sẽ ra góc nhọn `45`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Bình phương vô hướng)
Cho hai vectơ $\vec{a}$ và $\vec{b}$ thỏa mãn $|\vec{a}| = 4$, $|\vec{b}| = 5$ và góc giữa hai vectơ là $(\vec{a}, \vec{b}) = 120^\circ$. Tính độ dài của vectơ $\vec{w} = 2\vec{a} + 3\vec{b}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Trước hết tính tích vô hướng $\vec{a}\cdot \vec{b}$:
  $$\vec{a} \cdot \vec{b} = |\vec{a}|\cdot |\vec{b}|\cdot \cos 120^\circ = 4 \cdot 5 \cdot \left(-\frac{1}{2}\right) = -10$$
- Bình phương độ dài của vectơ $\vec{w} = 2\vec{a} + 3\vec{b}$:
  $$|\vec{w}|^2 = (2\vec{a} + 3\vec{b})^2 = 4\vec{a}^2 + 12(\vec{a}\cdot \vec{b}) + 9\vec{b}^2 = 4|\vec{a}|^2 + 12(\vec{a}\cdot \vec{b}) + 9|\vec{b}|^2$$
  $$= 4\cdot 4^2 + 12\cdot (-10) + 9\cdot 5^2 = 64 - 120 + 225 = 169$$
- Suy ra $|\vec{w}| = \sqrt{169} = 13$.
- **Đáp số:** `13`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 11 – Dạng 01: Tích vô hướng & Góc giữa hai vectơ (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có đưa hai vectơ về chung điểm đầu trước khi xác định góc không, có nhớ đúng rằng công thức góc giữa hai vectơ KHÔNG có trị tuyệt đối không, hay ở Câu 4 có khai triển đúng bình phương vô hướng không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính tích vô hướng trên hình thang/hình vuông hoặc tìm m để hai vectơ tổ hợp vuông góc để tôi luyện tiếp.
```

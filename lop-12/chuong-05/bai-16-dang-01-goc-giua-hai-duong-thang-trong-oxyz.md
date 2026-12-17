# 🔹 Bài 16 (Lớp 12) – Dạng 01: Góc giữa hai đường thẳng trong $Oxyz$ & Bài toán tham số

> **Mục tiêu:** Áp dụng chính xác công thức $\cos(d_1, d_2) = \dfrac{|\vec{u}_1 \cdot \vec{u}_2|}{|\vec{u}_1| \cdot |\vec{u}_2|}$ (luôn có **dấu giá trị tuyệt đối** ở tử số!), phân biệt sự khác nhau với góc giữa hai *vectơ* khi giải phương trình chứa tham số $m$.

---

## 1. Bảng công thức chuẩn Góc giữa hai đường thẳng

Cho $d_1$ có VTCP $\vec{u}_1 = (a_1; b_1; c_1)$ và $d_2$ có VTCP $\vec{u}_2 = (a_2; b_2; c_2)$:

| Khái niệm | Công thức chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Góc $(d_1, d_2)$** *($0^\circ \le \varphi \le 90^\circ$)* | $$\cos(d_1, d_2) = \frac{|\vec{u}_1 \cdot \vec{u}_2|}{|\vec{u}_1| \cdot |\vec{u}_2|} = \frac{|a_1 a_2 + b_1 b_2 + c_1 c_2|}{\sqrt{a_1^2+b_1^2+c_1^2}\cdot\sqrt{a_2^2+b_2^2+c_2^2}}$$ | **Tử số BẮT BUỘC có dấu trị tuyệt đối!** |
| **Tìm $m$ biết $(d_1, d_2) = \alpha$** | Bình phương hai vế:<br>$$(\vec{u}_1 \cdot \vec{u}_2)^2 = \cos^2\alpha \cdot |\vec{u}_1|^2 \cdot |\vec{u}_2|^2$$ | Vì có $|\vec{u}_1 \cdot \vec{u}_2|$ nên **KHÔNG** cần điều kiện $\vec{u}_1 \cdot \vec{u}_2 > 0$ (khác với góc $2$ vectơ!). |
| **Góc lớn nhất có thể** | $90^\circ$ ($\cos\varphi = 0$) | Đạt được khi $\vec{u}_1 \cdot \vec{u}_2 = 0$ ($d_1 \perp d_2$). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu trị tuyệt đối trên tử số:** Khi $\vec{u}_1 \cdot \vec{u}_2 < 0$, nếu quên trị tuyệt đối sẽ ra góc tù (ví dụ $120^\circ$) — vi phạm quy ước $0^\circ \le (d_1, d_2) \le 90^\circ$!
2. **Khi giải tìm $m$ để góc hai *đường thẳng* bằng $60^\circ$:** Đặt điều kiện tử dương rồi **loại nhầm** nghiệm làm tích vô hướng âm (chỉ loại khi đề hỏi góc giữa hai *vectơ*, còn giữa hai *đường thẳng* thì nhận cả hai!).
3. **Đọc nhầm tọa độ điểm đi qua thay cho tọa độ VTCP** khi đường thẳng cho ở dạng tham số.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Gài bẫy trị tuyệt đối $\cos(d_1, d_2)$)
Trong không gian $Oxyz$, cho hai đường thẳng:
$$d_1: \begin{cases} x = 1 + t \\ y = -2 + t \\ z = 3 \end{cases} \qquad\text{và}\qquad d_2: \begin{cases} x = 2 - s \\ y = 1 \\ z = 4 + s \end{cases}$$
Tính số đo góc giữa hai đường thẳng $d_1$ và $d_2$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Đọc VTCP (hệ số của $t$ và $s$): $\vec{u}_1 = (1; 1; 0)$ và $\vec{u}_2 = (-1; 0; 1)$.
- Áp dụng công thức (nhớ dấu giá trị tuyệt đối!):
  $$\cos(d_1, d_2) = \frac{|1\cdot (-1) + 1\cdot 0 + 0\cdot 1|}{\sqrt{1^2 + 1^2 + 0^2}\cdot \sqrt{(-1)^2 + 0^2 + 1^2}} = \frac{|-1|}{\sqrt{2}\cdot \sqrt{2}} = \frac{1}{2}$$
- Suy ra $(d_1, d_2) = 60^\circ$.
- **Đáp số:** `60` *(Bẫy: quên trị tuyệt đối ra $-\dfrac{1}{2} \Rightarrow 120^\circ$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Tính $\cos\varphi$ từ phương trình chính tắc)
Trong không gian $Oxyz$, cho hai đường thẳng $d: \dfrac{x - 2}{1} = \dfrac{y + 1}{1} = \dfrac{z - 3}{0}$ *(tức có VTCP $\vec{u}_d = (1; 1; 0)$ và đi qua $(2; -1; 3)$ — dạng tham số $\begin{cases} x = 2 + t \\ y = -1 + t \\ z = 3 \end{cases}$)* và $\Delta: \dfrac{x}{3} = \dfrac{y - 1}{4} = \dfrac{z + 2}{5}$. Gọi $\varphi$ là góc giữa $d$ và $\Delta$. Tính giá trị $\cos\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Hai VTCP là $\vec{u}_d = (1; 1; 0)$ (độ dài $\sqrt{2}$) và $\vec{u}_\Delta = (3; 4; 5)$ (độ dài $\sqrt{3^2 + 4^2 + 5^2} = \sqrt{50} = 5\sqrt{2}$).
- Tính $\cos\varphi$:
  $$\cos\varphi = \frac{|1\cdot 3 + 1\cdot 4 + 0\cdot 5|}{\sqrt{2}\cdot 5\sqrt{2}} = \frac{7}{10} = 0{,}7$$
- **Đáp số:** `0,7`

</details>

---

### 🟠 Câu 3 (Mức 3 — Tìm tham số $m$ biết $(d_1, d_2) = 60^\circ$)
Trong không gian $Oxyz$, cho hai đường thẳng:
$$d_1: \begin{cases} x = t \\ y = 1 + t \\ z = -2 \end{cases} \qquad\text{và}\qquad d_2: \begin{cases} x = 1 + s \\ y = 2 + ms \\ z = s \end{cases}$$
Tính **tổng** tất cả các giá trị thực của tham số $m$ để góc giữa hai đường thẳng $d_1$ và $d_2$ bằng $60^\circ$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Hai VTCP là $\vec{u}_1 = (1; 1; 0)$ và $\vec{u}_2 = (1; m; 1)$.
- Theo giả thiết $\cos(d_1, d_2) = \cos 60^\circ = \dfrac{1}{2}$:
  $$\frac{|1\cdot 1 + 1\cdot m + 0\cdot 1|}{\sqrt{1^2 + 1^2}\cdot \sqrt{1^2 + m^2 + 1^2}} = \frac{1}{2} \Leftrightarrow \frac{|1 + m|}{\sqrt{2}\cdot \sqrt{m^2 + 2}} = \frac{1}{2}$$
- Bình phương hai vế (với trị tuyệt đối $|1 + m|^2 = (1 + m)^2$, nhận mọi nghiệm làm $(1+m)$ âm hay dương!):
  $$4(1 + 2m + m^2) = 2(m^2 + 2) \Leftrightarrow 2m^2 + 8m = 0 \Leftrightarrow \left[\begin{array}{l} m = 0 \\ m = -4 \end{array}\right.$$
- Tổng các giá trị của $m$ là $0 + (-4) = -4$.
- **Đáp số:** `-4` *(Bẫy: loại nhầm $m = -4$ như bài toán góc hai vectơ!).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm tham số để góc giữa hai đường thẳng đạt lớn nhất)
Trong không gian $Oxyz$, cho đường thẳng $d: \dfrac{x}{1} = \dfrac{y}{1} = \dfrac{z}{1}$ và hai điểm $A(1; 0; 0),\; B(0; 2; m)$. Gọi $\Delta$ là đường thẳng đi qua $A$ và $B$. Tìm giá trị của tham số $m$ để góc giữa hai đường thẳng $d$ và $\Delta$ đạt **giá trị lớn nhất**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì góc giữa hai đường thẳng thỏa $0^\circ \le (d, \Delta) \le 90^\circ$, nên góc đạt giá trị lớn nhất bằng $90^\circ$ khi $d \perp \Delta$.
- Ta có $\vec{u}_d = (1; 1; 1)$ và $\vec{u}_\Delta = \overrightarrow{AB} = (-1; 2; m)$.
- Kiểm tra xem có tồn tại $m$ để $\vec{u}_d \cdot \overrightarrow{AB} = 0$ hay không:
  $$1\cdot (-1) + 1\cdot 2 + 1\cdot m = 0 \Leftrightarrow 1 + m = 0 \Leftrightarrow m = -1$$
- Vậy khi $m = -1$, hai đường thẳng vuông góc nhau và góc giữa chúng đạt giá trị lớn nhất bằng $90^\circ$.
- **Đáp số:** `-1`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 16 – Dạng 01: Góc giữa 2 đường thẳng Oxyz (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có dùng dấu giá trị tuyệt đối ở tử số để ra góc nhọn 60° không, và ở Câu 3 có nhận cả hai nghiệm m = 0 và m = -4 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: nếu ở Câu 3 đề hỏi "góc giữa hai vectơ chỉ phương u₁ và u₂ bằng 60°" (thay vì hai đường thẳng) thì có mấy giá trị m thỏa mãn?
```

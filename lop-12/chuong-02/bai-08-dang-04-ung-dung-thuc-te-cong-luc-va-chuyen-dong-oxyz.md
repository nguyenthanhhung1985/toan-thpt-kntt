# 🔹 Bài 8 (Lớp 12) – Dạng 04: Ứng dụng thực tế $Oxyz$ — Công cơ học, Góc bay & Chuyển động (`Bài 2.23, 2.24` SGK)

> **Mục tiêu:** Áp dụng biểu thức tọa độ của tích vô hướng và độ dài để giải trọn vẹn các bài toán thực tế trong SGK: tính **công cơ học** $A = \vec{F}\cdot \overrightarrow{AB}$, tính **góc nâng đường bay** so với mặt đất $(Oxy)$, góc giữa hai đường cáp/hướng bay và tìm **khoảng cách gần nhất giữa $2$ thiết bị bay chuyển động thẳng đều**.

---

## 1. Bảng công thức Ứng dụng thực tế trong Hệ tọa độ $Oxyz$

| Bài toán thực tế (SGK KNTT) | Công thức tọa độ chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Công cơ học** khi lực $\vec{F}$ dịch chuyển vật từ $A$ đến $B$ | $$A = \vec{F}\cdot \overrightarrow{AB} = F_x\Delta x + F_y\Delta y + F_z\Delta z$$ | Nhớ lấy $\overrightarrow{AB} = B - A$ chứ không lấy tọa độ của $B$! |
| **Góc nâng $\alpha$ của hướng bay $\vec{u}$ so với mặt đất $(Oxy)$** | Tính góc $(\vec{u}, \vec{k})$ với $\vec{k} = (0; 0; 1)$, rồi lấy **$\alpha = 90^\circ - (\vec{u}, \vec{k})$** | Tức **$\sin\alpha = \dfrac{|z_u|}{\sqrt{x_u^2 + y_u^2 + z_u^2}}$**! (Đừng nhầm sang $\cos\alpha$!). |
| **Khoảng cách giữa $2$ vật chuyển động đều** | $M_1(t) = A + t\vec{v}_1$;\quad $M_2(t) = B + t\vec{v}_2$ | Bình phương khoảng cách $d^2(t) = \left|\overrightarrow{M_1M_2}\right|^2$ là **tam thức bậc hai $at^2 + bt + c$**! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lấy nhầm $\cos\alpha$ thành $\sin\alpha$ khi tính góc nâng với mặt đất $(Oxy)$:** Tích vô hướng của $\vec{u}$ với trục đứng $\vec{k} = (0; 0; 1)$ cho ra côsin góc với **trục đứng $Oz$**, tức chính là **$\sin$ góc với mặt đất $(Oxy)$**!
2. **Khi tìm khoảng cách gần nhất $d_{\min}$ giữa $2$ thiết bị bay:** Tính ra thời điểm $t_{\min} = 3\text{ s}$ rồi điền luôn `3`, quên thay ngược vào tính độ dài $M_1M_2$ (hoặc quên lấy căn bậc hai của $d^2_{\min}$)!
3. **Ở bài toán tính góc giữa hai hướng đường thẳng $AB$ và $OC$:** Đừng quên dùng giá trị tuyệt đối $|\overrightarrow{AB}\cdot\overrightarrow{OC}|$ nếu đề hỏi góc giữa *hai đường thẳng* (nếu kết quả ra dương sẵn thì không đổi).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Tính công cơ học trong tọa độ $Oxyz$ — Bài 2.23 SGK)
Trong không gian $Oxyz$ (đơn vị trên mỗi trục là $1\text{ m}$), một vật nặng dịch chuyển thẳng từ điểm $A(1; 2; 0)$ đến điểm $B(4; 6; 2)$ dưới tác dụng của một lực không đổi có tọa độ $\vec{F} = (20; 15; -10)$ (đơn vị Newton). Tính công sinh ra bởi lực $\vec{F}$ trong quá trình dịch chuyển đó (đơn vị Joule).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Xác định vectơ độ dịch chuyển $\overrightarrow{AB}$:
  $$\overrightarrow{AB} = (4 - 1;\; 6 - 2;\; 2 - 0) = (3; 4; 2)$$
- Công sinh ra bởi lực $\vec{F}$ là tích vô hướng $\vec{F}\cdot \overrightarrow{AB}$:
  $$A = 20\cdot 3 + 15\cdot 4 + (-10)\cdot 2 = 60 + 60 - 20 = 100\text{ (J)}$$
- **Đáp số:** `100`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Gài bẫy tính góc nâng đường bay so với mặt đất $(Oxy)$)
Trong không gian $Oxyz$ (với mặt phẳng $(Oxy)$ là mặt đất nằm ngang và trục $Oz$ hướng thẳng đứng lên trời), một chiếc Flycam bay thẳng theo hướng của vectơ $\vec{u} = \left(1;\; \sqrt{3};\; 2\sqrt{3}\right)$. Tính góc nâng của đường bay so với mặt đất $(Oxy)$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Độ dài vectơ chỉ phương đường bay: $|\vec{u}| = \sqrt{1^2 + (\sqrt{3})^2 + (2\sqrt{3})^2} = \sqrt{1 + 3 + 12} = \sqrt{16} = 4$.
- Trục thẳng đứng $Oz$ có vectơ đơn vị $\vec{k} = (0; 0; 1)$ vuông góc với mặt đất $(Oxy)$.
- Côsin góc tạo bởi đường bay và trục thẳng đứng $Oz$ (cũng chính là $\sin\alpha$ với mặt đất $(Oxy)$) là:
  $$\sin\alpha = \cos(\vec{u}, \vec{k}) = \frac{|\vec{u}\cdot\vec{k}|}{|\vec{u}|\cdot|\vec{k}|} = \frac{2\sqrt{3}}{4 \cdot 1} = \frac{\sqrt{3}}{2}$$
- Suy ra góc nâng của đường bay so với mặt đất là $\alpha = 60^\circ$ *(vì góc với phương thẳng đứng $Oz$ là $30^\circ$)*.
- **Đáp số:** `60` *(Bẫy: tính ra $\cos(\vec{u}, \vec{k}) = \dfrac{\sqrt{3}}{2}$ rồi kết luận ngay góc `30`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Góc giữa hướng bay và tia radar — Bài 2.24 SGK)
Trong không gian $Oxyz$, một máy bay không người lái bay theo đường thẳng đi qua hai điểm $A(1; 2; 1)$ và $B(3; 4; 2)$, trong khi một trạm radar đặt tại gốc $O(0; 0; 0)$ chiếu chùm tia thẳng theo hướng qua điểm $C(2; -1; 2)$. Gọi $\alpha$ là góc giữa hai đường thẳng $AB$ và $OC$. Tính giá trị biểu thức $9\cos\alpha$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vectơ chỉ phương của hai đường thẳng:
  + $\overrightarrow{AB} = (3 - 1;\; 4 - 2;\; 2 - 1) = (2; 2; 1) \Rightarrow |\overrightarrow{AB}| = \sqrt{2^2 + 2^2 + 1^2} = 3$.
  + $\overrightarrow{OC} = (2; -1; 2) \Rightarrow |\overrightarrow{OC}| = \sqrt{2^2 + (-1)^2 + 2^2} = 3$.
- Tính côsin góc giữa hai đường thẳng $AB$ và $OC$:
  $$\cos\alpha = \frac{|\overrightarrow{AB}\cdot \overrightarrow{OC}|}{|\overrightarrow{AB}|\cdot |\overrightarrow{OC}|} = \frac{|2\cdot 2 + 2\cdot (-1) + 1\cdot 2|}{3 \cdot 3} = \frac{4}{9}$$
- Vậy $9\cos\alpha = 9 \cdot \dfrac{4}{9} = 4$.
- **Đáp số:** `4`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Khoảng cách ngắn nhất giữa $2$ Flycam chuyển động thẳng đều)
Trong không gian $Oxyz$ (đơn vị trên mỗi trục là $1\text{ m}$), cùng tại thời điểm $t = 0$:
- Chiếc Flycam thứ nhất xuất phát từ điểm $A(2; 18; 1)$ và bay thẳng đều với vectơ vận tốc $\vec{v}_1 = (4; -1; 5)$ ($\text{m/s}$).
- Chiếc Flycam thứ hai xuất phát từ điểm $B(8; 3; 6)$ và bay thẳng đều với vectơ vận tốc $\vec{v}_2 = (2; 3; 2)$ ($\text{m/s}$).
Tính **khoảng cách ngắn nhất** giữa hai chiếc Flycam trong suốt quá trình bay ($t \ge 0$, đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tại thời điểm $t$ giây ($t \ge 0$), vị trí của hai chiếc Flycam là:
  + $M_1(t) = A + t\vec{v}_1 = (2 + 4t;\; 18 - t;\; 1 + 5t)$.
  + $M_2(t) = B + t\vec{v}_2 = (8 + 2t;\; 3 + 3t;\; 6 + 2t)$.
- Vectơ khoảng cách giữa hai Flycam tại thời điểm $t$:
  $$\overrightarrow{M_2M_1} = (-6 + 2t;\; 15 - 4t;\; -5 + 3t)$$
- Bình phương khoảng cách $d^2(t) = \left|\overrightarrow{M_2M_1}\right|^2$:
  $$d^2(t) = (2t - 6)^2 + (-4t + 15)^2 + (3t - 5)^2$$
  $$= (4t^2 - 24t + 36) + (16t^2 - 120t + 225) + (9t^2 - 30t + 25) = 29t^2 - 174t + 286$$
- Hàm bậc hai $f(t) = 29t^2 - 174t + 286$ đạt giá trị nhỏ nhất tại đỉnh $t = -\dfrac{-174}{2\cdot 29} = 3\text{ (giây)} \ge 0$.
- Thay $t = 3$ vào $d^2(t)$ (hoặc thay vào $\overrightarrow{M_2M_1}(3) = (0; 3; 4)$):
  $$d_{\min} = \sqrt{0^2 + 3^2 + 4^2} = 5\text{ (m)}$$
- **Đáp số:** `5` *(Bẫy: dừng lại ở $t = 3$ hoặc quên lấy căn bậc hai ra $25$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 8 – Dạng 04: Thực tế Công, Góc & Chuyển động Oxyz (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có dùng đúng sin α = cos(u, k) cho góc với mặt đất (Oxy) không, và ở Câu 4 có thiết lập đúng tọa độ M₁(t), M₂(t) rồi lấy căn bậc hai của giá trị nhỏ nhất d²(t) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu hai chiếc Flycam vẫn giữ nguyên điểm xuất phát và vận tốc đó thì vào lúc t = 5 giây, khoảng cách giữa chúng bằng bao nhiêu mét (làm tròn đến hàng phần mười)?
```

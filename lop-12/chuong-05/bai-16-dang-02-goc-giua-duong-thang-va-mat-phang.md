# 🔹 Bài 16 (Lớp 12) – Dạng 02: Góc giữa đường thẳng & mặt phẳng ($\sin(\Delta, (P))$)

> **Mục tiêu:** Ghi nhớ tuyệt đối công thức **$\sin\big(\Delta, (P)\big) = \dfrac{|\vec{u}\cdot\vec{n}|}{|\vec{u}|\cdot|\vec{n}|}$** (dùng **$\sin$**, không phải $\cos$!), biết tìm tham số $m$ thỏa mãn góc đường – mặt và gắn trục tọa độ $Oxyz$ tính nhanh góc trong hình hộp.

---

## 1. Bảng công thức chuẩn Góc giữa Đường thẳng và Mặt phẳng

Cho đường thẳng $\Delta$ có VTCP $\vec{u} = (a; b; c)$ và mặt phẳng $(P)$ có VTPT $\vec{n} = (A; B; C)$:

| Khái niệm | Công thức chuẩn | Giải thích để không bao giờ nhầm $\sin$ với $\cos$ |
|---|---|---|
| **Góc $\alpha = \big(\Delta, (P)\big)$** *($0^\circ \le \alpha \le 90^\circ$)* | **$\sin\alpha = \dfrac{|\vec{u}\cdot \vec{n}|}{|\vec{u}|\cdot |\vec{n}|} = \dfrac{|Aa + Bb + Cc|}{\sqrt{a^2+b^2+c^2}\cdot\sqrt{A^2+B^2+C^2}}$** | Vì $\vec{n} \perp (P)$ nên góc $(\vec{u}, \vec{n})$ là góc phụ $(90^\circ - \alpha)$ $\Rightarrow \cos(90^\circ - \alpha) = \mathbf{\sin\alpha}$! |
| **Ghi nhớ nhanh** | • Đường – Đường: $\cos$<br>• Mặt – Mặt: $\cos$<br>• **Đường – Mặt: $\sin$!** | Chỉ có duy nhất cặp **khác loại (Đường – Mặt)** mới dùng hàm **$\sin$**! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Dùng nhầm hàm $\cos$ thay vì $\sin$:** Khi tính ra $\dfrac{|\vec{u}\cdot\vec{n}|}{|\vec{u}||\vec{n}|} = \dfrac{1}{2}$, rất nhiều bạn vội kết luận $60^\circ$ thay vì $\arcsin\left(\dfrac{1}{2}\right) = \mathbf{30^\circ}$!
2. **Quên đổi sang hàm $\sin$ trong phương trình tham số $m$:** Nếu đề cho góc $(\Delta, (P)) = 30^\circ$ thì vế phải là $\sin 30^\circ = \dfrac{1}{2}$, đừng thay nhầm thành $\cos 30^\circ = \dfrac{\sqrt{3}}{2}$.
3. **Ở bài toán gắn trục $Oxyz$:** Đọc sai tọa độ các điểm trên hình hộp chữ nhật hoặc tính sai VTPT mặt phẳng $(A'BD)$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tính $\sin(\Delta, (P))$)
Trong không gian $Oxyz$, cho đường thẳng $d: \begin{cases} x = 1 + t \\ y = -2 + t \\ z = 3 \end{cases}$ và mặt phẳng $(P): 4x + 5y + 3z - 7 = 0$. Gọi $\alpha$ là góc giữa đường thẳng $d$ và mặt phẳng $(P)$. Tính giá trị $\sin\alpha$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- VTCP của $d$ là $\vec{u} = (1; 1; 0)$ ($|\vec{u}| = \sqrt{2}$).
- VTPT của $(P)$ là $\vec{n} = (4; 5; 3)$ ($|\vec{n}| = \sqrt{4^2 + 5^2 + 3^2} = \sqrt{50} = 5\sqrt{2}$).
- Áp dụng công thức $\sin(\text{đường}, \text{mặt})$:
  $$\sin\alpha = \frac{|\vec{u}\cdot \vec{n}|}{|\vec{u}|\cdot |\vec{n}|} = \frac{|1\cdot 4 + 1\cdot 5 + 0\cdot 3|}{\sqrt{2}\cdot 5\sqrt{2}} = \frac{9}{10} = 0{,}9$$
- **Đáp số:** `0,9`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy $\sin\alpha = \dfrac{1}{2} \Rightarrow \alpha = 30^\circ$)
Trong không gian $Oxyz$, cho đường thẳng $\Delta: \dfrac{x - 1}{1} = \dfrac{y}{1} = \dfrac{z + 1}{\sqrt{6}}$ và mặt phẳng $(P): x + y + 3 = 0$. Tính số đo góc giữa đường thẳng $\Delta$ và mặt phẳng $(P)$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- VTCP của $\Delta$: $\vec{u} = (1; 1; \sqrt{6}) \Rightarrow |\vec{u}| = \sqrt{1 + 1 + 6} = \sqrt{8} = 2\sqrt{2}$.
- VTPT của $(P)$ (chú ý khuyết $z$ nên cao độ bằng $0$): $\vec{n} = (1; 1; 0) \Rightarrow |\vec{n}| = \sqrt{2}$.
- Áp dụng công thức **$\sin$** cho góc giữa đường thẳng và mặt phẳng:
  $$\sin\big(\Delta, (P)\big) = \frac{|1\cdot 1 + 1\cdot 1 + \sqrt{6}\cdot 0|}{2\sqrt{2}\cdot \sqrt{2}} = \frac{2}{4} = \frac{1}{2}$$
- Suy ra $\big(\Delta, (P)\big) = 30^\circ$.
- **Đáp số:** `30` *(Bẫy: dùng nhầm $\cos$ ra `60`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Tìm tham số $m$ thỏa mãn góc $(\Delta, (P)) = 45^\circ$)
Trong không gian $Oxyz$, cho đường thẳng $\Delta: \begin{cases} x = 1 + t \\ y = -2 + t \\ z = mt \end{cases}$ và mặt phẳng $(P): 2x + y + 2z - 5 = 0$. Tính **tổng** tất cả các giá trị thực của tham số $m$ để góc giữa đường thẳng $\Delta$ và mặt phẳng $(P)$ bằng $45^\circ$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- VTCP của $\Delta$: $\vec{u} = (1; 1; m)$;\qquad VTPT của $(P)$: $\vec{n} = (2; 1; 2)$ ($|\vec{n}| = 3$).
- Áp dụng $\sin 45^\circ = \dfrac{\sqrt{2}}{2}$:
  $$\frac{|1\cdot 2 + 1\cdot 1 + m\cdot 2|}{\sqrt{1^2 + 1^2 + m^2}\cdot 3} = \frac{\sqrt{2}}{2} \Leftrightarrow \frac{|3 + 2m|}{3\sqrt{m^2 + 2}} = \frac{1}{\sqrt{2}}$$
- Bình phương hai vế:
  $$2(3 + 2m)^2 = 9(m^2 + 2) \Leftrightarrow 2(4m^2 + 12m + 9) = 9m^2 + 18 \Leftrightarrow 8m^2 + 24m + 18 = 9m^2 + 18$$
  $$\Leftrightarrow m^2 - 24m = 0 \Leftrightarrow \left[\begin{array}{l} m = 0 \\ m = 24 \end{array}\right.$$
- Tổng các giá trị của $m$ là $0 + 24 = 24$.
- **Đáp số:** `24`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Gắn trục $Oxyz$ tính góc giữa $AM$ và $(A'BD)$ trong hình hộp chữ nhật)
Cho hình hộp chữ nhật $ABCD.A'B'C'D'$ có $AB = 2,\; AD = 4$ và $AA' = 4$. Gọi $M$ là trung điểm của cạnh bên $BB'$. Sử dụng hệ trục tọa độ $Oxyz$, tính số đo góc giữa đường thẳng $AM$ và mặt phẳng $(A'BD)$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Chọn hệ trục $Oxyz$ với gốc $O \equiv A$, các tia $Ox \equiv AB,\; Oy \equiv AD,\; Oz \equiv AA'$.
- Tọa độ các điểm liên quan: $A(0;0;0)$, $B(2;0;0)$, $D(0;4;0)$, $A'(0;0;4)$, $B'(2;0;4)$.
- Vì $M$ là trung điểm $BB'$ nên $M(2; 0; 2) \Rightarrow$ VTCP của $AM$ là $\overrightarrow{AM} = (2; 0; 2)$ (hoặc rút gọn $\vec{u} = (1; 0; 1)$, $|\vec{u}| = \sqrt{2}$).
- Mặt phẳng $(A'BD)$ qua $B(2;0;0),\; D(0;4;0),\; A'(0;0;4)$ có phương trình đoạn chắn:
  $$\frac{x}{2} + \frac{y}{4} + \frac{z}{4} = 1 \Leftrightarrow 2x + y + z - 4 = 0 \Rightarrow \vec{n} = (2; 1; 1)\quad (|\vec{n}| = \sqrt{6})$$
- Tính $\sin$ góc giữa đường thẳng $AM$ và $(A'BD)$:
  $$\sin\big(AM, (A'BD)\big) = \frac{|1\cdot 2 + 0\cdot 1 + 1\cdot 1|}{\sqrt{2}\cdot \sqrt{6}} = \frac{3}{2\sqrt{3}} = \frac{\sqrt{3}}{2}$$
- Suy ra góc giữa $AM$ và $(A'BD)$ bằng $60^\circ$.
- **Đáp số:** `60`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 16 – Dạng 02: Góc giữa đường thẳng & mặt phẳng (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1, 2 tôi có dùng đúng hàm sin (thay vì cos) khi tính góc giữa đường và mặt không, và ở Câu 4 có lập đúng phương trình đoạn chắn mặt phẳng (A'BD) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: nếu ở Câu 2 đề đổi dấu tọa độ mặt phẳng thành (P): x + y + 2z + 3 = 0 thì sin góc giữa Δ và (P) bằng bao nhiêu?
```

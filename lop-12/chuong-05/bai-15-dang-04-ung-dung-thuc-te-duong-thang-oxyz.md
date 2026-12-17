# 🔹 Bài 15 (Lớp 12) – Dạng 04: Ứng dụng thực tế Đường thẳng trong $Oxyz$ (`Bài 5.18, 5.19` SGK)

> **Mục tiêu:** Mô hình hóa các đường chuyển động thẳng thực tế trong không gian $Oxyz$ (tia laser, máy bay cất cánh, hai tuyến đường bay kiểm tra phân tầng hay va chạm, khoảng cách từ trạm radar tới đường bay thẳng) bằng phương trình đường thẳng và công thức khoảng cách $d(M, d)$.

---

## 1. Bảng công thức Ứng dụng thực tế Đường thẳng $Oxyz$

| Bài toán thực tế (SGK KNTT) | Cách xử lý bằng tọa độ $Oxyz$ | Công thức hay dùng |
|---|---|---|
| **Tia laser / Đạn bắn thẳng chạm sàn $(Oxy)$** | Viết PT tham số $d$, cho $z = 0$ tìm $t$ $\Rightarrow$ tọa độ điểm chạm. | Khoảng cách tới $O$: $OB = \sqrt{x_B^2 + y_B^2}$. |
| **Máy bay cất cánh đạt độ cao $H$** (`Bài 5.18`) | Cho $z(t) = H$ tìm thời gian/tham số $t$, rồi tính độ dài $\left\|t\vec{u}\right\|$. | Quãng đường bay $AM = |t|\cdot |\vec{u}|$. |
| **Hai đường bay cắt nhau / va chạm** (`Bài 5.19`) | Giải hệ $d_1(t) = d_2(s)$ tìm giao điểm $I$. | Chú ý: **cắt quỹ đạo** ($t \ne s$) khác với **va chạm cùng lúc** ($t = s$)! |
| **Khoảng cách từ trạm radar $M$ tới đường bay $d(M_0, \vec{u})$** | $$d(M, d) = \frac{\left|\left[\overrightarrow{M_0 M},\; \vec{u}\right]\right|}{|\vec{u}|}$$ | Hoặc tìm hình chiếu $H \in d$ bằng $\overrightarrow{MH}\cdot\vec{u} = 0$ rồi tính $MH$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm công thức khoảng cách $d(M, d)$ với khoảng cách tới mặt phẳng:** Tới đường thẳng phải lấy **tích có hướng** $\left|\left[\overrightarrow{M_0 M},\; \vec{u}\right]\right|$ chia cho $|\vec{u}|$ (chứ không phải tích vô hướng!).
2. **Đọc nhầm câu hỏi "độ cao đạt được" với "quãng đường bay thẳng":** Độ cao là tọa độ $z$, còn quãng đường bay thẳng là độ dài đoạn $AM = |t|\cdot |\vec{u}|$.
3. **Khi tính tích có hướng $\left[\overrightarrow{M_0 M},\; \vec{u}\right]$:** Sai dấu ở thành phần ở giữa làm sai toàn bộ độ dài vectơ!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Tia laser chiếu chạm mặt sàn $(Oxy)$)
Trong không gian $Oxyz$ (đơn vị mét, với mặt sàn phẳng nằm ngang là $(Oxy): z = 0$), một tia laser được chiếu thẳng từ nguồn phát đặt tại điểm $A(1; 0; 6)$ theo hướng vectơ $\vec{u} = (1; 2; -3)$. Tia laser chạm mặt sàn tại điểm $B$. Tính khoảng cách từ điểm $B$ đến gốc tọa độ $O$ (đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Phương trình tham số của tia laser đi qua $A(1; 0; 6)$ có VTCP $\vec{u} = (1; 2; -3)$:
  $$\begin{cases} x = 1 + t \\ y = 2t \\ z = 6 - 3t \end{cases}$$
- Điểm chạm sàn $B \in (Oxy)$ ứng với $z = 0 \Leftrightarrow 6 - 3t = 0 \Leftrightarrow t = 2$.
- Thay $t = 2$ được $B(3; 4; 0)$.
- Khoảng cách từ $B$ đến gốc tọa độ $O(0; 0; 0)$ là:
  $$OB = \sqrt{3^2 + 4^2 + 0^2} = 5\text{ (m)}$$
- **Đáp số:** `5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Quãng đường cất cánh của máy bay — Bài 5.18 SGK)
Trong không gian $Oxyz$ (đơn vị $\text{km}$, với $(Oxy)$ là mặt đất nằm ngang), một chiếc máy bay cất cánh từ điểm $A(1; 2; 0)$ và bay thẳng lên theo hướng của vectơ $\vec{u} = (12; 4; 3)$. Hỏi khi máy bay đạt độ cao $6\text{ km}$ so với mặt đất thì nó đã bay được quãng đường thẳng dài bao nhiêu $\text{km}$ kể từ $A$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đường bay của máy bay có phương trình tham số:
  $$\begin{cases} x = 1 + 12t \\ y = 2 + 4t \\ z = 3t \end{cases}\quad (t \ge 0)$$
- Khi máy bay đạt độ cao $6\text{ km}$: $z = 6 \Leftrightarrow 3t = 6 \Leftrightarrow t = 2$.
- Khi đó vectơ độ dịch chuyển từ $A$ đến vị trí $M$ là $\overrightarrow{AM} = 2\vec{u} = (24; 8; 6)$.
- Độ dài quãng đường máy bay đã bay được là:
  $$AM = \sqrt{24^2 + 8^2 + 6^2} = 2\sqrt{12^2 + 4^2 + 3^2} = 2\sqrt{144 + 16 + 9} = 2\sqrt{169} = 26\text{ (km)}$$
- **Đáp số:** `26`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Hai tuyến đường bay cắt nhau — Bài 5.19 SGK)
Trong không gian $Oxyz$ (đơn vị $\text{km}$), hai tuyến đường bay thẳng của hai máy bay được mô hình hóa bởi:
- Tuyến $d_1$: $\begin{cases} x = 1 + 2t \\ y = 3 - t \\ z = 2 + t \end{cases}$ \qquad và \qquad Tuyến $d_2$: $\begin{cases} x = 5 - s \\ y = 1 + 2s \\ z = 4 - s \end{cases}$
Biết hai tuyến đường bay này cắt nhau tại một điểm $I(a; b; c)$. Tính tổng $a + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Giải hệ tìm giao điểm của $d_1$ và $d_2$ từ $2$ phương trình $x, y$:
  $$\begin{cases} 1 + 2t = 5 - s \\ 3 - t = 1 + 2s \end{cases} \Leftrightarrow \begin{cases} 2t + s = 4 \\ t + 2s = 2 \end{cases} \Leftrightarrow \begin{cases} t = 2 \\ s = 0 \end{cases}$$
- Thay $t = 2,\; s = 0$ vào phương trình $z$: $2 + 2 = 4 - 0 = 4$ (khớp đúng!).
- Thay $t = 2$ vào $d_1$ được tọa độ giao điểm là $I(5; 1; 4)$.
- Tổng $a + b + c = 5 + 1 + 4 = 10$.
- **Đáp số:** `10`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Khoảng cách ngắn nhất từ trạm radar đến đường bay thẳng)
Trong không gian $Oxyz$ (đơn vị $\text{km}$), một trạm radar đặt tại điểm $M(5; -1; 4)$. Một chiếc máy bay bay dọc theo đường thẳng $d: \dfrac{x - 1}{2} = \dfrac{y + 1}{1} = \dfrac{z - 2}{2}$. Tính khoảng cách ngắn nhất từ trạm radar $M$ đến đường bay $d$ (đơn vị $\text{km}$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đường thẳng $d$ đi qua điểm $M_0(1; -1; 2)$ và có VTCP $\vec{u} = (2; 1; 2)$ (độ dài $|\vec{u}| = \sqrt{2^2 + 1^2 + 2^2} = 3$).
- Tính vectơ $\overrightarrow{M_0 M} = (5 - 1;\; -1 - (-1);\; 4 - 2) = (4; 0; 2)$.
- Tính tích có hướng $\left[\overrightarrow{M_0 M},\; \vec{u}\right]$:
  + Hoành độ: $0\cdot 2 - 2\cdot 1 = -2$.
  + Tung độ: $2\cdot 2 - 4\cdot 2 = -4$.
  + Cao độ: $4\cdot 1 - 0\cdot 2 = 4$.
  $\Rightarrow \left[\overrightarrow{M_0 M},\; \vec{u}\right] = (-2; -4; 4)$, có độ dài $\sqrt{(-2)^2 + (-4)^2 + 4^2} = \sqrt{36} = 6$.
- Khoảng cách từ trạm radar $M$ đến đường bay $d$ là:
  $$d(M, d) = \frac{\left|\left[\overrightarrow{M_0 M},\; \vec{u}\right]\right|}{|\vec{u}|} = \frac{6}{3} = 2\text{ (km)}$$
- **Đáp số:** `2`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 15 – Dạng 04: Thực tế Đường thẳng Oxyz (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có tính đúng quãng đường bay AM (cạnh huyền) thay vì chỉ tìm cao độ z không, và ở Câu 4 có sử dụng đúng công thức khoảng cách bằng tích có hướng |[M₀M, u]| / |u| không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, giả sử t và s chính là thời gian (giờ) sau lúc xuất phát của hai máy bay thì tại giao điểm I(5; 1; 4) hai máy bay có va chạm nhau không và vì sao?
```

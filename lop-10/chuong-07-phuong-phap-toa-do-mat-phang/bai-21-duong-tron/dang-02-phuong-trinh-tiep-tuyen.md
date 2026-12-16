# 🔹 Bài 21 – Dạng 02: Phương trình tiếp tuyến của đường tròn

> **Mục tiêu:** Viết thành thạo tiếp tuyến tại một điểm thuộc đường tròn, tiếp tuyến song song/vuông góc với đường thẳng cho trước và tiếp tuyến kẻ từ một điểm ngoài đường tròn (không bao giờ làm mất tiếp tuyến thẳng đứng!).

---

## 1. Quy trình chuẩn cho $3$ dạng bài toán tiếp tuyến
Cho đường tròn $(C)$ có tâm $I(a; b)$ và bán kính $R$:
- **Loại 1 — Tiếp tuyến tại điểm $M_0(x_0; y_0)$ thuộc $(C)$:**
  + Tiếp tuyến đi qua $M_0(x_0; y_0)$ và nhận $\overrightarrow{IM_0} = (x_0 - a;\; y_0 - b)$ làm **VTPT**:
    $$(x_0 - a)(x - x_0) + (y_0 - b)(y - y_0) = 0$$
- **Loại 2 — Tiếp tuyến song song (hoặc vuông góc) với đường thẳng $\Delta: Ax + By + C = 0$:**
  + Đặt phương trình tiếp tuyến $d$ theo VTPT đã biết:
    - Nếu $d \parallel \Delta$: $d$ có dạng **$Ax + By + m = 0$** (với **$m \ne C$**!).
    - Nếu $d \perp \Delta$: $d$ có dạng **$Bx - Ay + m = 0$**.
  + Giải điều kiện tiếp xúc **$d(I, d) = R$** để tìm ra $2$ giá trị $m$ (nhớ kiểm tra điều kiện $m \ne C$ nếu song song!).
- **Loại 3 — Tiếp tuyến kẻ từ điểm $A(x_A; y_A)$ nằm ngoài $(C)$:**
  + Đặt VTPT của $d$ là $\vec{n} = (\alpha; \beta)$ ($\alpha^2 + \beta^2 > 0$). Phương trình $d: \alpha(x - x_A) + \beta(y - y_A) = 0$.
  + Giải phương trình $d(I, d) = R$ (bình phương hai vế được phương trình bậc hai đẳng cấp theo $\alpha, \beta$).
  + **Tính độ dài đoạn tiếp tuyến $AT$** ($T$ là tiếp điểm): Dùng ngay Pythagore trong $\triangle IAT$ vuông tại $T$: **$AT = \sqrt{IA^2 - R^2}$**.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm dấu tâm $I(a; b)$ trước khi thay vào điều kiện tiếp xúc $d(I, d) = R$:** Ví dụ đường tròn $(x + 1)^2 + (y - 2)^2 = 25$ có tâm là $(-1; 2)$ chứ không phải $(1; -2)$!
2. **Chỉ lấy $1$ nghiệm từ phương trình giá trị tuyệt đối $|c - 11| = 25$:** Luôn phải tách đủ $2$ trường hợp $c - 11 = 25$ và $c - 11 = -25$ (vì một đường tròn luôn có $2$ tiếp tuyến song song cùng một phương!).
3. **Làm mất tiếp tuyến thẳng đứng ($x = x_A$) khi kẻ từ điểm ngoài $A$:** Nếu đặt đường thẳng theo hệ số góc $y = k(x - x_A) + y_A$ (hay vội chia bỏ $\beta$ ở $\beta(7\beta - 24\alpha) = 0$) sẽ bỏ sót nghiệm $\beta = 0$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tiếp tuyến tại điểm)
Cho đường tròn $(C): x^2 + y^2 - 6x + 4y - 12 = 0$ và điểm $M(7; 1)$ thuộc $(C)$. Phương trình tiếp tuyến của $(C)$ tại điểm $M$ có dạng $4x + by + c = 0$. Tính giá trị biểu thức $T = b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Từ phương trình $(C)$, tìm tâm $I\left(\dfrac{-6}{-2};\; \dfrac{4}{-2}\right) = (3; -2)$.
- Kiểm tra $M(7; 1) \in (C)$: $7^2 + 1^2 - 6\cdot 7 + 4\cdot 1 - 12 = 49 + 1 - 42 + 4 - 12 = 0$ (đúng).
- Tiếp tuyến tại $M(7; 1)$ nhận $\overrightarrow{IM} = (7 - 3;\; 1 - (-2)) = (4; 3)$ làm VTPT, nên có phương trình:
  $$4(x - 7) + 3(y - 1) = 0 \Leftrightarrow 4x + 3y - 31 = 0$$
- Đối chiếu với $4x + by + c = 0$, ta có $b = 3$ và $c = -31$. Vậy $T = 3 + (-31) = -28$.
- **Đáp số:** `-28`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy đủ 2 tiếp tuyến song song & dấu tâm $I$)
Cho đường tròn $(C): (x + 1)^2 + (y - 2)^2 = 25$. Có hai tiếp tuyến của $(C)$ song song với đường thẳng $\Delta: 3x - 4y + 1 = 0$, lần lượt có phương trình là $3x - 4y + c_1 = 0$ và $3x - 4y + c_2 = 0$. Tính tổng $c_1 + c_2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đường tròn $(C)$ có tâm $I(-1; 2)$ và bán kính $R = \sqrt{25} = 5$.
- Vì tiếp tuyến $d$ song song với $\Delta: 3x - 4y + 1 = 0$ nên $d$ có dạng:
  $$3x - 4y + c = 0 \quad (c \ne 1)$$
- Điều kiện tiếp xúc $d(I, d) = R$:
  $$\frac{|3\cdot (-1) - 4\cdot 2 + c|}{\sqrt{3^2 + (-4)^2}} = 5 \Leftrightarrow \frac{|c - 11|}{5} = 5 \Leftrightarrow |c - 11| = 25$$
- Giải phương trình trị tuyệt đối được hai giá trị:
  + $c - 11 = 25 \Leftrightarrow c = 36$ (thỏa $c \ne 1$).
  + $c - 11 = -25 \Leftrightarrow c = -14$ (thỏa $c \ne 1$).
- Tổng cần tìm là $c_1 + c_2 = 36 + (-14) = 22$.
- **Đáp số:** `22` *(Bẫy: đổi nhầm tâm thành $I(1; -2)$ sẽ ra `-22`; chỉ giải 1 nhánh $c - 11 = 25$ sẽ ra `36`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tính độ dài đoạn tiếp tuyến tới vùng tròn)
Trên bản đồ tọa độ $Oxy$ (đơn vị: km), một khu bảo tồn thiên nhiên có ranh giới là đường tròn $(C): (x - 1)^2 + (y - 2)^2 = 4$. Từ trạm quan sát đặt tại $A(5; 4)$ nằm bên ngoài khu bảo tồn, người ta mở một tuyến đường thẳng đi qua $A$ và tiếp xúc với đường tròn ranh giới $(C)$ tại điểm $T$. Tính độ dài đoạn đường $AT$ (đơn vị: km).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Đường tròn $(C)$ có tâm $I(1; 2)$ và bán kính $R = \sqrt{4} = 2\text{ (km)}$.
- Tính khoảng cách bình phương từ trạm $A(5; 4)$ đến tâm $I(1; 2)$:
  $$IA^2 = (5 - 1)^2 + (4 - 2)^2 = 16 + 4 = 20$$
- Vì $AT$ là tiếp tuyến của $(C)$ tại tiếp điểm $T$ nên $IT \perp AT$ (tam giác $IAT$ vuông tại $T$, với $IT = R = 2$).
- Áp dụng định lí Pythagore trong $\triangle IAT$:
  $$AT = \sqrt{IA^2 - IT^2} = \sqrt{20 - 2^2} = \sqrt{16} = 4\text{ (km)}$$
- **Đáp số:** `4`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tiếp tuyến kẻ từ điểm ngoài $(C)$)
Trong mặt phẳng tọa độ $Oxy$, cho đường tròn $(C): (x - 4)^2 + (y - 1)^2 = 9$ và điểm $A(1; 5)$ nằm ngoài $(C)$. Từ $A$ kẻ được hai tiếp tuyến tới $(C)$: một tiếp tuyến song song với trục tung $Oy$, và tiếp tuyến còn lại có phương trình tổng quát dạng $7x + by + c = 0$. Tính giá trị biểu thức $S = b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đường tròn $(C)$ có tâm $I(4; 1)$ và bán kính $R = \sqrt{9} = 3$.
- Gọi $\vec{n} = (\alpha; \beta)$ ($\alpha^2 + \beta^2 > 0$) là VTPT của tiếp tuyến $d$ đi qua $A(1; 5)$. Phương trình $d$ là:
  $$\alpha(x - 1) + \beta(y - 5) = 0 \Leftrightarrow \alpha x + \beta y - \alpha - 5\beta = 0$$
- Điều kiện tiếp xúc $d(I, d) = R$:
  $$\frac{|4\alpha + 1\cdot\beta - \alpha - 5\beta|}{\sqrt{\alpha^2 + \beta^2}} = 3 \Leftrightarrow |3\alpha - 4\beta| = 3\sqrt{\alpha^2 + \beta^2}$$
- Bình phương hai vế:
  $$9\alpha^2 - 24\alpha\beta + 16\beta^2 = 9\alpha^2 + 9\beta^2 \Leftrightarrow 7\beta^2 - 24\alpha\beta = 0 \Leftrightarrow \beta(7\beta - 24\alpha) = 0$$
- Xét hai trường hợp:
  + $\beta = 0$: chọn $\alpha = 1 \Rightarrow d_1: x - 1 = 0$ (đây chính là tiếp tuyến song song trục tung $Oy$).
  + $7\beta - 24\alpha = 0 \Leftrightarrow 7\beta = 24\alpha$: chọn $\alpha = 7,\; \beta = 24$, suy ra phương trình tiếp tuyến còn lại là:
    $$7(x - 1) + 24(y - 5) = 0 \Leftrightarrow 7x + 24y - 127 = 0$$
- Đối chiếu với $7x + by + c = 0$, ta có $b = 24$ và $c = -127$. Vậy $S = 24 + (-127) = -103$.
- **Đáp số:** `-103`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 21 – Dạng 02: Phương trình tiếp tuyến của đường tròn (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có đọc đúng dấu tọa độ tâm I(a; b) không, có lấy đủ 2 nhánh dấu trị tuyệt đối khi giải d(I, d) = R không, hay ở Câu 4 có giữ nguyên nhánh β = 0 (tiếp tuyến thẳng đứng) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán viết tiếp tuyến vuông góc với đường thẳng Δ cho trước để tôi luyện tiếp.
```

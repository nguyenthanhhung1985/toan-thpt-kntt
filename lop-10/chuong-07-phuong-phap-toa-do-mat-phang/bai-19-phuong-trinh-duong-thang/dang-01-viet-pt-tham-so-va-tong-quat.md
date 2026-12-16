# 🔹 Bài 19 – Dạng 01: Viết phương trình tham số, tổng quát & đoạn chắn

> **Mục tiêu:** Chuyển đổi linh hoạt giữa vectơ chỉ phương (VTCP) và vectơ pháp tuyến (VTPT), viết đúng phương trình đường cao, trung trực, phương trình chuyển động thẳng đều theo tham số $t$ và phương trình đoạn chắn.

---

## 1. Bộ công thức & Quy trình lập phương trình đường thẳng
Để lập phương trình đường thẳng $\Delta$:
- **Bước 1 (Tìm $1$ điểm đi qua $M_0(x_0; y_0)$ và $1$ vectơ định hướng):**
  + **VTCP** $\vec{u} = (u_1; u_2) \ne \vec{0}$: có giá song song hoặc trùng $\Delta$.
  + **VTPT** $\vec{n} = (a; b) \ne \vec{0}$: có giá vuông góc với $\Delta$.
  + **Chuyển đổi nhanh $\vec{u} \leftrightarrow \vec{n}$:** Từ $\vec{u} = (u_1; u_2)$ $\longrightarrow$ chọn $\vec{n} = (u_2; -u_1)$ hoặc $\vec{n} = (-u_2; u_1)$ *(đảo vị trí rồi đổi dấu **đúng 1 thành phần**)*.
- **Bước 2 (Lập phương trình theo đúng dạng):**
  + **Phương trình tham số** (biết $M_0$ và VTCP $\vec{u}$):
    $$\begin{cases} x = x_0 + u_1 t \\ y = y_0 + u_2 t \end{cases} \quad (t \in \mathbb{R})$$
  + **Phương trình tổng quát** (biết $M_0$ và VTPT $\vec{n} = (a; b)$):
    $$a(x - x_0) + b(y - y_0) = 0 \Leftrightarrow ax + by + c = 0$$
  + **Phương trình đoạn chắn** (biết $\Delta$ cắt $Ox$ tại $A(a; 0)$ và $Oy$ tại $B(0; b)$ với $a, b \ne 0$):
    $$\frac{x}{a} + \frac{y}{b} = 1$$
- **Bước 3 (Phân biệt 3 đường trong tam giác $ABC$):**
  + **Đường cao** hạ từ $A$: đi qua **$A$**, nhận $\overrightarrow{BC}$ làm **VTPT**.
  + **Đường trung trực** của đoạn $BC$: đi qua **trung điểm $M$ của $BC$**, nhận $\overrightarrow{BC}$ làm **VTPT**.
  + **Đường trung tuyến** từ $A$: đi qua **$A$** và **trung điểm $M$ của $BC$** ($\overrightarrow{AM}$ là **VTCP**).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lấy nhầm VTCP lắp thẳng làm VTPT vào phương trình tổng quát:** Biết đường thẳng qua $2$ điểm $A, B$ thì $\overrightarrow{AB}$ chỉ là **VTCP**, phải đổi sang VTPT rồi mới viết $a(x - x_0) + b(y - y_0) = 0$!
2. **Đổi sai dấu khi chuyển $\vec{u} = (u_1; u_2) \to \vec{n}$:** Nếu đổi dấu cả hai thành phần hoặc giữ nguyên dấu cả hai thành phần thì $\vec{u} \cdot \vec{n} \ne 0$ (kiểm tra nhẩm nhanh: luôn phải có $\vec{u} \cdot \vec{n} = 0$!).
3. **Nhầm lẫn đường cao với đường trung trực:** Đường cao từ $A$ đi qua đỉnh $A$ (không đi qua trung điểm $BC$); đường trung trực của $BC$ đi qua trung điểm $BC$ (không nhất thiết qua $A$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Trong mặt phẳng tọa độ $Oxy$, cho đường thẳng $d$ đi qua điểm $M(-2; 3)$ và có vectơ chỉ phương $\vec{u} = (5; -2)$. Phương trình tổng quát của $d$ có dạng $2x + by + c = 0$. Tính giá trị biểu thức $T = b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì $d$ có VTCP $\vec{u} = (5; -2)$, ta đổi sang VTPT là $\vec{n} = (2; 5)$ *(kiểm tra nhanh: $\vec{u} \cdot \vec{n} = 5\cdot 2 + (-2)\cdot 5 = 0$, đúng!)*.
- Phương trình tổng quát của $d$ đi qua $M(-2; 3)$ là:
  $$2(x - (-2)) + 5(y - 3) = 0 \Leftrightarrow 2(x + 2) + 5(y - 3) = 0 \Leftrightarrow 2x + 5y - 11 = 0$$
- Đối chiếu với dạng $2x + by + c = 0$, ta có $b = 5$ và $c = -11$.
- Vậy $T = 5 + (-11) = -6$.
- **Đáp số:** `-6` *(Bẫy: đổi nhầm VTPT thành $(2; -5)$ sẽ ra sai thành `-24`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy đường cao trong tam giác)
Trong mặt phẳng tọa độ $Oxy$, cho tam giác $ABC$ với $A(1; -2)$, $B(4; 3)$ và $C(-2; 5)$. Đường cao hạ từ đỉnh $A$ của tam giác $ABC$ có phương trình tổng quát là $3x + by + c = 0$. Tính giá trị biểu thức $S = b + 2c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đường cao $AH$ hạ từ đỉnh $A$ vuông góc với cạnh $BC$, nên nhận $\overrightarrow{BC}$ làm **VTPT**:
  $$\overrightarrow{BC} = (-2 - 4;\; 5 - 3) = (-6; 2)$$
- Rút gọn chia cho $-2$, ta chọn VTPT cùng phương là $\vec{n} = (3; -1)$.
- Đường cao $AH$ đi qua đỉnh $A(1; -2)$ và có VTPT $\vec{n} = (3; -1)$ nên có phương trình:
  $$3(x - 1) - 1(y + 2) = 0 \Leftrightarrow 3x - y - 5 = 0$$
- Đối chiếu với $3x + by + c = 0$, ta được $b = -1$ và $c = -5$.
- Vậy $S = b + 2c = -1 + 2\cdot (-5) = -11$.
- **Đáp số:** `-11` *(Bẫy: dùng nhầm $\overrightarrow{BC}$ làm VTCP hoặc viết đường thẳng đi qua trung điểm của $BC$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Chuyển động thẳng đều theo phương trình tham số)
Trên một vùng biển gắn hệ trục tọa độ $Oxy$ (đơn vị: km), một tàu cá xuất phát từ cảng $A(2; 5)$ vào lúc $t = 0$ (giờ) và chạy thẳng đều theo hướng vectơ vận tốc $\vec{v} = (6; -8)$ (km/giờ). Hỏi vào thời điểm $t$ bằng bao nhiêu giờ ($t > 0$), tàu cá sẽ đi qua tuyến đường biển có phương trình $2x + y - 21 = 0$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vị trí của tàu cá chuyển động thẳng đều tại thời điểm $t$ (giờ) được mô tả bởi phương trình tham số (qua $A(2; 5)$ với VTCP $\vec{v} = (6; -8)$):
  $$\begin{cases} x = 2 + 6t \\ y = 5 - 8t \end{cases} \quad (t \ge 0)$$
- Tàu đi qua tuyến đường $2x + y - 21 = 0$ khi tọa độ $(x; y)$ của tàu thỏa mãn phương trình đường thẳng này:
  $$2(2 + 6t) + (5 - 8t) - 21 = 0 \Leftrightarrow 4 + 12t + 5 - 8t - 21 = 0 \Leftrightarrow 4t - 12 = 0 \Leftrightarrow t = 3\text{ (giờ)}$$
  *(Khi đó tàu ở tọa độ $(20; -19)$).*
- **Đáp số:** `3`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Phương trình đoạn chắn & Cực trị diện tích)
Trong mặt phẳng tọa độ $Oxy$, viết phương trình đường thẳng $\Delta$ đi qua điểm $M(2; 3)$ và cắt hai tia $Ox, Oy$ lần lượt tại hai điểm phân biệt $A, B$ (khác gốc $O$) sao cho **diện tích tam giác $OAB$ đạt giá trị nhỏ nhất**. Biết phương trình tổng quát của $\Delta$ có dạng $3x + by + c = 0$, tính giá trị biểu thức $P = b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $\Delta$ cắt hai **tia** $Ox, Oy$ tại $A, B$ khác $O$ nên $A(a; 0)$ và $B(0; b_0)$ với $a > 0,\; b_0 > 0$.
- Phương trình đường thẳng $\Delta$ theo đoạn chắn là:
  $$\frac{x}{a} + \frac{y}{b_0} = 1$$
- Do $M(2; 3) \in \Delta$ nên $\dfrac{2}{a} + \dfrac{3}{b_0} = 1$.
- Áp dụng bất đẳng thức Cauchy (AM-GM) cho hai số dương $\dfrac{2}{a}$ và $\dfrac{3}{b_0}$:
  $$1 = \frac{2}{a} + \frac{3}{b_0} \ge 2\sqrt{\frac{6}{ab_0}} \Leftrightarrow \sqrt{\frac{6}{ab_0}} \le \frac{1}{2} \Leftrightarrow \frac{6}{ab_0} \le \frac{1}{4} \Leftrightarrow ab_0 \ge 24$$
- Diện tích tam giác vuông $OAB$ là $S_{\triangle OAB} = \dfrac{1}{2}OA\cdot OB = \dfrac{1}{2}ab_0 \ge \dfrac{1}{2}\cdot 24 = 12$.
- Dấu `=` xảy ra (diện tích nhỏ nhất bằng $12$) khi và chỉ khi:
  $$\frac{2}{a} = \frac{3}{b_0} = \frac{1}{2} \Leftrightarrow \begin{cases} a = 4 \\ b_0 = 6 \end{cases}$$
  *(Lưu ý: khi đó $M(2; 3)$ chính là trung điểm của đoạn $AB$).*
- Thay $a = 4, b_0 = 6$ vào phương trình đoạn chắn:
  $$\frac{x}{4} + \frac{y}{6} = 1 \Leftrightarrow 3x + 2y - 12 = 0$$
- Đối chiếu với $3x + by + c = 0$, ta có $b = 2$ và $c = -12$. Vậy $P = 2 + (-12) = -10$.
- **Đáp số:** `-10`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 19 – Dạng 01: Phương trình tham số, tổng quát & đoạn chắn (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay giúp tôi: tôi có phân biệt đúng VTCP và VTPT không, có nhớ kiểm tra điều kiện u · n = 0 sau khi chuyển đổi không, hay ở Câu 4 có thiết lập đúng phương trình đoạn chắn x/a + y/b = 1 và điều kiện dấu "=" AM-GM không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán viết phương trình đường trung trực của đoạn thẳng hoặc chuyển từ phương trình tham số sang phương trình tổng quát để tôi luyện tiếp.
```

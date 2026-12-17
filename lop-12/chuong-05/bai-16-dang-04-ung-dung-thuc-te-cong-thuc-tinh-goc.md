# 🔹 Bài 16 (Lớp 12) – Dạng 04: Ứng dụng thực tế Công thức tính góc (`Bài 5.23 – 5.25` SGK)

> **Mục tiêu:** Mô hình hóa các tình huống kỹ thuật – kiến trúc – hàng không trong SGK Kết nối tri thức (`Bài 5.23 – 5.25`) sang tọa độ $Oxyz$ để tính **góc nâng đường bay khi cất cánh**, **góc tạo bởi hai mái nhà dốc**, **góc giữa tuyến cáp treo và sườn núi**, và **góc giữa hai mặt bên của mái kính Kim tự tháp**.

---

## 1. Bảng chuyển hóa mô hình thực tế Tính góc $Oxyz$

| Bài toán thực tế (SGK KNTT) | Chọn hàm lượng giác chuẩn | Gắn hệ trục thông minh |
|---|---|---|
| **Góc nâng máy bay $AB$** với mặt đất $(Oxy)$ (`Bài 5.23`) | $\sin\alpha = \dfrac{|z_B - z_A|}{AB}$ | Vì $(Oxy)$ có $\vec{k} = (0; 0; 1)$ $\Rightarrow$ đường với mặt dùng **$\sin$**! |
| **Góc giữa hai mặt mái nhà $(P)$ và $(Q)$** (`Bài 5.24`) | $\cos\varphi = \dfrac{|\vec{n}_P \cdot \vec{n}_Q|}{|\vec{n}_P|\cdot|\vec{n}_Q|}$ | Hai mặt dùng **$\cos$**. |
| **Góc giữa tuyến cáp treo $AB$ và sườn núi phẳng $(P)$** | $\sin\alpha = \dfrac{|\overrightarrow{AB} \cdot \vec{n}_P|}{|\overrightarrow{AB}|\cdot|\vec{n}_P|}$ | Đường với mặt dùng **$\sin$**! |
| **Mái kính chóp tứ giác đều $S.ABCD$** (`Bài 5.25`) | Đặt gốc $O$ tại tâm đáy, trục $Ox \parallel AB,\; Oy \parallel AD$ | Mặt $(SAB)$ và $(SBC)$ lập tức thành phương trình đoạn chắn $2$ biến! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lẫn lộn $\sin$ và $\cos$** giữa bài toán *cáp treo – sườn núi* (Đường – Mặt $\to \sin$) và bài toán *hai mái nhà* (Mặt – Mặt $\to \cos$).
2. **Đặt nhầm hướng trục $Ox, Oy$ dọc theo đường chéo ở bài toán mái kính chóp tứ giác đều** khiến phải giải tích có hướng dài dòng thay vì đặt song song cạnh đáy $AB, AD$.
3. **Tính sai tọa độ vectơ chỉ phương $\overrightarrow{AB}$** khi máy bay hoặc cáp treo xuất phát từ điểm $A \ne O$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Góc nâng máy bay khi cất cánh — Bài 5.23 SGK)
Trong không gian $Oxyz$ (với mặt phẳng $(Oxy)$ là mặt đất phẳng nằm ngang), một chiếc máy bay cất cánh từ điểm $A(1; 2; 0)$ và bay thẳng qua điểm $B(4;\; 2 + 3\sqrt{3};\; 2\sqrt{3})$. Tính góc nâng đường bay của chiếc máy bay đó so với mặt đất (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vectơ chỉ phương của đường bay là $\overrightarrow{AB} = (3;\; 3\sqrt{3};\; 2\sqrt{3})$.
- Độ dài $\left|\overrightarrow{AB}\right| = \sqrt{3^2 + (3\sqrt{3})^2 + (2\sqrt{3})^2} = \sqrt{9 + 27 + 12} = \sqrt{48} = 4\sqrt{3}$.
- Mặt đất $(Oxy)$ có VTPT $\vec{k} = (0; 0; 1)$. Áp dụng công thức $\sin$ (đường với mặt):
  $$\sin\alpha = \frac{|\overrightarrow{AB}\cdot \vec{k}|}{|\overrightarrow{AB}|\cdot |\vec{k}|} = \frac{2\sqrt{3}}{4\sqrt{3} \cdot 1} = \frac{1}{2}$$
- Suy ra góc nâng của đường bay so với mặt đất là $\alpha = 30^\circ$.
- **Đáp số:** `30`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Góc giữa hai mặt mái nhà nghiêng — Bài 5.24 SGK)
Hai mặt phẳng chứa hai mái nhà giao nhau được mô hình hóa trong không gian $Oxyz$ bởi $(P): x + 2y + 2z - 10 = 0$ và $(Q): x - 2y + 2z + 4 = 0$. Gọi $\varphi$ là góc giữa hai mặt mái nhà $(P)$ và $(Q)$. Tính giá trị biểu thức $9\cos\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Hai VTPT là $\vec{n}_P = (1; 2; 2)$ ($|\vec{n}_P| = 3$) và $\vec{n}_Q = (1; -2; 2)$ ($|\vec{n}_Q| = 3$).
- Áp dụng công thức $\cos$ góc giữa hai mặt phẳng:
  $$\cos\varphi = \frac{|1\cdot 1 + 2\cdot (-2) + 2\cdot 2|}{3 \cdot 3} = \frac{|1 - 4 + 4|}{9} = \frac{1}{9}$$
- Vậy $9\cos\varphi = 9 \cdot \dfrac{1}{9} = 1$.
- **Đáp số:** `1`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Góc giữa tuyến cáp treo và sườn núi phẳng)
Trong không gian $Oxyz$ (đơn vị mét), một sườn núi phẳng được mô tả bởi mặt phẳng $(P): x + 2y + 2z - 12 = 0$. Một tuyến cáp treo chạy thẳng từ trạm $A(1; 0; 3)$ đến trạm $B(3; 1; 5)$. Gọi $\alpha$ là góc tạo bởi tuyến cáp treo $AB$ và mặt phẳng sườn núi $(P)$. Tính giá trị biểu thức $9\sin\alpha$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tuyến cáp treo $AB$ có VTCP $\overrightarrow{AB} = (2; 1; 2)$, độ dài $|\overrightarrow{AB}| = \sqrt{2^2 + 1^2 + 2^2} = 3$.
- Sườn núi $(P)$ có VTPT $\vec{n}_P = (1; 2; 2)$, độ dài $|\vec{n}_P| = 3$.
- Áp dụng công thức $\sin$ góc giữa đường thẳng $AB$ và mặt phẳng $(P)$:
  $$\sin\alpha = \frac{|\overrightarrow{AB}\cdot \vec{n}_P|}{|\overrightarrow{AB}|\cdot |\vec{n}_P|} = \frac{|2\cdot 1 + 1\cdot 2 + 2\cdot 2|}{3 \cdot 3} = \frac{8}{9}$$
- Vậy $9\sin\alpha = 9 \cdot \dfrac{8}{9} = 8$.
- **Đáp số:** `8`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Gắn trục $Oxyz$ tính góc hai mặt bên Kim tự tháp kính — Bài 5.25)
Một mái kính trang trí có dạng hình chóp tứ giác đều $S.ABCD$ với cạnh đáy $AB = 6\text{ m}$ và chiều cao $SO = 3\text{ m}$. Chọn hệ trục tọa độ $Oxyz$ có gốc $O$ là tâm của đáy $ABCD$, trục $Ox$ song song với $AB$, trục $Oy$ song song với $AD$ và tia $Oz$ trùng với tia $OS$. Dùng phương pháp tọa độ $Oxyz$, tính số đo góc giữa hai mặt bên kề nhau $(SAB)$ và $(SBC)$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Theo cách chọn trục $Ox \parallel AB,\; Oy \parallel AD$ và tâm $O$ là tâm hình vuông cạnh $6$:
  + Cạnh $AB$ nằm dọc đường $y = -3$, cạnh $BC$ nằm dọc đường $x = 3$, còn đỉnh $S(0; 0; 3)$.
- Lập nhanh phương trình hai mặt bên (theo đoạn chắn $2$ biến!):
  + Mặt $(SAB)$ song song $Ox$ (khuyết $x$), cắt $Oy$ tại $-3$ và $Oz$ tại $3$:
    $$\frac{y}{-3} + \frac{z}{3} = 1 \Leftrightarrow -y + z - 3 = 0 \Rightarrow \vec{n}_1 = (0; -1; 1)$$
  + Mặt $(SBC)$ song song $Oy$ (khuyết $y$), cắt $Ox$ tại $3$ và $Oz$ tại $3$:
    $$\frac{x}{3} + \frac{z}{3} = 1 \Leftrightarrow x + z - 3 = 0 \Rightarrow \vec{n}_2 = (1; 0; 1)$$
- Tính góc giữa $(SAB)$ và $(SBC)$:
  $$\cos\big((SAB), (SBC)\big) = \frac{|0\cdot 1 + (-1)\cdot 0 + 1\cdot 1|}{\sqrt{2}\cdot \sqrt{2}} = \frac{1}{2}$$
- Suy ra góc giữa hai mặt bên kề nhau bằng $60^\circ$.
- **Đáp số:** `60`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 16 – Dạng 04: Thực tế Công thức tính góc (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1, 3 tôi có dùng đúng hàm sin (góc đường với mặt) và ở Câu 2 dùng đúng hàm cos (góc mặt với mặt) không, và ở Câu 4 có thiết lập đúng phương trình đoạn chắn 2 biến cho (SAB) và (SBC) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: so sánh cách giải Câu 4 bằng hệ trục tọa độ Oxyz với cách dựng trực tiếp đường cao AH ⊥ SB của hình học không gian cổ điển, cách nào ít bước suy luận hơn?
```

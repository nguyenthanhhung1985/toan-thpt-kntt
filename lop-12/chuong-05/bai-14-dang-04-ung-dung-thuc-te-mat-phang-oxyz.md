# 🔹 Bài 14 (Lớp 12) – Dạng 04: Ứng dụng thực tế Phương trình mặt phẳng (`Bài 5.9, 5.10` SGK)

> **Mục tiêu:** Vận dụng phương trình mặt phẳng trong $Oxyz$ để giải quyết các bài toán thực tế SGK Kết nối tri thức (`Bài 5.9, 5.10`): tính **góc nghiêng mái nhà** so với mặt đất, tính **khoảng cách an toàn từ Flycam đến sườn núi phẳng**, tìm **chiều cao trụ đỡ tấm kính đồng phẳng**, và dùng phương pháp tọa độ tính khoảng cách trong khối đa diện kiến trúc.

---

## 1. Bảng công thức Ứng dụng thực tế Mặt phẳng $Oxyz$

| Mô hình thực tế (SGK KNTT) | Công thức tọa độ chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Góc nghiêng của mái nhà $(P)$** so với mặt đất $(Oxy)$ | $\cos\varphi = \dfrac{|\vec{n}_P \cdot \vec{k}|}{|\vec{n}_P|\cdot |\vec{k}|} = \dfrac{|C|}{\sqrt{A^2 + B^2 + C^2}}$ | Không giống đường thẳng ($90^\circ - \alpha$), góc giữa **hai mặt phẳng** dùng trực tiếp **$\cos\varphi$** của hai VTPT! |
| **Khoảng cách từ Flycam $M$ tới sườn núi phẳng $(P)$** | $d(M, (P)) = \dfrac{|Ax_M + By_M + Cz_M + D|}{\sqrt{A^2 + B^2 + C^2}}$ | Kết quả cùng đơn vị độ dài của hệ trục $Oxyz$. |
| **Kiểm tra $4$ điểm neo đồng phẳng** của tấm kính | Lập PT mặt phẳng qua $3$ điểm $A, B, C$, rồi thay tọa độ điểm thứ $4$ vào PT vừa lập. | Tìm ngay cao độ $h$ của trụ đỡ thẳng đứng $D(x_D; y_D; h)$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm $\cos$ thành $\sin$ khi tính góc giữa mái nhà $(P)$ và mặt đất $(Oxy)$:** Với *đường thẳng* và mặt đất mới dùng $\sin$; còn giữa **mặt phẳng $(P)$ và mặt đất $(Oxy)$** phải dùng trực tiếp **$\cos\varphi = \frac{|C|}{\sqrt{A^2 + B^2 + C^2}}$**!
2. **Khi tìm chiều cao trụ đỡ thứ $4$ của tấm kính:** Viết sai tọa độ $1$ trong $3$ điểm neo hoặc tính nhầm tích có hướng VTPT.
3. **Ở bài toán khối chóp kiến trúc $S.ABCD$ gắn trục $Oxyz$:** Quên chia đôi tọa độ khi tìm trung điểm $M$ của cạnh $SC$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Góc nghiêng mái nhà so với mặt đất — Bài 5.9 SGK)
Trong không gian $Oxyz$ (với mặt phẳng $(Oxy)$ là mặt đất nằm ngang), một mái nhà phẳng có phương trình $x + \sqrt{3}y + 2\sqrt{3}z - 12 = 0$. Tính góc nghiêng của mái nhà đó so với mặt đất nằm ngang (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Mặt phẳng mái nhà có VTPT $\vec{n}_P = \left(1;\; \sqrt{3};\; 2\sqrt{3}\right)$, mặt đất $(Oxy)$ ($z = 0$) có VTPT $\vec{k} = (0; 0; 1)$.
- Gọi $\varphi$ là góc giữa hai mặt phẳng $(P)$ và $(Oxy)$ ($0^\circ \le \varphi \le 90^\circ$):
  $$\cos\varphi = \frac{|\vec{n}_P \cdot \vec{k}|}{|\vec{n}_P|\cdot |\vec{k}|} = \frac{|2\sqrt{3}|}{\sqrt{1^2 + (\sqrt{3})^2 + (2\sqrt{3})^2}\cdot 1} = \frac{2\sqrt{3}}{\sqrt{1 + 3 + 12}} = \frac{2\sqrt{3}}{4} = \frac{\sqrt{3}}{2}$$
- Suy ra góc nghiêng của mái nhà là $\varphi = 30^\circ$.
- **Đáp số:** `30` *(Bẫy: nhầm công thức góc đường thẳng $\sin\varphi = \dfrac{\sqrt{3}}{2}$ ra `60`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Khoảng cách từ Flycam đến sườn núi phẳng — Bài 5.10 SGK)
Trong không gian $Oxyz$ (đơn vị mét), một sườn núi phẳng được mô hình hóa bởi mặt phẳng $(P): 2x - y + 2z - 10 = 0$. Một chiếc Flycam đang bay tại vị trí có tọa độ $M(15; 20; 45)$. Tính khoảng cách ngắn nhất từ chiếc Flycam đến sườn núi (đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Khoảng cách ngắn nhất từ Flycam $M(15; 20; 45)$ đến sườn núi $(P)$ chính là $d(M, (P))$:
  $$d\big(M, (P)\big) = \frac{|2\cdot 15 - 1\cdot 20 + 2\cdot 45 - 10|}{\sqrt{2^2 + (-1)^2 + 2^2}} = \frac{|30 - 20 + 90 - 10|}{\sqrt{9}} = \frac{90}{3} = 30\text{ (m)}$$
- **Đáp số:** `30`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Chiều cao trụ đỡ thứ $4$ của tấm kính phẳng)
Trong không gian $Oxyz$ (đơn vị mét, với $(Oxy)$ là mặt sàn phẳng), một tấm kính phẳng làm mái che đi qua ba điểm neo $A(2; 0; 5)$, $B(0; 4; 5)$ và $C(0; 0; 7)$. Người thợ lắp thêm một trụ đỡ thứ $4$ dựng thẳng đứng từ điểm $D_0(2; 2; 0)$ trên mặt sàn lên chạm vào tấm kính tại điểm $D(2; 2; h)$ (để $4$ điểm neo cùng nằm trên một mặt phẳng). Tính chiều cao $h$ của trụ đỡ (đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tìm phương trình mặt phẳng tấm kính $(ABC)$:
  + $\overrightarrow{AB} = (-2; 4; 0)$,\qquad $\overrightarrow{AC} = (-2; 0; 2)$.
  + VTPT: $\left[\overrightarrow{AB}, \overrightarrow{AC}\right] = (8; 4; 8) = 4(2; 1; 2) \Rightarrow$ chọn $\vec{n} = (2; 1; 2)$.
  + Phương trình $(ABC)$ qua $C(0; 0; 7)$: $2x + y + 2(z - 7) = 0 \Leftrightarrow 2x + y + 2z - 14 = 0$.
- Vì điểm $D(2; 2; h)$ nằm trên tấm kính $(ABC)$, thay tọa độ $D$ vào phương trình mặt phẳng:
  $$2\cdot 2 + 2 + 2h - 14 = 0 \Leftrightarrow 6 + 2h - 14 = 0 \Leftrightarrow 2h = 8 \Leftrightarrow h = 4\text{ (m)}$$
- **Đáp số:** `4`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Dùng $Oxyz$ tính khoảng cách trong khối kiến trúc chóp)
Một khối bê tông trang trí có dạng hình chóp $S.ABCD$ với đáy $ABCD$ là hình chữ nhật ($AB = 7\text{ dm},\; AD = 14\text{ dm}$), cạnh bên $SA \perp (ABCD)$ và $SA = 21\text{ dm}$. Chọn hệ trục $Oxyz$ có gốc $O \equiv A$, các tia $Ox \equiv AB,\; Oy \equiv AD,\; Oz \equiv AS$. Gọi $M$ là trung điểm của cạnh bên $SC$. Sử dụng phương trình mặt phẳng trong $Oxyz$, tính khoảng cách từ $M$ đến mặt phẳng $(SBD)$ (đơn vị $\text{dm}$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đọc tọa độ các đỉnh theo hệ trục đã gắn (đơn vị $\text{dm}$):
  $$A(0;0;0),\quad B(7; 0; 0),\quad D(0; 14; 0),\quad S(0; 0; 21),\quad C(7; 14; 0)$$
- Vì $M$ là trung điểm của $SC$, ta có: $M\left(\dfrac{0 + 7}{2};\; \dfrac{0 + 14}{2};\; \dfrac{21 + 0}{2}\right) = (3{,}5;\; 7;\; 10{,}5)$.
- Vì $B, D, S$ nằm đúng trên $3$ trục $Ox, Oy, Oz$, viết nhanh phương trình $(SBD)$ theo đoạn chắn:
  $$\frac{x}{7} + \frac{y}{14} + \frac{z}{21} = 1 \Leftrightarrow 6x + 3y + 2z - 42 = 0\quad (\text{nhân hai vế với } 42)$$
- Tính khoảng cách từ $M(3{,}5;\; 7;\; 10{,}5)$ đến $(SBD)$:
  $$d\big(M, (SBD)\big) = \frac{|6\cdot 3{,}5 + 3\cdot 7 + 2\cdot 10{,}5 - 42|}{\sqrt{6^2 + 3^2 + 2^2}} = \frac{|21 + 21 + 21 - 42|}{\sqrt{49}} = \frac{21}{7} = 3\text{ (dm)}$$
- **Đáp số:** `3`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 14 – Dạng 04: Thực tế Mặt phẳng Oxyz (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có dùng đúng cos φ (chứ không phải sin φ) cho góc giữa hai mặt phẳng không, và ở Câu 4 có dùng nhanh được phương trình đoạn chắn cho (SBD) và tìm đúng tọa độ trung điểm M của SC không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu hỏi khoảng cách từ đỉnh A hoặc đỉnh C đến mặt phẳng (SBD) thì hai khoảng cách đó có bằng nhau và bằng bao nhiêu dm?
```

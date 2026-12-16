# 🔹 Bài 26 (Lớp 11) – Dạng 04: Bài toán thực tế & Khoảng cách tổng hợp nâng cao

> **Mục tiêu:** Mô hình hóa các bài toán thực tế SGK Kết nối tri thức (độ sâu bể nước `Bài 7.27`, giá đỡ ba chân `Bài 7.26`, khoảng cách giữa hai cầu vượt/dây cáp chéo nhau), đồng thời kết hợp nhuần nhuyễn tính chất mặt bên vuông góc đáy và dời điểm qua trọng tâm.

---

## 1. Bảng chuyển hóa mô hình thực tế & Kỹ thuật kết hợp

| Tình huống thực tế (SGK KNTT) | Mô hình hình học | Cách giải nhanh |
|---|---|---|
| **Độ sâu bể nước / Khoảng cách 2 sàn song song** (`Bài 7.27`) | Khoảng cách giữa hai mặt phẳng song song | Nếu có thước đo đặt **nghiêng** dài $l$ với hình chiếu nằm ngang $a$: $h = \sqrt{l^2 - a^2}$. |
| **Giá đỡ ba chân đều** (`Bài 7.26`) | Hình chóp tam giác đều $S.ABC$ ($SA = SB = SC = l$, đáy đều cạnh $a$) | Tâm đáy $O$ có $OA = \dfrac{a}{\sqrt{3}}$; chiều cao $SO = \sqrt{l^2 - OA^2}$. |
| **Dời điểm từ trọng tâm $G$ của đáy $\triangle ABC$ tới mặt bên $(SBC)$** | Kéo dài $AG$ cắt $BC$ tại trung điểm $M \in (SBC)$ | **$\dfrac{d(G, (SBC))}{d(A, (SBC))} = \dfrac{GM}{AM} = \dfrac{1}{3}$** *(cẩn thận nhầm thành $\frac{2}{3}$!)*. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm bán kính đáy $OA$ của tam giác đều cạnh $a$:** Đường cao là $\dfrac{a\sqrt{3}}{2}$, nhưng $OA = \dfrac{2}{3}$ đường cao $= \dfrac{a\sqrt{3}}{3} = \dfrac{a}{\sqrt{3}}$ (rất nhiều bạn lấy nhầm $\dfrac{a\sqrt{3}}{2}$).
2. **Dời điểm từ trọng tâm $G$ tới $(SBC)$ lại nhân tỉ lệ $\dfrac{2}{3}$:** Trọng tâm $G$ cách $M \in BC$ bằng $\dfrac{1}{3}AM$, nên $d(G, (SBC)) = \mathbf{\dfrac{1}{3}} d(A, (SBC))$!
3. **Áp dụng nhầm tam diện vuông ở hình hộp chữ nhật khi các kích thước khác nhau:** Công thức $\dfrac{1}{h^2} = \dfrac{1}{a^2} + \dfrac{1}{b^2} + \dfrac{1}{c^2}$ vẫn đúng cho $3$ cạnh $a, b, c$ khác nhau, miễn là chúng đôi một vuông góc tại $1$ đỉnh!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Đo độ sâu bể nước — Bài 7.27 biến thể)
Một bể chứa nước có mặt đáy phẳng nằm ngang, mặt thoáng của nước song song với mặt đáy. Để đo độ sâu của nước, người ta thả một cây sào thẳng dài chạm đáy bể ở góc nghiêng so với mặt nước sao cho phần sào ngập từ mặt nước đến đáy dài $2{,}6\text{ m}$ và hình chiếu vuông góc của phần sào đó lên mặt đáy dài $1\text{ m}$. Tính độ sâu của nước trong bể (tức khoảng cách giữa mặt nước và đáy bể, đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Gọi điểm mặt nước chạm sào là $S$, điểm đầu sào chạm đáy bể là $B$, và hình chiếu vuông góc của $S$ lên mặt đáy là $H$.
- Vì mặt nước và mặt đáy song song nhau nên độ sâu của bể chính là đoạn vuông góc $SH$.
- Trong $\triangle SHB$ vuông tại $H$ có đường xiên $SB = 2{,}6\text{ m}$ và hình chiếu $HB = 1\text{ m}$:
  $$SH = \sqrt{SB^2 - HB^2} = \sqrt{2{,}6^2 - 1^2} = \sqrt{6{,}76 - 1} = \sqrt{5{,}76} = 2{,}4\text{ (m)}$$
- **Đáp số:** `2,4`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Giá đỡ ba chân — Bài 7.26 SGK)
Một giá đỡ ba chân (mô hình chóp tam giác đều $S.ABC$) đang được mở trên mặt sàn phẳng nằm ngang sao cho ba gốc chân $A, B, C$ cách đều nhau một khoảng bằng $60\sqrt{3}\text{ cm}$. Biết độ dài mỗi chân giá đỡ $SA = SB = SC = 100\text{ cm}$. Tính khoảng cách từ đỉnh giá đỡ $S$ đến mặt sàn nằm ngang (đơn vị $\text{cm}$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Gọi $O$ là tâm của tam giác đều $ABC$ (cạnh $a = 60\sqrt{3}\text{ cm}$). Vì $SA = SB = SC$ nên $SO \perp (ABC)$, khoảng cách từ đỉnh $S$ tới mặt sàn chính là $SO$.
- Tính bán kính đường tròn ngoại tiếp đáy $OA$:
  $$OA = \frac{a}{\sqrt{3}} = \frac{60\sqrt{3}}{\sqrt{3}} = 60\text{ (cm)}$$
- Trong $\triangle SOA$ vuông tại $O$:
  $$SO = \sqrt{SA^2 - OA^2} = \sqrt{100^2 - 60^2} = 80\text{ (cm)}$$
- **Đáp số:** `80`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Khoảng cách hai thanh giằng chéo nhau trong khối nhà hộp chữ nhật)
Một khung giàn thép có dạng hình hộp chữ nhật $ABCD.A'B'C'D'$ với chiều rộng $AB = 7\text{ m}$, chiều dài $AD = 14\text{ m}$ và chiều cao $AA' = 21\text{ m}$. Tính khoảng cách an toàn ngắn nhất giữa hai thanh giằng chéo nhau $BD$ và $CD'$ (đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tương tự kỹ thuật ở Dạng 03: vì $CD' \parallel BA' \subset (A'BD)$ nên $CD' \parallel (A'BD)$.
- Do đó $d(BD, CD') = d(C, (A'BD)) = d(A, (A'BD))$ (vì tâm $O$ của đáy $ABCD$ là trung điểm $AC$).
- Trong tứ diện $A.A'BD$ có $AA' = 21,\; AB = 7,\; AD = 14$ đôi một vuông góc tại $A$, gọi $h = d(A, (A'BD))$:
  $$\frac{1}{h^2} = \frac{1}{7^2} + \frac{1}{14^2} + \frac{1}{21^2} = \frac{1}{49} + \frac{1}{196} + \frac{1}{441} = \frac{36 + 9 + 4}{1764} = \frac{49}{1764} = \frac{1}{36}$$
- Suy ra $h = 6\text{ (m)}$.
- **Đáp số:** `6`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Mặt bên vuông góc đáy kết hợp dời điểm qua trọng tâm $G$)
Cho hình chóp $S.ABC$ có đáy $ABC$ là tam giác vuông tại $B$ với $AB = 6,\; BC = 8$. Mặt bên $(SAB)$ cân tại $S$ với $SA = SB = 5$ và nằm trong mặt phẳng vuông góc với đáy $(ABC)$. Gọi $G$ là trọng tâm của tam giác $ABC$. Tính khoảng cách từ trọng tâm $G$ đến mặt phẳng $(SBC)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Bước 1 — Dựng chân đường cao & tính $d(H, (SBC))$:**
  + Gọi $H$ là trung điểm $AB$. Vì $\triangle SAB$ cân tại $S$ nên $SH \perp AB$, $HB = 3$, suy ra $SH = \sqrt{5^2 - 3^2} = 4$.
  + Do $(SAB) \perp (ABC)$ theo giao tuyến $AB \Rightarrow SH \perp (ABC)$.
  + Ta có $BC \perp AB$ (gt) và $BC \perp SH \Rightarrow BC \perp (SAB) \Rightarrow (SBC) \perp (SAB)$ theo giao tuyến $SB$.
  + Trong $(SAB)$, kẻ $HK \perp SB$ ($K \in SB$) $\Rightarrow HK \perp (SBC) \Rightarrow d(H, (SBC)) = HK$.
  + Trong $\triangle SHB$ vuông tại $H$ ($SH = 4,\; HB = 3 \Rightarrow SB = 5$):
    $$HK = \frac{SH \cdot HB}{SB} = \frac{4 \cdot 3}{5} = 2{,}4$$
- **Bước 2 — Dời $H \rightarrow A \rightarrow G$:**
  + Vì $H$ là trung điểm $AB$ (cạnh $AB$ cắt $(SBC)$ tại $B$) nên $\dfrac{d(A, (SBC))}{d(H, (SBC))} = \dfrac{AB}{HB} = 2 \Rightarrow d(A, (SBC)) = 2 \cdot 2{,}4 = 4{,}8$.
  + Gọi $M$ là trung điểm $BC$. Khi đó $M \in (SBC)$, đường thẳng $AM$ cắt $(SBC)$ tại $M$, và trọng tâm $G$ thỏa $\dfrac{GM}{AM} = \dfrac{1}{3}$.
  + Vậy:
    $$d(G, (SBC)) = \frac{1}{3} \cdot d(A, (SBC)) = \frac{1}{3} \cdot 4{,}8 = 1{,}6$$
- **Đáp số:** `1,6` *(Bẫy: nhân nhầm tỉ số $\dfrac{2}{3}$ ra $3{,}2$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 26 – Dạng 04: Thực tế & Khoảng cách tổng hợp (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có tính đúng OA = a/√3 không; ở Câu 4 tôi có đặt đúng tỉ lệ 1/3 (thay vì 2/3) khi dời từ trọng tâm G tới mặt (SBC) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu muốn tính khoảng cách từ trung điểm N của SC đến mặt phẳng (SAB) thì bằng bao nhiêu?
```

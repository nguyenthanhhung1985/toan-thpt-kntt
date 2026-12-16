# 🔹 Bài 7 (Lớp 12) – Dạng 03: Gắn hệ trục tọa độ $Oxyz$ vào Hình không gian

> **Mục tiêu:** Chọn được gốc tọa độ $O$ và $3$ trục $Ox, Oy, Oz$ hợp lý nhất cho các khối đa diện quen thuộc (hình hộp chữ nhật, hình lập phương, hình chóp có $SA \perp$ đáy, hình chóp tứ giác đều), đọc chính xác tọa độ dương và **tọa độ âm** (trên tia đối) của các đỉnh.

---

## 1. Bảng cách chọn Hệ trục tọa độ chuẩn cho từng hình

| Khối hình không gian | Chọn gốc $O$ và $3$ trục $Ox, Oy, Oz$ | Tọa độ các đỉnh đặc trưng |
|---|---|---|
| **Hình hộp chữ nhật / Lập phương** $OABC.O'A'B'C'$ | Gốc tại $O$, tia $Ox \equiv OA,\; Oy \equiv OC,\; Oz \equiv OO'$. | $A(a;0;0),\; B(a;b;0),\; C(0;b;0),\; O'(0;0;c),\; B'(a;b;c)$ |
| **Chóp $S.ABCD$ đáy chữ nhật/vuông**, $SA \perp (ABCD)$ | Gốc $O \equiv A$, tia $Ox \equiv AB,\; Oy \equiv AD,\; Oz \equiv AS$. | $B(a;0;0),\; C(a;b;0),\; D(0;b;0),\; S(0;0;h)$ |
| **Chóp tứ giác đều $S.ABCD$** *(tâm đáy $O$, $OA = r = \frac{a\sqrt{2}}{2}$, cao $SO = h$)* | Gốc $O$ tại **tâm đáy**, tia $Ox \equiv OA,\; Oy \equiv OB,\; Oz \equiv OS$. | $A(r;0;0),\; B(0;r;0)$;<br>**$C(-r;0;0),\; D(0;-r;0)$** *(nằm trên tia đối!)*; $S(0;0;h)$ |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Đọc quên dấu âm khi điểm nằm trên tia đối:** Ở hình chóp tứ giác đều có gốc $O$ là tâm đáy và $Ox \equiv OA$, thì $C$ nằm trên tia đối của $Ox$ nên hoành độ phải là **$-OA$** (chứ không phải $+OA$!).
2. **Nhầm thứ tự $2$ trục $Ox$ và $Oy$** trên mặt đáy: Trước khi đọc tọa độ điểm, hãy tô đậm tên từng trục $Ox, Oy, Oz$ trên hình vẽ theo đúng giả thiết đề bài.
3. **Đọc sai tọa độ tâm của một mặt bên** (ví dụ mặt $CDD'C'$): Tâm nằm ngay giữa mặt đó nên có tọa độ bằng trung bình cộng hai đỉnh đối diện $C$ và $D'$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đọc tọa độ đỉnh và trung điểm cạnh bên Hình hộp chữ nhật)
Cho hình hộp chữ nhật $OABC.O'A'B'C'$ có $OA = 4,\; OC = 6$ và $OO' = 6$. Chọn hệ trục tọa độ $Oxyz$ sao cho các tia $Ox, Oy, Oz$ lần lượt trùng với các tia $OA, OC, OO'$. Gọi $B'(x; y; z)$ là đỉnh đối diện với $O$ và $M(a; b; c)$ là trung điểm của cạnh $BB'$. Tính giá trị biểu thức $x + y + z + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Chiếu điểm $B'$ xuống $3$ trục $Ox, Oy, Oz$, ta đọc được tọa độ $B'(4; 6; 6) \Rightarrow x = 4,\; y = 6,\; z = 6$.
- Điểm $B$ nằm dưới đáy ngay dưới $B'$ có tọa độ $B(4; 6; 0)$. Trung điểm $M$ của cạnh đứng $BB'$ nằm ở độ cao một nửa $BB'$, nên $M(4; 6; 3) \Rightarrow c = 3$.
- Tổng cần tìm: $x + y + z + c = 4 + 6 + 6 + 3 = 19$.
- **Đáp số:** `19`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tâm hai mặt của hình lập phương & tọa độ vectơ)
Cho hình lập phương $ABCD.A'B'C'D'$ có cạnh bằng $4$. Chọn hệ trục tọa độ $Oxyz$ có gốc $O \equiv A$, các tia $Ox, Oy, Oz$ lần lượt trùng với các tia $AB, AD, AA'$. Gọi $I$ là tâm hình vuông $CDD'C'$ và $K$ là tâm hình vuông $A'B'C'D'$. Biết vectơ $\overrightarrow{IK} = (u; v; w)$. Tính giá trị biểu thức $u + 2v + 3w$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Xác định tọa độ các đỉnh liên quan: $A(0;0;0),\; B(4;0;0),\; D(0;4;0),\; A'(0;0;4)$.
- Đọc tọa độ hai tâm mặt:
  + Mặt $CDD'C'$ nằm ở mặt phẳng $y = 4$, nên tâm $I$ của nó có tọa độ $I(2; 4; 2)$.
  + Mặt $A'B'C'D'$ nằm ở độ cao $z = 4$, nên tâm $K$ của nó có tọa độ $K(2; 2; 4)$.
- Tính tọa độ vectơ $\overrightarrow{IK}$ (lấy $K$ trừ $I$):
  $$\overrightarrow{IK} = (2 - 2;\; 2 - 4;\; 4 - 2) = (0; -2; 2)$$
- Suy ra $u = 0,\; v = -2,\; w = 2 \Rightarrow u + 2v + 3w = 0 + 2(-2) + 3(2) = 2$.
- **Đáp số:** `2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Gắn trục vào hình chóp $S.ABCD$ có $SA \perp$ đáy)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình chữ nhật với $AB = 6,\; AD = 8$, cạnh bên $SA \perp (ABCD)$ và $SA = 6$. Chọn hệ trục tọa độ $Oxyz$ với gốc $O \equiv A$, các tia $Ox, Oy, Oz$ lần lượt trùng với các tia $AB, AD, AS$. Gọi $M$ là hình chiếu vuông góc của $A$ lên $SB$ và $K$ là tâm của hình chữ nhật $ABCD$. Biết vectơ $\overrightarrow{KM} = (a; b; c)$. Tính giá trị biểu thức $a - b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tọa độ các điểm: $A(0;0;0),\; B(6;0;0),\; D(0;8;0),\; C(6;8;0),\; S(0;0;6)$.
- Vì $ABCD$ là hình chữ nhật tâm $K$ (nằm chính giữa đáy): $K(3; 4; 0)$.
- Xét $\triangle SAB$ vuông cân tại $A$ (vì $SA = AB = 6$), nên hình chiếu $M$ của $A$ lên $SB$ chính là **trung điểm của $SB$**!
  + Điểm $M$ có hoành độ bằng một nửa $B$ và cao độ bằng một nửa $S$: $M(3; 0; 3)$.
- Tính $\overrightarrow{KM} = (3 - 3;\; 0 - 4;\; 3 - 0) = (0; -4; 3)$.
- Suy ra $a = 0,\; b = -4,\; c = 3 \Rightarrow a - b + c = 0 - (-4) + 3 = 7$.
- **Đáp số:** `7`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Gắn trục tại tâm hình chóp tứ giác đều có tọa độ âm)
Cho hình chóp tứ giác đều $S.ABCD$ có cạnh đáy $AB = 6\sqrt{2}$ và chiều cao $SO = 5$. Chọn hệ trục tọa độ $Oxyz$ sao cho gốc $O$ là tâm của hình vuông $ABCD$, tia $Ox$ trùng tia $OA$, tia $Oy$ trùng tia $OB$ và tia $Oz$ trùng tia $OS$. Biết các đỉnh $C(x_C; y_C; z_C)$, $D(x_D; y_D; z_D)$ và $S(x_S; y_S; z_S)$. Tính tổng $x_C + y_D + z_S$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Trong hình vuông $ABCD$ cạnh $6\sqrt{2}$: đường chéo $AC = BD = 6\sqrt{2}\cdot\sqrt{2} = 12 \Rightarrow OA = OB = OC = OD = 6$.
- Xác định tọa độ theo chiều các trục xuất phát từ tâm $O$:
  + $A$ trên tia $Ox \Rightarrow A(6; 0; 0)$, còn **$C$ nằm trên tia đối của $Ox$** $\Rightarrow C(-6; 0; 0) \Rightarrow x_C = -6$.
  + $B$ trên tia $Oy \Rightarrow B(0; 6; 0)$, còn **$D$ nằm trên tia đối của $Oy$** $\Rightarrow D(0; -6; 0) \Rightarrow y_D = -6$.
  + $S$ trên tia $Oz$ cách $O$ một khoảng $5$ $\Rightarrow S(0; 0; 5) \Rightarrow z_S = 5$.
- Vậy $x_C + y_D + z_S = -6 + (-6) + 5 = -7$.
- **Đáp số:** `-7` *(Bẫy: quên dấu âm ở tọa độ $C$ và $D$ ra $6 + 6 + 5 = 17$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 7 – Dạng 03: Gắn hệ trục tọa độ Oxyz (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có nhận ra ΔSAB vuông cân nên M là trung điểm SB không, và ở Câu 4 có đặt đúng dấu âm cho các điểm C, D nằm trên tia đối của Ox, Oy không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu người ta xoay hệ trục để tia Ox trùng với tia AB, tia Oy trùng với tia AD (vẫn giữ gốc O tại tâm hình vuông) thì tọa độ của đỉnh A mới là bao nhiêu?
```

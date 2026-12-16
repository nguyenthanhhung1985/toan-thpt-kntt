# 🔹 Bài 9 (Lớp 12) – Dạng 03: Ghép nhóm số liệu thô & So sánh mức độ đồng đều của hai mẫu

> **Mục tiêu:** Thành thạo việc đếm tần số từ dãy số liệu thô đưa vào các nửa khoảng $[a; b)$ (chú ý quy tắc nửa khoảng để không đếm sai giá trị ở biên!), rồi tính và **so sánh mức độ phân tán** của $2$ mẫu số liệu bằng cả $R$ và $\Delta_Q$.

---

## 1. Bảng quy tắc Ghép nhóm & So sánh độ phân tán

| Thao tác / Tiêu chí | Quy tắc chuẩn | Lưu ý chống nhầm lẫn |
|---|---|---|
| **Đếm số liệu vào nửa khoảng $[a; b)$** | Bao gồm giá trị **$x = a$**, **KHÔNG** bao gồm $x = b$ ($a \le x < b$) | Giá trị nằm đúng ở ranh giới $b$ phải xếp vào **nhóm kế tiếp $[b; c)$**! |
| **So sánh độ đồng đều giữa $2$ mẫu $A$ và $B$** | • $R_A < R_B \Rightarrow$ toàn mẫu $A$ ít phân tán hơn (theo $R$).<br>• $\Delta_{Q,A} < \Delta_{Q,B} \Rightarrow$ $50\%$ số liệu giữa của $A$ đồng đều hơn. | Nếu $R$ lớn bất thường do vài số liệu ngoại lệ thì nên dùng **$\Delta_Q$** để so sánh khách quan hơn! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Xếp nhầm số liệu nằm đúng biên $b$ vào nhóm $[a; b)$:** Ký hiệu $[155; 160)$ nghĩa là $155 \le x < 160$, nên số $160$ phải nằm ở nhóm **$[160; 165)$**!
2. **Đếm thiếu hoặc đếm thừa khi lập bảng từ dãy số thô:** Sau khi đếm xong tần số từng nhóm, **luôn cộng tổng tần số lại** xem có khớp đúng với số phần tử ban đầu không!
3. **Ngộ nhận mẫu có $\Delta_Q$ lớn hơn thì $R$ cũng phải lớn hơn:** Hoàn toàn có thể xảy ra $R_A < R_B$ nhưng $\Delta_{Q,A} > \Delta_{Q,B}$ (như Câu 2 bên dưới!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Ghép nhóm $16$ số liệu thô & tính $\Delta_Q$)
Cho mẫu số liệu thống kê thời gian giải một bài toán (đơn vị phút) của $16$ học sinh như sau:
$$4;\; 7;\; 12;\; 15;\; 16;\; 18;\; 21;\; 22;\; 24;\; 25;\; 27;\; 29;\; 31;\; 33;\; 36;\; 38$$
Ghép nhóm dãy số liệu trên thành $4$ nhóm: $[0; 10),\; [10; 20),\; [20; 30),\; [30; 40)$. Tính khoảng tứ phân vị $\Delta_Q$ của mẫu số liệu ghép nhóm vừa lập.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Đếm tần số vào từng nhóm (kiểm tra tổng $n = 16$):
  + $[0; 10)$: $\{4; 7\} \rightarrow n_1 = 2$.
  + $[10; 20)$: $\{12; 15; 16; 18\} \rightarrow n_2 = 4$.
  + $[20; 30)$: $\{21; 22; 24; 25; 27; 29\} \rightarrow n_3 = 6$.
  + $[30; 40)$: $\{31; 33; 36; 38\} \rightarrow n_4 = 4$.
- Tần số tích lũy: $2;\; 6;\; 12;\; 16$.
- Tính $Q_1, Q_3$:
  + $\dfrac{n}{4} = 4 \in [10; 20) \Rightarrow Q_1 = 10 + \dfrac{4 - 2}{4} \cdot 10 = 15$.
  + $\dfrac{3n}{4} = 12 \in [20; 30) \Rightarrow Q_3 = 20 + \dfrac{12 - 6}{6} \cdot 10 = 30$.
- Khoảng tứ phân vị: $\Delta_Q = 30 - 15 = 15$.
- **Đáp số:** `15`

</details>

---

### 🟡 Câu 2 (Mức 2 — So sánh độ phân tán giữa $R$ và $\Delta_Q$ khi có ngoại lệ)
Bảng thống kê tuổi nghề (năm) của $20$ công nhân ở Phân xưởng $A$ và $20$ công nhân ở Phân xưởng $B$:
- **Phân xưởng $A$:** $[10; 20): 4$;\quad $[20; 30): 8$;\quad $[30; 40): 4$;\quad $[40; 50): 4$.
- **Phân xưởng $B$:** $[0; 10): 1$;\quad $[10; 20): 4$;\quad $[20; 30): 10$;\quad $[30; 40): 4$;\quad $[40; 50): 0$;\quad $[50; 60): 1$.
Tính giá trị chênh lệch $\left|\Delta_{Q,A} - \Delta_{Q,B}\right|$ giữa hai phân xưởng (từ đó thấy dù $R_B = 60 > R_A = 40$ nhưng $50\%$ số liệu giữa của $B$ lại tập trung hơn $A$!).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- **Phân xưởng $A$ ($n = 20$, $cf = 4; 12; 16; 20$):**
  + $\dfrac{n}{4} = 5 \in [20; 30) \Rightarrow Q_{1,A} = 20 + \dfrac{5 - 4}{8}\cdot 10 = 21{,}25$.
  + $\dfrac{3n}{4} = 15 \in [30; 40) \Rightarrow Q_{3,A} = 30 + \dfrac{15 - 12}{4}\cdot 10 = 37{,}5$.
  + $\Delta_{Q,A} = 37{,}5 - 21{,}25 = 16{,}25$.
- **Phân xưởng $B$ ($n = 20$, $cf = 1; 5; 15; 19; 19; 20$):**
  + $\dfrac{n}{4} = 5 \in [10; 20) \Rightarrow Q_{1,B} = 10 + \dfrac{5 - 1}{4}\cdot 10 = 20$.
  + $\dfrac{3n}{4} = 15 \in [20; 30) \Rightarrow Q_{3,B} = 20 + \dfrac{15 - 5}{10}\cdot 10 = 30$.
  + $\Delta_{Q,B} = 30 - 20 = 10$.
- Chênh lệch khoảng tứ phân vị: $\left|\Delta_{Q,A} - \Delta_{Q,B}\right| = |16{,}25 - 10| = 6{,}25$.
- **Đáp số:** `6,25`

</details>

---

### 🟠 Câu 3 (Mức 3 — Ghép nhóm $20$ số liệu có giá trị rơi đúng biên nửa khoảng)
Chiều cao (đơn vị $\text{cm}$) của $20$ học sinh nam được đo như sau:
$$151;\; 152;\; 154;\; 155;\; 156;\; 157;\; 158;\; 159;\; 160;\; 161;\; 161;\; 162;\; 163;\; 164;\; 164;\; 166;\; 167;\; 169;\; 171;\; 173$$
Ghép nhóm mẫu số liệu trên theo các khoảng $[150; 155),\; [155; 160),\; [160; 165),\; [165; 170),\; [170; 175)$. Tính khoảng tứ phân vị $\Delta_Q$ của mẫu số liệu ghép nhóm thu được.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Chú ý quy tắc nửa khoảng $[a; b)$ để xếp đúng các số nằm ở biên $155$ và $160$:
  + $[150; 155)$: $\{151; 152; 154\} \rightarrow 3$ bạn.
  + $[155; 160)$: $\{155; 156; 157; 158; 159\} \rightarrow 5$ bạn (lấy $155$, không lấy $160$).
  + $[160; 165)$: $\{160; 161; 161; 162; 163; 164; 164\} \rightarrow 7$ bạn.
  + $[165; 170)$: $\{166; 167; 169\} \rightarrow 3$ bạn.
  + $[170; 175)$: $\{171; 173\} \rightarrow 2$ bạn.
- Kiểm tra tổng $3 + 5 + 7 + 3 + 2 = 20$. Tần số tích lũy: $3;\; 8;\; 15;\; 18;\; 20$.
- Tính $Q_1, Q_3$:
  + $\dfrac{n}{4} = 5 \in [155; 160) \Rightarrow Q_1 = 155 + \dfrac{5 - 3}{5}\cdot 5 = 157$.
  + $\dfrac{3n}{4} = 15 \in [160; 165) \Rightarrow Q_3 = 160 + \dfrac{15 - 8}{7}\cdot 5 = 165$.
- Khoảng tứ phân vị: $\Delta_Q = 165 - 157 = 8$.
- **Đáp số:** `8` *(Bẫy: xếp nhầm $155$ hoặc $160$ sang nhóm đứng trước).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / So sánh độ phân tán điểm thi giữa $2$ lớp 12A1 và 12A2)
Bảng thống kê điểm kiểm tra Toán (thang $10$) của hai lớp 12A1 và 12A2 (mỗi lớp đều có $40$ học sinh) như sau:
- **Lớp 12A1:** $[5; 6): 2$;\quad $[6; 7): 8$;\quad $[7; 8): 16$;\quad $[8; 9): 10$;\quad $[9; 10): 4$.
- **Lớp 12A2:** $[5; 6): 4$;\quad $[6; 7): 12$;\quad $[7; 8): 14$;\quad $[8; 9): 6$;\quad $[9; 10): 4$.
Gọi $\Delta_{Q,1}$ và $\Delta_{Q,2}$ lần lượt là khoảng tứ phân vị điểm thi của lớp 12A1 và lớp 12A2. Tính hiệu $\left|\Delta_{Q,2} - \Delta_{Q,1}\right|$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Lớp 12A1 ($n = 40$, $cf = 2; 10; 26; 36; 40$):**
  + $\dfrac{n}{4} = 10 \in [6; 7) \Rightarrow Q_{1,1} = 6 + \dfrac{10 - 2}{8}\cdot 1 = 7$.
  + $\dfrac{3n}{4} = 30 \in [8; 9) \Rightarrow Q_{3,1} = 8 + \dfrac{30 - 26}{10}\cdot 1 = 8{,}4$.
  + $\Delta_{Q,1} = 8{,}4 - 7 = 1{,}4$.
- **Lớp 12A2 ($n = 40$, $cf = 4; 16; 30; 36; 40$):**
  + $\dfrac{n}{4} = 10 \in [6; 7) \Rightarrow Q_{1,2} = 6 + \dfrac{10 - 4}{12}\cdot 1 = 6{,}5$.
  + $\dfrac{3n}{4} = 30 \in [7; 8) \Rightarrow Q_{3,2} = 7 + \dfrac{30 - 16}{14}\cdot 1 = 8$.
  + $\Delta_{Q,2} = 8 - 6{,}5 = 1{,}5$.
- Hiệu hai khoảng tứ phân vị: $\left|\Delta_{Q,2} - \Delta_{Q,1}\right| = |1{,}5 - 1{,}4| = 0{,}1$. *(Vì $\Delta_{Q,1} < \Delta_{Q,2}$ nên điểm lớp 12A1 đồng đều hơn một chút ở nhóm giữa!).*
- **Đáp số:** `0,1`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 9 – Dạng 03: Ghép nhóm & So sánh hai mẫu (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có xếp đúng hai giá trị biên 155 và 160 vào đúng nửa khoảng [a; b) không, và ở Câu 2 có giải thích được vì sao R_B > R_A nhưng Δ_{Q,B} < Δ_{Q,A} không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu chỉ dựa vào khoảng biến thiên R của 2 lớp 12A1 và 12A2 thì ta có phân biệt được lớp nào có điểm đồng đều hơn không và vì sao?
```

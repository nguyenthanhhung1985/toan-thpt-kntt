# 🔹 Bài 27 (Lớp 11) – Dạng 03: Thể tích khối chóp cụt đều & Tỉ số thể tích

> **Mục tiêu:** Áp dụng chính xác công thức thể tích **khối chóp cụt đều**, biết tìm chiều cao $h$ từ trung đoạn/cạnh bên trước khi tính thể tích, và làm chủ công thức **tỉ số thể tích Simson** (kể cả khi mở rộng sang chóp đáy hình bình hành).

---

## 1. Bảng công thức chuẩn Chóp cụt đều & Tỉ số thể tích

| Chuyên đề | Công thức chuẩn | Ghi chú bắt buộc |
|---|---|---|
| **Thể tích khối chóp cụt đều** | $$V = \frac{1}{3} h \left(S + \sqrt{S \cdot S'} + S'\right)$$ | • Với chóp cụt **tứ giác đều** đáy $a, b$: $V = \dfrac{1}{3} h (a^2 + ab + b^2)$.<br>• **Tìm $h$ từ trung đoạn $d$:** $h = \sqrt{d^2 - \left(\dfrac{a-b}{2}\right)^2}$ (tứ giác đều). |
| **Tỉ số thể tích chóp tam giác** *(Simson)* | Trên $SA, SB, SC$ lấy $M, N, P$:<br>$$\frac{V_{S.MNP}}{V_{S.ABC}} = \frac{SM}{SA} \cdot \frac{SN}{SB} \cdot \frac{SP}{SC}$$ | **CHỈ áp dụng trực tiếp cho khối chóp TAM GIÁC** (đáy là $3$ đỉnh)! |
| **Mở rộng cho chóp đáy hình bình hành $S.ABCD$** | Tách đôi khối chóp qua mặt chéo $(SAC)$ hoặc $(SBD)$ | $V_{S.ABMN} = V_{S.ABM} + V_{S.AMN}$, rồi dùng Simson cho từng khối chóp tam giác! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Thay nhầm độ dài trung đoạn (hoặc cạnh bên) của chóp cụt đều vào vị trí chiều cao $h$:** Phải dùng Pytago tính đúng chiều cao $h = OO'$ trước khi bấm công thức thể tích!
2. **Đọc sót chữ "phần còn lại":** Sau khi tính được $V_{S.MNP}$, đề hỏi thể tích khối đa diện **còn lại** $ABCMNP$ thì phải lấy $V_{S.ABC} - V_{S.MNP}$.
3. **Áp dụng bừa công thức nhân $4$ tỉ số $\dfrac{SM}{SA}\cdot\dfrac{SN}{SB}\cdot\dfrac{SP}{SC}\cdot\dfrac{SQ}{SD}$ cho chóp tứ giác:** Sai hoàn toàn! Với chóp đáy tứ giác bắt buộc phải tách thành $2$ khối chóp tam giác.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Thể tích khối chóp cụt tứ giác đều)
Tính thể tích của khối chóp cụt tứ giác đều có cạnh đáy lớn $a = 6$, cạnh đáy nhỏ $b = 3$ và chiều cao $h = 4$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Diện tích hai đáy: $S = 6^2 = 36$, $S' = 3^2 = 9$.
- Áp dụng công thức thể tích khối chóp cụt đều:
  $$V = \frac{1}{3} h \left(S + \sqrt{S \cdot S'} + S'\right) = \frac{1}{3} \cdot 4 \cdot \left(36 + \sqrt{36 \cdot 9} + 9\right) = \frac{1}{3} \cdot 4 \cdot (36 + 18 + 9) = \frac{1}{3} \cdot 4 \cdot 63 = 84$$
- **Đáp số:** `84`

</details>

---

### 🟡 Câu 2 (Mức 2 — Chóp cụt đều biết trung đoạn thay vì chiều cao)
Cho khối chóp cụt tứ giác đều có cạnh đáy lớn $a = 10$, cạnh đáy nhỏ $b = 4$ và trung đoạn (chiều cao của mỗi mặt bên) bằng $5$. Tính thể tích khối chóp cụt đều đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tính chiều cao $h$ của khối chóp cụt tứ giác đều:
  $$h = \sqrt{d^2 - \left(\frac{a - b}{2}\right)^2} = \sqrt{5^2 - \left(\frac{10 - 4}{2}\right)^2} = \sqrt{5^2 - 3^2} = 4$$
- Diện tích hai đáy: $S = 10^2 = 100$, $S' = 4^2 = 16$, suy ra $\sqrt{S\cdot S'} = 10 \cdot 4 = 40$.
- Thể tích khối chóp cụt đều:
  $$V = \frac{1}{3} \cdot 4 \cdot (100 + 40 + 16) = \frac{1}{3} \cdot 4 \cdot 156 = 4 \cdot 52 = 208$$
- **Đáp số:** `208` *(Bẫy: thay thẳng $h = 5$ vào công thức).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Tỉ số thể tích Simson & Phần còn lại)
Cho khối chóp $S.ABC$ có thể tích bằng $48$. Gọi $M$ là trung điểm của cạnh $SA$, điểm $N$ thuộc cạnh $SB$ sao cho $SN = 2NB$, và điểm $P$ thuộc cạnh $SC$ sao cho $SC = 4SP$. Tính thể tích khối đa diện $ABCMNP$ (phần còn lại sau khi cắt bỏ khối chóp $S.MNP$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Từ giả thiết ta có các tỉ số: $\dfrac{SM}{SA} = \dfrac{1}{2}$, $\dfrac{SN}{SB} = \dfrac{2}{3}$, và $\dfrac{SP}{SC} = \dfrac{1}{4}$.
- Áp dụng công thức tỉ số thể tích Simson:
  $$\frac{V_{S.MNP}}{V_{S.ABC}} = \frac{SM}{SA} \cdot \frac{SN}{SB} \cdot \frac{SP}{SC} = \frac{1}{2} \cdot \frac{2}{3} \cdot \frac{1}{4} = \frac{1}{12}$$
- Suy ra $V_{S.MNP} = \dfrac{48}{12} = 4$.
- Thể tích phần còn lại là:
  $$V_{ABCMNP} = V_{S.ABC} - V_{S.MNP} = 48 - 4 = 44$$
- **Đáp số:** `44` *(Bẫy: dừng lại ngay ở `4`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tỉ số thể tích khối chóp đáy hình bình hành)
Cho khối chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành và thể tích $V_{S.ABCD} = 80$. Mặt phẳng $(\alpha)$ đi qua $A, B$ và trung điểm $M$ của cạnh $SC$, cắt cạnh $SD$ tại $N$. Tính thể tích khối chóp $S.ABMN$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $AB \parallel CD$ nên giao tuyến của $(\alpha)$ và $(SCD)$ qua $M$ phải song song với $CD$, tức $MN \parallel CD$. Do $M$ là trung điểm $SC$ nên $N$ là trung điểm của $SD$.
- Vì đáy $ABCD$ là hình bình hành nên mặt chéo $(SAC)$ chia khối chóp thành hai phần bằng nhau:
  $$V_{S.ABC} = V_{S.ACD} = \frac{1}{2} V_{S.ABCD} = 40$$
- Mặt phẳng $(SAM)$ chia khối chóp $S.ABMN$ thành $2$ khối chóp tam giác $S.ABM$ và $S.AMN$:
  + Với $S.ABM$ (so với $S.ABC$): $\dfrac{V_{S.ABM}}{V_{S.ABC}} = \dfrac{SA}{SA}\cdot\dfrac{SB}{SB}\cdot\dfrac{SM}{SC} = \dfrac{1}{2} \Rightarrow V_{S.ABM} = \dfrac{40}{2} = 20$.
  + Với $S.AMN$ (so với $S.ACD$): $\dfrac{V_{S.AMN}}{V_{S.ACD}} = \dfrac{SA}{SA}\cdot\dfrac{SM}{SC}\cdot\dfrac{SN}{SD} = 1\cdot\dfrac{1}{2}\cdot\dfrac{1}{2} = \dfrac{1}{4} \Rightarrow V_{S.AMN} = \dfrac{40}{4} = 10$.
- Cộng hai phần lại:
  $$V_{S.ABMN} = V_{S.ABM} + V_{S.AMN} = 20 + 10 = 30$$
- **Đáp số:** `30` *(Bẫy: áp dụng nhầm Simson ra $\dfrac{1}{4}\cdot 80 = 20$ hoặc $\dfrac{1}{8}\cdot 80 = 10$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 27 – Dạng 03: Chóp cụt đều & Tỉ số thể tích (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi đã tính đúng chiều cao h từ trung đoạn chưa; ở Câu 4 tôi có tách đúng chóp tứ giác thành 2 chóp tam giác trước khi dùng công thức Simson không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, nếu tỉ lệ trên các cạnh bằng nhau là 1/2 (M, N, P đều là trung điểm) thì thể tích phần còn lại chiếm bao nhiêu phần trăm thể tích chóp ban đầu?
```

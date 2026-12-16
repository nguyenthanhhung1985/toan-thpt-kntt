# 🔹 Bài 26 (Lớp 11) – Dạng 02: Khoảng cách song song (Đường // Mặt & Mặt // Mặt)

> **Mục tiêu:** Thành thạo chuyển đổi khoảng cách giữa đường thẳng song song mặt phẳng (hoặc hai mặt phẳng song song) về khoảng cách từ **một điểm thuận lợi nhất** (chân đường cao hoặc đỉnh hình hộp/chóp), giải nhanh các mô hình `Bài 7.22, 7.23, 7.25` SGK.

---

## 1. Bảng quy tắc chuyển đổi Khoảng cách Song song

| Quan hệ song song | Công thức chuyển về điểm | Chọn điểm $M$ nào cho dễ nhất? |
|---|---|---|
| **$a \parallel (P)$** | $d(a, (P)) = d(M, (P))$ với mọi $M \in a$ | Chọn $M$ là **chân đường cao** của hình chóp/lăng trụ (hoặc trung điểm trên $a$ có chân đường cao hạ xuống). |
| **$(P) \parallel (Q)$** | $d((P), (Q)) = d(M, (Q))$ với mọi $M \in (P)$ | Chọn $M$ là đỉnh chứa $3$ cạnh đôi một vuông góc hoặc tâm đối xứng của mặt đáy. |

**Kết quả đáng nhớ cho Hình lập phương cạnh $a$ (`Bài 7.25` SGK):**
- Hai mặt phẳng $(AB'D')$ và $(BC'D)$ song song với nhau, cùng vuông góc với đường chéo $AC'$ và chia $AC'$ thành $3$ phần bằng nhau, nên:
  $$d\big((AB'D'),\; (BC'D)\big) = \frac{AC'}{3} = \frac{a\sqrt{3}}{3}$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Áp dụng công thức $d(a, (P)) = d(M, (P))$ khi $a$ KHÔNG song song với $(P)$:** Nếu $a$ cắt $(P)$ thì khoảng cách bằng $0$! Luôn phải kiểm tra có đường $b \subset (P)$ sao cho $a \parallel b$ trước.
2. **Nhầm hình hộp chữ nhật với hình lập phương khi tính $d(AA', (BDD'B'))$:** Ở hình hộp chữ nhật ($AB \ne AD$), hai đường chéo đáy $AC$ và $BD$ không vuông góc, nên khoảng cách từ $A$ tới $BD$ là đường cao $\triangle ABD$, **không phải** $\dfrac{AC}{2}$.
3. **Chọn nhầm điểm $M$ gây tự làm khó mình:** Ví dụ tính $d(AD, (SBC))$ khi $SA \perp (ABCD)$: hãy chọn điểm **$A$** (chân đường cao) chứ đừng chọn điểm $D$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Khoảng cách $d(AD, (SBC))$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình chữ nhật với $AB = 9,\; AD = 12$. Cạnh bên $SA \perp (ABCD)$ và $SA = 12$. Tính khoảng cách giữa đường thẳng $AD$ và mặt phẳng $(SBC)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì $ABCD$ là hình chữ nhật nên $AD \parallel BC$, mà $BC \subset (SBC)$ nên $AD \parallel (SBC)$.
- Do đó $d(AD, (SBC)) = d(A, (SBC))$.
- Vì $BC \perp AB$ và $BC \perp SA \Rightarrow BC \perp (SAB)$. Trong $(SAB)$, kẻ $AH \perp SB$ ($H \in SB$) $\Rightarrow AH \perp (SBC)$.
- Trong $\triangle SAB$ vuông tại $A$ ($SA = 12,\; AB = 9$): $SB = \sqrt{12^2 + 9^2} = 15$, nên:
  $$d(AD, (SBC)) = AH = \frac{SA \cdot AB}{SB} = \frac{12 \cdot 9}{15} = 7{,}2$$
- **Đáp số:** `7,2`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy Hình hộp chữ nhật — Bài 7.23 SGK)
Cho hình hộp chữ nhật $ABCD.A'B'C'D'$ có $AB = 6,\; AD = 8$ và $AA' = 10$. Tính khoảng cách giữa đường thẳng $AA'$ và mặt phẳng $(BDD'B')$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $AA' \parallel BB'$ và $BB' \subset (BDD'B')$ nên $AA' \parallel (BDD'B') \Rightarrow d(AA', (BDD'B')) = d(A, (BDD'B'))$.
- Do $BB' \perp (ABCD)$ nên $(BDD'B') \perp (ABCD)$ theo giao tuyến $BD$.
- Trong $(ABCD)$, kẻ $AH \perp BD$ ($H \in BD$) $\Rightarrow AH \perp (BDD'B') \Rightarrow d(A, (BDD'B')) = AH$.
- Trong $\triangle ABD$ vuông tại $A$ ($AB = 6,\; AD = 8$): $BD = \sqrt{6^2 + 8^2} = 10$, nên:
  $$AH = \frac{AB \cdot AD}{BD} = \frac{6 \cdot 8}{10} = 4{,}8$$
- **Đáp số:** `4,8` *(Bẫy: lấy nhầm $\dfrac{AC}{2} = 5$ như hình vuông).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Mặt bên vuông góc đáy — Bài 7.22 biến thể)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình chữ nhật với $AB = 3,\; AD = 6$. Mặt bên $(SAD)$ cân tại $S$ với $SA = SD = 5$ và nằm trong mặt phẳng vuông góc với đáy $(ABCD)$. Tính khoảng cách giữa đường thẳng $AD$ và mặt phẳng $(SBC)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $H$ là trung điểm $AD$. Vì $\triangle SAD$ cân tại $S$ nên $SH \perp AD$; lại có $(SAD) \perp (ABCD)$ theo giao tuyến $AD$ nên $SH \perp (ABCD)$.
- Trong $\triangle SHD$ vuông tại $H$ ($HD = 3,\; SD = 5$): $SH = \sqrt{5^2 - 3^2} = 4$.
- Vì $AD \parallel BC \subset (SBC)$ nên $AD \parallel (SBC) \Rightarrow d(AD, (SBC)) = d(H, (SBC))$ (chọn điểm $H \in AD$ chính là chân đường cao!).
- Gọi $M$ là trung điểm $BC$: ta có $HM \parallel AB$ nên $HM = AB = 3$ và $HM \perp BC$. Lại có $SH \perp BC \Rightarrow BC \perp (SHM) \Rightarrow (SBC) \perp (SHM)$ theo giao tuyến $SM$.
- Kẻ $HK \perp SM \Rightarrow HK \perp (SBC) \Rightarrow d(H, (SBC)) = HK$.
- Trong $\triangle SHM$ vuông tại $H$ ($SH = 4,\; HM = 3 \Rightarrow SM = 5$):
  $$HK = \frac{SH \cdot HM}{SM} = \frac{4 \cdot 3}{5} = 2{,}4$$
- **Đáp số:** `2,4`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Khoảng cách hai mặt phẳng song song trong Hình lập phương — Bài 7.25)
Cho hình lập phương $ABCD.A'B'C'D'$ có cạnh bằng $6\sqrt{3}$. Tính khoảng cách giữa hai mặt phẳng song song $(AB'D')$ và $(BC'D)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Chứng minh song song & vuông góc $AC'$:
  + Có $AB' \parallel DC'$ và $AD' \parallel BC'$ nên $(AB'D') \parallel (BC'D)$.
  + Ta có $B'D' \perp A'C'$ và $B'D' \perp AA' \Rightarrow B'D' \perp (AA'C') \Rightarrow B'D' \perp AC'$.
  + Tương tự $AB' \perp A'B$ và $AB' \perp BC \Rightarrow AB' \perp (A'BC) \Rightarrow AB' \perp AC'$.
  + Suy ra $AC' \perp (AB'D')$ tại $G_1$ và $AC' \perp (BC'D)$ tại $G_2$.
- Tính độ dài $G_1G_2$:
  + Gọi $O, O'$ là tâm hai đáy $ABCD$ và $A'B'C'D'$. Trong $(AA'C'C)$, $AO'$ cắt $AC'$ tại $G_1$ với $\dfrac{AG_1}{AC'} = \dfrac{1}{3}$ (vì $A'O' = \dfrac{1}{2}AC$); tương tự $CG_2'$ cắt $AC'$ tại $G_2$ với $\dfrac{C'G_2}{AC'} = \dfrac{1}{3}$.
  + Suy ra $G_1G_2 = \dfrac{1}{3}AC'$.
- Với cạnh hình lập phương $a = 6\sqrt{3}$: đường chéo $AC' = a\sqrt{3} = 6\sqrt{3}\cdot\sqrt{3} = 18$.
- Do đó:
  $$d\big((AB'D'),\; (BC'D)\big) = G_1G_2 = \frac{18}{3} = 6$$
- **Đáp số:** `6`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 26 – Dạng 02: Khoảng cách song song (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi đã chọn điểm thuận lợi nhất (chân đường cao) khi chuyển khoảng cách song song chưa, và ở Câu 2 có bị nhầm đường cao ΔABD thành nửa đường chéo AC không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu đổi cạnh hình lập phương thành a = 3 thì khoảng cách giữa (AB'D') và (BC'D) bằng bao nhiêu?
```

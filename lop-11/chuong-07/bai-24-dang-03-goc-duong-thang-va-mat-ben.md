# 🔹 Bài 24 (Lớp 11) – Dạng 03: Góc giữa đường thẳng và mặt phẳng đứng / mặt bên

> **Mục tiêu:** Thành thạo kỹ năng dựng hình chiếu lên các **mặt phẳng đứng** như $(SAB)$, $(SAD)$, $(SAC)$, $(CDD'C')$ và lên **mặt bên xiên** $(SBD)$ để tính đúng góc giữa đường thẳng và mặt phẳng đó.

---

## 1. Bảng xác định nhanh hình chiếu lên Mặt đứng & Mặt bên

| Cần tính góc giữa | Mặt phẳng đích | Điểm hạ vuông góc & Hình chiếu | Góc cần tìm |
|---|---|---|---|
| **$SC$** và $(SAB)$ *(đáy vuông tại $B$, $SA \perp$ đáy)* | $(SAB)$ | Vì $CB \perp (SAB)$ nên $C$ chiếu xuống thành **$B$** | $\widehat{CSB}$ *(vuông tại $B$)* |
| **$SB$** và $(SAC)$ *(đáy vuông hoặc thoi tâm $O$, $SA \perp$ đáy)* | $(SAC)$ | Vì $BO \perp (SAC)$ nên $B$ chiếu xuống thành **$O$** | $\widehat{BSO}$ *(vuông tại $O$)* |
| **$BD'$** và $(CDD'C')$ *(hình hộp chữ nhật)* | $(CDD'C')$ | Vì $BC \perp (CDD'C')$ nên $B$ chiếu xuống thành **$C$** | $\widehat{BD'C}$ *(vuông tại $C$)* |
| **$SA$** và mặt bên **$(SBD)$** *($SA \perp$ đáy, $BD \perp AC$)* | $(SBD)$ | Kẻ $AH \perp SO \Rightarrow AH \perp (SBD)$ | $\widehat{ASO}$ *(vuông tại $H$)* |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Chọn nhầm mặt phẳng đích về lại mặt đáy:** Ví dụ đề hỏi góc giữa $SC$ và **$(SAB)$**, nhiều học sinh đọc lướt thành $(ABC)$ rồi đi tính $\widehat{SCA}$!
2. **Hạ đường vuông góc sai đỉnh:** Để tìm $(SC, (SAB))$, giao điểm là $S$, nên phải hạ vuông góc từ điểm **$C$** lên $(SAB)$ (chính là $CB$), **không phải** hạ từ $S$ hay $A$.
3. **Nhầm $\sin$ và $\tan$ khi tính trong tam giác vuông:** Phải kiểm tra rõ cạnh nào là cạnh huyền (thường là đoạn xiên $SC, SB, BD'$), cạnh nào là đoạn vuông góc hạ từ điểm đến mặt phẳng!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Góc giữa cạnh bên $SC$ và mặt đứng $(SAB)$)
Cho hình chóp $S.ABC$ có $SA \perp (ABC)$, đáy $ABC$ là tam giác vuông tại $B$, $AB = 6$, $BC = 8$ và $SA = 8$. Gọi $\varphi$ là góc giữa đường thẳng $SC$ và mặt phẳng $(SAB)$. Tính giá trị $\tan\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Giao điểm của $SC$ và $(SAB)$ là $S$.
- Vì $BC \perp AB$ (gt) và $BC \perp SA$ (do $SA \perp (ABC)$) nên $BC \perp (SAB)$.
- Do đó $B$ là hình chiếu vuông góc của $C$ lên $(SAB)$, suy ra hình chiếu của $SC$ lên $(SAB)$ là $SB$, và $\varphi = (SC, (SAB)) = \widehat{CSB}$ (trong $\triangle SBC$ vuông tại $B$).
- Trong $\triangle SAB$ vuông tại $A$: $SB = \sqrt{SA^2 + AB^2} = \sqrt{8^2 + 6^2} = 10$.
- Vậy:
  $$\tan\varphi = \frac{BC}{SB} = \frac{8}{10} = 0{,}8$$
- **Đáp số:** `0,8` *(Bẫy: chia nhầm $BC/SA = 1$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Đường chéo hình hộp chữ nhật với mặt bên)
Cho hình hộp chữ nhật $ABCD.A'B'C'D'$ có $AB = 4,\; AD = 3,\; AA' = 12$. Gọi $\varphi$ là góc giữa đường chéo $BD'$ và mặt phẳng $(CDD'C')$. Tính giá trị biểu thức $13\sin\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Giao điểm của $BD'$ với $(CDD'C')$ là $D'$.
- Trong hình hộp chữ nhật, cạnh $BC$ vuông góc với cả $CD$ và $CC'$ nên $BC \perp (CDD'C')$.
- Do đó $C$ là hình chiếu của $B$ lên $(CDD'C')$, hình chiếu của $BD'$ là $CD'$, và $\varphi = \widehat{BD'C}$ (trong $\triangle BCD'$ vuông tại $C$).
- Ta có $BC = AD = 3$ và đường chéo hộp $BD' = \sqrt{AB^2 + AD^2 + AA'^2} = \sqrt{4^2 + 3^2 + 12^2} = 13$.
- Suy ra $\sin\varphi = \dfrac{BC}{BD'} = \dfrac{3}{13} \Rightarrow 13\sin\varphi = 3$.
- **Đáp số:** `3` *(Bẫy: lấy nhầm $AB = 4$ thay cho $BC = 3$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Góc với mặt phẳng đối xứng $(SAC)$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $6$, cạnh bên $SA \perp (ABCD)$ và $SA = 6$. Gọi $\varphi$ là góc giữa đường thẳng $SB$ và mặt phẳng $(SAC)$. Tính số đo góc $\varphi$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Giao điểm của $SB$ và $(SAC)$ là $S$. Gọi $O$ là tâm hình vuông $ABCD$.
- Vì $BO \perp AC$ (hai đường chéo hình vuông) và $BO \perp SA$ (do $SA \perp (ABCD)$) nên $BO \perp (SAC)$.
- Vậy $O$ là hình chiếu vuông góc của $B$ lên $(SAC)$, hình chiếu của $SB$ lên $(SAC)$ là $SO$, nên $\varphi = (SB, (SAC)) = \widehat{BSO}$ (trong $\triangle SOB$ vuông tại $O$).
- Tính các cạnh:
  + $BO = \dfrac{BD}{2} = \dfrac{6\sqrt{2}}{2} = 3\sqrt{2}$.
  + $SB = \sqrt{SA^2 + AB^2} = \sqrt{6^2 + 6^2} = 6\sqrt{2}$.
- Trong $\triangle SOB$ vuông tại $O$:
  $$\sin\varphi = \frac{BO}{SB} = \frac{3\sqrt{2}}{6\sqrt{2}} = \frac{1}{2} \Rightarrow \varphi = 30^\circ$$
- **Đáp số:** `30`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Góc giữa $SA$ và mặt bên xiên $(SBD)$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình thoi tâm $O$ cạnh bằng $5$, đường chéo $BD = 8$. Cạnh bên $SA \perp (ABCD)$ và $SA = 4$. Gọi $\varphi$ là góc giữa đường thẳng $SA$ và mặt phẳng $(SBD)$. Tính giá trị $\sin\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Giao điểm của $SA$ và $(SBD)$ là $S$.
- Trong hình thoi $ABCD$ tâm $O$: $BO = \dfrac{BD}{2} = 4$, $AO \perp BD$, nên $AO = \sqrt{AB^2 - BO^2} = \sqrt{5^2 - 4^2} = 3$.
- Vì $BD \perp AC$ và $BD \perp SA$ nên $BD \perp (SAC)$.
- Trong mặt phẳng $(SAC)$, kẻ $AH \perp SO$ tại $H$ ($H \in SO$). Vì $BD \perp (SAC)$ nên $BD \perp AH$, kết hợp $AH \perp SO \Rightarrow AH \perp (SBD)$.
- Do đó $H$ là hình chiếu của $A$ lên $(SBD)$, hình chiếu của $SA$ lên $(SBD)$ là $SH$ (nằm trên $SO$), và $\varphi = (SA, (SBD)) = \widehat{ASH} = \widehat{ASO}$.
- Trong $\triangle SAO$ vuông tại $A$ ($SA = 4, AO = 3$): $SO = \sqrt{SA^2 + AO^2} = \sqrt{4^2 + 3^2} = 5$.
- Vậy $\sin\varphi = \sin\widehat{ASO} = \dfrac{AO}{SO} = \dfrac{3}{5} = 0{,}6$.
- **Đáp số:** `0,6`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 24 – Dạng 03: Góc với mặt đứng & mặt bên (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi đã xác định đúng điểm nào phải hạ vuông góc lên mặt phẳng đích chưa, dùng đúng cạnh vuông góc (BO hay BC) chưa, và ở Câu 4 có chứng minh được AH ⊥ (SBD) trước khi kết luận góc bằng ASO không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1, nếu tính góc giữa SC và mặt phẳng (ABC) thay vì (SAB) thì tan góc đó bằng bao nhiêu?
```

# 🔹 Bài 23 (Lớp 11) – Dạng 03: Dựng thiết diện vuông góc với đường thẳng & Tính diện tích

> **Mục tiêu:** Biết cách dựng mặt phẳng $(\alpha)$ đi qua một điểm $M$ cho trước và vuông góc với đường thẳng $\Delta$, tìm chính xác đa giác thiết diện bằng quan hệ song song – vuông góc rồi tính diện tích thiết diện đó.

---

## 1. Quy trình chuẩn dựng thiết diện của $(\alpha)$ đi qua $M$ và $(\alpha) \perp \Delta$

| Cách dựng | Cách làm chi tiết | Khi nào dùng? |
|---|---|---|
| **Cách 1: Kẻ song song với mặt phẳng vuông góc sẵn có** | Nếu đã chứng minh được $\Delta \perp (P)$ sẵn có, thì $(\alpha) \parallel (P)$. Từ $M$ chỉ cần kẻ các đường lần lượt **song song với các giao tuyến/cạnh của $(P)$** trên từng mặt của hình chóp/lăng trụ. | Nhanh nhất khi $\Delta$ là cạnh đáy ($AB, AD$) hoặc đường chéo ($BD$) với $SA \perp$ đáy. |
| **Cách 2: Dựng hai đường cắt nhau vuông góc với $\Delta$** | Qua $M$ dựng $2$ đường thẳng $a, b$ (nằm trên hai mặt phẳng chứa $M$) sao cho $a \perp \Delta$ và $b \perp \Delta$. Mở rộng mặt phẳng $(a, b)$ tìm giao tuyến với các mặt còn lại. | Khi chưa có sẵn mặt phẳng $(P) \perp \Delta$ (ví dụ $\Delta$ là cạnh bên $SC$ của chóp đều). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm kích thước thiết diện bằng đúng kích thước mặt song song với nó:** Ví dụ $(\alpha) \parallel (BCC'B')$ đi qua trung điểm $M$ của $AB$ trong *lăng trụ tam giác*, nhiều bạn lấy luôn chiều rộng bằng $BC$ mà quên thu nhỏ theo tỉ lệ Thales $\dfrac{AM}{AB} = \dfrac{1}{2}$.
2. **Xác định sai giao tuyến trên mặt đáy hoặc mặt bên** khi điểm $M$ nằm trên cạnh nghiêng, dẫn đến thiếu một cạnh của thiết diện (tứ giác biến thành tam giác hoặc ngược lại).
3. **Không chứng minh góc vuông của thiết diện (hình thang vuông / hình chữ nhật)** trước khi dùng công thức diện tích.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Thiết diện lăng trụ đứng vuông góc cạnh đáy)
Cho hình lăng trụ đứng $ABC.A'B'C'$ có đáy $ABC$ là tam giác vuông tại $B$, $AB = 6$, $BC = 8$ và cạnh bên $AA' = 5$. Gọi $(\alpha)$ là mặt phẳng đi qua trung điểm $M$ của cạnh $AB$ và vuông góc với $AB$. Tính diện tích thiết diện của $(\alpha)$ cắt hình lăng trụ.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì $\triangle ABC$ vuông tại $B$ nên $BC \perp AB$; lại có lăng trụ đứng nên $BB' \perp AB$. Suy ra $AB \perp (BCC'B')$.
- Vì $(\alpha) \perp AB$ nên $(\alpha) \parallel (BCC'B')$.
- Từ $M$ (trung điểm $AB$), mặt phẳng $(\alpha)$ cắt các mặt của lăng trụ theo các giao tuyến song song với $BC$ và $BB'$:
  + Trong $(ABC)$: qua $M$ kẻ $MN \parallel BC$ ($N \in AC$) $\Rightarrow N$ là trung điểm $AC$, nên $MN = \dfrac{BC}{2} = \dfrac{8}{2} = 4$.
  + Trong $(ABB'A')$: qua $M$ kẻ $MQ \parallel AA'$ ($Q \in A'B'$) $\Rightarrow MQ = AA' = 5$.
  + Tương tự qua $N$ kẻ $NP \parallel CC'$ ($P \in A'C'$), nối $PQ \parallel B'C'$.
- Do $MQ \perp (ABC)$ nên $MQ \perp MN$. Vậy thiết diện $MNPQ$ là **hình chữ nhật** kích thước $MN = 4$ và $MQ = 5$:
  $$S_{MNPQ} = 4 \cdot 5 = 20$$
- **Đáp số:** `20` *(Bẫy: lấy luôn $8 \cdot 5 = 40$ mà quên tỉ lệ đường trung bình $MN = \dfrac{1}{2}BC$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Thiết diện hình thang vuông trong hình chóp $S.ABCD$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $6$, cạnh bên $SA \perp (ABCD)$ và $SA = 8$. Mặt phẳng $(\alpha)$ đi qua trung điểm $M$ của cạnh $AB$ và vuông góc với $AB$. Tính diện tích thiết diện của $(\alpha)$ và hình chóp $S.ABCD$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $AB \perp AD$ và $AB \perp SA$ nên $AB \perp (SAD)$, suy ra $(\alpha) \parallel (SAD)$.
- Tìm các giao tuyến của $(\alpha)$ qua $M$:
  + Trong $(ABCD)$: qua $M$ kẻ $MN \parallel AD$ ($N \in CD$) $\Rightarrow N$ là trung điểm $CD$, $MN = AD = 6$.
  + Trong $(SAB)$: qua $M$ kẻ $MQ \parallel SA$ ($Q \in SB$) $\Rightarrow Q$ là trung điểm $SB$, $MQ = \dfrac{SA}{2} = 4$.
  + Trong $(SBC)$: giao tuyến qua $Q$ song song với $BC$ (vì $BC \parallel AD \subset (SAD)$) cắt $SC$ tại trung điểm $P \Rightarrow PQ = \dfrac{BC}{2} = 3$ và $PQ \parallel MN$.
- Vì $MQ \parallel SA$ và $SA \perp (ABCD)$ nên $MQ \perp MN$.
- Thiết diện $MNPQ$ là **hình thang vuông** tại $M, Q$ với hai đáy $MN = 6,\; PQ = 3$ và chiều cao $MQ = 4$:
  $$S_{MNPQ} = \frac{(MN + PQ) \cdot MQ}{2} = \frac{(6 + 3) \cdot 4}{2} = 18$$
- **Đáp số:** `18`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thiết diện vuông góc đường chéo đáy $BD$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $6$, cạnh bên $SA \perp (ABCD)$ và $SA = 8$. Mặt phẳng $(\alpha)$ đi qua trung điểm $M$ của cạnh $AB$ và vuông góc với đường chéo $BD$. Gọi $S$ là diện tích thiết diện của $(\alpha)$ cắt hình chóp. Tính $S^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì $BD \perp AC$ (hình vuông) và $BD \perp SA$ (do $SA \perp (ABCD)$) nên $BD \perp (SAC) \Rightarrow (\alpha) \parallel (SAC)$.
- Tìm giao tuyến của $(\alpha)$ qua trung điểm $M$ của $AB$:
  + Trong $(ABCD)$: qua $M$ kẻ $MN \parallel AC$ ($N \in BC$) $\Rightarrow N$ là trung điểm $BC$, và $MN = \dfrac{AC}{2} = \dfrac{6\sqrt{2}}{2} = 3\sqrt{2}$.
  + Trong $(SAB)$: qua $M$ kẻ $MQ \parallel SA$ ($Q \in SB$) $\Rightarrow Q$ là trung điểm $SB$, và $MQ = \dfrac{SA}{2} = 4$.
  + Trong $(SBC)$: nối $N$ với $Q$ tạo thành cạnh thứ ba (vì $(\alpha)$ không cắt các cạnh $AD, SD, SC, CD$).
- Vì $MQ \parallel SA \perp (ABCD)$ nên $MQ \perp MN$. Thiết diện là **tam giác vuông** $\triangle MNQ$ tại $M$:
  $$S = \frac{1}{2} \cdot MN \cdot MQ = \frac{1}{2} \cdot 3\sqrt{2} \cdot 4 = 6\sqrt{2} \Rightarrow S^2 = 72$$
- **Đáp số:** `72`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Mặt phẳng qua tâm đáy vuông góc cạnh bên $SC$)
Cho hình chóp tứ giác đều $S.ABCD$ có tất cả các cạnh (cạnh đáy và cạnh bên) đều bằng $6$. Gọi $O$ là tâm của đáy $ABCD$ và $(P)$ là mặt phẳng đi qua $O$ và vuông góc với cạnh bên $SC$. Gọi $S_{\text{td}}$ là diện tích thiết diện của $(P)$ và hình chóp. Tính $S_{\text{td}}^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Kiểm tra tính chất vuông góc trong $(SAC)$:
  + $AC = 6\sqrt{2}$, $SA = SC = 6 \Rightarrow SA^2 + SC^2 = 36 + 36 = 72 = AC^2 \Rightarrow SA \perp SC$.
- Tìm hai đường vuông góc với $SC$ đi qua $O$:
  + Vì chóp đều nên $SO \perp (ABCD) \Rightarrow SO \perp BD$; lại có $AC \perp BD \Rightarrow BD \perp (SAC) \Rightarrow BD \perp SC$. Vì $O \in BD$ nên đường thẳng $BD$ nằm hoàn toàn trong $(P)$!
  + Trong $(SAC)$, qua $O$ kẻ đường thẳng vuông góc với $SC$: vì $SA \perp SC$ nên đường này song song với $SA$, cắt $SC$ tại trung điểm $M$ của $SC$, với $OM = \dfrac{SA}{2} = 3$.
- Vậy thiết diện của $(P)$ cắt hình chóp là $\triangle BDM$.
- Vì $BD \perp (SAC)$ nên $BD \perp OM$. Do đó $OM$ là đường cao ứng với đáy $BD = 6\sqrt{2}$ của $\triangle BDM$:
  $$S_{\text{td}} = \frac{1}{2} \cdot BD \cdot OM = \frac{1}{2} \cdot 6\sqrt{2} \cdot 3 = 9\sqrt{2} \Rightarrow S_{\text{td}}^2 = 162$$
- **Đáp số:** `162`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 23 – Dạng 03: Thiết diện vuông góc đường thẳng (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi đã xác định đúng mặt phẳng cố định nào vuông góc với đường thẳng cho trước chưa, các giao tuyến kẻ song song có đúng mặt chứa không, và ở Câu 3 có bị nhầm thiết diện thành tứ giác thay vì tam giác không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, tại sao mặt phẳng (P) đi qua O vuông góc với SC lại không cắt cạnh SA và SD?
```

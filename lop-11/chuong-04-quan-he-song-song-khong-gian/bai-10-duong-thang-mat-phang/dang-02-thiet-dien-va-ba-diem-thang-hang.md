# 🔹 Bài 10 (Lớp 11) – Dạng 02: Thiết diện & Ba điểm thẳng hàng, Đồng quy

> **Mục tiêu:** Dựng chuẩn thiết diện bằng cách nối tiếp các đoạn giao tuyến khép kín trên từng mặt của hình chóp/tứ diện; sử dụng hai mặt phẳng cắt nhau để chứng minh ba điểm thẳng hàng, ba đường thẳng đồng quy và tính toán diện tích hoặc tỉ số cạnh trên thiết diện.

---

## 1. Quy trình chuẩn dựng thiết diện & chứng minh thẳng hàng/đồng quy
- **Dựng thiết diện của hình chóp (hoặc tứ diện) khi cắt bởi mặt phẳng $(\alpha)$:**
  1. **Bước 1:** Tìm một đoạn giao tuyến có sẵn trên một mặt của hình chóp (do có $2$ điểm thuộc $(\alpha)$ cùng nằm trên mặt đó).
  2. **Bước 2 (Mở rộng mặt phẳng):** Kéo dài đoạn giao tuyến vừa có cắt các cạnh (hoặc đường kéo dài cạnh) trong chính mặt đó để tạo ra **điểm chung mới** nằm trên các mặt bên cạnh.
  3. **Bước 3 (Khép kín vòng đa giác):** Nối liên tiếp các đoạn giao tuyến trên từng mặt cho tới khi quay về đúng điểm xuất phát. Hình đa giác phẳng tạo thành trên bề mặt khối chóp chính là **thiết diện**.
- **Chứng minh $3$ điểm $A, B, C$ thẳng hàng:** Chứng minh cả $3$ điểm $A, B, C$ cùng thuộc **hai mặt phẳng phân biệt $(P)$ và $(Q)$** $\Rightarrow$ cùng nằm trên giao tuyến $\Delta = (P) \cap (Q)$.
- **Chứng minh $3$ đường thẳng $d_1, d_2, d_3$ đồng quy:**
  + Gọi $I = d_1 \cap d_2$ (chứng minh $d_1, d_2$ đồng phẳng và cắt nhau).
  + Chứng minh $I$ thuộc $d_3$ bằng cách chỉ ra $I$ thuộc hai mặt phẳng $(P), (Q)$ có giao tuyến là $d_3$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nối bừa hai điểm nằm trên hai mặt khác nhau làm một cạnh của thiết diện:** Một đoạn giao tuyến của thiết diện **bắt buộc** phải nằm hoàn toàn trên **cùng một mặt phẳng** của hình chóp (tức hai đầu mút nằm trên hai cạnh thuộc cùng một mặt!).
2. **Bỏ sót mặt bị cắt (nên đếm thiếu cạnh của thiết diện):** Ví dụ khi kéo dài $MN$ trên đáy $(ABCD)$ cắt cả $AD$ lẫn $CD$ ở phần ngoài, hai điểm mới này tiếp tục cắt thêm $SA$ và $SC$, biến thiết diện từ tứ giác thành **ngũ giác** ($5$ cạnh)!
3. **Ngộ nhận trung điểm qua hình vẽ không gian:** Trong không gian, khi một điểm chia cạnh theo tỉ lệ khác (như $AP = 2PD$), nó sẽ kéo điểm cắt trên cạnh đối diện lệch khỏi trung điểm theo định lí Menelaus — tuyệt đối không nhìn bằng mắt mà đoán trung điểm!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đếm số cạnh thiết diện)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành. Gọi $M, N, P$ lần lượt là trung điểm của các cạnh $AB, BC$ và $SD$. Mặt phẳng $(MNP)$ cắt hình chóp $S.ABCD$ theo thiết diện là một đa giác có bao nhiêu cạnh?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Trên mặt đáy $(ABCD)$, ta có đoạn giao tuyến đầu tiên là $MN$ ($M \in AB, N \in BC$).
- Kéo dài đường thẳng $MN$ trong mặt đáy $(ABCD)$:
  + $MN$ cắt đường thẳng $AD$ tại điểm $E$ (về phía $A$).
  + $MN$ cắt đường thẳng $CD$ tại điểm $F$ (về phía $C$).
- Chuyển lên hai mặt bên chứa $SD$:
  + Trong mặt phẳng $(SAD)$: $E \in AD$ và $P \in SD$, nối $EP$ cắt cạnh $SA$ tại điểm $Q$.
  + Trong mặt phẳng $(SCD)$: $F \in CD$ và $P \in SD$, nối $FP$ cắt cạnh $SC$ tại điểm $R$.
- Khép kín các đoạn giao tuyến trên $5$ mặt của hình chóp: $MN$ trên $(ABCD)$, $NR$ trên $(SBC)$, $RP$ trên $(SCD)$, $PQ$ trên $(SAD)$ và $QM$ trên $(SAB)$.
- Thiết diện thu được là **ngũ giác $MNRPQ$**, gồm $5$ cạnh.
- **Đáp số:** `5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy tỉ số trên thiết diện tứ diện)
Cho tứ diện đều $ABCD$ có tất cả các cạnh đều bằng $6$. Gọi $M, N$ lần lượt là trung điểm của $AB$ và $CD$, và $P$ là điểm thuộc cạnh $AD$ sao cho $AP = 2PD$. Biết mặt phẳng $(MNP)$ cắt cạnh $BC$ tại điểm $Q$. Tính độ dài đoạn thẳng $BQ$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Trong mặt phẳng $(ABD)$, $M$ là trung điểm $AB$ và $P \in AD$ có $\dfrac{AP}{PD} = 2$ nên $MP$ cắt đường thẳng $BD$ tại điểm $E$ (về phía $D$).
- Áp dụng định lí Menelaus cho $\triangle ABD$ với cát tuyến $M - P - E$:
  $$\frac{MA}{MB} \cdot \frac{EB}{ED} \cdot \frac{PD}{PA} = 1 \Leftrightarrow 1 \cdot \frac{EB}{ED} \cdot \frac{1}{2} = 1 \Leftrightarrow EB = 2\,ED \quad (\text{tức } D \text{ là trung điểm } EB)$$
- Trong mặt phẳng $(BCD)$, nối $E$ với $N$ (trung điểm $CD$) cắt cạnh $BC$ tại điểm $Q$ $\Rightarrow Q = BC \cap (MNP)$.
- Áp dụng định lí Menelaus cho $\triangle BCD$ với cát tuyến $E - N - Q$:
  $$\frac{NC}{ND} \cdot \frac{ED}{EB} \cdot \frac{QB}{QC} = 1 \Leftrightarrow 1 \cdot \frac{1}{2} \cdot \frac{QB}{QC} = 1 \Leftrightarrow \frac{QB}{QC} = 2$$
- Vì $Q$ nằm trên đoạn $BC = 6$ và $QB = 2\,QC$, nên $BQ = \dfrac{2}{3}BC = \dfrac{2}{3}\cdot 6 = 4$.
- **Đáp số:** `4` *(Bẫy: nhìn hình đoán nhầm $Q$ là trung điểm $BC$ sẽ trả lời sai thành `3`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Cắt khối gỗ tứ diện đều tính diện tích thiết diện)
Một khối gỗ dạng tứ diện đều $ABCD$ có tất cả các cạnh đều bằng $12\text{ cm}$. Người thợ mộc cưa khối gỗ theo mặt phẳng đi qua trung điểm $M$ của $AB$, trung điểm $N$ của $AC$ và trung điểm $P$ của $BD$. Tính **diện tích** của mặt cắt (thiết diện) thu được (đơn vị: $\text{cm}^2$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Xác định thiết diện của tứ diện $ABCD$ cắt bởi $(MNP)$:
  + Gọi $Q$ là trung điểm của cạnh $CD$. Trong $\triangle ABC$ và $\triangle DBC$, $MN$ là đường trung bình ứng với $BC$ nên $MN \parallel BC$ và $MN = \dfrac{1}{2}BC = 6\text{ cm}$; còn $PQ$ là đường trung bình $\triangle DBC$ nên $PQ \parallel BC$ và $PQ = \dfrac{1}{2}BC = 6\text{ cm}$.
  + Suy ra $MN \parallel PQ$ và $MN = PQ$, nên $M, N, Q, P$ đồng phẳng (tức $(MNP)$ cắt cạnh $CD$ đúng tại trung điểm $Q$) và $MNQP$ là hình bình hành.
- Tiếp tục kiểm tra góc và cạnh bên trong tứ diện đều $ABCD$ cạnh $12\text{ cm}$:
  + $MP$ là đường trung bình $\triangle ABD \Rightarrow MP = \dfrac{1}{2}AD = 6\text{ cm}$ và $MP \parallel AD$.
  + Trong tứ diện đều $ABCD$, cặp cạnh đối diện vuông góc với nhau ($AD \perp BC$). Vì $MP \parallel AD$ và $MN \parallel BC$ nên $MP \perp MN$.
- Do đó thiết diện $MNQP$ là **hình vuông** cạnh $6\text{ cm}$.
- Diện tích mặt cắt là $S = 6^2 = 36\text{ (cm}^2\text{)}$.
- **Đáp số:** `36`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Đồng quy & Thẳng hàng trong hình chóp tứ giác)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là tứ giác lồi ($AB$ và $CD$ cắt nhau tại điểm $E$ sao cho $EB = \dfrac{1}{2}EA$ và $EC = \dfrac{2}{3}ED$). Gọi $M$ là trung điểm của cạnh $SA$ và $N$ là điểm thuộc cạnh $SD$ sao cho $SN = \dfrac{1}{3}SD$. Mặt phẳng $(BMN)$ cắt cạnh $SC$ tại điểm $P$. Tính tỉ số $\dfrac{SP}{SC}$ (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Bước 1:** Trong $(SAD)$, $MN$ cắt đường thẳng $AD$ tại $F$ (vì $\dfrac{SM}{SA} = \dfrac{1}{2} \ne \dfrac{1}{3} = \dfrac{SN}{SD}$).
  Áp dụng Menelaus cho $\triangle SAD$ với cát tuyến $M - N - F$:
  $$\frac{MS}{MA}\cdot \frac{FA}{FD}\cdot \frac{ND}{NS} = 1 \Leftrightarrow 1\cdot \frac{FA}{FD}\cdot \frac{2}{1} = 1 \Leftrightarrow FD = 2\,FA \quad (\text{tức } A \text{ là trung điểm } DF)$$
- **Bước 2:** Trong mặt đáy $(ABCD)$, $B$ và $F$ cùng thuộc $(BMN) \cap (ABCD)$, nối $BF$ cắt đường thẳng $CD$ (tức đường $ED$) tại $G$.
  Áp dụng Menelaus cho $\triangle EAD$ với cát tuyến $F - B - G$:
  $$\frac{FA}{FD}\cdot \frac{GD}{GE}\cdot \frac{BE}{BA} = 1 \Leftrightarrow \frac{1}{2}\cdot \frac{GD}{GE}\cdot 1 = 1 \Leftrightarrow GD = 2\,GE$$
  Vì $G$ nằm trên đường thẳng $ED$ ($EC = \dfrac{2}{3}ED$), hệ thức $GD = 2\,GE$ cho thấy $G$ nằm giữa $E$ và $D$ với $EG = \dfrac{1}{3}ED$, nên $GC = EC - EG = \dfrac{1}{3}ED$ và $GD = \dfrac{2}{3}ED$. Tức là **$C$ là trung điểm của đoạn $GD$** ($\dfrac{GC}{GD} = \dfrac{1}{2}$).
- **Bước 3:** Điểm $G \in CD \subset (SCD)$ và $G \in BF \subset (BMN)$, nên giao tuyến $(BMN) \cap (SCD) = NG$. Trong $(SCD)$, $NG$ cắt $SC$ tại $P$.
  Áp dụng Menelaus cho $\triangle SCD$ với cát tuyến $N - P - G$:
  $$\frac{PS}{PC}\cdot \frac{GC}{GD}\cdot \frac{ND}{NS} = 1 \Leftrightarrow \frac{PS}{PC}\cdot \frac{1}{2}\cdot 2 = 1 \Leftrightarrow \frac{PS}{PC} = 1$$
- Suy ra $P$ là trung điểm của cạnh $SC$, do đó $\dfrac{SP}{SC} = 0{,}5$.
- **Đáp số:** `0,5`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 10 – Dạng 02: Thiết diện & Thẳng hàng, Đồng quy (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: mỗi đoạn giao tuyến của thiết diện tôi vẽ có nằm trọn trên cùng một mặt của hình chóp không, tôi có đếm đủ tất cả các mặt bị cắt không, hay ở Câu 2 và Câu 4 tôi có áp dụng đúng định lí Menelaus cho đúng tam giác không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm thiết diện của tứ diện ABCD cắt bởi (MNP) với M, N, P trên 3 cạnh không đồng quy để tôi luyện tiếp.
```

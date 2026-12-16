# 🔹 Bài 12 (Lớp 11) – Dạng 01: Đường thẳng song song mặt phẳng & Thiết diện

> **Mục tiêu:** Nắm chắc dấu hiệu nhận biết $d \parallel (P)$ (không bao giờ quên điều kiện $d \not\subset (P)$), vận dụng thành thạo định lí giao tuyến song song để dựng nhanh thiết diện hình bình hành, hình thang, ngũ giác và tính chính xác chu vi, tỉ số cạnh.

---

## 1. Hai định lí cốt lõi & Quy trình dựng thiết diện song song
- **Định lí 1 (Dấu hiệu chứng minh $d \parallel (P)$):**
  $$\begin{cases} d \not\subset (P) \\ d \parallel d' \\ d' \subset (P) \end{cases} \Longrightarrow d \parallel (P)$$
- **Định lí 2 (Dùng để dựng giao tuyến khi biết $a \parallel (P)$):**
  $$\begin{cases} a \parallel (P) \\ a \subset (Q) \\ (P) \cap (Q) = b \end{cases} \Longrightarrow b \parallel a$$
- **Quy trình $3$ bước dựng thiết diện qua $M$ và song song với đường thẳng $d$ (hoặc song song hai đường $a, b$):**
  1. Chọn mặt phẳng $(Q)$ chứa $M$ và song song với $d$ (tức $(Q)$ chứa đường thẳng $d' \parallel d$, thường là mặt phẳng chứa sẵn $d$).
  2. Từ điểm $M \in (\alpha) \cap (Q)$, kẻ đường thẳng **song song với $d$** nằm trọn trong $(Q)$ để cắt các cạnh của $(Q)$ tại điểm mới.
  3. Từ các điểm mới thu được, tiếp tục chuyển sang mặt phẳng bên cạnh có chứa đường thẳng song song với $d$ (hoặc nối trực tiếp các điểm cùng thuộc một mặt) cho đến khi khép kín đa giác thiết diện.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên điều kiện $d \not\subset (P)$ khi phát biểu định lí $d \parallel (P)$:** Nếu chỉ nói *"đường thẳng $d$ song song với một đường thẳng $d' \subset (P)$ thì $d \parallel (P)$"* là **SAI**, vì $d$ hoàn toàn có thể nằm **bên trong** $(P)$!
2. **Ngộ nhận rằng $d \parallel (P)$ thì $d$ song song với *mọi* đường thẳng trong $(P)$:** Thực tế trong $(P)$ có vô số đường thẳng **chéo nhau** với $d$!
3. **Nhầm tỉ số Thales khi điểm $M$ chia đoạn $AB$ theo tỉ lệ khác nhau:** Với tứ diện $ABCD$ có $AM = \dfrac{1}{3}AB$, đoạn giao tuyến song song với $BD$ đi qua $M$ nằm trong $\triangle ABD$ có tỉ số theo đỉnh $A$ là **$\dfrac{AM}{AB} = \dfrac{1}{3}$**; còn đoạn song song với $AC$ nằm trong $\triangle ABC$ lại có tỉ số theo đỉnh $B$ là **$\dfrac{BM}{BA} = \dfrac{2}{3}$**!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Dấu hiệu nhận biết $d \parallel (P)$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành tâm $O$. Gọi $M, N$ lần lượt là trung điểm của các cạnh $SA$ và $SC$. Xét $4$ khẳng định sau:
(1) Đường thẳng $MN$ song song với mặt phẳng $(ABCD)$.
(2) Đường thẳng $OM$ song song với mặt phẳng $(SBC)$.
(3) Nếu một đường thẳng $d$ song song với một đường thẳng $d'$ nằm trong mặt phẳng $(P)$ thì chắc chắn $d \parallel (P)$.
(4) Nếu đường thẳng $d$ song song với mặt phẳng $(P)$ thì $d$ song song với mọi đường thẳng nằm trong $(P)$.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) Trong $\triangle SAC$, $MN$ là đường trung bình nên $MN \parallel AC$. Lại có $AC \subset (ABCD)$ và $MN \not\subset (ABCD) \Rightarrow MN \parallel (ABCD)$: **Đúng**.
- (2) Trong $\triangle SAC$, $O$ là trung điểm $AC$ và $M$ là trung điểm $SA$ nên $OM$ là đường trung bình $\Rightarrow OM \parallel SC$. Vì $SC \subset (SBC)$ và $OM \not\subset (SBC) \Rightarrow OM \parallel (SBC)$: **Đúng**.
- (3) Thiếu điều kiện $d \not\subset (P)$ (vì $d$ có thể nằm trong $(P)$): **Sai**.
- (4) Trong $(P)$ chỉ có các đường thẳng song song hoặc **chéo nhau** với $d$: **Sai**.
- Có $2$ khẳng định đúng là (1) và (2).
- **Đáp số:** `2`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy tỉ số ngược đầu đoạn thẳng trên tứ diện)
Cho tứ diện $ABCD$ có $AC = 12\text{ cm}$ và $BD = 18\text{ cm}$. Gọi $M$ là điểm thuộc cạnh $AB$ sao cho $AM = \dfrac{1}{3}AB$. Mặt phẳng $(\alpha)$ đi qua $M$ và **song song với cả hai đường thẳng $AC$ và $BD$**, cắt các cạnh $BC, CD, DA$ lần lượt tại $N, P, Q$. Tính **chu vi** của thiết diện $MNPQ$ (đơn vị: cm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- **Dựng thiết diện:**
  + Vì $(\alpha) \parallel AC$ và $M \in (\alpha) \cap (ABC)$, giao tuyến với $(ABC)$ là $MN \parallel AC$ ($N \in BC$). Tương tự, trên $(ACD)$ có $PQ \parallel AC$.
  + Vì $(\alpha) \parallel BD$ và $M \in (\alpha) \cap (ABD)$, giao tuyến với $(ABD)$ là $MQ \parallel BD$ ($Q \in AD$). Tương tự, trên $(BCD)$ có $NP \parallel BD$.
  + Vậy thiết diện $MNPQ$ là hình bình hành.
- **Tính độ dài hai cạnh kề (cẩn thận hai tỉ số khác đỉnh!):**
  + Trong $\triangle ABC$, vì $MN \parallel AC$ nên theo Thales tính từ đỉnh **$B$**:
    $$\frac{MN}{AC} = \frac{BM}{BA} = \frac{2}{3} \Rightarrow MN = \frac{2}{3}\cdot 12 = 8\text{ (cm)}$$
  + Trong $\triangle ABD$, vì $MQ \parallel BD$ nên theo Thales tính từ đỉnh **$A$**:
    $$\frac{MQ}{BD} = \frac{AM}{AB} = \frac{1}{3} \Rightarrow MQ = \frac{1}{3}\cdot 18 = 6\text{ (cm)}$$
- Chu vi hình bình hành $MNPQ$ là $2(MN + MQ) = 2(8 + 6) = 28\text{ (cm)}$.
- **Đáp số:** `28` *(Bẫy: dùng chung tỉ số $\dfrac{1}{3}$ cho cả hai cạnh sẽ ra `20`, hoặc dùng chung $\dfrac{2}{3}$ ra `40`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Thiết diện hình thang cân trên khối chóp đều)
Một khối gỗ trang trí dạng hình chóp tứ giác đều $S.ABCD$ có tất cả các cạnh đáy và cạnh bên đều bằng $15\text{ cm}$. Gọi $M$ là điểm thuộc cạnh $AB$ sao cho $AM = 5\text{ cm}$. Người thợ cưa khối gỗ theo mặt phẳng $(\alpha)$ đi qua $M$ và **song song với hai đường thẳng $AD$ và $SB$**. Tính **chu vi** của mặt cắt (thiết diện) thu được (đơn vị: cm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- **Bước 1 (Dựng khép kín thiết diện của $S.ABCD$ cắt bởi $(\alpha)$):**
  + Trong đáy $(ABCD)$: $(\alpha) \parallel AD \Rightarrow$ qua $M \in AB$ kẻ $MN \parallel AD$ ($N \in CD$). Vì $ABCD$ là hình vuông cạnh $15\text{ cm}$ nên $MN = AD = 15\text{ cm}$ và $DN = AM = 5\text{ cm}$.
  + Trong $(SAB)$: $(\alpha) \parallel SB \Rightarrow$ qua $M \in AB$ kẻ $MQ \parallel SB$ ($Q \in SA$). Theo Thales, $\dfrac{AQ}{AS} = \dfrac{MQ}{SB} = \dfrac{AM}{AB} = \dfrac{5}{15} = \dfrac{1}{3}$, nên $MQ = \dfrac{1}{3}\cdot 15 = 5\text{ cm}$ và $SQ = \dfrac{2}{3}SA = 10\text{ cm}$.
  + Trong $(SAD)$: $(\alpha) \parallel AD \Rightarrow$ qua $Q \in SA$ kẻ $QP \parallel AD$ ($P \in SD$). Theo Thales, $\dfrac{QP}{AD} = \dfrac{SQ}{SA} = \dfrac{2}{3} \Rightarrow QP = \dfrac{2}{3}\cdot 15 = 10\text{ cm}$, và $DP = \dfrac{1}{3}SD = 5\text{ cm}$.
  + Thiết diện là hình thang $MNPQ$.
- **Bước 2 (Tính cạnh còn lại $NP$):**
  Trong $\triangle SCD$ đều cạnh $15\text{ cm}$ ($\widehat{SDC} = 60^\circ$), có $DN = 5\text{ cm}$ và $DP = 5\text{ cm}$, nên $\triangle DNP$ là tam giác đều cạnh $5\text{ cm} \Rightarrow NP = 5\text{ cm}$.
- Chu vi thiết diện $MNPQ$ là: $MN + NP + PQ + QM = 15 + 5 + 10 + 5 = 35\text{ (cm)}$.
- **Đáp số:** `35`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Thiết diện ngũ giác song song $BD$ và $SC$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành tâm $O$. Gọi $M$ là điểm thuộc cạnh $SA$ sao cho $SM = \dfrac{1}{3}SA$. Mặt phẳng $(\alpha)$ đi qua $M$ và **song song với cả hai đường thẳng $BD$ và $SC$**, cắt hình chóp $S.ABCD$ theo thiết diện là một đa giác có $k$ cạnh, đồng thời cắt cạnh $SB$ tại điểm $R$. Tính giá trị biểu thức $T = k + 6\cdot \dfrac{SR}{SB}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Bước 1 (Tìm giao điểm $E$ trên $AC$):**
  Trong mặt phẳng $(SAC)$, vì $(\alpha) \parallel SC$ và $M \in SA$, giao tuyến của $(\alpha)$ và $(SAC)$ qua $M$ song song $SC$, cắt $AC$ tại $E$.
  Theo định lí Thales trong $\triangle SAC$: $\dfrac{CE}{CA} = \dfrac{SM}{SA} = \dfrac{1}{3}$.
  Vì $O$ là trung điểm $AC$ nên $CO = \dfrac{1}{2}CA$, suy ra $CE = \dfrac{2}{3}CO$ (tức $E$ nằm giữa $O$ và $C$).
- **Bước 2 (Mở rộng xuống đáy $(ABCD)$):**
  Trong $(ABCD)$, vì $(\alpha) \parallel BD$ và $E \in OC$, giao tuyến qua $E$ song song $BD$ cắt $BC$ tại $P$ và cắt $CD$ tại $Q$.
  Theo Thales trong $\triangle OBC$ và $\triangle ODC$: $\dfrac{CP}{CB} = \dfrac{CQ}{CD} = \dfrac{CE}{CO} = \dfrac{2}{3}$.
- **Bước 3 (Dựng giao tuyến trên hai mặt bên $(SBC)$ và $(SCD)$):**
  + Trong $(SBC)$, $(\alpha) \parallel SC \Rightarrow$ qua $P \in BC$ kẻ $PR \parallel SC$ ($R \in SB$). Theo Thales:
    $$\frac{SR}{SB} = \frac{CP}{CB} = \frac{2}{3}$$
  + Tương tự trong $(SCD)$, qua $Q \in CD$ kẻ $QK \parallel SC$ ($K \in SD$) với $\dfrac{SK}{SD} = \dfrac{CQ}{CD} = \dfrac{2}{3}$.
  + Nối $MR$ trên $(SAB)$ và $MK$ trên $(SAD)$ để khép kín vòng đa giác.
- Thiết diện thu được là **ngũ giác $MRPQT$** (có $5$ đỉnh $M \in SA,\; R \in SB,\; P \in BC,\; Q \in CD,\; K \in SD$), nên số cạnh $k = 5$, và $\dfrac{SR}{SB} = \dfrac{2}{3}$.
- Vậy $T = 5 + 6\cdot \dfrac{2}{3} = 5 + 4 = 9$.
- **Đáp số:** `9`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 12 – Dạng 01: Đường thẳng song song mặt phẳng & Thiết diện (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhớ điều kiện d ⊄ (P) khi chứng minh d || (P) không, ở Câu 2 có phân biệt đúng tỉ số AM/AB và BM/BA cho hai phương song song BD và AC không, hay ở Câu 4 có dùng đúng trục (SAC) và tâm O để tìm tỉ số trên mặt phẳng đáy không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm thiết diện của hình chóp S.ABCD cắt bởi mặt phẳng qua trọng tâm G của ΔSAB và song song với (SBC) hay với BC và SA để tôi luyện tiếp.
```

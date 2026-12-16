# 🔹 Bài 26 (Lớp 11) – Dạng 01: Khoảng cách từ điểm đến đường thẳng & đến mặt phẳng (Kỹ thuật dời điểm)

> **Mục tiêu:** Thành thạo quy trình $2$ nét kẻ tính khoảng cách từ chân đường cao $A$ đến mặt bên $(SBC)$ hoặc $(SBD)$, đồng thời nắm vững kỹ thuật **dời điểm** (tỉ lệ cắt nhau và song song) để đưa mọi điểm lạ về chân đường cao.

---

## 1. Bảng quy trình chuẩn tính $d(M, a)$ và $d(M, (P))$

| Bài toán | Quy trình dựng đoạn vuông góc | Công thức / Tỉ lệ vàng |
|---|---|---|
| **$d(M, a)$** *(từ điểm tới đường thẳng)* | Đưa $M$ và $a$ về cùng $1$ mặt phẳng $\Rightarrow$ tìm chân đường cao $MH \perp a$. | Dùng Pytago, hệ thức lượng tam giác vuông, hoặc $\dfrac{2S_{\triangle MAB}}{AB}$. |
| **$d(A, (P))$** *(từ chân đường cao $A$ tới mặt bên)* | **2 nét kẻ chuẩn:**<br>1. Từ $A$ kẻ $AI \perp \text{cạnh đáy}$ ($I \in \text{cạnh đáy}$).<br>2. Trong $(SAI)$, kẻ **$AH \perp SI$** $\Rightarrow d(A, (P)) = AH$. | $\dfrac{1}{AH^2} = \dfrac{1}{SA^2} + \dfrac{1}{AI^2}$ hay $AH = \dfrac{SA\cdot AI}{\sqrt{SA^2 + AI^2}}$. |
| **Dời điểm $M \rightarrow A$** *(khi $MA \cap (P) = \{I\}$)* | So sánh khoảng cách theo đoạn nối tới **giao điểm $I$**. | **$\dfrac{d(M, (P))}{d(A, (P))} = \dfrac{IM}{IA}$** *(nếu $MA \parallel (P)$ thì $d(M, (P)) = d(A, (P))$!)*. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lấy nhầm tỉ số dời điểm:** Khi $AM$ cắt $(P)$ tại $B$ với $AM = \frac{1}{3}AB$, nhiều bạn vội nhân $\frac{1}{3}$ thay vì phải nhân **$\frac{MB}{AB} = \frac{2}{3}$** (luôn lấy đoạn nối tới **giao điểm $B$** với mặt phẳng!).
2. **Kẻ nhầm nét thứ nhất không vuông góc với cạnh đáy:** Ví dụ với $d(A, (SBC))$ khi $\triangle ABC$ vuông tại $C$ (không phải $B$), đường vuông góc phải kẻ là $AC$ chứ không phải $AB$.
3. **Cố dựng trực tiếp đường vuông góc từ một điểm khó (như $B, M, G$) lên $(SCD)$** thay vì dời về chân đường cao $A$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Khoảng cách từ điểm đến đường thẳng)
Cho hình chóp $S.ABC$ có $SA \perp (ABC)$, đáy $ABC$ là tam giác vuông tại $B$, $AB = 6,\; BC = 8$ và $SA = 8$. Tính khoảng cách từ đỉnh $S$ đến đường thẳng $BC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì $\triangle ABC$ vuông tại $B$ nên $BC \perp AB$; lại có $SA \perp (ABC) \Rightarrow BC \perp SA$.
- Suy ra $BC \perp (SAB) \Rightarrow BC \perp SB$ tại $B$.
- Do đó hình chiếu vuông góc của $S$ lên đường thẳng $BC$ chính là điểm $B$, nên khoảng cách cần tìm là đoạn $SB$:
  $$d(S, BC) = SB = \sqrt{SA^2 + AB^2} = \sqrt{8^2 + 6^2} = 10$$
- **Đáp số:** `10`

</details>

---

### 🟡 Câu 2 (Mức 2 — Khoảng cách từ chân đường cao $A$ đến $(SBD)$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình thoi tâm $O$ cạnh bằng $5$, đường chéo $BD = 8$, cạnh bên $SA \perp (ABCD)$ và $SA = 4$. Tính khoảng cách từ điểm $A$ đến mặt phẳng $(SBD)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Trong hình thoi $ABCD$ tâm $O$: $BO = \dfrac{BD}{2} = 4$ và $AO \perp BD$, nên $AO = \sqrt{AB^2 - BO^2} = \sqrt{5^2 - 4^2} = 3$.
- Nét 1 đã có sẵn $AO \perp BD$. Lại có $SA \perp BD \Rightarrow BD \perp (SAO) \Rightarrow (SBD) \perp (SAO)$ theo giao tuyến $SO$.
- Nét 2: Trong $\triangle SAO$ vuông tại $A$, kẻ $AH \perp SO$ ($H \in SO$) $\Rightarrow AH \perp (SBD) \Rightarrow d(A, (SBD)) = AH$.
- Với $SA = 4,\; AO = 3 \Rightarrow SO = \sqrt{4^2 + 3^2} = 5$:
  $$AH = \frac{SA \cdot AO}{SO} = \frac{4 \cdot 3}{5} = 2{,}4$$
- **Đáp số:** `2,4`

</details>

---

### 🟠 Câu 3 (Mức 3 — Gài bẫy tỉ lệ dời điểm qua giao điểm)
Cho hình chóp $S.ABC$ có $SA \perp (ABC)$, đáy $ABC$ là tam giác vuông tại $B$ với $AB = 6,\; BC = 8$ và $SA = 8$. Trên cạnh $AB$ lấy điểm $M$ sao cho $AM = 2$. Tính khoảng cách từ điểm $M$ đến mặt phẳng $(SBC)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Trước hết tính $d(A, (SBC))$: vì $BC \perp (SAB)$, trong $(SAB)$ kẻ $AH \perp SB \Rightarrow AH \perp (SBC)$.
  + Với $SA = 8,\; AB = 6 \Rightarrow SB = 10 \Rightarrow d(A, (SBC)) = AH = \dfrac{SA \cdot AB}{SB} = \dfrac{8 \cdot 6}{10} = 4{,}8$.
- Dùng kỹ thuật **dời điểm**: đường thẳng $AM$ cắt mặt phẳng $(SBC)$ tại điểm **$B$**, với $MB = AB - AM = 6 - 2 = 4$.
- Suy ra tỉ lệ khoảng cách:
  $$\frac{d(M, (SBC))}{d(A, (SBC))} = \frac{MB}{AB} = \frac{4}{6} = \frac{2}{3} \Rightarrow d(M, (SBC)) = \frac{2}{3} \cdot 4{,}8 = 3{,}2$$
- **Đáp số:** `3,2` *(Bẫy: lấy nhầm tỉ số $\dfrac{AM}{AB} = \dfrac{1}{3}$ ra $1{,}6$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Dời điểm trên đáy hình thang vuông)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình thang vuông tại $A$ và $B$ với $AB = BC = 6$, $AD = 12$. Cạnh bên $SA \perp (ABCD)$ và $SA = 6\sqrt{2}$. Tính khoảng cách từ điểm $B$ đến mặt phẳng $(SCD)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Bước 1 — Tìm $d(A, (SCD))$:**
  + Trong hình thang vuông $ABCD$ ($AB = BC = 6, AD = 12$), gọi $I$ là trung điểm $AD$ thì $ABCI$ là hình vuông cạnh $6 \Rightarrow CI = ID = 6$ và $CI \perp AD$, suy ra $\triangle ACD$ vuông cân tại $C$ với $AC = CD = 6\sqrt{2}$ (hoặc dùng Pytago: $AC^2 + CD^2 = 72 + 72 = 144 = AD^2 \Rightarrow AC \perp CD$).
  + Vì $CD \perp AC$ và $CD \perp SA \Rightarrow CD \perp (SAC)$. Trong $(SAC)$, kẻ $AH \perp SC \Rightarrow AH \perp (SCD) \Rightarrow d(A, (SCD)) = AH$.
  + Trong $\triangle SAC$ vuông cân tại $A$ ($SA = AC = 6\sqrt{2}$): $SC = 12 \Rightarrow AH = \dfrac{6\sqrt{2}\cdot 6\sqrt{2}}{12} = 6$.
- **Bước 2 — Dời từ $A$ sang $B$:**
  + Trong mặt phẳng $(ABCD)$, $AB$ cắt $CD$ tại $E$. Vì $BC \parallel AD$ và $BC = \dfrac{1}{2}AD$ nên $BC$ là đường trung bình của $\triangle EAD \Rightarrow B$ là trung điểm của $EA$, hay $\dfrac{EB}{EA} = \dfrac{1}{2}$.
  + Vì $AB$ cắt $(SCD)$ tại $E$ nên:
    $$d(B, (SCD)) = \frac{EB}{EA} \cdot d(A, (SCD)) = \frac{1}{2} \cdot 6 = 3$$
- **Đáp số:** `3`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 26 – Dạng 01: Khoảng cách điểm đến đường và mặt (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi đã kẻ đúng 2 nét vuông góc từ chân đường cao chưa, và ở Câu 3, 4 có lấy đúng tỉ số đoạn thẳng tính từ giao điểm với mặt phẳng không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu hỏi khoảng cách từ trung điểm M của SA đến (SCD) thì bằng bao nhiêu?
```

# 🔹 Bài 24 (Lớp 11) – Dạng 01: Phép chiếu vuông góc (Hình chiếu điểm, đoạn thẳng & đa giác)

> **Mục tiêu:** Tìm chính xác hình chiếu vuông góc của một điểm, một đoạn thẳng hay một tam giác lên mặt phẳng (cả mặt đáy lẫn mặt bên), sử dụng công thức độ dài hình chiếu $A'B' = AB\cdot \cos\varphi$ và kỹ thuật hình chiếu trên cạnh bên.

---

## 1. Quy tắc chuẩn tìm Hình chiếu vuông góc lên $(P)$

| Đối tượng cần chiếu | Cách xác định hình chiếu lên $(P)$ | Lưu ý quan trọng |
|---|---|---|
| **Điểm $M$** | Tìm đường thẳng qua $M$ và **vuông góc với $(P)$**, cắt $(P)$ tại $H$ $\Rightarrow H$ là hình chiếu của $M$. | Nếu $M \in (P)$ thì hình chiếu là chính $M$. |
| **Đoạn thẳng $AB$** | Chiếu hai đầu mút $A \rightarrow A'$, $B \rightarrow B'$ lên $(P)$ $\Rightarrow$ hình chiếu là đoạn $A'B'$. | Nếu $AB \perp (P)$ thì hình chiếu thu gọn thành **1 điểm**! Độ dài $A'B' = AB \cdot \cos(AB, (P))$. |
| **Tam giác $ABC$** | Chiếu $3$ đỉnh $A, B, C$ lên $(P)$ được $A', B', C'$. | Nếu $(ABC) \perp (P)$ (như mặt $\triangle SBC$ chiếu lên $(SAB)$ khi $BC \perp (SAB)$) thì hình chiếu suy biến thành **đoạn thẳng $SB$**! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm hình chiếu của $\triangle SBC$ lên $(SAB)$ là một tam giác:** Khi $BC \perp (SAB)$, đỉnh $C$ chiếu xuống trùng với $B$, nên hình chiếu của cả tam giác $SBC$ chỉ là **đoạn thẳng $SB$** (diện tích bằng $0$).
2. **Chiếu nhầm điểm $A$ lên mặt bên $(SBC)$ ra trung điểm của $SB$:** Chỉ đúng khi $\triangle SAB$ vuông cân tại $A$ ($SA = AB$); tổng quát phải là chân đường cao $AH \perp SB$ với $SH = \dfrac{SA^2}{SB}$.
3. **Tính độ dài $A'B'$ khi biết khoảng cách hai đầu mút tới $(P)$:** Nếu $A, B$ nằm **cùng phía** với $(P)$ thì hiệu khoảng cách là $|d_A - d_B|$; nếu **khác phía** phải là tổng $d_A + d_B$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Chiếu tam giác và đoạn thẳng lên hai mặt phẳng)
Cho hình chóp $S.ABC$ có $SA \perp (ABC)$ và $\triangle ABC$ vuông tại $B$, biết $AB = 6$, $BC = 8$, $SA = 8$. Gọi $S_1$ là diện tích hình chiếu vuông góc của $\triangle SBC$ lên mặt phẳng $(ABC)$, và $L$ là độ dài hình chiếu vuông góc của đoạn $SC$ lên mặt phẳng $(SAB)$. Tính tổng $S_1 + L$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- **Tìm $S_1$:** Vì $SA \perp (ABC)$ nên hình chiếu của $S$ lên $(ABC)$ là $A$, còn $B, C \in (ABC)$ nên giữ nguyên. Do đó hình chiếu của $\triangle SBC$ lên $(ABC)$ là $\triangle ABC$:
  $$S_1 = S_{\triangle ABC} = \frac{1}{2} \cdot AB \cdot BC = \frac{1}{2} \cdot 6 \cdot 8 = 24$$
- **Tìm $L$:** Vì $BC \perp AB$ và $BC \perp SA \Rightarrow BC \perp (SAB)$, nên hình chiếu của $C$ lên $(SAB)$ là $B$. Suy ra hình chiếu của $SC$ lên $(SAB)$ là đoạn $SB$:
  $$L = SB = \sqrt{SA^2 + AB^2} = \sqrt{8^2 + 6^2} = 10$$
- Vậy $S_1 + L = 24 + 10 = 34$.
- **Đáp số:** `34`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy hình chiếu của một điểm lên mặt bên)
Cho hình chóp $S.ABC$ có $SA \perp (ABC)$, đáy $ABC$ vuông tại $B$, $SA = 8$, $AB = 6$, $BC = 8$. Gọi $H$ là hình chiếu vuông góc của điểm $A$ lên mặt phẳng $(SBC)$. Tính độ dài đoạn thẳng $SH$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Trong mặt phẳng $(SAB)$, kẻ $AH \perp SB$ tại $H$.
- Vì $BC \perp AB$ và $BC \perp SA \Rightarrow BC \perp (SAB) \Rightarrow BC \perp AH$.
- Kết hợp $AH \perp SB$ và $AH \perp BC$ ($SB \cap BC = \{B\}$) $\Rightarrow AH \perp (SBC)$. Vậy $H$ chính là hình chiếu vuông góc của $A$ lên $(SBC)$.
- Trong $\triangle SAB$ vuông tại $A$: $SB = \sqrt{SA^2 + AB^2} = \sqrt{8^2 + 6^2} = 10$.
- Áp dụng hệ thức lượng trong tam giác vuông $SAB$:
  $$SA^2 = SH \cdot SB \Rightarrow SH = \frac{SA^2}{SB} = \frac{8^2}{10} = 6{,}4$$
- **Đáp số:** `6,4` *(Bẫy: vội chia đôi $SB$ ra $SH = 5$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Độ dài hình chiếu khi biết khoảng cách tới mặt phẳng)
Cho đoạn thẳng $AB = 13$ có hai đầu mút $A, B$ nằm **cùng phía** đối với mặt phẳng $(P)$. Biết khoảng cách từ $A$ và $B$ đến mặt phẳng $(P)$ lần lượt là $4$ và $9$. Gọi $A', B'$ lần lượt là hình chiếu vuông góc của $A, B$ lên $(P)$. Tính độ dài đoạn thẳng $A'B'$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì $AA' \perp (P)$ và $BB' \perp (P)$ nên $AA' \parallel BB'$, tứ giác $ABB'A'$ là hình thang vuông tại $A', B'$ với $AA' = 4,\; BB' = 9$.
- Trong mặt phẳng $(ABB'A')$, kẻ $AH \perp BB'$ tại $H$ ($H \in BB'$). Khi đó $AHB'A'$ là hình chữ nhật nên $AH = A'B'$ và $B'H = AA' = 4$.
- Suy ra $BH = BB' - B'H = 9 - 4 = 5$.
- Áp dụng định lí Pytago trong $\triangle AHB$ vuông tại $H$:
  $$A'B' = AH = \sqrt{AB^2 - BH^2} = \sqrt{13^2 - 5^2} = 12$$
- **Đáp số:** `12`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Hình chiếu của điểm $C$ lên mặt phẳng $(AMN)$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình chữ nhật với $AB = 9,\; AD = 12$. Cạnh bên $SA \perp (ABCD)$ và $SA = 20$. Gọi $M, N$ lần lượt là hình chiếu vuông góc của $A$ lên $SB$ và $SD$. Gọi $H$ là hình chiếu vuông góc của điểm $C$ lên mặt phẳng $(AMN)$. Tính độ dài đoạn thẳng $CH$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tương tự tính chất quen thuộc của chóp $S.ABCD$:
  + $BC \perp (SAB) \Rightarrow BC \perp AM$, mà $AM \perp SB \Rightarrow AM \perp (SBC) \Rightarrow AM \perp SC$.
  + $CD \perp (SAD) \Rightarrow CD \perp AN$, mà $AN \perp SD \Rightarrow AN \perp (SCD) \Rightarrow AN \perp SC$.
- Suy ra $SC \perp (AMN)$. Gọi $K$ là giao điểm của $SC$ và $(AMN)$ thì $CK \perp (AMN)$, nghĩa là hình chiếu vuông góc $H$ của $C$ lên $(AMN)$ **trùng với $K$**, và $AK \perp SC$.
- Tính toán trong $\triangle SAC$ vuông tại $A$:
  + $AC = \sqrt{AB^2 + AD^2} = \sqrt{9^2 + 12^2} = 15$.
  + $SC = \sqrt{SA^2 + AC^2} = \sqrt{20^2 + 15^2} = 25$.
- Áp dụng hệ thức lượng trong $\triangle SAC$ vuông tại $A$ có đường cao $AK$:
  $$AC^2 = CK \cdot SC \Rightarrow CH = CK = \frac{AC^2}{SC} = \frac{15^2}{25} = \frac{225}{25} = 9$$
- **Đáp số:** `9`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 24 – Dạng 01: Phép chiếu vuông góc (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có xác định đúng chân đường vuông góc trên mặt phẳng chiếu không, ở Câu 2 có nhầm H là trung điểm SB không, và ở Câu 4 có chứng minh được SC ⊥ (AMN) để suy ra CH = CK không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, nếu hai đầu mút A và B nằm khác phía đối với (P) với cùng khoảng cách 4 và 9 (AB = 13) thì độ dài hình chiếu A'B' bằng bao nhiêu?
```

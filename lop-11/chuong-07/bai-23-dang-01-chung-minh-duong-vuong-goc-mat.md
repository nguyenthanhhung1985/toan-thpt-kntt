# 🔹 Bài 23 (Lớp 11) – Dạng 01: Chứng minh đường thẳng vuông góc với mặt phẳng & Suy ra hai đường thẳng vuông góc

> **Mục tiêu:** Thành thạo quy trình chứng minh $d \perp (P)$ bằng dấu hiệu $2$ đường thẳng cắt nhau, biết dùng kỹ thuật "bắc cầu" $d \perp (P) \Rightarrow d \perp c$ (với mọi $c \subset (P)$) để giải quyết các mô hình kinh điển của hình chóp $S.ABC$, $S.ABCD$.

---

## 1. Quy trình chuẩn "Bắc cầu" trong Không gian

| Mục tiêu | Công thức / Điều kiện chuẩn | Mô hình kinh điển hay gặp |
|---|---|---|
| **Chứng minh $d \perp (P)$** | Tìm $2$ đường thẳng **$a, b$ cắt nhau** cùng nằm trong $(P)$ sao cho:<br>$$\begin{cases} d \perp a \\ d \perp b \\ a \cap b = \{I\} \subset (P) \end{cases} \Rightarrow d \perp (P)$$ | • $BC \perp AB,\; BC \perp SA \Rightarrow BC \perp (SAB)$<br>• $BD \perp AC,\; BD \perp SA \Rightarrow BD \perp (SAC)$ |
| **Chứng minh $d \perp c$** *(khi $d, c$ chéo nhau)* | Đưa $c$ vào một mặt phẳng $(P)$ phù hợp rồi chứng minh **$d \perp (P)$** $\Rightarrow d \perp c$ | Cho $SA \perp (ABCD)$, $M$ là hình chiếu của $A$ lên $SB$ $\Rightarrow AM \perp (SBC) \Rightarrow AM \perp SC$ |

**Chú ý quan trọng với $S.ABCD$ có $SA \perp (ABCD)$:**
- Nếu đáy là **hình chữ nhật** (chỉ có góc vuông ở $4$ đỉnh): $BC \perp (SAB)$ và $CD \perp (SAD)$, nhưng **$BD$ KHÔNG vuông góc với $(SAC)$**!
- Nếu đáy là **hình vuông** (thêm $BD \perp AC$): thì có thêm **$BD \perp (SAC)$** và $AC \perp (SBD)$ (nếu là chóp đều).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên điều kiện "hai đường thẳng cắt nhau":** Nếu $d$ vuông góc với hai đường thẳng *song song* nằm trong $(P)$ thì chưa đủ kết luận $d \perp (P)$.
2. **Ngộ nhận hai đường chéo hình chữ nhật vuông góc:** Khi đáy $ABCD$ là hình chữ nhật (không phải hình vuông/hình thoi), học sinh rất hay viết nhầm $BD \perp AC \Rightarrow BD \perp (SAC)$!
3. **Kẻ sai chân đường vuông góc:** Với $\triangle SAB$ vuông tại $A$, hình chiếu của $A$ lên $SB$ là chân đường cao $AM \perp SB$, chứ **không** phải trung điểm $SB$ (trừ khi $SA = AB$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đếm khẳng định đúng trong hình chóp đáy chữ nhật)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là **hình chữ nhật** và cạnh bên $SA \perp (ABCD)$. Xét $4$ khẳng định sau:
(1) $BC \perp (SAB)$.
(2) $CD \perp (SAD)$.
(3) $BD \perp (SAC)$.
(4) $SA \perp AC$.
Hỏi có bao nhiêu khẳng định **đúng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) Do $BC \perp AB$ (hình chữ nhật) và $BC \perp SA$ (vì $SA \perp (ABCD)$), mà $AB, SA$ cắt nhau trong $(SAB)$ $\Rightarrow BC \perp (SAB)$ $\rightarrow$ **Đúng**.
- (2) Tương tự: $CD \perp AD$ và $CD \perp SA \Rightarrow CD \perp (SAD)$ $\rightarrow$ **Đúng**.
- (3) Vì $ABCD$ chỉ là **hình chữ nhật** (hai đường chéo không vuông góc khi $AB \ne AD$), nên $BD$ không vuông góc với $AC$, suy ra $BD$ không vuông góc với $(SAC)$ $\rightarrow$ **Sai**.
- (4) Vì $SA \perp (ABCD)$ và $AC \subset (ABCD)$ nên $SA \perp AC$ $\rightarrow$ **Đúng**.
- Có $3$ khẳng định đúng là (1), (2), (4).
- **Đáp số:** `3` *(Bẫy: tưởng hình chữ nhật cũng có $BD \perp AC$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Chóp $S.ABC$ đáy tam giác cân)
Cho hình chóp $S.ABC$ có đáy $ABC$ là tam giác cân tại $A$ với $AB = AC = 5$, $BC = 6$. Cạnh bên $SA \perp (ABC)$ và $SA = 3$. Gọi $M$ là trung điểm của cạnh $BC$. Bằng cách chứng minh $BC \perp (SAM)$, hãy tính diện tích tam giác $SBC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $\triangle ABC$ cân tại $A$ và $M$ là trung điểm $BC$ nên $AM \perp BC$, đồng thời $BM = \dfrac{BC}{2} = 3$.
- Trong $\triangle ABM$ vuông tại $M$: $AM = \sqrt{AB^2 - BM^2} = \sqrt{5^2 - 3^2} = 4$.
- Ta có $BC \perp AM$ và $BC \perp SA$ (do $SA \perp (ABC)$), suy ra $BC \perp (SAM) \Rightarrow BC \perp SM$ (tức $SM$ là đường cao của $\triangle SBC$).
- Trong $\triangle SAM$ vuông tại $A$: $SM = \sqrt{SA^2 + AM^2} = \sqrt{3^2 + 4^2} = 5$.
- Diện tích tam giác $SBC$ là:
  $$S_{\triangle SBC} = \frac{1}{2} \cdot BC \cdot SM = \frac{1}{2} \cdot 6 \cdot 5 = 15$$
- **Đáp số:** `15`

</details>

---

### 🟠 Câu 3 (Mức 3 — Hình chiếu lên cạnh bên trong hình chóp)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $6$, cạnh bên $SA \perp (ABCD)$ và $SA = 8$. Gọi $H$ là hình chiếu vuông góc của $A$ lên $SB$. Khi đó $AH$ cũng vuông góc với $SC$ (vì $AH \perp (SBC)$). Tính độ dài đoạn thẳng $AH$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì $SA \perp (ABCD)$ nên $SA \perp AB$, do đó $\triangle SAB$ vuông tại $A$.
- Độ dài cạnh huyền $SB = \sqrt{SA^2 + AB^2} = \sqrt{8^2 + 6^2} = 10$.
- Vì $AH$ là đường cao ứng với cạnh huyền của $\triangle SAB$ vuông tại $A$ nên:
  $$AH = \frac{SA \cdot AB}{SB} = \frac{8 \cdot 6}{10} = 4{,}8$$
- **Đáp số:** `4,8`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Mặt phẳng vuông góc cạnh bên $SC$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình chữ nhật với $AB = 6,\; AD = 8$. Cạnh bên $SA \perp (ABCD)$ và $SA = 10$. Gọi $M, N$ lần lượt là hình chiếu vuông góc của $A$ lên $SB$ và $SD$, đồng thời $K$ là giao điểm của $SC$ với mặt phẳng $(AMN)$. Tính giá trị $AK^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Ta chứng minh $SC \perp (AMN)$:
  + Có $BC \perp (SAB) \Rightarrow BC \perp AM$. Lại có $AM \perp SB \Rightarrow AM \perp (SBC) \Rightarrow AM \perp SC$.
  + Tương tự $CD \perp (SAD) \Rightarrow CD \perp AN$. Lại có $AN \perp SD \Rightarrow AN \perp (SCD) \Rightarrow AN \perp SC$.
  + Vì $SC \perp AM$ và $SC \perp AN$ ($AM \cap AN = \{A\}$) nên $SC \perp (AMN)$.
- Vì $K = SC \cap (AMN)$ và $AK \subset (AMN)$ nên $AK \perp SC$, tức $AK$ là đường cao của $\triangle SAC$ vuông tại $A$.
- Trong hình chữ nhật $ABCD$: $AC = \sqrt{AB^2 + AD^2} = \sqrt{6^2 + 8^2} = 10$.
- Trong $\triangle SAC$ vuông cân tại $A$ ($SA = AC = 10$): $SC = 10\sqrt{2}$, nên:
  $$AK = \frac{SA \cdot AC}{SC} = \frac{10 \cdot 10}{10\sqrt{2}} = 5\sqrt{2} \Rightarrow AK^2 = \left(5\sqrt{2}\right)^2 = 50$$
- **Đáp số:** `50`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 23 – Dạng 01: Đường thẳng vuông góc với mặt phẳng (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi đã chỉ rõ đủ 2 đường thẳng cắt nhau nằm trong mặt phẳng chưa, có nhầm hình chữ nhật với hình vuông ở Câu 1 không, và ở Câu 4 có chứng minh được SC ⊥ (AMN) trước khi suy ra AK ⊥ SC không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu gọi M, N lần lượt là hình chiếu của A lên SB, SD thì tam giác AMK vuông tại đâu và vì sao?
```

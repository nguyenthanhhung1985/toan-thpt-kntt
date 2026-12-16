# 🔹 Bài 10 (Lớp 11) – Dạng 01: Giao tuyến hai mặt phẳng & Giao điểm đường với mặt

> **Mục tiêu:** Thành thạo kỹ năng tìm điểm chung thứ hai để dựng giao tuyến của hai mặt phẳng, chọn mặt phẳng phụ chính xác để tìm giao điểm $d \cap (P)$ và tính đúng tỉ số đoạn thẳng bằng tính chất trọng tâm hoặc định lí Menelaus.

---

## 1. Quy trình chuẩn dựng giao tuyến & giao điểm
- **Tìm giao tuyến $\Delta = (P) \cap (Q)$:** Cần tìm **$2$ điểm chung phân biệt** của $(P)$ và $(Q)$:
  1. Tìm điểm chung thứ nhất $A$ (thường có sẵn trong tên hai mặt phẳng, ví dụ đỉnh $S$).
  2. Chọn một mặt phẳng phụ $(R)$ có sẵn cặp đường thẳng $a \subset (P)$ và $b \subset (Q)$ **cùng nằm trong $(R)$** và không song song với nhau $\rightarrow$ giao điểm $B = a \cap b$ chính là điểm chung thứ hai. Khi đó $\Delta = AB$.
- **Tìm giao điểm $I = d \cap (P)$ (3 bước vàng):**
  1. **Bước 1:** Chọn một mặt phẳng phụ $(Q)$ **chứa đường thẳng $d$** (sao cho dễ tìm giao tuyến với $(P)$ nhất).
  2. **Bước 2:** Tìm giao tuyến $\Delta = (P) \cap (Q)$.
  3. **Bước 3:** Trong mặt phẳng $(Q)$, tìm giao điểm $I = d \cap \Delta$. Khi đó **$I = d \cap (P)$**.
- **Nhắc lại định lí Menelaus (cực mạnh để tính tỉ số đoạn thẳng trong tam giác phẳng phụ):**
  Cho $\triangle ABC$ và đường thẳng cắt các đường thẳng chứa cạnh $AB, BC, CA$ lần lượt tại $M, N, P$ (không trùng các đỉnh). Khi đó:
  $$\frac{MA}{MB} \cdot \frac{NB}{NC} \cdot \frac{PC}{PA} = 1$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhìn hình vẽ 2D thấy hai đường thẳng cắt nhau nên cho cắt nhau trong không gian:** Chỉ được phép cho $2$ đường thẳng cắt nhau khi chúng **nằm trong cùng một mặt phẳng** (đồng phẳng) và không song song! Ví dụ trong hình chóp $S.ABCD$, $SA$ và $BC$ **chéo nhau** (không cắt nhau).
2. **Viết nhầm thứ tự đỉnh hoặc xác định nhầm phía của giao điểm ngoài đoạn thẳng:** Khi chia tỉ lệ $AN = \dfrac{1}{4}AC$ và $M$ trung điểm $AB$, đường thẳng $MN$ cắt đường thẳng $BC$ tại $I$ nằm **về phía $B$** (ngoài đoạn $BC$), không phải nằm trên đoạn $BC$.
3. **Chọn mặt phẳng phụ quá khó để tìm giao tuyến với $(P)$:** Với hình chóp đáy hình bình hành $ABCD$ tâm $O$, các mặt phẳng chéo **$(SAC)$** và **$(SBD)$** cắt nhau theo trục giữa **$SO$** là công cụ trung gian cực kỳ mạnh!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Nhận diện giao tuyến & vị trí không gian)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là tứ giác lồi có các cặp cạnh đối không song song (gọi $O = AC \cap BD$, $E = AB \cap CD$). Xét $4$ khẳng định sau:
(1) Giao tuyến của hai mặt phẳng $(SAC)$ và $(SBD)$ là đường thẳng $SO$.
(2) Giao tuyến của hai mặt phẳng $(SAB)$ và $(SCD)$ là đường thẳng $SE$.
(3) Hai đường thẳng $SA$ và $BC$ cắt nhau tại một điểm.
(4) Số mặt của hình chóp $S.ABCD$ (gồm các mặt bên và mặt đáy) bằng $5$.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) $S$ là điểm chung thứ nhất; $O = AC \cap BD$ nên $O \in (SAC) \cap (SBD) \Rightarrow (SAC) \cap (SBD) = SO$: **Đúng**.
- (2) $S$ là điểm chung thứ nhất; $E = AB \cap CD$ nên $E \in (SAB) \cap (SCD) \Rightarrow (SAB) \cap (SCD) = SE$: **Đúng**.
- (3) Vì $B, C, A$ nằm trong đáy $(ABCD)$ không thẳng hàng, còn $S \notin (ABCD)$, nên hai đường thẳng $SA$ và $BC$ **chéo nhau** (không đồng phẳng, không thể cắt nhau): **Sai**.
- (4) Hình chóp $S.ABCD$ có $4$ mặt bên và $1$ mặt đáy, tổng cộng $5$ mặt: **Đúng**.
- Có $3$ khẳng định đúng là (1), (2), (4).
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy giao điểm $MN \cap (BCD)$ nằm ngoài đoạn $BC$)
Cho tứ diện $ABCD$ có độ dài cạnh $BC = 12\text{ cm}$. Gọi $M$ là trung điểm của cạnh $AB$ và $N$ là điểm thuộc cạnh $AC$ sao cho $AN = \dfrac{1}{4}AC$. Gọi $I$ là giao điểm của đường thẳng $MN$ và mặt phẳng $(BCD)$. Tính độ dài đoạn thẳng $IB$ (đơn vị: cm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Chọn mặt phẳng phụ chứa $MN$ là $(ABC)$. Giao tuyến của $(ABC)$ và $(BCD)$ là đường thẳng $BC$.
- Trong $\triangle ABC$, vì $\dfrac{AM}{AB} = \dfrac{1}{2} \ne \dfrac{1}{4} = \dfrac{AN}{AC}$ nên $MN$ cắt đường thẳng $BC$ tại điểm $I$ — đó chính là giao điểm $MN \cap (BCD)$.
- Vì $\dfrac{AN}{AC} < \dfrac{AM}{AB}$, tia $MN$ hướng về phía $B$ nên $I$ nằm trên tia đối của tia $BC$ (tức $B$ nằm giữa $I$ và $C$).
- Áp dụng định lí Menelaus cho $\triangle ABC$ với ba điểm thẳng hàng $M, N, I$:
  $$\frac{MA}{MB} \cdot \frac{IB}{IC} \cdot \frac{NC}{NA} = 1$$
- Thay $\dfrac{MA}{MB} = 1$ và $\dfrac{NC}{NA} = \dfrac{3}{1} = 3$:
  $$1 \cdot \frac{IB}{IC} \cdot 3 = 1 \Leftrightarrow \frac{IB}{IC} = \frac{1}{3} \Leftrightarrow IC = 3\,IB$$
- Vì $B$ nằm giữa $I$ và $C$ nên $IC = IB + BC \Rightarrow 3\,IB = IB + 12 \Leftrightarrow 2\,IB = 12 \Leftrightarrow IB = 6\text{ (cm)}$.
- **Đáp số:** `6` *(Bẫy: đặt $I$ nằm phía $C$ hoặc chia nhầm $IB = \dfrac{1}{3}BC = 4$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Vận dụng / Giao điểm trong hình chóp dùng trọng tâm)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành tâm $O$. Gọi $M$ là trung điểm của cạnh $SC$. Gọi $I$ là giao điểm của đường thẳng $AM$ với mặt phẳng $(SBD)$. Tính tỉ số $\dfrac{IA}{IM}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Chọn mặt phẳng phụ chứa đường thẳng $AM$ là $(SAC)$.
- Tìm giao tuyến của $(SAC)$ và $(SBD)$: có $S$ là điểm chung thứ nhất, và $O = AC \cap BD$ là điểm chung thứ hai $\Rightarrow (SAC) \cap (SBD) = SO$.
- Trong mặt phẳng $(SAC)$, giao điểm $I = AM \cap SO$ chính là giao điểm của $AM$ với $(SBD)$.
- Xét $\triangle SAC$: $O$ là trung điểm $AC$ (tâm hình bình hành), $M$ là trung điểm $SC$, nên $SO$ và $AM$ là hai đường trung tuyến của $\triangle SAC$.
- Do đó $I$ là **trọng tâm** của $\triangle SAC$, suy ra $IA = 2\,IM$, hay $\dfrac{IA}{IM} = 2$.
- **Đáp số:** `2`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Giao điểm qua hai mặt phẳng trung gian)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành tâm $O$. Gọi $M$ là trung điểm của cạnh $SA$ và $N$ là điểm thuộc cạnh $SC$ sao cho $SN = 2NC$. Mặt phẳng $(BMN)$ cắt đường thẳng $SD$ tại điểm $K$. Tính tỉ số $\dfrac{SK}{SD}$ (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Bước 1 (Tìm giao tuyến trung gian trên trục $SO$):**
  Trong mặt phẳng $(SAC)$, $MN$ cắt đường trung tuyến $SO$ tại điểm $I$ (vì $\dfrac{SM}{SA} = \dfrac{1}{2} \ne \dfrac{2}{3} = \dfrac{SN}{SC}$).
- **Bước 2 (Tìm giao điểm $K = SD \cap (BMN)$):**
  Chọn mặt phẳng phụ $(SBD)$ chứa $SD$. Ta có $B \in (SBD) \cap (BMN)$ và $I \in SO \subset (SBD)$ (đồng thời $I \in MN \subset (BMN)$), nên giao tuyến $(SBD) \cap (BMN) = BI$.
  Trong mặt phẳng $(SBD)$, kéo dài $BI$ cắt $SD$ tại $K$ $\Rightarrow K = SD \cap (BMN)$.
- **Bước 3 (Tính tỉ số bằng hệ thức vectơ hoặc Menelaus qua trung tuyến $SO$):**
  + Trong $\triangle SAC$ ($O$ trung điểm $AC$, $\overrightarrow{SO} = \dfrac{1}{2}(\overrightarrow{SA} + \overrightarrow{SC})$): đặt $\overrightarrow{SI} = t\,\overrightarrow{SO} = \dfrac{t}{2}\overrightarrow{SA} + \dfrac{t}{2}\overrightarrow{SC}$.
    Vì $\overrightarrow{SA} = 2\overrightarrow{SM}$ và $\overrightarrow{SC} = \dfrac{3}{2}\overrightarrow{SN}$ nên $\overrightarrow{SI} = t\overrightarrow{SM} + \dfrac{3t}{4}\overrightarrow{SN}$.
    Do $M, I, N$ thẳng hàng nên tổng hai hệ số bằng $1$:
    $$t + \frac{3t}{4} = 1 \Leftrightarrow \frac{7t}{4} = 1 \Leftrightarrow t = \frac{4}{7}$$
  + Tương tự trong $\triangle SBD$ ($O$ trung điểm $BD$, $\overrightarrow{SO} = \dfrac{1}{2}(\overrightarrow{SB} + \overrightarrow{SD})$): ta có $\overrightarrow{SI} = \dfrac{4}{7}\overrightarrow{SO} = \dfrac{2}{7}\overrightarrow{SB} + \dfrac{2}{7}\overrightarrow{SD}$.
    Đặt $\overrightarrow{SK} = k\,\overrightarrow{SD} \Rightarrow \overrightarrow{SD} = \dfrac{1}{k}\overrightarrow{SK}$. Thay vào được $\overrightarrow{SI} = \dfrac{2}{7}\overrightarrow{SB} + \dfrac{2}{7k}\overrightarrow{SK}$.
    Do $B, I, K$ thẳng hàng nên tổng hai hệ số bằng $1$:
    $$\frac{2}{7} + \frac{2}{7k} = 1 \Leftrightarrow \frac{2}{7k} = \frac{5}{7} \Leftrightarrow k = \frac{2}{5} = 0{,}4$$
- Vậy $\dfrac{SK}{SD} = 0{,}4$.
- **Đáp số:** `0,4`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 10 – Dạng 01: Giao tuyến hai mặt phẳng & Giao điểm đường với mặt (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: hai đường thẳng tôi cho cắt nhau có thực sự nằm trong cùng một mặt phẳng không, mặt phẳng phụ tôi chọn có dễ tìm giao tuyến với mặt phẳng đích không, hay ở Câu 2 và Câu 4 tôi có đặt đúng thứ tự tỉ số Menelaus không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm giao điểm của một đường thẳng với mặt phẳng (SBD) khi biết các điểm chia cạnh mới để tôi luyện tiếp.
```

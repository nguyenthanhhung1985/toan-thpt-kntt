# 🔹 Bài 11 (Lớp 11) – Dạng 01: Hai đường thẳng song song & Định lí $3$ đường giao tuyến

> **Mục tiêu:** Phân biệt chính xác hai đường thẳng song song với chéo nhau, vận dụng thuần thục **Định lí $3$ đường giao tuyến** để tìm nhanh giao tuyến phương song song và tính chu vi, tỉ số cạnh của thiết diện hình thang.

---

## 1. Quy trình giải chuẩn bằng Định lí $3$ đường giao tuyến
- **Định lí (Ba đường giao tuyến):** Nếu ba mặt phẳng phân biệt đôi một cắt nhau theo ba giao tuyến phân biệt thì **ba giao tuyến ấy hoặc đồng quy, hoặc đôi một song song**.
- **Hệ quả vàng (Dùng để dựng giao tuyến song song nhanh nhất):**
  + Giả sử hai mặt phẳng phân biệt $(P)$ và $(Q)$ có một điểm chung là $M$.
  + Nếu trong $(P)$ có đường thẳng $a$ và trong $(Q)$ có đường thẳng $b$ sao cho **$a \parallel b$**, thì giao tuyến $d = (P) \cap (Q)$ chính là đường thẳng **đi qua $M$ và song song với cả $a$ lẫn $b$** (nếu $M \notin a, b$).
- **Quy trình 3 bước tính tỉ số / độ dài trên thiết diện song song:**
  1. Chỉ ra cặp đường thẳng song song $a \subset (P),\; b \subset (Q)$ và điểm chung $M \in (P) \cap (Q)$.
  2. Kẻ giao tuyến $MN \parallel a \parallel b$ (với $N$ nằm trên cạnh còn lại của mặt $(Q)$).
  3. Áp dụng định lí **Thales** (hoặc tam giác đồng dạng) trong mặt phẳng $(Q)$ để tính độ dài $MN$ và vị trí điểm $N$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Khẳng định $3$ mặt phẳng cắt nhau từng đôi một thì $3$ giao tuyến *luôn* song song:** Sai! Ba giao tuyến đó có thể **đồng quy tại một điểm** (ví dụ $3$ mặt bên của hình chóp cắt nhau theo $3$ cạnh bên đồng quy tại đỉnh $S$).
2. **Áp dụng định lí Thales nhầm sang đáy đối diện trong hình chóp đáy hình thang ($AB \parallel CD$):** Khi giao tuyến $MN$ nằm trên mặt bên **$(SCD)$** (cắt $SC, SD$), tỉ số $\dfrac{MN}{CD} = \dfrac{SM}{SC}$ phải nhân với đáy **$CD$**, tuyệt đối không nhân nhầm với đáy $AB$!
3. **Không nhận ra các đường thẳng song song ẩn qua trọng tâm $\triangle SAB$ và $\triangle SCD$:** Gọi $E, F$ là trung điểm $AB, CD$ thì hai trọng tâm $G_1, G_2$ chia $SE, SF$ theo cùng tỉ số $\dfrac{2}{3} \Rightarrow G_1G_2 \parallel EF \parallel AD$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Lý thuyết & Vị trí tương đối)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành. Gọi $M, N$ lần lượt là trung điểm của các cạnh bên $SA$ và $SD$. Xét $4$ khẳng định sau:
(1) Hai đường thẳng $MN$ và $BC$ song song với nhau.
(2) Giao tuyến của hai mặt phẳng $(SAB)$ và $(SCD)$ là đường thẳng đi qua $S$ và song song với $AB$.
(3) Hai đường thẳng $SC$ và $AD$ chéo nhau.
(4) Nếu ba mặt phẳng phân biệt đôi một cắt nhau theo ba giao tuyến phân biệt thì ba giao tuyến đó chắc chắn đôi một song song.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) Trong $\triangle SAD$, $MN$ là đường trung bình nên $MN \parallel AD$. Lại có $AD \parallel BC$ (vì $ABCD$ là hình bình hành), theo tính chất bắc cầu suy ra $MN \parallel BC$ $\rightarrow$ **Đúng**.
- (2) $(SAB)$ và $(SCD)$ có điểm chung $S$, đồng thời lần lượt chứa hai đường thẳng song song $AB$ và $CD$, nên giao tuyến là đường thẳng đi qua $S$ và song song với $AB, CD$ $\rightarrow$ **Đúng**.
- (3) Vì $A, C, D$ nằm trong $(ABCD)$ không thẳng hàng còn $S \notin (ABCD)$ nên $SC$ và $AD$ không đồng phẳng (chéo nhau) $\rightarrow$ **Đúng**.
- (4) Theo Định lí $3$ đường giao tuyến, ba giao tuyến đó có thể **đồng quy** hoặc **đôi một song song** $\rightarrow$ **Sai**.
- Có $3$ khẳng định đúng là (1), (2), (3).
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy hình thang hai đáy khác nhau)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình thang với hai đáy là $AB = 18\text{ cm}$ và $CD = 12\text{ cm}$ ($AB \parallel CD$). Trên cạnh $SC$ lấy điểm $M$ sao cho $SM = \dfrac{1}{3}SC$. Mặt phẳng $(MAB)$ cắt cạnh $SD$ tại điểm $N$. Tính độ dài đoạn thẳng $MN$ (đơn vị: cm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Xét hai mặt phẳng $(MAB)$ và $(SCD)$:
  + Có điểm chung thứ nhất là $M \in SC \subset (SCD)$ và $M \in (MAB)$.
  + Mặt phẳng $(MAB)$ chứa $AB$, mặt phẳng $(SCD)$ chứa $CD$, mà $AB \parallel CD$.
- Theo hệ quả giao tuyến song song, giao tuyến của $(MAB)$ và $(SCD)$ là đường thẳng đi qua $M$ và **song song với $CD$ và $AB$**, cắt cạnh $SD$ tại điểm $N$.
- Trong tam giác $SCD$, vì $MN \parallel CD$ nên theo định lí Thales:
  $$\frac{MN}{CD} = \frac{SM}{SC} = \frac{1}{3} \Rightarrow MN = \frac{1}{3}\cdot 12 = 4\text{ (cm)}$$
- **Đáp số:** `4` *(Bẫy: nhân nhầm tỉ số $\dfrac{1}{3}$ với đáy $AB = 18$ sẽ ra sai thành `6`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Thiết diện hình thang cân trên khối chóp đều)
Một khối gỗ dạng hình chóp tứ giác đều $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh bằng $8\text{ cm}$ và tất cả các cạnh bên đều bằng $14\text{ cm}$ ($SA = SB = SC = SD = 14\text{ cm}$). Gọi $M$ là trung điểm của cạnh $SB$. Người thợ cắt khối gỗ theo mặt phẳng $(MAD)$, cắt cạnh $SC$ tại điểm $N$. Tính **chu vi** của mặt cắt (thiết diện) $AMND$ thu được (đơn vị: cm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- **Bước 1 (Tìm thiết diện $AMND$):**
  Hai mặt phẳng $(MAD)$ và $(SBC)$ có điểm chung $M$, lần lượt chứa hai cạnh đối song song của hình vuông đáy là $AD \parallel BC$, nên giao tuyến là $MN \parallel BC$ (với $N$ là trung điểm của $SC$).
  Thiết diện thu được là tứ giác $AMND$ (hình thang cân vì $MN \parallel AD$ và $AM = DN$).
- **Bước 2 (Tính độ dài $4$ cạnh của $AMND$):**
  + $AD = 8\text{ cm}$.
  + $MN$ là đường trung bình $\triangle SBC$ nên $MN = \dfrac{1}{2}BC = \dfrac{8}{2} = 4\text{ cm}$.
  + Tính $AM$ trong $\triangle SAB$ cân tại $S$ ($SA = SB = 14\text{ cm}$, $AB = 8\text{ cm}$):
    Gọi $H$ là trung điểm $AB \Rightarrow SH \perp AB$ và $BH = 4\text{ cm}$. Trong tam giác vuông $SHB$, ta có $\cos\widehat{SBA} = \dfrac{BH}{SB} = \dfrac{4}{14} = \dfrac{2}{7}$.
    Áp dụng Định lí Cosin trong $\triangle ABM$ (với $BM = \dfrac{1}{2}SB = 7\text{ cm}$):
    $$AM^2 = AB^2 + BM^2 - 2\cdot AB\cdot BM\cdot \cos\widehat{SBA} = 8^2 + 7^2 - 2\cdot 8\cdot 7\cdot \frac{2}{7} = 64 + 49 - 32 = 81 \Rightarrow AM = 9\text{ cm}$$
  + Tương tự trong $\triangle SCD$ có $DN = AM = 9\text{ cm}$.
- Chu vi thiết diện $AMND$ là: $AD + MN + AM + DN = 8 + 4 + 9 + 9 = 30\text{ (cm)}$.
- **Đáp số:** `30`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Giao tuyến song song qua hai trọng tâm)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành với $AB = 12\text{ cm}$ và $AD = 18\text{ cm}$. Gọi $G_1, G_2$ lần lượt là trọng tâm của hai tam giác $SAB$ và $SCD$; điểm $M$ nằm trên cạnh $SA$ sao cho $SM = \dfrac{1}{3}SA$. Mặt phẳng $(G_1G_2M)$ cắt cạnh $SD$ tại $N$ và cắt cạnh $AB$ tại $P$. Tính tổng độ dài $AP + MN$ (đơn vị: cm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Bước 1 (Xác định phương song song của $G_1G_2$):**
  Gọi $E, F$ lần lượt là trung điểm của $AB$ và $CD$. Vì $ABCD$ là hình bình hành nên $EF \parallel AD$.
  Trong $\triangle SEF$, vì $G_1, G_2$ là trọng tâm $\triangle SAB$ và $\triangle SCD$ nên $\dfrac{SG_1}{SE} = \dfrac{SG_2}{SF} = \dfrac{2}{3} \Rightarrow G_1G_2 \parallel EF \parallel AD$.
- **Bước 2 (Tìm điểm $N$ và độ dài $MN$):**
  Hai mặt phẳng $(G_1G_2M)$ và $(SAD)$ có điểm chung $M$, lần lượt chứa hai đường song song $G_1G_2 \parallel AD$, nên giao tuyến là đường thẳng qua $M$ song song $AD$, cắt $SD$ tại $N$.
  Theo Thales trong $\triangle SAD$: $\dfrac{MN}{AD} = \dfrac{SM}{SA} = \dfrac{1}{3} \Rightarrow MN = \dfrac{1}{3}\cdot 18 = 6\text{ (cm)}$.
- **Bước 3 (Tìm điểm $P$ và độ dài $AP$):**
  Trong mặt phẳng $(SAB)$, nối $MG_1$ cắt cạnh $AB$ tại $P$ (chính xác là cắt đường thẳng $AE$).
  Vì $\dfrac{SM}{SA} = \dfrac{1}{3} < \dfrac{2}{3} = \dfrac{SG_1}{SE}$, tia $MG_1$ hướng ra phía ngoài đoạn $AE$ về phía $E$ (tức $E$ nằm giữa $A$ và $P$).
  Áp dụng định lí Menelaus cho $\triangle SAE$ với cát tuyến $M - G_1 - P$:
  $$\frac{MA}{MS}\cdot \frac{G_1S}{G_1E}\cdot \frac{PE}{PA} = 1 \Leftrightarrow \frac{2}{1}\cdot \frac{2}{1}\cdot \frac{PE}{PA} = 1 \Leftrightarrow \frac{PE}{PA} = \frac{1}{4} \Leftrightarrow PE = \frac{1}{4}PA$$
  Vì $E$ nằm giữa $A$ và $P$ nên $PA - PE = AE = \dfrac{1}{2}AB$, suy ra:
  $$PA - \frac{1}{4}PA = \frac{1}{2}AB \Leftrightarrow \frac{3}{4}PA = \frac{1}{2}AB \Leftrightarrow AP = \frac{2}{3}AB = \frac{2}{3}\cdot 12 = 8\text{ (cm)}$$
  *(Chú ý: $\dfrac{2}{3}AB < AB$ nên $P$ nằm hoàn toàn trên cạnh $AB$!).*
- Vậy $AP + MN = 8 + 6 = 14\text{ (cm)}$.
- **Đáp số:** `14`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 11 – Dạng 01: Hai đường thẳng song song & Định lí 3 đường giao tuyến (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có chỉ ra được cặp đường thẳng song song nằm trong hai mặt phẳng trước khi dựng giao tuyến song song không, ở Câu 2 có dùng đúng đáy CD thay vì AB không, hay ở Câu 4 có xác định đúng vị trí điểm P nằm giữa E và B không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán thiết diện hình thang trong hình chóp đáy hình bình hành dùng giao tuyến song song để tôi luyện tiếp.
```

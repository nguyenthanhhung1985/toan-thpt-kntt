# 🔹 Bài 24 (Lớp 11) – Dạng 04: Bài toán thực tế & Tổng hợp hình lăng trụ xiên

> **Mục tiêu:** Giải quyết trọn vẹn nhóm bài toán thực tế SGK Kết nối tri thức (đo góc tia nắng mặt trời, máy bay cất cánh, tính chất đường xiên – hình chiếu `Bài 7.13 – 7.15`), đồng thời xử lý góc trong hình lăng trụ xiên có hình chiếu đỉnh lên đáy.

---

## 1. Bảng chuyển hóa mô hình thực tế & Đường xiên SGK KNTT

| Mô hình thực tế / Định lí | Mô hình hình học | Công thức áp dụng nhanh |
|---|---|---|
| **Đo góc tia nắng mặt trời** (`Bài 7.15`) | Cọc thẳng đứng $SA \perp$ sân phẳng, bóng cọc là $AB$ trên sân | $\tan\alpha = \dfrac{\text{chiều cao cọc } SA}{\text{độ dài bóng } AB}$ |
| **Máy bay cất cánh / Tàu ngầm lặn** (`Bài 7.14`) | Bay thẳng đường xiên độ dài $s = v \cdot t$ tạo với mặt ngang góc $\alpha$ | Độ cao đạt được: **$h = s \cdot \sin\alpha$** *(chú ý đổi phút $\rightarrow$ giờ!)* |
| **Đường xiên & Hình chiếu** (`Bài 7.13`) | Điểm $S$ chiếu xuống $H \in (P)$, xét $2$ đường xiên $SA, SB$ | $SA = SB \Leftrightarrow HA = HB \Leftrightarrow (SA, (P)) = (SB, (P))$ |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên đổi đơn vị thời gian trong bài toán vận tốc thực tế:** Cho vận tốc $\text{km/h}$ và thời gian tính bằng **phút** hoặc **giây**, học sinh hay nhân thẳng $240 \cdot 3$ mà quên đổi $3\text{ phút} = \dfrac{3}{60}\text{ giờ}$.
2. **Nhầm $\sin\alpha$ với $\tan\alpha$ khi biết quãng đường bay nghiêng $s$:** Quãng đường bay $s$ là **cạnh huyền** (chứ không phải hình chiếu nằm ngang), nên độ cao phải là $h = s \cdot \sin\alpha$.
3. **Ở hình lăng trụ xiên $ABC.A'B'C'$:** Nhầm tưởng các cạnh bên $AA', BB', CC'$ vuông góc với đáy! Phải xác định rõ **chân đường cao $H$ của riêng đỉnh $A'$** (hoặc $B', C'$) trên $(ABC)$ theo giả thiết đề bài.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Đo góc tia sáng mặt trời — Bài 7.15 SGK)
Tại một thời điểm trong ngày, một chiếc cọc thẳng đứng vuông góc với mặt sân phẳng nằm ngang có chiều cao $1{,}8\text{ m}$ đổ bóng trên mặt sân dài $1{,}8\sqrt{3}\text{ m}$. Tính số đo góc (đơn vị độ) giữa đường thẳng chứa tia sáng mặt trời và mặt sân nằm ngang tại thời điểm đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Gọi chiếc cọc thẳng đứng là $SA$ ($A$ trên mặt sân, $SA \perp$ sân) và đầu bóng của đỉnh cọc trên mặt sân là $B$.
- Khi đó đường thẳng chứa tia sáng mặt trời đi qua $S$ và $B$, hình chiếu của $SB$ lên mặt sân là bóng cọc $AB$.
- Góc giữa tia sáng mặt trời và mặt sân là $\alpha = \widehat{SBA}$ (trong $\triangle SAB$ vuông tại $A$):
  $$\tan\alpha = \frac{SA}{AB} = \frac{1{,}8}{1{,}8\sqrt{3}} = \frac{1}{\sqrt{3}} \Rightarrow \alpha = 30^\circ$$
- **Đáp số:** `30`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Máy bay cất cánh — Bài 7.14 SGK)
Trong khoảng thời gian đầu kể từ khi cất cánh trên đường băng phẳng nằm ngang, một chiếc máy bay bay thẳng theo hướng tạo với mặt đất một góc $30^\circ$ với vận tốc không đổi $240\text{ km/h}$. Hỏi sau đúng $3$ phút kể từ lúc rời mặt đất, máy bay đạt được độ cao bao nhiêu $\text{km}$ so với mặt đất?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đổi thời gian: $t = 3\text{ phút} = \dfrac{3}{60} = 0{,}05\text{ (giờ)}$.
- Quãng đường thẳng máy bay đã bay (cạnh huyền của tam giác vuông) là:
  $$s = v \cdot t = 240 \cdot 0{,}05 = 12\text{ (km)}$$
- Độ cao máy bay so với mặt đất chính là cạnh góc vuông đối diện với góc nâng $30^\circ$:
  $$h = s \cdot \sin 30^\circ = 12 \cdot \frac{1}{2} = 6\text{ (km)}$$
- **Đáp số:** `6`

</details>

---

### 🟠 Câu 3 (Mức 3 — Đường xiên & hình chiếu trên mặt phẳng — Bài 7.13 SGK)
Cho điểm $S$ nằm ngoài mặt phẳng $(P)$, có hình chiếu vuông góc trên $(P)$ là điểm $H$ với $SH = 12$. Trên mặt phẳng $(P)$ lấy hai điểm $A, B$ sao cho hai đường xiên có độ dài $SA = 12\sqrt{2}$ và $SB = 13$, đồng thời $\widehat{AHB} = 90^\circ$. Tính độ dài đoạn thẳng $AB$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì $SH \perp (P)$ nên $SH \perp HA$ và $SH \perp HB$.
- Tính độ dài hai hình chiếu $HA, HB$ trên $(P)$:
  + Trong $\triangle SHA$ vuông tại $H$: $HA = \sqrt{SA^2 - SH^2} = \sqrt{(12\sqrt{2})^2 - 12^2} = \sqrt{288 - 144} = 12$.
  + Trong $\triangle SHB$ vuông tại $H$: $HB = \sqrt{SB^2 - SH^2} = \sqrt{13^2 - 12^2} = \sqrt{169 - 144} = 5$.
- Xét $\triangle AHB$ nằm trong $(P)$ có $\widehat{AHB} = 90^\circ$:
  $$AB = \sqrt{HA^2 + HB^2} = \sqrt{12^2 + 5^2} = 13$$
- **Đáp số:** `13`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Góc cạnh bên trong hình lăng trụ xiên)
Cho hình lăng trụ $ABC.A'B'C'$ có đáy $ABC$ là tam giác đều cạnh $6$. Hình chiếu vuông góc của đỉnh $A'$ lên mặt phẳng $(ABC)$ trùng với trung điểm $H$ của cạnh $BC$. Biết góc giữa cạnh bên $AA'$ và mặt đáy $(ABC)$ bằng $60^\circ$. Gọi $\varphi$ là góc giữa đường thẳng $A'B$ và mặt đáy $(ABC)$. Tính giá trị $\tan\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $A'H \perp (ABC)$ nên:
  + Hình chiếu của $AA'$ lên $(ABC)$ là $AH \Rightarrow (AA', (ABC)) = \widehat{A'AH} = 60^\circ$.
  + Hình chiếu của $A'B$ lên $(ABC)$ là $BH \Rightarrow \varphi = (A'B, (ABC)) = \widehat{A'BH}$.
- Tính $A'H$ (chiều cao của lăng trụ):
  + Trong tam giác đều $ABC$ cạnh $6$, đường cao $AH = \dfrac{6\sqrt{3}}{2} = 3\sqrt{3}$.
  + Trong $\triangle A'HA$ vuông tại $H$: $A'H = AH \cdot \tan 60^\circ = 3\sqrt{3} \cdot \sqrt{3} = 9$.
- Trong $\triangle A'HB$ vuông tại $H$ có $BH = \dfrac{BC}{2} = 3$:
  $$\tan\varphi = \frac{A'H}{BH} = \frac{9}{3} = 3$$
- **Đáp số:** `3`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 24 – Dạng 04: Thực tế & Lăng trụ xiên (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có đổi đúng phút sang giờ và dùng đúng hàm sin (cạnh huyền) không; ở Câu 4 tôi có xác định đúng hình chiếu của A'B lên (ABC) là BH chứ không phải cạnh khác không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu muốn tính diện tích tam giác A'BC thì bằng bao nhiêu và vì sao A'H lại vuông góc với BC?
```

# 🔹 Bài 25 (Lớp 11) – Dạng 02: Góc giữa hai mặt phẳng ($0^\circ \le \varphi \le 90^\circ$)

> **Mục tiêu:** Thành thạo quy trình $3$ bước tìm góc giữa mặt bên và mặt đáy, đồng thời xử lý tốt $2$ kỹ thuật tìm góc giữa hai mặt bên (qua giao tuyến chung hoặc qua hai đường thẳng vuông góc với hai mặt phẳng).

---

## 1. Quy trình chuẩn xác định góc $\varphi = ((P), (Q))$ ($0^\circ \le \varphi \le 90^\circ$)

| Tình huống | Quy trình $3$ bước chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Mặt bên $(SBC)$ và mặt đáy $(ABC)$** *(chân đường cao $H \in (ABC)$)* | 1. Tìm giao tuyến $\Delta = BC$.<br>2. Từ chân đường cao $H$, kẻ **$HK \perp BC$** ($K \in BC$).<br>3. Nối $SK \Rightarrow$ góc là **$\widehat{SKH}$** (vuông tại $H$). | $\tan\widehat{SKH} = \dfrac{SH}{HK}$. |
| **Hai mặt phẳng $(P), (Q)$ cắt nhau theo giao tuyến $\Delta$** | Tìm $2$ đường $m \subset (P),\; n \subset (Q)$ cùng vuông góc với $\Delta$ tại $1$ điểm $I$ $\Rightarrow \varphi = (m, n)$. | Nếu góc trong tam giác ra **tù ($\alpha > 90^\circ$)** thì phải lấy **$180^\circ - \alpha$**! |
| **Hai mặt $(SAB), (SCD)$ chỉ có $1$ điểm chung $S$ và $AB \parallel CD$** | Giao tuyến là đường $d$ qua $S$ và **$d \parallel AB \parallel CD$**. Dựng $m \subset (SAB), n \subset (SCD)$ cùng $\perp d$ tại $S$. | Ví dụ 1 SGK: $SA \perp d$ và $SD \perp d \Rightarrow ((SAB), (SCD)) = (SA, SD) = \widehat{ASD}$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Kẻ sai chân đường cao lên giao tuyến:** Ví dụ $(SBC)$ và $(ABC)$ khi $\triangle ABC$ vuông tại $C$ (không phải tại $B$): đường vuông góc từ $A$ đến $BC$ là $AC$, không phải $AB$; còn khi $\triangle ABC$ đều thì là trung điểm $BC$.
2. **Kết luận góc giữa hai mặt phẳng là góc tù (ví dụ $120^\circ$):** Góc giữa hai mặt phẳng luôn nằm trong **$[0^\circ; 90^\circ]$** (khác với *góc nhị diện* ở Dạng 03!).
3. **Không nhận ra giao tuyến qua $S$ song song với $AB, CD$** khi tính góc giữa hai mặt bên đối diện $(SAB)$ và $(SCD)$ của chóp đáy hình vuông/chữ nhật/hình thang.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Góc giữa mặt bên $(SBC)$ và mặt đáy $(ABC)$)
Cho hình chóp $S.ABC$ có $SA \perp (ABC)$, đáy $ABC$ là tam giác vuông tại $B$, $AB = 6,\; BC = 8$ và $SA = 6$. Tính số đo góc (đơn vị độ) giữa mặt phẳng $(SBC)$ và mặt phẳng $(ABC)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Giao tuyến của $(SBC)$ và $(ABC)$ là $BC$.
- Vì $AB \perp BC$ và $SA \perp BC \Rightarrow BC \perp (SAB) \Rightarrow SB \perp BC$.
- Ta có $AB \subset (ABC),\; SB \subset (SBC)$ cùng vuông góc với giao tuyến $BC$ tại $B$, nên:
  $$((SBC), (ABC)) = (SB, AB) = \widehat{SBA}$$
- Trong $\triangle SAB$ vuông cân tại $A$ ($SA = AB = 6$), ta có $\widehat{SBA} = 45^\circ$.
- **Đáp số:** `45`

</details>

---

### 🟡 Câu 2 (Mức 2 — Góc giữa mặt nghiêng $(SBD)$ và mặt đáy $(ABCD)$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $3\sqrt{2}$, cạnh bên $SA \perp (ABCD)$ và $SA = 3\sqrt{3}$. Tính số đo góc (đơn vị độ) giữa mặt phẳng $(SBD)$ và mặt phẳng $(ABCD)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Giao tuyến của $(SBD)$ và $(ABCD)$ là đường chéo $BD$. Gọi $O$ là tâm hình vuông $ABCD$.
- Ta có $AO \perp BD$ (tính chất hình vuông) và $SA \perp BD \Rightarrow BD \perp (SAO) \Rightarrow SO \perp BD$.
- Do đó $((SBD), (ABCD)) = (SO, AO) = \widehat{SOA}$.
- Tính $AO$: đường chéo $AC = AB\sqrt{2} = 3\sqrt{2}\cdot \sqrt{2} = 6 \Rightarrow AO = \dfrac{AC}{2} = 3$.
- Trong $\triangle SAO$ vuông tại $A$:
  $$\tan\widehat{SOA} = \frac{SA}{AO} = \frac{3\sqrt{3}}{3} = \sqrt{3} \Rightarrow \widehat{SOA} = 60^\circ$$
- **Đáp số:** `60`

</details>

---

### 🟠 Câu 3 (Mức 3 — Góc giữa hai mặt bên đối diện $(SAB)$ và $(SCD)$ — Ví dụ 1 SGK)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $a$, cạnh bên $SA \perp (ABCD)$ và $SA = a\sqrt{3}$. Tính số đo góc (đơn vị độ) giữa hai mặt phẳng $(SAB)$ và $(SCD)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Hai mặt phẳng $(SAB)$ và $(SCD)$ có điểm chung $S$ và chứa hai đường thẳng song song $AB \parallel CD$, nên giao tuyến của chúng là đường thẳng $d$ đi qua $S$ và $d \parallel AB \parallel CD$.
- Chứng minh hai đường cùng vuông góc với $d$ tại $S$:
  + Vì $SA \perp (ABCD) \Rightarrow SA \perp AB \Rightarrow SA \perp d$.
  + Vì $CD \perp AD$ và $CD \perp SA \Rightarrow CD \perp (SAD) \Rightarrow CD \perp SD \Rightarrow SD \perp d$.
- Do đó $((SAB), (SCD)) = (SA, SD) = \widehat{ASD}$ (vì $\triangle SAD$ vuông tại $A$ nên $\widehat{ASD}$ nhọn).
- Trong $\triangle SAD$ vuông tại $A$:
  $$\tan\widehat{ASD} = \frac{AD}{SA} = \frac{a}{a\sqrt{3}} = \frac{1}{\sqrt{3}} \Rightarrow \widehat{ASD} = 30^\circ$$
- **Đáp số:** `30`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Gài bẫy góc tù giữa hai mặt bên kề nhau của chóp đều)
Cho hình chóp tứ giác đều $S.ABCD$ có cạnh đáy $AB = 6$ và chiều cao $SO = 3$. Tính số đo góc (đơn vị độ) giữa hai mặt phẳng bên kề nhau $(SAB)$ và $(SBC)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Giao tuyến của $(SAB)$ và $(SBC)$ là cạnh bên $SB$.
- Kẻ $AH \perp SB$ tại $H$ ($H \in SB$). Vì $\triangle SAB = \triangle SBC$ (c.c.c) nên $CH \perp SB$ (hai đường cao tương ứng bằng nhau của hai tam giác bằng nhau chung cạnh $SB$).
- Do đó $((SAB), (SBC)) = (AH, CH)$.
- Tính các cạnh của $\triangle AHC$:
  + $AO = \dfrac{AC}{2} = \dfrac{6\sqrt{2}}{2} = 3\sqrt{2} \Rightarrow SB = \sqrt{SO^2 + OB^2} = \sqrt{3^2 + (3\sqrt{2})^2} = 3\sqrt{3}$.
  + Trong $\triangle SAB$ cân tại $S$ ($SA = SB = 3\sqrt{3}, AB = 6$): gọi $M$ là trung điểm $AB \Rightarrow SM = \sqrt{SB^2 - MB^2} = \sqrt{27 - 9} = 3\sqrt{2}$.
  + Diện tích $\triangle SAB$: $\dfrac{1}{2}\cdot AB \cdot SM = \dfrac{1}{2}\cdot SB \cdot AH \Rightarrow AH = \dfrac{6\cdot 3\sqrt{2}}{3\sqrt{3}} = 2\sqrt{6} = CH$.
- Áp dụng định lí côsin trong $\triangle AHC$ ($AC = 6\sqrt{2}$):
  $$\cos\widehat{AHC} = \frac{AH^2 + CH^2 - AC^2}{2\cdot AH\cdot CH} = \frac{24 + 24 - 72}{2\cdot 24} = -\frac{1}{2} \Rightarrow \widehat{AHC} = 120^\circ$$
- Vì góc giữa hai mặt phẳng luôn $\le 90^\circ$ nên:
  $$((SAB), (SBC)) = 180^\circ - 120^\circ = 60^\circ$$
- **Đáp số:** `60` *(Bẫy: vội điền góc tù `120`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 25 – Dạng 02: Góc giữa hai mặt phẳng (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có xác định đúng giao tuyến của hai mặt phẳng chưa, hai đường kẻ vuông góc với giao tuyến có thật sự cùng vuông tại 1 điểm không, và ở Câu 4 có nhớ đổi 120° thành 60° không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, nếu cho SA = a thì góc giữa (SAB) và (SCD) bằng bao nhiêu độ?
```

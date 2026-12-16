# 🔹 Bài 25 (Lớp 11) – Dạng 03: Góc nhị diện & Góc phẳng nhị diện ($0^\circ < \alpha < 180^\circ$)

> **Mục tiêu:** Phân biệt rạch ròi giữa **góc giữa hai mặt phẳng** ($[0^\circ; 90^\circ]$) và **số đo góc nhị diện** ($0^\circ < \alpha < 180^\circ$ — có thể là **góc tù!**), xác định chuẩn xác $2$ tia nằm về đúng hai phía của cạnh nhị diện $[P, d, Q]$.

---

## 1. Bảng phân biệt cốt lõi: Góc giữa 2 mặt phẳng vs Góc nhị diện

| Tiêu chí | **Góc giữa hai mặt phẳng $(P), (Q)$** | **Góc nhị diện $[P, d, Q]$** *(hoặc $[A, d, B]$)* |
|---|---|---|
| **Giới hạn số đo** | **$0^\circ \le \varphi \le 90^\circ$** *(không bao giờ tù)* | **$0^\circ < \alpha < 180^\circ$** *(có thể nhọn, vuông hoặc **TÙ**!)* |
| **Cách dựng góc chuẩn** | Dựng $2$ **đường thẳng** $m \subset (P), n \subset (Q)$ cùng $\perp \Delta$. | Dựng $2$ **tia** $Ox \subset (P), Oy \subset (Q)$ cùng gốc $O \in d$, cùng $\perp d$, và **hướng đúng về phía điểm $A, B$ tương ứng**! |
| **Ví dụ ghế bàn ăn (SGK)** | Lưng ghế & mặt ghế tạo góc $75^\circ - 80^\circ$. | Góc nhị diện giữa lưng ghế và mặt ghế là **$100^\circ - 105^\circ$ (góc tù)**. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Tự động lấy $180^\circ - \alpha$ khi tính góc nhị diện ra góc tù:** Với góc nhị diện $[A, d, B]$, nếu góc phẳng nhị diện tính ra $120^\circ$ hoặc $135^\circ$ thì **giữ nguyên $120^\circ$, $135^\circ$** (chứ không trừ khỏi $180^\circ$!).
2. **Chọn nhầm tia đối khi xác định góc nhị diện $[C, BD, S]$:** Khi $O$ là tâm hình vuông, tia hướng về $C$ là tia **$OC$** (nằm phía bên kia $BD$ so với $A$), nên góc nhị diện $[C, BD, S]$ là $\widehat{SOC}$ (tù), **không phải** $\widehat{SOA}$ (nhọn)!
3. **Nhầm ký hiệu $[A, d, B]$:** Đường thẳng $d$ ở giữa là **cạnh của góc nhị diện**, hai chữ $A, B$ ở hai đầu là hai điểm nằm trên hai nửa mặt phẳng bờ $d$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Góc nhị diện nhọn $[S, BC, A]$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $a$, cạnh bên $SA \perp (ABCD)$ và $SA = a\sqrt{3}$. Tính số đo góc nhị diện $[S, BC, A]$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Cạnh của góc nhị diện là $BC$.
- Trên nửa mặt phẳng $(ABC)$ bờ $BC$ chứa $A$, tại $B$ có tia $BA \perp BC$.
- Trên nửa mặt phẳng $(SBC)$ bờ $BC$ chứa $S$, tại $B$ có tia $BS \perp BC$ (vì $BC \perp (SAB)$).
- Vậy góc phẳng nhị diện của $[S, BC, A]$ là $\widehat{SBA}$.
- Trong $\triangle SAB$ vuông tại $A$:
  $$\tan\widehat{SBA} = \frac{SA}{AB} = \frac{a\sqrt{3}}{a} = \sqrt{3} \Rightarrow \widehat{SBA} = 60^\circ$$
- **Đáp số:** `60`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy góc nhị diện tù $[B, SA, D]$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình thoi với $\widehat{ABC} = 60^\circ$ và cạnh bên $SA \perp (ABCD)$. Tính số đo góc nhị diện $[B, SA, D]$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Cạnh của góc nhị diện là $SA$.
- Vì $SA \perp (ABCD)$ nên $SA \perp AB$ (tia $AB$ nằm trong nửa mặt phẳng $(SAB)$ chứa $B$) và $SA \perp AD$ (tia $AD$ nằm trong nửa mặt phẳng $(SAD)$ chứa $D$).
- Do đó góc phẳng nhị diện của $[B, SA, D]$ chính là góc $\widehat{BAD}$.
- Trong hình thoi $ABCD$, hai góc kề $\widehat{ABC}$ và $\widehat{BAD}$ bù nhau, nên:
  $$\widehat{BAD} = 180^\circ - \widehat{ABC} = 180^\circ - 60^\circ = 120^\circ$$
- Vì đây là **góc nhị diện** nên số đo giữ nguyên là $120^\circ$.
- **Đáp số:** `120` *(Bẫy: lấy `60` theo thói quen góc giữa hai mặt phẳng).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Góc nhị diện $[C, BD, S]$ khi chọn đúng tia hướng về $C$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $6$, cạnh bên $SA \perp (ABCD)$ và $SA = 3\sqrt{2}$. Tính số đo góc nhị diện $[C, BD, S]$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $O$ là tâm hình vuông $ABCD$. Cạnh của góc nhị diện là $BD$.
- Tại $O \in BD$:
  + Tia $OC$ nằm trong nửa mặt phẳng đáy bờ $BD$ chứa $C$ và $OC \perp BD$.
  + Tia $OS$ nằm trong nửa mặt phẳng $(SBD)$ bờ $BD$ chứa $S$ và $OS \perp BD$ (do $BD \perp (SAC)$).
- Vậy góc phẳng nhị diện của $[C, BD, S]$ là **$\widehat{SOC}$**.
- Tính $\widehat{SOA}$ trước: $AO = \dfrac{AC}{2} = \dfrac{6\sqrt{2}}{2} = 3\sqrt{2}$. Trong $\triangle SAO$ vuông cân tại $A$ ($SA = AO = 3\sqrt{2}$), suy ra $\widehat{SOA} = 45^\circ$.
- Vì $A, O, C$ thẳng hàng ($O$ nằm giữa $A$ và $C$), hai góc $\widehat{SOA}$ và $\widehat{SOC}$ kề bù nhau:
  $$\widehat{SOC} = 180^\circ - 45^\circ = 135^\circ$$
- **Đáp số:** `135` *(Bẫy: tính xong $\widehat{SOA} = 45^\circ$ rồi điền luôn `45`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Góc nhị diện $[A, SB, C]$ trong chóp tứ giác đều)
Cho hình chóp tứ giác đều $S.ABCD$ có cạnh đáy $AB = 8$ và chiều cao $SO = 4$. Tính số đo góc nhị diện $[A, SB, C]$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Cạnh của góc nhị diện là $SB$. Gọi $H$ là hình chiếu vuông góc của $A$ lên $SB$ ($HA \perp SB$).
- Do tính đối xứng của chóp tứ giác đều ($\triangle SAB = \triangle SCB$), ta cũng có $HC \perp SB$ tại chính điểm $H$.
- Do đó góc phẳng nhị diện của $[A, SB, C]$ chính là **$\widehat{AHC}$**.
- Tính các cạnh của $\triangle AHC$:
  + $AC = 8\sqrt{2}$, $OB = \dfrac{AC}{2} = 4\sqrt{2} \Rightarrow SB = \sqrt{SO^2 + OB^2} = \sqrt{4^2 + (4\sqrt{2})^2} = 4\sqrt{3}$.
  + Trong $\triangle SAB$ cân tại $S$ ($SA = SB = 4\sqrt{3}, AB = 8$): trung tuyến $SM = \sqrt{SB^2 - 4^2} = \sqrt{48 - 16} = 4\sqrt{2}$.
  + Đường cao $AH = \dfrac{AB \cdot SM}{SB} = \dfrac{8\cdot 4\sqrt{2}}{4\sqrt{3}} = \dfrac{8\sqrt{6}}{3} = CH \Rightarrow AH^2 = CH^2 = \dfrac{128}{3}$.
- Áp dụng định lí côsin trong $\triangle AHC$:
  $$\cos\widehat{AHC} = \frac{AH^2 + CH^2 - AC^2}{2\cdot AH\cdot CH} = \frac{\dfrac{128}{3} + \dfrac{128}{3} - 128}{2\cdot \dfrac{128}{3}} = \frac{-\dfrac{128}{3}}{\dfrac{256}{3}} = -\frac{1}{2}$$
- Suy ra $\widehat{AHC} = 120^\circ$. Vì đây là **góc nhị diện** nên kết luận ngay $[A, SB, C] = 120^\circ$.
- **Đáp số:** `120`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 25 – Dạng 03: Góc nhị diện (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có chọn đúng hai tia xuất phát từ cạnh nhị diện và hướng về đúng hai điểm ở hai đầu ký hiệu (như tia OC thay vì OA ở Câu 3) chưa, và có giữ nguyên góc tù cho góc nhị diện không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: so sánh số đo góc nhị diện [C, BD, S] ở Câu 3 với góc giữa hai mặt phẳng (SBD) và (ABCD) khác nhau chỗ nào?
```

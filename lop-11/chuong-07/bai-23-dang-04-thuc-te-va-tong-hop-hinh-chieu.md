# 🔹 Bài 23 (Lớp 11) – Dạng 04: Bài toán thực tế & Tổng hợp hình chiếu không gian

> **Mục tiêu:** Vận dụng định nghĩa và dấu hiệu đường thẳng vuông góc với mặt phẳng để giải quyết các bài toán thực tế trong SGK (kiểm tra cột vuông góc mặt sân, cánh cửa xoay, quả dọi) và làm chủ bài toán hình chiếu vuông góc nâng cao (`Bài 7.7` SGK).

---

## 1. Bảng chuyển hóa mô hình thực tế & Kỹ thuật hình chiếu

| Mô hình thực tế / Hình học | Cách lập luận chuẩn | Công thức hay dùng |
|---|---|---|
| **Kiểm tra cột đứng $SA$ có vuông góc mặt sân $(P)$ không** | Đo độ dài từ $A$ và $S$ tới **$2$ cọc $B, C$ không thẳng hàng với $A$** trên sân. Kiểm tra **Pytago đảo** ở cả $\triangle SAB$ và $\triangle SAC$. | Nếu $SA^2 + AB^2 = SB^2$ và $SA^2 + AC^2 = SC^2$ $\Rightarrow SA \perp (P) \Rightarrow SA \perp AD$ với mọi cọc $D \in (P)$! |
| **Cánh cửa xoay quanh bản lề $d \perp (P)$** | Đường trục $d$ vuông góc với $(P)$ thì vuông góc với **mọi đường trên sàn** (kể cả đường không cắt chân bản lề). | Hai cột cùng $\perp (P)$ tại $2$ điểm khác nhau thì **song song** với nhau. |
| **Hình chiếu $H$ lên $SB$, $K$ lên $SC$ (với $SA \perp$ đáy vuông tại $B$)** | $BC \perp (SAB) \Rightarrow BC \perp AH \Rightarrow AH \perp (SBC) \Rightarrow AH \perp HK$ và $SC \perp (AHK)$. | Tam giác $AHK$ **vuông tại $H$**; trong $\triangle SBC$ vuông tại $B$ có $\triangle SHK \sim \triangle SCB$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Chỉ kiểm tra vuông góc với $1$ phương trên mặt đất** (chỉ đo $1$ cọc $B$) rồi kết luận cột vuông góc mặt sân $\rightarrow$ Sai, phải kiểm tra $2$ đường cắt nhau không thẳng hàng với chân cột!
2. **Nghĩ rằng $d \perp (P)$ thì $d$ chỉ vuông góc với các đường đi qua chân đường vuông góc $A$:** Thực tế $d$ vuông góc với mọi đường thẳng nằm trong $(P)$ (kể cả đường chéo nhau).
3. **Ở bài toán hình chiếu $S.ABCD$, nhầm tam giác $AMK$ vuông tại $A$ hoặc $K$:** Thực chất $AM \perp (SBC) \Rightarrow AM \perp MK$ (vuông tại **$M$**), còn $AK \perp SC$ (vuông tại $K$ so với $SC$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Kiểm tra cột cờ vuông góc mặt sân)
Để kiểm tra một cột cờ $SA$ cao $12\text{ m}$ có dựng vuông góc với mặt sân phẳng hay không, bạn Nam đo từ chân cột $A$ đến hai cọc $B, C$ trên sân (ba điểm $A, B, C$ không thẳng hàng) được $AB = 5\text{ m}$ và $AC = 16\text{ m}$, đồng thời đo thẳng từ đỉnh cột $S$ đến hai cọc được $SB = 13\text{ m}$ và $SC = 20\text{ m}$. Sau khi xác nhận được cột cờ vuông góc với mặt sân, bạn Nam đo khoảng cách từ đỉnh $S$ đến một cọc $D$ khác trên sân cách chân cột $AD = 9\text{ m}$. Tính độ dài đoạn $SD$ (đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Kiểm tra hai tam giác tại chân cột $A$:
  + $SA^2 + AB^2 = 12^2 + 5^2 = 144 + 25 = 169 = 13^2 = SB^2 \Rightarrow SA \perp AB$.
  + $SA^2 + AC^2 = 12^2 + 16^2 = 144 + 256 = 400 = 20^2 = SC^2 \Rightarrow SA \perp AC$.
- Vì $AB, AC$ cắt nhau tại $A$ trên mặt sân (do $A, B, C$ không thẳng hàng) nên $SA$ vuông góc với mặt sân.
- Suy ra $SA \perp AD$, nên trong $\triangle SAD$ vuông tại $A$:
  $$SD = \sqrt{SA^2 + AD^2} = \sqrt{12^2 + 9^2} = 15\text{ (m)}$$
- **Đáp số:** `15`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Cánh cửa xoay quanh bản lề)
Một cánh cửa hình chữ nhật gắn bản lề thẳng đứng dọc theo đường thẳng $d$ vuông góc với mặt sàn phẳng $(P)$. Xét $4$ khẳng định sau:
(1) Dù mở cánh cửa ở bất kỳ góc nào, mép dưới của cánh cửa luôn vuông góc với $d$.
(2) Nếu trên sàn nhà vẽ một đường thẳng $\Delta$ bất kỳ không đi qua chân bản lề, đường thẳng $d$ vẫn vuông góc với $\Delta$.
(3) Mép đứng còn lại của cánh cửa (song song với $d$) luôn vuông góc với mặt sàn $(P)$.
(4) Nếu dựng thêm một cột trụ khác cũng vuông góc với mặt sàn $(P)$ tại một điểm khác chân bản lề, cột trụ đó sẽ chéo nhau với $d$.
Hỏi có bao nhiêu khẳng định **đúng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) **Đúng** — Mép dưới nằm trong $(P)$ mà $d \perp (P)$ nên $d$ vuông góc với mép dưới ở mọi góc mở.
- (2) **Đúng** — Đường thẳng vuông góc với $(P)$ thì vuông góc với mọi đường thẳng nằm trong $(P)$ (kể cả khi chúng chéo nhau).
- (3) **Đúng** — Mép đứng song song với $d$, mà $d \perp (P)$ nên mép đứng cũng vuông góc với $(P)$.
- (4) **Sai** — Hai đường thẳng phân biệt cùng vuông góc với một mặt phẳng thì **song song** với nhau, không thể chéo nhau.
- Có $3$ khẳng định đúng là (1), (2), (3).
- **Đáp số:** `3`

</details>

---

### 🟠 Câu 3 (Mức 3 — Hình chiếu $H, K$ trong chóp $S.ABC$)
Cho hình chóp $S.ABC$ có đáy $ABC$ là tam giác vuông tại $B$, $AB = 16$, $BC = 15$. Cạnh bên $SA \perp (ABC)$ và $SA = 12$. Gọi $H$ là hình chiếu vuông góc của $A$ lên $SB$ và $K$ là hình chiếu vuông góc của $A$ lên $SC$. Tính độ dài đoạn thẳng $HK$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì $BC \perp AB$ và $BC \perp SA \Rightarrow BC \perp (SAB) \Rightarrow BC \perp AH$ và $BC \perp SB$.
- Lại có $AH \perp SB \Rightarrow AH \perp (SBC) \Rightarrow AH \perp SC$.
- Kết hợp $AK \perp SC \Rightarrow SC \perp (AHK) \Rightarrow SC \perp HK$.
- Tính các độ dài cần thiết:
  + Trong $\triangle SAB$ vuông tại $A$: $SB = \sqrt{SA^2 + AB^2} = \sqrt{12^2 + 16^2} = 20$, suy ra $SH = \dfrac{SA^2}{SB} = \dfrac{144}{20} = 7{,}2$.
  + Trong $\triangle SBC$ vuông tại $B$: $SC = \sqrt{SB^2 + BC^2} = \sqrt{20^2 + 15^2} = 25$.
- Trong $\triangle SBC$ vuông tại $B$, xét hai tam giác vuông $\triangle SHK$ (vuông tại $K$ vì $HK \perp SC$) và $\triangle SCB$ (vuông tại $B$) có chung góc nhọn $\widehat{S}$:
  $$\triangle SHK \sim \triangle SCB \Rightarrow \frac{HK}{BC} = \frac{SH}{SC} \Rightarrow HK = \frac{BC \cdot SH}{SC} = \frac{15 \cdot 7{,}2}{25} = 4{,}32$$
- **Đáp số:** `4,32`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Diện tích tứ giác hình chiếu $AMKN$ — Bài 7.7 SGK nâng cao)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $6$, cạnh bên $SA \perp (ABCD)$ và $SA = 6$. Gọi $M, N$ lần lượt là hình chiếu vuông góc của $A$ lên $SB$ và $SD$, và $K$ là giao điểm của $SC$ với mặt phẳng $(AMN)$. Gọi $S$ là diện tích tứ giác $AMKN$. Tính giá trị $S^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tương tự Câu 4 Dạng 01: ta có $AM \perp (SBC) \Rightarrow AM \perp MK$, $AN \perp (SCD) \Rightarrow AN \perp NK$, và $SC \perp (AMN) \Rightarrow AK \perp SC$.
- Vì $SA = AB = AD = 6$ nên $\triangle SAB$ và $\triangle SAD$ vuông cân tại $A$, suy ra $M, N$ lần lượt là trung điểm của $SB, SD$, với:
  $$AM = AN = \frac{6\sqrt{2}}{2} = 3\sqrt{2}$$
- Trong $\triangle SAC$ vuông tại $A$ có $SA = 6$, $AC = 6\sqrt{2}$, cạnh huyền $SC = \sqrt{6^2 + (6\sqrt{2})^2} = 6\sqrt{3}$, nên:
  $$AK = \frac{SA \cdot AC}{SC} = \frac{6 \cdot 6\sqrt{2}}{6\sqrt{3}} = 2\sqrt{6}$$
- Trong $\triangle AMK$ vuông tại $M$:
  $$MK = \sqrt{AK^2 - AM^2} = \sqrt{(2\sqrt{6})^2 - (3\sqrt{2})^2} = \sqrt{24 - 18} = \sqrt{6}$$
- Do tính đối xứng qua $(SAC)$, hai tam giác vuông $\triangle AMK$ và $\triangle ANK$ bằng nhau, nên diện tích tứ giác $AMKN$ là:
  $$S = 2 \cdot S_{\triangle AMK} = 2 \cdot \left(\frac{1}{2} \cdot AM \cdot MK\right) = 3\sqrt{2} \cdot \sqrt{6} = 6\sqrt{3} \Rightarrow S^2 = 108$$
- **Đáp số:** `108`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 23 – Dạng 04: Thực tế & Hình chiếu nâng cao (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi đã kiểm tra đủ 2 cặp cạnh Pytago đảo chưa; ở Câu 3, 4 tôi có nhầm góc vuông của ΔAHK (vuông tại H) và ΔAMK (vuông tại M) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu đáy ABCD là hình chữ nhật AB ≠ AD thì tứ giác AMKN có còn hai cạnh AM = AN bằng nhau không, và công thức tính diện tích cần đổi như thế nào?
```

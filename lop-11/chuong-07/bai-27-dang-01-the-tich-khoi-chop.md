# 🔹 Bài 27 (Lớp 11) – Dạng 01: Thể tích khối chóp (Vuông đáy, Chóp đều & Mặt bên vuông góc đáy)

> **Mục tiêu:** Nắm vững công thức $V = \dfrac{1}{3} S_{\text{đáy}} \cdot h$, xác định chính xác chân đường cao $h$ trong mọi mô hình chóp ($SA \perp$ đáy, chóp đều, mặt bên vuông góc đáy, các cạnh bên bằng nhau $SA = SB = SD$) và tính đúng diện tích đáy.

---

## 1. Bảng công thức chuẩn Thể tích & Diện tích đáy hay gặp

$$V_{\text{chóp}} = \frac{1}{3} \cdot S_{\text{đáy}} \cdot h$$

| Loại hình chóp / Đáy | Cách xác định chiều cao $h$ & Diện tích đáy $S_{\text{đáy}}$ |
|---|---|
| **Có $SA \perp$ đáy** | $h = SA$ (thường dùng $\tan\alpha = \dfrac{SA}{\text{hình chiếu}}$ khi biết góc cạnh bên với đáy). |
| **Chóp đều** *(tam giác đều / tứ giác đều)* | Chân đường cao là **tâm đáy $O$** ($h = SO = \sqrt{SA^2 - OA^2}$). |
| **Mặt bên $(SAB) \perp$ đáy** | Hạ $SH \perp AB$ ($H \in AB$) $\Rightarrow h = SH$. |
| **Có $SA = SB = SC$** *(hoặc $SA = SB = SD$)* | Chân đường cao trùng với **tâm đường tròn ngoại tiếp** $\triangle ABC$ (hoặc $\triangle ABD$)! |
| **Công thức diện tích đáy nhanh** | • $\triangle$ đều cạnh $a$: $S = \dfrac{a^2\sqrt{3}}{4}$<br>• $\triangle$ bất kỳ: $S = \dfrac{1}{2}ab\sin C$<br>• Hình thoi: $S = \dfrac{1}{2} d_1 d_2 = a^2\sin\alpha$ |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên hệ số $\dfrac{1}{3}$** khi tính thể tích khối chóp (nhầm sang công thức lăng trụ).
2. **Nhầm chân đường cao khi biết $SA = SB = SD$ trên đáy hình thoi/chữ nhật:** Hình chiếu của $S$ chỉ là tâm đường tròn ngoại tiếp của tam giác $ABD$ (với $\triangle ABD$ đều thì trùng trọng tâm $G$, không phải tâm $O$ của hình thoi!).
3. **Tính nhầm $AO$ của đáy tam giác đều cạnh $a$:** $AO = \dfrac{a}{\sqrt{3}}$, còn hình vuông cạnh $a$ thì $AO = \dfrac{a\sqrt{2}}{2}$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Chóp $S.ABCD$ đáy chữ nhật, $SA \perp$ đáy)
Cho khối chóp $S.ABCD$ có đáy $ABCD$ là hình chữ nhật với $AB = 6,\; AD = 8$. Cạnh bên $SA \perp (ABCD)$ và góc giữa đường thẳng $SC$ với mặt phẳng $(ABCD)$ bằng $45^\circ$. Tính thể tích khối chóp $S.ABCD$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Diện tích đáy hình chữ nhật: $S_{ABCD} = AB \cdot AD = 6 \cdot 8 = 48$.
- Vì $SA \perp (ABCD)$ nên hình chiếu của $SC$ lên $(ABCD)$ là $AC$, suy ra $(SC, (ABCD)) = \widehat{SCA} = 45^\circ$.
- Trong hình chữ nhật $ABCD$: $AC = \sqrt{AB^2 + AD^2} = \sqrt{6^2 + 8^2} = 10$.
- Trong $\triangle SAC$ vuông tại $A$ có $\widehat{SCA} = 45^\circ \Rightarrow SA = AC \cdot \tan 45^\circ = 10$.
- Thể tích khối chóp:
  $$V = \frac{1}{3} \cdot S_{ABCD} \cdot SA = \frac{1}{3} \cdot 48 \cdot 10 = 160$$
- **Đáp số:** `160` *(Bẫy: quên nhân $\dfrac{1}{3}$ ra `480`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Khối chóp tứ giác đều — Bài 7.30 SGK biến thể)
Cho khối chóp tứ giác đều $S.ABCD$ có cạnh đáy $AB = 6\sqrt{2}$ và cạnh bên $SA = 10$. Tính thể tích khối chóp $S.ABCD$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đáy $ABCD$ là hình vuông cạnh $6\sqrt{2}$ nên diện tích đáy là:
  $$S_{ABCD} = \left(6\sqrt{2}\right)^2 = 72$$
- Gọi $O$ là tâm hình vuông $ABCD$. Vì chóp đều nên $SO \perp (ABCD)$.
- Độ dài đường chéo $AC = AB\sqrt{2} = 6\sqrt{2}\cdot \sqrt{2} = 12 \Rightarrow AO = \dfrac{AC}{2} = 6$.
- Trong $\triangle SAO$ vuông tại $O$: $SO = \sqrt{SA^2 - AO^2} = \sqrt{10^2 - 6^2} = 8$.
- Thể tích khối chóp:
  $$V = \frac{1}{3} \cdot S_{ABCD} \cdot SO = \frac{1}{3} \cdot 72 \cdot 8 = 192$$
- **Đáp số:** `192`

</details>

---

### 🟠 Câu 3 (Mức 3 — Mặt bên vuông góc với đáy)
Cho khối chóp $S.ABC$ có đáy $ABC$ là tam giác vuông tại $B$ với $AB = 6,\; BC = 8$. Mặt bên $(SAB)$ cân tại $S$ với $SA = SB = 5$ và nằm trong mặt phẳng vuông góc với đáy $(ABC)$. Tính thể tích khối chóp $S.ABC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $H$ là trung điểm $AB$. Vì $\triangle SAB$ cân tại $S$ ($SA = SB = 5$) nên $SH \perp AB$, đồng thời $HA = \dfrac{AB}{2} = 3$.
- Do $(SAB) \perp (ABC)$ theo giao tuyến $AB \Rightarrow SH \perp (ABC)$, tức $h = SH$.
- Trong $\triangle SHA$ vuông tại $H$: $SH = \sqrt{SA^2 - HA^2} = \sqrt{5^2 - 3^2} = 4$.
- Diện tích đáy $\triangle ABC$ vuông tại $B$: $S_{\triangle ABC} = \dfrac{1}{2} \cdot AB \cdot BC = \dfrac{1}{2} \cdot 6 \cdot 8 = 24$.
- Thể tích khối chóp:
  $$V = \frac{1}{3} \cdot 24 \cdot 4 = 32$$
- **Đáp số:** `32`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Ba cạnh bên $SA = SB = SD$ trên đáy hình thoi)
Cho khối chóp $S.ABCD$ có đáy $ABCD$ là hình thoi cạnh bằng $6$ và $\widehat{BAD} = 60^\circ$. Biết ba cạnh bên thỏa mãn $SA = SB = SD = 4$. Biết thể tích khối chóp $S.ABCD$ viết được dưới dạng $k\sqrt{3}$. Tìm giá trị $k$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $ABCD$ là hình thoi cạnh $6$ có $\widehat{BAD} = 60^\circ$ nên $\triangle ABD$ là **tam giác đều** cạnh $6$.
- Diện tích hình thoi $ABCD$:
  $$S_{ABCD} = 2 \cdot S_{\triangle ABD} = 2 \cdot \frac{6^2\sqrt{3}}{4} = 18\sqrt{3}$$
- Gọi $G$ là hình chiếu vuông góc của $S$ lên $(ABCD)$. Vì $SA = SB = SD$ nên $GA = GB = GD$ (các hình chiếu của đường xiên bằng nhau thì bằng nhau!), do đó **$G$ là tâm đường tròn ngoại tiếp tam giác đều $ABD$**!
- Bán kính đường tròn ngoại tiếp tam giác đều cạnh $6$ là $GA = \dfrac{6}{\sqrt{3}} = 2\sqrt{3}$.
- Trong $\triangle SGA$ vuông tại $G$:
  $$SG = \sqrt{SA^2 - GA^2} = \sqrt{4^2 - (2\sqrt{3})^2} = \sqrt{16 - 12} = 2$$
- Thể tích khối chóp:
  $$V = \frac{1}{3} \cdot 18\sqrt{3} \cdot 2 = 12\sqrt{3} \Rightarrow k = 12$$
- **Đáp số:** `12` *(Bẫy: tưởng hình chiếu của $S$ là tâm $O$ của hình thoi $ABCD$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 27 – Dạng 01: Thể tích khối chóp (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhớ nhân 1/3 không, ở Câu 3 có hạ đúng chân đường cao từ S lên giao tuyến AB không, và ở Câu 4 có chứng minh được G là tâm ngoại tiếp ΔABD chứ không phải tâm hình thoi O không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 2 (chóp tứ giác đều), nếu giữ nguyên cạnh đáy 6√2 nhưng thay giả thiết cạnh bên bằng "góc giữa mặt bên và mặt đáy bằng 45°" thì thể tích bằng bao nhiêu?
```

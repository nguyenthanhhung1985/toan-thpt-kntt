# 🔹 Bài 24 (Lớp 11) – Dạng 02: Góc giữa đường thẳng và mặt phẳng đáy

> **Mục tiêu:** Thực hiện chuẩn xác quy trình $3$ bước tìm góc $(d, (P))$ đối với mặt đáy trong hình chóp có $SA \perp$ đáy, hình chóp đều (chân đường cao là tâm đáy $O$ hoặc $G$) và hình chóp có chân đường cao là trung điểm cạnh đáy.

---

## 1. Quy trình 3 bước vàng xác định góc $\varphi = (d, (P))$

| Bước | Thao tác thực hiện | Lưu ý nhận diện nhanh |
|---|---|---|
| **Bước 1** | Tìm giao điểm **$I = d \cap (P)$** | Lấy một điểm $S \in d$ khác $I$ (thường là đỉnh hình chóp). |
| **Bước 2** | Tìm hình chiếu vuông góc **$H$** của $S$ lên $(P)$ | • Nếu $SA \perp (P)$ thì $H \equiv A$.<br>• Nếu **chóp đều** thì $H \equiv O$ (tâm đáy) hoặc $G$ (trọng tâm).<br>• Nếu $(SAB) \perp (P)$ thì $H$ nằm trên giao tuyến $AB$. |
| **Bước 3** | Nối $IH$ (hình chiếu của $d$), góc cần tìm là **$\varphi = \widehat{SIH}$** | Tam giác $SIH$ **luôn vuông tại $H$**: $\sin\varphi = \dfrac{SH}{SI},\; \tan\varphi = \dfrac{SH}{IH},\; \cos\varphi = \dfrac{IH}{SI}$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lấy nhầm góc của hình chóp đều sang đỉnh $A$:** Ví dụ với chóp tứ giác đều $S.ABCD$, góc giữa $SA$ và $(ABCD)$ là $\widehat{SAO}$ (với $O$ là tâm đáy), **không phải** $\widehat{SAB}$ hay $\widehat{SAC}$ (dù $\widehat{SAO}$ và $\widehat{SAC}$ cùng tia, nhưng độ dài tính $\cos$ phải dùng $AO = \frac{1}{2}AC$ chứ không phải $AC$!).
2. **Quên xác định đúng chân đường vuông góc $H$ khi $SA$ không vuông góc với đáy:** Phải đọc kỹ giả thiết "hình chiếu của $S$ trên $(ABC)$ là điểm nào" trước khi nối $IH$.
3. **Nhầm vị trí góc vuông trong $\triangle SIH$:** Góc vuông luôn nằm ở **chân đường cao $H$**, góc cần tìm luôn nằm ở **giao điểm $I$** với mặt phẳng!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Chóp $S.ABCD$ có $SA \perp (ABCD)$ — Bài 7.11 SGK)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $a$, cạnh bên $SA \perp (ABCD)$ và $SA = a\sqrt{2}$. Tính số đo góc (đơn vị độ) giữa đường thẳng $SC$ và mặt phẳng $(ABCD)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Giao điểm của $SC$ với $(ABCD)$ là $C$.
- Vì $SA \perp (ABCD)$ nên hình chiếu của $S$ lên $(ABCD)$ là $A$, suy ra hình chiếu của $SC$ lên $(ABCD)$ là $AC$.
- Vậy $(SC, (ABCD)) = \widehat{SCA}$.
- Trong hình vuông $ABCD$ cạnh $a$: đường chéo $AC = a\sqrt{2}$.
- Xét $\triangle SAC$ vuông tại $A$ có $SA = AC = a\sqrt{2}$ (tam giác vuông cân) $\Rightarrow \widehat{SCA} = 45^\circ$.
- **Đáp số:** `45`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy chân đường cao tâm $O$ của hình chóp tứ giác đều)
Cho hình chóp tứ giác đều $S.ABCD$ có cạnh đáy $AB = 3\sqrt{2}$ và cạnh bên $SA = 6$. Tính số đo góc (đơn vị độ) giữa cạnh bên $SA$ và mặt phẳng đáy $(ABCD)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Gọi $O$ là tâm của hình vuông $ABCD$. Vì $S.ABCD$ là hình chóp tứ giác đều nên $SO \perp (ABCD)$.
- Do đó hình chiếu của $SA$ lên $(ABCD)$ là $AO$, và $(SA, (ABCD)) = \widehat{SAO}$.
- Tính $AO$: $AC = AB\sqrt{2} = 3\sqrt{2}\cdot \sqrt{2} = 6 \Rightarrow AO = \dfrac{AC}{2} = 3$.
- Trong $\triangle SAO$ vuông tại $O$:
  $$\cos\widehat{SAO} = \frac{AO}{SA} = \frac{3}{6} = \frac{1}{2} \Rightarrow \widehat{SAO} = 60^\circ$$
- **Đáp số:** `60`

</details>

---

### 🟠 Câu 3 (Mức 3 — Chân đường cao là trung điểm cạnh đáy)
Cho hình chóp $S.ABC$ có đáy $ABC$ là tam giác đều cạnh $6$. Hình chiếu vuông góc của đỉnh $S$ lên mặt phẳng $(ABC)$ trùng với trung điểm $H$ của cạnh $BC$. Biết cạnh bên $SA = 6$. Tính số đo góc (đơn vị độ) giữa đường thẳng $SA$ và mặt phẳng $(ABC)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì $SH \perp (ABC)$ nên hình chiếu vuông góc của $SA$ lên $(ABC)$ là $AH$.
- Suy ra $(SA, (ABC)) = \widehat{SAH}$ (trong $\triangle SHA$ vuông tại $H$).
- Vì $\triangle ABC$ đều cạnh $6$ và $H$ là trung điểm $BC$ nên đường cao $AH = \dfrac{6\sqrt{3}}{2} = 3\sqrt{3}$.
- Trong $\triangle SHA$ vuông tại $H$:
  $$\cos\widehat{SAH} = \frac{AH}{SA} = \frac{3\sqrt{3}}{6} = \frac{\sqrt{3}}{2} \Rightarrow \widehat{SAH} = 30^\circ$$
- **Đáp số:** `30`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Góc giữa đường nối trung điểm $AM$ và đáy)
Cho hình chóp tam giác đều $S.ABC$ có cạnh đáy $AB = 6$ và cạnh bên $SA = 2\sqrt{6}$. Gọi $M$ là trung điểm của cạnh bên $SC$, và $\varphi$ là góc giữa đường thẳng $AM$ và mặt phẳng đáy $(ABC)$. Tính giá trị biểu thức $8\sin^2\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $G$ là trọng tâm tam giác đều $ABC$ (tâm đáy), $D$ là trung điểm $AB$. Vì chóp đều nên $SG \perp (ABC)$.
- Tính chiều cao $SG$:
  + $CD = \dfrac{6\sqrt{3}}{2} = 3\sqrt{3} \Rightarrow CG = AG = \dfrac{2}{3}CD = 2\sqrt{3}$.
  + Trong $\triangle SGA$ vuông tại $G$: $SG = \sqrt{SA^2 - AG^2} = \sqrt{24 - 12} = 2\sqrt{3}$.
- Gọi $K$ là trung điểm của $CG$. Trong $\triangle SGC$, vì $M$ là trung điểm $SC$ và $K$ là trung điểm $CG$ nên $MK \parallel SG$ và $MK = \dfrac{SG}{2} = \sqrt{3}$.
- Do $SG \perp (ABC) \Rightarrow MK \perp (ABC)$, suy ra hình chiếu của $AM$ lên $(ABC)$ là $AK$, và $\varphi = (AM, (ABC)) = \widehat{MAK}$ (trong $\triangle MKA$ vuông tại $K$).
- Tính $AK$: Trong $\triangle AGK$ có $AG = 2\sqrt{3}$, $GK = \dfrac{CG}{2} = \sqrt{3}$, và $\widehat{AGK} = 120^\circ$ (do $G$ là tâm tam giác đều nên $\widehat{AGC} = 120^\circ$). Áp dụng định lí côsin:
  $$AK^2 = AG^2 + GK^2 - 2\cdot AG\cdot GK\cdot \cos 120^\circ = 12 + 3 - 2(2\sqrt{3})(\sqrt{3})\left(-\frac{1}{2}\right) = 21$$
- Trong $\triangle MKA$ vuông tại $K$: $AM^2 = AK^2 + MK^2 = 21 + 3 = 24$.
- Vậy $\sin^2\varphi = \dfrac{MK^2}{AM^2} = \dfrac{3}{24} = \dfrac{1}{8} \Rightarrow 8\sin^2\varphi = 1$.
- **Đáp số:** `1`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 24 – Dạng 02: Góc giữa đường thẳng và mặt đáy (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi đã xác định đúng chân đường cao H (tâm đáy O, trọng tâm G hay trung điểm cạnh) chưa, góc có đúng đỉnh giao điểm với mặt đáy không, và ở Câu 4 có tính đúng góc AGK = 120° không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1, nếu đổi đề thành góc giữa SB và (ABCD) với SA = a√3, AB = a thì góc bằng bao nhiêu độ?
```

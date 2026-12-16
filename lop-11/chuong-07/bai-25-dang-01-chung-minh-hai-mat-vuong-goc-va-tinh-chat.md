# 🔹 Bài 25 (Lớp 11) – Dạng 01: Chứng minh hai mặt phẳng vuông góc & Tính chất giao tuyến

> **Mục tiêu:** Vận dụng thành thạo dấu hiệu nhận biết $(P) \perp (Q)$, khai thác $2$ tính chất vàng của hai mặt phẳng vuông góc để xác định đúng đường cao hình chóp khi mặt bên vuông góc đáy hoặc khi $2$ mặt bên cùng vuông góc đáy.

---

## 1. Bảng dấu hiệu & Tính chất chuẩn Hai mặt phẳng vuông góc

| Định lí / Tính chất | Điều kiện | Kết luận chuẩn & Ứng dụng |
|---|---|---|
| **Dấu hiệu nhận biết** | $\begin{cases} a \subset (P) \\ a \perp (Q) \end{cases}$ | $\Rightarrow \mathbf{(P) \perp (Q)}$ *(tìm $1$ đường nằm trong mặt này và vuông góc với mặt kia)* |
| **Tính chất 1** *(Dựng đường cao khi mặt bên $\perp$ đáy)* | $\begin{cases} (P) \perp (Q) \\ (P) \cap (Q) = \Delta \\ a \subset (P),\; a \perp \Delta \end{cases}$ | $\Rightarrow \mathbf{a \perp (Q)}$ *(chân đường cao nằm ngay trên giao tuyến $\Delta$!)* |
| **Tính chất 2** *(Hai mặt cùng $\perp$ đáy)* | $\begin{cases} (P) \perp (R),\; (Q) \perp (R) \\ (P) \cap (Q) = \Delta \end{cases}$ | $\Rightarrow \mathbf{\Delta \perp (R)}$ *(giao tuyến hai mặt bên chính là đường cao!)* |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm hai mặt bên đối diện/kề nhau của chóp $S.ABCD$ vuông góc với nhau:** Khi $SA \perp (ABCD)$ và đáy là hình vuông, ta có $(SBC) \perp (SAB)$ và $(SBD) \perp (SAC)$, nhưng **$(SBC)$ KHÔNG vuông góc với $(SCD)$** (dù đáy có $\widehat{BCD} = 90^\circ$!).
2. **Thấy $(SAB) \perp (ABCD)$ lại tưởng $SA \perp (ABCD)$:** Sai hoàn toàn! Đường cao phải là đoạn $SH$ kẻ vuông góc với giao tuyến $AB$ (nếu $\triangle SAB$ cân/đều tại $S$ thì $H$ là trung điểm $AB$).
3. **Thấy $(SAB)$ và $(SBC)$ cùng $\perp (ABCD)$ nhưng lại quen tay vẽ $SA \perp$ đáy:** Thực tế giao tuyến là **$SB$**, nên **$SB \perp (ABCD)$** mới đúng!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đếm cặp mặt phẳng vuông góc)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông và cạnh bên $SA \perp (ABCD)$. Xét $4$ khẳng định sau:
(1) $(SAB) \perp (ABCD)$.
(2) $(SBC) \perp (SAB)$.
(3) $(SBD) \perp (SAC)$.
(4) $(SBC) \perp (SCD)$.
Hỏi có bao nhiêu khẳng định **đúng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) Vì $SA \subset (SAB)$ và $SA \perp (ABCD) \Rightarrow (SAB) \perp (ABCD)$ $\rightarrow$ **Đúng**.
- (2) Vì $BC \perp AB$ và $BC \perp SA \Rightarrow BC \perp (SAB)$, mà $BC \subset (SBC) \Rightarrow (SBC) \perp (SAB)$ $\rightarrow$ **Đúng**.
- (3) Vì $BD \perp AC$ (hình vuông) và $BD \perp SA \Rightarrow BD \perp (SAC)$, mà $BD \subset (SBD) \Rightarrow (SBD) \perp (SAC)$ $\rightarrow$ **Đúng**.
- (4) Kẻ $BM \perp SC \Rightarrow DM \perp SC$ (tính đối xứng). Trong $\triangle BMD$, $BM < BC = a$ và $DM < CD = a$, nên $BM^2 + DM^2 < 2a^2 = BD^2 \Rightarrow \widehat{BMD} > 90^\circ$ (không vuông góc!) $\rightarrow$ **Sai**.
- Có $3$ khẳng định đúng là (1), (2), (3).
- **Đáp số:** `3` *(Bẫy: nhìn $\widehat{BCD} = 90^\circ$ rồi ngộ nhận $(SBC) \perp (SCD)$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Mặt bên $(SAB) \perp (ABCD)$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình chữ nhật với $AB = 6,\; BC = 4$. Biết mặt bên $(SAB)$ nằm trong mặt phẳng vuông góc với đáy $(ABCD)$ và $SA = SB = 5$. Gọi $H$ là trung điểm của cạnh $AB$. Tính diện tích tam giác $SHC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $\triangle SAB$ cân tại $S$ ($SA = SB = 5$) và $H$ là trung điểm $AB$ nên $SH \perp AB$, với $HB = \dfrac{AB}{2} = 3$.
- Trong $\triangle SHB$ vuông tại $H$: $SH = \sqrt{SB^2 - HB^2} = \sqrt{5^2 - 3^2} = 4$.
- Do $(SAB) \perp (ABCD)$ theo giao tuyến $AB$ mà $SH \subset (SAB),\; SH \perp AB$ nên **$SH \perp (ABCD)$** $\Rightarrow SH \perp HC$.
- Trong $\triangle HBC$ vuông tại $B$: $HC = \sqrt{HB^2 + BC^2} = \sqrt{3^2 + 4^2} = 5$.
- Diện tích tam giác $SHC$ vuông tại $H$ là:
  $$S_{\triangle SHC} = \frac{1}{2} \cdot SH \cdot HC = \frac{1}{2} \cdot 4 \cdot 5 = 10$$
- **Đáp số:** `10`

</details>

---

### 🟠 Câu 3 (Mức 3 — Hai mặt bên cùng vuông góc đáy)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình chữ nhật với $AB = 5,\; BC = 9$. Biết hai mặt bên $(SAB)$ và $(SBC)$ cùng vuông góc với mặt phẳng đáy $(ABCD)$, và cạnh bên $SA = 13$. Tính độ dài cạnh bên $SC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Hai mặt phẳng $(SAB)$ và $(SBC)$ cắt nhau theo giao tuyến **$SB$** và cùng vuông góc với mặt phẳng $(ABCD)$, nên **$SB \perp (ABCD)$**!
- Suy ra $SB \perp AB$ và $SB \perp BC$.
- Trong $\triangle SBA$ vuông tại $B$:
  $$SB = \sqrt{SA^2 - AB^2} = \sqrt{13^2 - 5^2} = 12$$
- Trong $\triangle SBC$ vuông tại $B$:
  $$SC = \sqrt{SB^2 + BC^2} = \sqrt{12^2 + 9^2} = 15$$
- **Đáp số:** `15` *(Bẫy: quen tay giả sử $SA \perp (ABCD)$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Kẻ vuông góc giao tuyến trong Bài 7.16 SGK)
Cho hình chóp $S.ABC$ có $SA \perp (ABC)$, đáy $ABC$ là tam giác vuông tại $A$ với $AB = 15,\; AC = 20$ và $SA = 16$. Gọi $H$ là hình chiếu vuông góc của $A$ trên $BC$ (khi đó $(SAH) \perp (SBC)$). Kẻ $AK \perp SH$ tại $K$ ($K \in SH$). Tính độ dài đoạn thẳng $AK$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Trong $\triangle ABC$ vuông tại $A$: $BC = \sqrt{AB^2 + AC^2} = \sqrt{15^2 + 20^2} = 25$.
- Đường cao $AH = \dfrac{AB \cdot AC}{BC} = \dfrac{15 \cdot 20}{25} = 12$.
- Ta có $BC \perp AH$ và $BC \perp SA \Rightarrow BC \perp (SAH) \Rightarrow (SBC) \perp (SAH)$ theo giao tuyến $SH$.
- Do $AK \subset (SAH)$ và $AK \perp SH$ nên **$AK \perp (SBC)$** (đoạn $AK$ là khoảng cách từ $A$ đến $(SBC)$).
- Trong $\triangle SAH$ vuông tại $A$: $SH = \sqrt{SA^2 + AH^2} = \sqrt{16^2 + 12^2} = 20$, suy ra:
  $$AK = \frac{SA \cdot AH}{SH} = \frac{16 \cdot 12}{20} = 9{,}6$$
- **Đáp số:** `9,6`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 25 – Dạng 01: Hai mặt phẳng vuông góc (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2, 3 tôi có xác định đúng chân đường cao nằm trên giao tuyến chung chưa; ở Câu 4 có giải thích được vì sao AK ⊥ SH lại suy ra được AK ⊥ (SBC) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu điểm M nằm trên đoạn BC sao cho BM = 10 thì mặt phẳng (SAM) có vuông góc với (SBC) không và vì sao?
```

# 🔹 Bài 26 (Lớp 11) – Dạng 03: Khoảng cách giữa hai đường thẳng chéo nhau

> **Mục tiêu:** Thành thạo $2$ phương pháp tìm $d(a, b)$ cho hai đường thẳng chéo nhau: (1) dựng trực tiếp **đoạn vuông góc chung** (khi $a \perp (P) \supset b$ hoặc tính đối xứng tứ diện đều) và (2) **đưa về mặt phẳng song song** $(P) \supset b,\; (P) \parallel a$.

---

## 1. Bảng hai phương pháp chuẩn tính $d(a, b)$ ($a, b$ chéo nhau)

| Phương pháp | Cách thực hiện | Mô hình tiêu biểu |
|---|---|---|
| **PP 1: Dựng đoạn vuông góc chung $MN$** | **Khi đã có $(P) \supset b$ và $a \perp (P)$ tại $I$:**<br>Từ $I$ kẻ **$IH \perp b$** ($H \in b$) $\Rightarrow IH$ là đoạn vuông góc chung ($d(a, b) = IH$). | • $d(AA', BD)$ trong hình hộp đứng.<br>• $d(BD, SC)$ khi $BD \perp (SAC)$ tại $O$ $\Rightarrow$ kẻ $OH \perp SC$.<br>• Đoạn nối $2$ trung điểm cạnh đối tứ diện đều (`Bài 7.24`). |
| **PP 2: Mặt phẳng song song** | Tìm hoặc dựng $(P)$ sao cho **$b \subset (P)$** và **$a \parallel (P)$** $\Rightarrow \mathbf{d(a, b) = d(a, (P)) = d(M, (P))}$ (với $M \in a$). | • $d(BD, CD')$ trong hình hộp ($CD' \parallel BA' \subset (A'BD)$).<br>• $d(AB, SC)$ trong chóp đáy chữ nhật ($AB \parallel (SCD)$). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Dựng nhầm đoạn nối 2 điểm bất kỳ làm đoạn vuông góc chung:** Đoạn vuông góc chung $MN$ bắt buộc phải **cùng vuông góc với cả $a$ và $b$** ($MN \perp a$ và $MN \perp b$).
2. **Quên dùng mặt phẳng phụ song song khi không nhìn ra đoạn vuông góc chung:** Nếu $a$ không vuông góc với mặt chứa $b$, hãy nhìn xem $a$ có song song với một đường nào xuất phát từ $1$ điểm trên $b$ không!
3. **Ở Câu 4 (`Bài 7.25`), dời điểm nhầm chiều khi chuyển từ $C$ sang $A$:** Kiểm tra kỹ tâm $O$ có phải trung điểm của $AC$ hay không trước khi suy ra $d(C, (A'BD)) = d(A, (A'BD))$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đoạn vuông góc chung trong hình hộp chữ nhật — Bài 7.23)
Cho hình hộp chữ nhật $ABCD.A'B'C'D'$ có $AB = 15,\; AD = 20$ và $AA' = 8$. Tính khoảng cách giữa hai đường thẳng chéo nhau $AA'$ và $BD$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Ta có $AA' \perp (ABCD)$ tại điểm $A$, và $BD \subset (ABCD)$.
- Trong mặt phẳng $(ABCD)$, kẻ $AH \perp BD$ tại $H$ ($H \in BD$).
- Vì $AA' \perp (ABCD)$ nên $AA' \perp AH$. Do đó $AH$ vừa vuông góc với $AA'$ vừa vuông góc với $BD$, tức $AH$ là đoạn vuông góc chung của $AA'$ và $BD$.
- Trong $\triangle ABD$ vuông tại $A$ ($AB = 15,\; AD = 20$): $BD = \sqrt{15^2 + 20^2} = 25$, suy ra:
  $$d(AA', BD) = AH = \frac{AB \cdot AD}{BD} = \frac{15 \cdot 20}{25} = 12$$
- **Đáp số:** `12`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tứ diện đều — Bài 7.24 SGK)
Cho tứ diện đều $ABCD$ có tất cả các cạnh đều bằng $6\sqrt{2}$. Gọi $M, N$ lần lượt là trung điểm của các cạnh $AB$ và $CD$. Biết $MN$ là đoạn vuông góc chung của $AB$ và $CD$. Tính khoảng cách $d(AB, CD)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Chứng minh nhanh: $\triangle ABC = \triangle ABD$ (đều cạnh $a = 6\sqrt{2}$) nên $CM = DM = \dfrac{a\sqrt{3}}{2}$. Trong $\triangle MCD$ cân tại $M$ có $MN$ là trung tuyến nên $MN \perp CD$ (tương tự $MN \perp AB$). Vậy $MN$ là đoạn vuông góc chung.
- Áp dụng định lí Pytago trong $\triangle MNC$ vuông tại $N$ ($NC = \dfrac{a}{2}$):
  $$MN = \sqrt{CM^2 - NC^2} = \sqrt{\frac{3a^2}{4} - \frac{a^2}{4}} = \frac{a\sqrt{2}}{2}$$
- Thay $a = 6\sqrt{2}$:
  $$d(AB, CD) = MN = \frac{6\sqrt{2} \cdot \sqrt{2}}{2} = 6$$
- **Đáp số:** `6`

</details>

---

### 🟠 Câu 3 (Mức 3 — Đoạn vuông góc chung từ giao điểm $O$ khi $BD \perp (SAC)$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình thoi tâm $O$ cạnh bằng $5$, đường chéo $BD = 6$, cạnh bên $SA \perp (ABCD)$ và $SA = 6$. Tính khoảng cách giữa hai đường thẳng chéo nhau $BD$ và $SC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì $BD \perp AC$ (hình thoi) và $BD \perp SA$ nên $BD \perp (SAC)$ tại điểm $O$.
- Trong mặt phẳng $(SAC)$, từ $O$ kẻ $OH \perp SC$ tại $H$ ($H \in SC$).
- Vì $OH \subset (SAC)$ và $BD \perp (SAC)$ nên $OH \perp BD$. Như vậy $OH$ là đoạn vuông góc chung của $BD$ và $SC$.
- Tính $OH$:
  + $BO = \dfrac{BD}{2} = 3 \Rightarrow AO = \sqrt{AB^2 - BO^2} = \sqrt{5^2 - 3^2} = 4 \Rightarrow OC = 4,\; AC = 8$.
  + Trong $\triangle SAC$ vuông tại $A$ ($SA = 6,\; AC = 8$): $SC = \sqrt{6^2 + 8^2} = 10$.
  + Hai tam giác vuông $\triangle OHC$ (vuông tại $H$) và $\triangle SAC$ (vuông tại $A$) đồng dạng (chung góc $\widehat{C}$):
    $$\frac{OH}{SA} = \frac{OC}{SC} \Rightarrow OH = \frac{SA \cdot OC}{SC} = \frac{6 \cdot 4}{10} = 2{,}4$$
- **Đáp số:** `2,4`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Dùng mặt phẳng song song trong Hình lập phương — Bài 7.25)
Cho hình lập phương $ABCD.A'B'C'D'$ có cạnh bằng $6$. Gọi $d$ là khoảng cách giữa hai đường thẳng chéo nhau $BD$ và $CD'$. Tính giá trị $d^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $A'B'CD$ là hình bình hành? (Chính xác: $A'D' \parallel BC$ và $A'D' = BC$ nên $A'BCD'$ là hình bình hành) $\Rightarrow CD' \parallel BA'$.
- Mà $BA' \subset (A'BD)$ nên $CD' \parallel (A'BD)$, suy ra:
  $$d(BD, CD') = d\big(CD', (A'BD)\big) = d\big(C, (A'BD)\big)$$
- Gọi $O$ là tâm hình vuông $ABCD$. Vì $O$ là trung điểm của $AC$ và $AC$ cắt $(A'BD)$ tại $O$ nên:
  $$d\big(C, (A'BD)\big) = d\big(A, (A'BD)\big)$$
- Xét tứ diện $A.A'BD$ có $AA', AB, AD$ đôi một vuông góc và đều bằng $6$. Gọi $h = d(A, (A'BD))$:
  $$\frac{1}{h^2} = \frac{1}{AA'^2} + \frac{1}{AB^2} + \frac{1}{AD^2} = \frac{1}{6^2} + \frac{1}{6^2} + \frac{1}{6^2} = \frac{3}{36} = \frac{1}{12} \Rightarrow h^2 = 12$$
- Vậy $d^2 = 12$.
- **Đáp số:** `12`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 26 – Dạng 03: Khoảng cách 2 đường chéo nhau (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1, 3 tôi đã chỉ rõ được đường thẳng cùng vuông góc cả 2 đường chéo nhau chưa; ở Câu 4 có chứng minh được CD' // (A'BD) và giải thích vì sao d(C, (A'BD)) = d(A, (A'BD)) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong tứ diện vuông A.A'BD ở Câu 4, tại sao công thức 1/h² = 1/AA'² + 1/AB² + 1/AD² lại đúng?
```

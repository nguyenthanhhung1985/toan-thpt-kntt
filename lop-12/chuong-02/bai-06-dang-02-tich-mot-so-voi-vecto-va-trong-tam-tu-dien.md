# 🔹 Bài 6 (Lớp 12) – Dạng 02: Tích của một số với một vectơ, Trọng tâm tứ diện & Phân tích vectơ

> **Mục tiêu:** Nắm chắc các quy tắc trung điểm, trọng tâm tam giác, **trọng tâm tứ diện**, và thành thạo kỹ thuật phân tích một vectơ bất kỳ theo $3$ vectơ không đồng phẳng ($\overrightarrow{MN} = x\vec{a} + y\vec{b} + z\vec{c}$).

---

## 1. Bảng công thức chuẩn Trọng tâm & Phân tích vectơ

| Đối tượng | Công thức vectơ chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Trung điểm $I$ của $AB$** | $\overrightarrow{MA} + \overrightarrow{MB} = 2\overrightarrow{MI}$ ($\forall M$) | Đặc biệt khi $M \equiv I$: $\overrightarrow{IA} + \overrightarrow{IB} = \vec{0}$. |
| **Trọng tâm $G$ của $\triangle ABC$** | $\overrightarrow{MA} + \overrightarrow{MB} + \overrightarrow{MC} = 3\overrightarrow{MG}$ | Hệ số là **$3$** (khi $M \equiv G$: tổng bằng $\vec{0}$). |
| **Trọng tâm $G$ của tứ diện $ABCD$** | $\overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC} + \overrightarrow{OD} = 4\overrightarrow{OG}$ | • $\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} + \overrightarrow{GD} = \vec{0}$.<br>• $G$ là **trung điểm của $3$ đoạn nối trung điểm $2$ cạnh đối**! |
| **Phân tích theo $3$ vectơ gốc $\vec{a}, \vec{b}, \vec{c}$** | Đưa mọi điểm về chung gốc $A$ bằng quy tắc hiệu: $\overrightarrow{XY} = \overrightarrow{AY} - \overrightarrow{AX}$ | Chia đoạn $CN = \frac{2}{3}CD \Rightarrow \overrightarrow{CN} = \frac{2}{3}(\overrightarrow{AD} - \overrightarrow{AC})$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm công thức trung điểm hai cạnh đối của tứ diện:** Với $M, N$ là trung điểm của $AB$ và $CD$, ta có $2\overrightarrow{MN} = \overrightarrow{AC} + \overrightarrow{BD} = \overrightarrow{AD} + \overrightarrow{BC}$, **KHÔNG phải** $\overrightarrow{AB} + \overrightarrow{CD}$!
2. **Nhầm thứ tự điểm khi chèn gốc $A$:** Viết $\overrightarrow{MN} = \overrightarrow{AM} - \overrightarrow{AN}$ là bị **ngược dấu hoàn toàn**! Đúng phải là $\overrightarrow{MN} = \overrightarrow{AN} - \overrightarrow{AM}$.
3. **Trong bài toán cực trị trọng tâm tứ diện $PA^2 + PB^2 + PC^2 + PD^2$:** Quên hệ số bình phương hoặc tính nhầm $GA^2 + GB^2 = 2GM^2 + \dfrac{AB^2}{2}$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tính chất trọng tâm tứ diện)
Cho tứ diện $ABCD$ có trọng tâm $G$, gọi $M$ và $N$ lần lượt là trung điểm của hai cạnh $AB$ và $CD$. Xét $4$ đẳng thức sau:
(1) $\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} + \overrightarrow{GD} = \vec{0}$.
(2) $G$ là trung điểm của đoạn thẳng $MN$.
(3) Với mọi điểm $O$ bất kỳ trong không gian: $\overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC} + \overrightarrow{OD} = 4\overrightarrow{OG}$.
(4) $\overrightarrow{AB} + \overrightarrow{CD} = 2\overrightarrow{MN}$.
Hỏi có bao nhiêu đẳng thức **đúng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) **Đúng** — Định nghĩa trọng tâm tứ diện.
- (2) **Đúng** — Từ (1): $(\overrightarrow{GA} + \overrightarrow{GB}) + (\overrightarrow{GC} + \overrightarrow{GD}) = 2\overrightarrow{GM} + 2\overrightarrow{GN} = \vec{0} \Rightarrow \overrightarrow{GM} + \overrightarrow{GN} = \vec{0}$, tức $G$ là trung điểm $MN$.
- (3) **Đúng** — Chèn $G$ vào $4$ vectơ rồi dùng (1).
- (4) **Sai** — Đúng phải là $2\overrightarrow{MN} = \overrightarrow{AC} + \overrightarrow{BD} = \overrightarrow{AD} + \overrightarrow{BC}$ (còn $\overrightarrow{AB} + \overrightarrow{CD}$ nối sai cặp đỉnh!).
- Có $3$ đẳng thức đúng là (1), (2), (3).
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Phân tích vectơ trọng tâm tam giác $B'CD'$ trong hình hộp)
Cho hình hộp $ABCD.A'B'C'D'$. Gọi $G$ là trọng tâm của tam giác $B'CD'$. Biết $\overrightarrow{AG} = x\overrightarrow{AB} + y\overrightarrow{AD} + z\overrightarrow{AA'}$. Tính tổng $x + y + z$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đặt $\vec{a} = \overrightarrow{AB},\; \vec{b} = \overrightarrow{AD},\; \vec{c} = \overrightarrow{AA'}$.
- Vì $G$ là trọng tâm $\triangle B'CD'$ nên:
  $$\overrightarrow{AG} = \frac{1}{3}\left(\overrightarrow{AB'} + \overrightarrow{AC} + \overrightarrow{AD'}\right)$$
- Phân tích từng vectơ theo $\vec{a}, \vec{b}, \vec{c}$:
  + $\overrightarrow{AB'} = \vec{a} + \vec{c}$
  + $\overrightarrow{AC} = \vec{a} + \vec{b}$
  + $\overrightarrow{AD'} = \vec{b} + \vec{c}$
- Cộng lại:
  $$\overrightarrow{AG} = \frac{1}{3}(2\vec{a} + 2\vec{b} + 2\vec{c}) = \frac{2}{3}\vec{a} + \frac{2}{3}\vec{b} + \frac{2}{3}\vec{c}$$
- Suy ra $x = y = z = \dfrac{2}{3}$, nên $x + y + z = \dfrac{2}{3} + \dfrac{2}{3} + \dfrac{2}{3} = 2$.
- **Đáp số:** `2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Phân tích vectơ theo $3$ cạnh tứ diện khi chia theo tỉ lệ)
Cho tứ diện $ABCD$. Gọi $M$ là trung điểm của cạnh $AB$ và $N$ là điểm thuộc cạnh $CD$ sao cho $CN = 2ND$. Đặt $\overrightarrow{AB} = \vec{a},\; \overrightarrow{AC} = \vec{b},\; \overrightarrow{AD} = \vec{c}$. Biết $\overrightarrow{MN} = x\vec{a} + y\vec{b} + z\vec{c}$. Tính giá trị biểu thức $6(x + y + z)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Đưa các điểm $M, N$ về chung gốc $A$:
  + $\overrightarrow{AM} = \dfrac{1}{2}\overrightarrow{AB} = \dfrac{1}{2}\vec{a}$.
  + Vì $N$ nằm trên đoạn $CD$ với $CN = 2ND \Rightarrow \overrightarrow{CN} = \dfrac{2}{3}\overrightarrow{CD}$, nên:
    $$\overrightarrow{AN} = \overrightarrow{AC} + \frac{2}{3}\overrightarrow{CD} = \vec{b} + \frac{2}{3}(\vec{c} - \vec{b}) = \frac{1}{3}\vec{b} + \frac{2}{3}\vec{c}$$
- Suy ra:
  $$\overrightarrow{MN} = \overrightarrow{AN} - \overrightarrow{AM} = -\frac{1}{2}\vec{a} + \frac{1}{3}\vec{b} + \frac{2}{3}\vec{c}$$
- Ta có $x = -\dfrac{1}{2},\; y = \dfrac{1}{3},\; z = \dfrac{2}{3} \Rightarrow x + y + z = -\dfrac{1}{2} + 1 = \dfrac{1}{2}$.
- Vậy $6(x + y + z) = 6 \cdot \dfrac{1}{2} = 3$.
- **Đáp số:** `3`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Cực trị tổng bình phương khoảng cách đến $4$ đỉnh tứ diện)
Cho tứ diện $ABCD$ có $AB = 6,\; CD = 8$. Gọi $M$ và $N$ lần lượt là trung điểm của $AB$ và $CD$, biết $MN = 6$. Khi điểm $P$ thay đổi tự do trong không gian, hãy tìm giá trị nhỏ nhất của biểu thức $T = PA^2 + PB^2 + PC^2 + PD^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $G$ là trọng tâm tứ diện $ABCD$ ($\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} + \overrightarrow{GD} = \vec{0}$). Chèn điểm $G$ vào $T$:
  $$T = \sum (\overrightarrow{PG} + \overrightarrow{GA})^2 = 4PG^2 + 2\overrightarrow{PG}\cdot\underbrace{\left(\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} + \overrightarrow{GD}\right)}_{\vec{0}} + \left(GA^2 + GB^2 + GC^2 + GD^2\right)$$
  $$\Rightarrow T = 4PG^2 + \left(GA^2 + GB^2 + GC^2 + GD^2\right) \ge GA^2 + GB^2 + GC^2 + GD^2$$
- Dấu bằng xảy ra khi $P \equiv G$. Để tính $GA^2 + GB^2 + GC^2 + GD^2$, dùng tính chất $G$ là trung điểm $MN$ ($GM = GN = \dfrac{MN}{2} = 3$):
  + $GA^2 + GB^2 = (\overrightarrow{GM} + \overrightarrow{MA})^2 + (\overrightarrow{GM} + \overrightarrow{MB})^2 = 2GM^2 + MA^2 + MB^2 = 2\cdot 3^2 + 3^2 + 3^2 = 36$.
  + $GC^2 + GD^2 = 2GN^2 + NC^2 + ND^2 = 2\cdot 3^2 + 4^2 + 4^2 = 18 + 16 + 16 = 50$.
- Vậy giá trị nhỏ nhất của $T$ là $36 + 50 = 86$.
- **Đáp số:** `86`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 6 – Dạng 02: Trọng tâm tứ diện & Phân tích vectơ (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có viết đúng MN = AN - AM thay vì đảo ngược dấu không, và ở Câu 4 có tách đúng GA² + GB² theo trung điểm M (với GM = 3) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 2 (hình hộp ABCD.A'B'C'D'), đẳng thức AG = 2/3 AC' chứng tỏ ba điểm A, G, C' có mối quan hệ gì?
```

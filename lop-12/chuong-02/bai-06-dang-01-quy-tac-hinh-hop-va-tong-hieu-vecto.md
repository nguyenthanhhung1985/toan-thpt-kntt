# 🔹 Bài 6 (Lớp 12) – Dạng 01: Tổng, hiệu vectơ & Quy tắc hình hộp trong không gian

> **Mục tiêu:** Vận dụng nhuần nhuyễn quy tắc ba điểm, quy tắc hiệu, **quy tắc hình hộp** và biến đổi vectơ trung điểm để rút gọn biểu thức vectơ và tính chính xác độ dài vectơ tổng/hiệu trong hình hộp, tứ diện.

---

## 1. Bảng quy tắc chuẩn Phép cộng – Trừ Vectơ trong không gian

| Quy tắc | Công thức chuẩn | Mẹo nhớ chống nhầm dấu |
|---|---|---|
| **Quy tắc $3$ điểm** | $\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$ | Điểm cuối vectơ trước = điểm đầu vectơ sau. |
| **Quy tắc hiệu** | $\overrightarrow{AB} - \overrightarrow{AC} = \overrightarrow{CB}$ | **Đảo ngược từ điểm sau về điểm trước** ($C \rightarrow B$)! |
| **Quy tắc hình hộp** *(tại đỉnh $A$ của hình hộp $ABCD.A'B'C'D'$)* | **$\overrightarrow{AB} + \overrightarrow{AD} + \overrightarrow{AA'} = \overrightarrow{AC'}$** | Tổng $3$ vectơ cạnh xuất phát từ **cùng $1$ đỉnh** bằng vectơ **đường chéo không gian** từ đỉnh đó! |
| **Chèn trung điểm $2$ cạnh đối tứ diện** *($M$ là TĐ $AB$, $N$ là TĐ $CD$)* | **$\overrightarrow{AC} + \overrightarrow{BD} = 2\overrightarrow{MN}$** | Cũng bằng $\overrightarrow{AD} + \overrightarrow{BC} = 2\overrightarrow{MN}$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm quy tắc hiệu $\overrightarrow{AB} - \overrightarrow{AC} = \overrightarrow{BC}$:** Sai thứ tự! Đúng phải là $\overrightarrow{CB}$ (cách thử nhanh: $\overrightarrow{AC} + \overrightarrow{CB} = \overrightarrow{AB}$).
2. **Cộng thẳng độ dài các vectơ thành phần thay vì tính độ dài vectơ tổng:** Ví dụ $|\overrightarrow{AB} + \overrightarrow{AD} + \overrightarrow{AA'}| = \sqrt{AB^2 + AD^2 + AA'^2}$ (trong hình hộp chữ nhật), chứ không bằng $AB + AD + AA'$!
3. **Quên đổi chiều dấu trừ vectơ:** $-\overrightarrow{C'C} = +\overrightarrow{CC'} = +\overrightarrow{AA'}$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Kiểm tra đẳng thức quy tắc hình hộp)
Cho hình hộp $ABCD.A'B'C'D'$. Xét $4$ đẳng thức vectơ sau:
(1) $\overrightarrow{AB} + \overrightarrow{AD} + \overrightarrow{AA'} = \overrightarrow{AC'}$.
(2) $\overrightarrow{BA} + \overrightarrow{BC} + \overrightarrow{BB'} = \overrightarrow{BD'}$.
(3) $\overrightarrow{AB} - \overrightarrow{AC} = \overrightarrow{BC}$.
(4) $\overrightarrow{AB} + \overrightarrow{C'D'} = \vec{0}$.
Hỏi có bao nhiêu đẳng thức **đúng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) **Đúng** — Quy tắc hình hộp tại đỉnh $A$.
- (2) **Đúng** — Quy tắc hình hộp tại đỉnh $B$.
- (3) **Sai** — Theo quy tắc hiệu, $\overrightarrow{AB} - \overrightarrow{AC} = \overrightarrow{CB}$ (ngược hướng với $\overrightarrow{BC}$).
- (4) **Đúng** — Trong hình hộp, $\overrightarrow{C'D'} = \overrightarrow{CD} = -\overrightarrow{AB}$, nên $\overrightarrow{AB} + \overrightarrow{C'D'} = \vec{0}$.
- Có $3$ đẳng thức đúng là (1), (2), (4).
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Độ dài vectơ tổng theo Quy tắc hình hộp)
Cho hình hộp chữ nhật $ABCD.A'B'C'D'$ có $AB = 3,\; AD = 4$ và $AA' = 12$. Tính độ dài của vectơ tổng $\vec{u} = \overrightarrow{AB} + \overrightarrow{AD} + \overrightarrow{AA'}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Áp dụng quy tắc hình hộp tại đỉnh $A$:
  $$\vec{u} = \overrightarrow{AB} + \overrightarrow{AD} + \overrightarrow{AA'} = \overrightarrow{AC'}$$
- Trong hình hộp chữ nhật kích thước $3 \times 4 \times 12$, độ dài đường chéo không gian $AC'$ là:
  $$|\vec{u}| = AC' = \sqrt{AB^2 + AD^2 + AA'^2} = \sqrt{3^2 + 4^2 + 12^2} = \sqrt{169} = 13$$
- **Đáp số:** `13` *(Bẫy: cộng đại số $3 + 4 + 12 = 19$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thay thế vectơ bằng nhau rồi dùng Quy tắc hình hộp)
Cho hình hộp chữ nhật $ABCD.A'B'C'D'$ có $AB = 8,\; AD = 6$ và $AA' = 24$. Tính độ dài của vectơ $\vec{v} = \overrightarrow{AB} + \overrightarrow{B'C'} + \overrightarrow{DD'}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Trong hình hộp chữ nhật, các cặp cạnh song song cùng hướng và bằng nhau cho ta:
  + $\overrightarrow{B'C'} = \overrightarrow{BC} = \overrightarrow{AD}$.
  + $\overrightarrow{DD'} = \overrightarrow{AA'}$.
- Thay về cùng gốc $A$ và dùng quy tắc hình hộp:
  $$\vec{v} = \overrightarrow{AB} + \overrightarrow{AD} + \overrightarrow{AA'} = \overrightarrow{AC'}$$
- Độ dài đường chéo $AC'$ là:
  $$|\vec{v}| = \sqrt{8^2 + 6^2 + 24^2} = \sqrt{64 + 36 + 576} = \sqrt{676} = 26$$
- **Đáp số:** `26`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tính $|\overrightarrow{AC} + \overrightarrow{BD}|$ trong tứ diện đều)
Cho tứ diện đều $ABCD$ có tất cả các cạnh đều bằng $5\sqrt{2}$. Tính độ dài của vectơ tổng $\vec{w} = \overrightarrow{AC} + \overrightarrow{BD}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $M, N$ lần lượt là trung điểm của hai cạnh đối diện $AB$ và $CD$.
- Chèn hai điểm $M, N$ vào từng vectơ:
  $$\overrightarrow{AC} = \overrightarrow{AM} + \overrightarrow{MN} + \overrightarrow{NC}$$
  $$\overrightarrow{BD} = \overrightarrow{BM} + \overrightarrow{MN} + \overrightarrow{ND}$$
- Cộng vế theo vế (chú ý $\overrightarrow{AM} + \overrightarrow{BM} = \vec{0}$ và $\overrightarrow{NC} + \overrightarrow{ND} = \vec{0}$ vì $M, N$ là trung điểm):
  $$\vec{w} = \overrightarrow{AC} + \overrightarrow{BD} = 2\overrightarrow{MN}$$
- Trong tứ diện đều cạnh $a = 5\sqrt{2}$, đoạn nối trung điểm hai cạnh đối có độ dài $MN = \dfrac{a\sqrt{2}}{2} = \dfrac{5\sqrt{2}\cdot\sqrt{2}}{2} = 5$.
- Vậy $|\vec{w}| = 2 \cdot MN = 2 \cdot 5 = 10$.
- **Đáp số:** `10`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 6 – Dạng 01: Tổng hiệu vectơ & Quy tắc hình hộp (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có áp dụng đúng quy tắc hiệu vectơ ở Câu 1 không, và ở Câu 4 có biết chèn trung điểm M, N để đưa tổng 2 vectơ chéo nhau về 2·MN không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4 (tứ diện đều ABCD), tổng vectơ AB + CD có bằng 2·MN không và vì sao?
```

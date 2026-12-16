# 🔹 Bài 22 (Lớp 11) – Dạng 02: Chứng minh hai đường thẳng vuông góc

> **Mục tiêu:** Phân biệt rõ tính chất vuông góc trong không gian (hai đường thẳng chéo nhau vẫn có thể vuông góc!), vận dụng linh hoạt 3 cách chứng minh: chuyển về song song, định lí Pytago đảo và tích vô hướng vectơ bằng $0$.

---

## 1. Bốn phương pháp chuẩn chứng minh $a \perp b$ trong không gian

| Phương pháp | Cách thực hiện | Khi nào nên dùng? |
|---|---|---|
| **1. Dùng quan hệ song song** | Chỉ ra $a \parallel a'$ (hoặc $b \parallel b'$) và $a' \perp b$ | Gặp hình hộp, hình lăng trụ, đường trung bình trong hình chóp. |
| **2. Chứng minh góc bằng $90^\circ$** | Đưa về cùng một tam giác rồi dùng **Pytago đảo** ($MN^2 + NP^2 = MP^2$), tính chất tam giác cân/đều, đường chéo hình vuông/hình thoi | Khi biết đầy đủ độ dài các cạnh của hình chóp hoặc tứ diện. |
| **3. Dùng tích vô hướng vectơ** | Phân tích $\vec{u}, \vec{v}$ theo 3 vectơ gốc $\vec{a}, \vec{b}, \vec{c}$ rồi chứng minh **$\vec{u}\cdot\vec{v} = 0$** | Khi biết góc giữa các cạnh xuất phát từ một đỉnh (như $\widehat{BAC} = 60^\circ, \widehat{CAD} = 90^\circ$). |
| **4. Đặt hệ tọa độ thử nhanh** *(kiểm tra trắc nghiệm)* | Gắn đỉnh vuông góc vào gốc $O(0;0;0)$ rồi kiểm tra $\vec{u}\cdot\vec{v} = 0$ | Khi gặp hình lập phương, hình hộp chữ nhật, tứ diện có $3$ cạnh đôi một vuông góc. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm lẫn "vuông góc thì phải cắt nhau":** Trong không gian, hai đường thẳng chéo nhau vẫn hoàn toàn có thể vuông góc với nhau (ví dụ trong hình lập phương: $AA'$ và $BC$ chéo nhau nhưng $AA' \perp BC$).
2. **Ngộ nhận tính chất "cùng vuông góc thì song song":** Trong mặt phẳng, $a \perp c$ và $b \perp c \Rightarrow a \parallel b$. Nhưng **trong không gian điều này SAI** (hai đường cùng vuông góc với một đường thẳng thứ ba có thể cắt nhau hoặc chéo nhau!).
3. **Tính sai dấu khi phân tích vectơ:** Ví dụ $\overrightarrow{CD} = \overrightarrow{AD} - \overrightarrow{AC}$ chứ không phải $\overrightarrow{AC} - \overrightarrow{AD}$; phải giữ đúng quy tắc $3$ điểm chèn gốc $A$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Quan hệ vuông góc trong hình lập phương)
Cho hình lập phương $ABCD.A'B'C'D'$. Trong $4$ đường thẳng sau đây: $AA'$, $BB'$, $A'C'$, $B'D'$, hỏi có bao nhiêu đường thẳng **vuông góc** với đường thẳng $AC$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Xét từng đường thẳng với $AC$:
  + $AA'$: Mặt $ACC'A'$ là hình chữ nhật (do cạnh bên vuông góc với hai đáy) nên $AA' \perp AC$ $\rightarrow$ **Đúng**.
  + $BB'$: Vì $BB' \parallel AA'$ và $AA' \perp AC \Rightarrow BB' \perp AC$ $\rightarrow$ **Đúng** (dù $BB'$ và $AC$ chéo nhau!).
  + $A'C'$: Vì $A'C' \parallel AC$ nên $(A'C', AC) = 0^\circ$ $\rightarrow$ **Sai**.
  + $B'D'$: Vì $B'D' \parallel BD$ và $ABCD$ là hình vuông nên $BD \perp AC \Rightarrow B'D' \perp AC$ $\rightarrow$ **Đúng**.
- Có $3$ đường thẳng vuông góc với $AC$ là $AA', BB', B'D'$.
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy lý thuyết không gian)
Xét $4$ khẳng định sau trong không gian:
(1) Hai đường thẳng vuông góc với nhau thì bắt buộc phải cắt nhau.
(2) Nếu đường thẳng $a$ vuông góc với $b$ và $b$ vuông góc với $c$ thì $a$ song song với $c$.
(3) Nếu $a \parallel b$ và $b \perp c$ thì $a \perp c$.
(4) Nếu hai đường thẳng $a$ và $b$ lần lượt song song với hai đường thẳng vuông góc $a'$ và $b'$ thì $a \perp b$.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) **Sai** — Hai đường thẳng vuông góc có thể chéo nhau hoặc cắt nhau.
- (2) **Sai** — Trong không gian, ba cạnh góc vuông tại một đỉnh của hình lập phương thỏa $Ox \perp Oz$ và $Oz \perp Oy$ nhưng $Ox \perp Oy$ (chứ không song song).
- (3) **Đúng** — Theo định nghĩa góc không đổi qua phép dịch chuyển song song: $(a, c) = (b, c) = 90^\circ$.
- (4) **Đúng** — Vì $a \parallel a', b \parallel b'$ nên $(a, b) = (a', b') = 90^\circ \Rightarrow a \perp b$.
- Có $2$ khẳng định đúng là (3) và (4).
- **Đáp số:** `2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Chứng minh vuông góc bằng vectơ / Pytago đảo trong tứ diện)
Cho tứ diện $ABCD$ có $AB = AC = AD = 6$, $\widehat{BAC} = \widehat{BAD} = 60^\circ$ và $\widehat{CAD} = 90^\circ$. Gọi $M$ và $N$ lần lượt là trung điểm của các cạnh $AB$ và $CD$. Tính độ dài đoạn thẳng $MN$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Trước hết kiểm tra các cạnh đáy:
  + $\triangle ABC$ cân tại $A$ có $\widehat{BAC} = 60^\circ \Rightarrow \triangle ABC$ đều $\Rightarrow BC = 6$.
  + Tương tự $\triangle ABD$ đều $\Rightarrow BD = 6$.
  + $\triangle ACD$ vuông cân tại $A$ có $AC = AD = 6 \Rightarrow CD = 6\sqrt{2}$, và trung tuyến $AN = \dfrac{CD}{2} = 3\sqrt{2}$.
- Xét $\triangle BCD$ có $BC = BD = 6$ và $CD = 6\sqrt{2}$:
  $$BC^2 + BD^2 = 36 + 36 = 72 = CD^2 \Rightarrow \triangle BCD \text{ vuông cân tại } B$$
  Suy ra trung tuyến $BN = \dfrac{CD}{2} = 3\sqrt{2}$.
- Xét $\triangle NAB$ có $NA = NB = 3\sqrt{2}$ và $AB = 6$:
  + Kiểm tra Pytago đảo: $NA^2 + NB^2 = 18 + 18 = 36 = AB^2 \Rightarrow \triangle NAB$ vuông cân tại $N$!
  + Do đó đường trung tuyến $NM = \dfrac{AB}{2} = \dfrac{6}{2} = 3$. *(Cũng có thể thấy $\overrightarrow{AB}\cdot\overrightarrow{CD} = 0 \Rightarrow AB \perp CD$).*
- **Đáp số:** `3`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm vị trí điểm để hai đường thẳng vuông góc)
Cho hình hộp chữ nhật $ABCD.A'B'C'D'$ có $AB = 4$, $AD = 6$ và $AA' = 8$. Trên cạnh $AA'$ lấy điểm $M$ sao cho $AM = x$ ($0 < x < 8$). Tìm giá trị của $x$ để đường thẳng $BM$ vuông góc với đường thẳng $AC'$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Cách 1 (Phân tích vectơ gốc $A$):** Đặt $\vec{a} = \overrightarrow{AB}$, $\vec{b} = \overrightarrow{AD}$, $\vec{c} = \overrightarrow{AA'}$. Ba vectơ này đôi một vuông góc nên các tích vô hướng chéo đều bằng $0$, và $|\vec{a}| = 4, |\vec{b}| = 6, |\vec{c}| = 8$.
- Biểu diễn:
  + $\overrightarrow{BM} = \overrightarrow{AM} - \overrightarrow{AB} = \dfrac{x}{8}\vec{c} - \vec{a}$
  + $\overrightarrow{AC'} = \vec{a} + \vec{b} + \vec{c}$
- Điều kiện $BM \perp AC' \Leftrightarrow \overrightarrow{BM}\cdot\overrightarrow{AC'} = 0$:
  $$\left(\frac{x}{8}\vec{c} - \vec{a}\right)\cdot(\vec{a} + \vec{b} + \vec{c}) = 0 \Leftrightarrow \frac{x}{8}\vec{c}^2 - \vec{a}^2 = 0$$
  $$\Leftrightarrow \frac{x}{8}\cdot 8^2 - 4^2 = 0 \Leftrightarrow 8x - 16 = 0 \Leftrightarrow x = 2$$
- *(Cách 2: Gắn tọa độ $A(0;0;0), B(4;0;0), C'(4;6;8), M(0;0;x)$ cho $\overrightarrow{BM}\cdot\overrightarrow{AC'} = -16 + 8x = 0 \Leftrightarrow x = 2$).*
- **Đáp số:** `2`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 22 – Dạng 02: Chứng minh hai đường thẳng vuông góc (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có mắc bẫy "hai đường cùng vuông góc với đường thứ ba thì song song" không, và ở Câu 3, Câu 4 có đặt đúng dấu vectơ khi tính tích vô hướng bằng 0 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi tôi cách chứng minh AB ⊥ CD trong tứ diện ABCD biết AC = AD và BC = BD để tôi luyện chứng minh không cần số liệu.
```

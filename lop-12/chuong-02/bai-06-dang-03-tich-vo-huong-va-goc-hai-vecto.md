# 🔹 Bài 6 (Lớp 12) – Dạng 03: Góc giữa hai vectơ ($0^\circ \le \alpha \le 180^\circ$) & Tích vô hướng

> **Mục tiêu:** Phân biệt chính xác **góc giữa hai vectơ** ($[0^\circ; 180^\circ]$, cần đưa về **cùng điểm đầu**!) với góc giữa hai đường thẳng ($[0^\circ; 90^\circ]$); dùng thành thạo tích vô hướng $\vec{u}\cdot\vec{v} = |\vec{u}||\vec{v}|\cos(\vec{u}, \vec{v})$ để tính độ dài và góc trong không gian.

---

## 1. Bảng công thức chuẩn Góc & Tích vô hướng hai vectơ

| Khái niệm / Công thức | Công thức chuẩn | Mẹo tránh sai sót |
|---|---|---|
| **Góc giữa hai vectơ** $(\vec{u}, \vec{v})$ | Vẽ từ **cùng $1$ điểm đầu $O$**: $\overrightarrow{OA} = \vec{u},\; \overrightarrow{OB} = \vec{v} \Rightarrow (\vec{u}, \vec{v}) = \widehat{AOB}$ | • $0^\circ \le (\vec{u}, \vec{v}) \le 180^\circ$ (có thể **TÙ**!).<br>• Nếu $2$ vectơ nối đuôi ($\overrightarrow{AB}$ và $\overrightarrow{BD}$): **$(\overrightarrow{AB}, \overrightarrow{BD}) = 180^\circ - \widehat{ABD}$**! |
| **Tích vô hướng** | $\vec{u}\cdot \vec{v} = |\vec{u}| \cdot |\vec{v}| \cdot \cos(\vec{u}, \vec{v})$ | $\vec{u} \perp \vec{v} \Leftrightarrow \vec{u}\cdot \vec{v} = 0$. |
| **Tính độ dài qua bình phương vô hướng** | $|\vec{a} \pm \vec{b}|^2 = |\vec{a}|^2 \pm 2\vec{a}\cdot\vec{b} + |\vec{b}|^2$ | $\cos 120^\circ = -\dfrac{1}{2}$ (chú ý dấu âm khi nhân vào!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Đọc nhầm góc giữa $\overrightarrow{AB}$ và $\overrightarrow{BD}$ bằng $\widehat{ABD} = 45^\circ$:** Điểm $B$ là điểm **cuối** của $\overrightarrow{AB}$ nhưng lại là điểm **đầu** của $\overrightarrow{BD}$! Phải đổi $\overrightarrow{AB} = -\overrightarrow{BA}$ nên góc đúng là $180^\circ - 45^\circ = \mathbf{135^\circ}$!
2. **Tính $\cos(\vec{u}, \vec{v})$ lại gắn dấu trị tuyệt đối vào tử số:** Góc giữa hai *vectơ* có thể tù (côsin âm), **không** lấy trị tuyệt đối $|\vec{u}\cdot\vec{v}|$ như góc giữa hai *đường thẳng*!
3. **Quên đổi dấu khi bình phương hiệu $|\vec{a} - \vec{b}|^2$ với góc tù $120^\circ$:** $-2\cdot |\vec{a}||\vec{b}|\cos 120^\circ = -2ab\left(-\frac{1}{2}\right) = \mathbf{+ab}$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Gài bẫy góc giữa hai vectơ nối đuôi)
Cho hình lập phương $ABCD.A'B'C'D'$. Tính số đo góc giữa hai vectơ $\overrightarrow{AB}$ và $\overrightarrow{BD}$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Để xác định góc $(\overrightarrow{AB}, \overrightarrow{BD})$, ta phải đưa hai vectơ về **cùng điểm đầu** (ví dụ lấy chung điểm đầu tại $B$).
- Vì $\overrightarrow{AB}$ và $\overrightarrow{BA}$ là hai vectơ đối nhau ($\overrightarrow{AB} = -\overrightarrow{BA}$), nên góc tạo bởi $\overrightarrow{AB}$ và $\overrightarrow{BD}$ kề bù với góc tạo bởi $\overrightarrow{BA}$ và $\overrightarrow{BD}$:
  $$\left(\overrightarrow{AB},\; \overrightarrow{BD}\right) = 180^\circ - \left(\overrightarrow{BA},\; \overrightarrow{BD}\right) = 180^\circ - \widehat{ABD}$$
- Vì $ABCD$ là hình vuông nên $\widehat{ABD} = 45^\circ$.
- Vậy $\left(\overrightarrow{AB},\; \overrightarrow{BD}\right) = 180^\circ - 45^\circ = 135^\circ$.
- **Đáp số:** `135` *(Bẫy: vội điền góc nhọn `45`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Tích vô hướng trong tứ diện đều)
Cho tứ diện đều $ABCD$ có tất cả các cạnh đều bằng $4$. Tính giá trị biểu thức $T = \overrightarrow{AB} \cdot \left(\overrightarrow{AC} + \overrightarrow{AD}\right)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $ABCD$ là tứ diện đều cạnh $4$ nên các tam giác $ABC$ và $ABD$ đều cạnh $4$, suy ra góc $\left(\overrightarrow{AB}, \overrightarrow{AC}\right) = 60^\circ$ và $\left(\overrightarrow{AB}, \overrightarrow{AD}\right) = 60^\circ$ (cùng xuất phát từ đỉnh $A$!).
- Áp dụng tính chất phân phối của tích vô hướng:
  $$T = \overrightarrow{AB}\cdot \overrightarrow{AC} + \overrightarrow{AB}\cdot \overrightarrow{AD} = 4\cdot 4\cdot \cos 60^\circ + 4\cdot 4\cdot \cos 60^\circ = 8 + 8 = 16$$
- **Đáp số:** `16`

</details>

---

### 🟠 Câu 3 (Mức 3 — Tính độ dài vectơ hiệu khi góc giữa hai vectơ bằng $120^\circ$)
Cho hai vectơ $\vec{a}$ và $\vec{b}$ trong không gian thỏa mãn $|\vec{a}| = 3$, $|\vec{b}| = 5$ và góc $(\vec{a}, \vec{b}) = 120^\circ$. Tính độ dài của vectơ hiệu $\vec{u} = \vec{a} - \vec{b}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính tích vô hướng $\vec{a}\cdot \vec{b} = |\vec{a}|\cdot |\vec{b}|\cdot \cos 120^\circ = 3 \cdot 5 \cdot \left(-\dfrac{1}{2}\right) = -\dfrac{15}{2}$.
- Tính bình phương độ dài của $\vec{u} = \vec{a} - \vec{b}$:
  $$|\vec{u}|^2 = (\vec{a} - \vec{b})^2 = |\vec{a}|^2 - 2\vec{a}\cdot \vec{b} + |\vec{b}|^2 = 3^2 - 2\cdot\left(-\frac{15}{2}\right) + 5^2 = 9 + 15 + 25 = 49$$
- Suy ra $|\vec{u}| = \sqrt{49} = 7$.
- **Đáp số:** `7`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tính côsin góc hai vectơ trong hình lập phương)
Cho hình lập phương $ABCD.A'B'C'D'$ có cạnh bằng $a$. Gọi $M$ và $N$ lần lượt là trung điểm của các cạnh $AD$ và $BB'$. Gọi $\varphi$ là góc giữa hai vectơ $\overrightarrow{MN}$ và $\overrightarrow{AC'}$. Tính giá trị biểu thức $9\cos^2\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt $3$ vectơ gốc $\vec{x} = \overrightarrow{AB}$, $\vec{y} = \overrightarrow{AD}$, $\vec{z} = \overrightarrow{AA'}$. Chúng đôi một vuông góc ($\vec{x}\cdot\vec{y} = \vec{y}\cdot\vec{z} = \vec{z}\cdot\vec{x} = 0$) và đều có độ dài bằng $a$.
- Phân tích $\overrightarrow{MN}$ và $\overrightarrow{AC'}$ theo $\vec{x}, \vec{y}, \vec{z}$:
  + $\overrightarrow{MN} = \overrightarrow{MA} + \overrightarrow{AB} + \overrightarrow{BN} = -\dfrac{1}{2}\vec{y} + \vec{x} + \dfrac{1}{2}\vec{z} = \vec{x} - \dfrac{1}{2}\vec{y} + \dfrac{1}{2}\vec{z}$.
    Độ dài: $|\overrightarrow{MN}| = \sqrt{a^2 + \dfrac{a^2}{4} + \dfrac{a^2}{4}} = \dfrac{a\sqrt{6}}{2}$.
  + $\overrightarrow{AC'} = \vec{x} + \vec{y} + \vec{z}$, có độ dài $|\overrightarrow{AC'}| = a\sqrt{3}$.
- Tính tích vô hướng $\overrightarrow{MN} \cdot \overrightarrow{AC'}$:
  $$\overrightarrow{MN} \cdot \overrightarrow{AC'} = 1\cdot a^2 - \frac{1}{2}\cdot a^2 + \frac{1}{2}\cdot a^2 = a^2$$
- Suy ra:
  $$\cos\varphi = \frac{a^2}{\dfrac{a\sqrt{6}}{2} \cdot a\sqrt{3}} = \frac{2}{3\sqrt{2}} = \frac{\sqrt{2}}{3} \Rightarrow 9\cos^2\varphi = 9 \cdot \frac{2}{9} = 2$$
- **Đáp số:** `2`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 6 – Dạng 03: Góc & Tích vô hướng hai vectơ (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có đưa hai vectơ về chung điểm đầu trước khi kết luận góc không, và ở Câu 4 có phân tích đúng dấu của vectơ MN theo 3 cạnh lập phương gốc A không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu đổi điểm N thành trung điểm của cạnh CC' (thay vì BB') thì tích vô hướng MN · AC' bằng bao nhiêu theo a²?
```

# 🔹 Bài 6 (Lớp 12) – Dạng 04: Ứng dụng thực tế — Hợp lực trong không gian & Công cơ học (`Bài 2.7, 2.8` SGK)

> **Mục tiêu:** Giải quyết trọn vẹn các bài toán thực tế Vật lý gắn với Vectơ trong không gian của SGK Kết nối tri thức (`Bài 2.7, 2.8`): tính **công cơ học** $A = \vec{F}\cdot \vec{d}$, tính **độ lớn hợp lực** khi các lực vuông góc hoặc hợp nhau góc $60^\circ$, và bài toán **cân bằng $3$ lực căng dây cáp treo vật nặng**.

---

## 1. Bảng công thức Ứng dụng Vật lý của Vectơ không gian

| Mô hình thực tế (SGK KNTT) | Công thức vectơ chuẩn | Lưu ý đơn vị & Hình học |
|---|---|---|
| **Công cơ học** của lực không đổi $\vec{F}$ làm vật dịch chuyển $\vec{d}$ | $$A = \vec{F}\cdot \vec{d} = |\vec{F}|\cdot |\vec{d}|\cdot \cos(\vec{F}, \vec{d})$$ | Lực tính bằng Newton (N), quãng đường bằng mét (m) $\Rightarrow$ Công tính bằng **Joule (J)**. |
| **Hợp lực của $3$ lực** $\vec{F} = \vec{F}_1 + \vec{F}_2 + \vec{F}_3$ | • Nếu $\vec{F}_1, \vec{F}_2, \vec{F}_3$ đôi một $\perp$: $|\vec{F}| = \sqrt{F_1^2 + F_2^2 + F_3^2}$.<br>• Tổng quát: bình phương $|\vec{F}|^2 = (\vec{F}_1 + \vec{F}_2 + \vec{F}_3)^2$. | Khai triển $(\vec{F}_1 + \vec{F}_2 + \vec{F}_3)^2 = F_1^2 + F_2^2 + F_3^2 + 2(\vec{F}_1\cdot\vec{F}_2 + \vec{F}_2\cdot\vec{F}_3 + \vec{F}_3\cdot\vec{F}_1)$. |
| **Cân bằng $3$ dây cáp giống nhau** treo vật trọng lượng $P$ | $\vec{F}_1 + \vec{F}_2 + \vec{F}_3 + \vec{P} = \vec{0}$ | Nếu mỗi dây tạo với phương thẳng đứng góc $\alpha$, do đối xứng ngang triệt tiêu nên **$3 \cdot T \cos\alpha = P$**! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Cộng đại số độ lớn của $3$ lực không cùng hướng:** Ví dụ $3$ lực cùng bằng $10\text{ N}$ hợp nhau $60^\circ$ thì hợp lực **KHÔNG** bằng $30\text{ N}$, mà phải tính qua bình phương vô hướng!
2. **Quên bình phương hoặc thiếu số $2$ khi khai triển $(\vec{F}_1 + \vec{F}_2 + \vec{F}_3)^2$:** Có tới **$3$ cặp tích vô hướng** $(\vec{F}_1\cdot\vec{F}_2 + \vec{F}_2\cdot\vec{F}_3 + \vec{F}_3\cdot\vec{F}_1)$ nhân với $2$.
3. **Ở bài toán $3$ dây cáp treo đèn chùm (`Bài 2.8` SGK):** Nhầm giữa **góc tạo bởi dây cáp với phương thẳng đứng** ($\alpha$) và góc tạo bởi dây cáp với mặt trần nằm ngang ($90^\circ - \alpha$)!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Tính công của lực kéo)
Một người kéo một kiện hàng trên sàn phẳng đi một đoạn thẳng dài $20\text{ m}$ bằng lực kéo không đổi có độ lớn $150\text{ N}$ hợp với hướng chuyển động một góc $60^\circ$. Tính công cơ học sinh ra bởi lực kéo đó (đơn vị Joule).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức tính công của lực không đổi:
  $$A = \vec{F}\cdot \vec{d} = |\vec{F}| \cdot |\vec{d}| \cdot \cos 60^\circ = 150 \cdot 20 \cdot \frac{1}{2} = 1500\text{ (J)}$$
- **Đáp số:** `1500`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Hợp lực $3$ lực đôi một vuông góc)
Một chất điểm $O$ chịu tác dụng đồng thời của ba lực $\vec{F}_1,\; \vec{F}_2,\; \vec{F}_3$ có giá đôi một vuông góc với nhau và có độ lớn lần lượt là $|\vec{F}_1| = 6\text{ N}$, $|\vec{F}_2| = 8\text{ N}$ và $|\vec{F}_3| = 24\text{ N}$. Tính độ lớn hợp lực $\vec{F} = \vec{F}_1 + \vec{F}_2 + \vec{F}_3$ tác dụng lên chất điểm $O$ (đơn vị Newton).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì ba lực có giá đôi một vuông góc nên $\vec{F}_1\cdot\vec{F}_2 = \vec{F}_2\cdot\vec{F}_3 = \vec{F}_3\cdot\vec{F}_1 = 0$ (mô hình quy tắc hình hộp chữ nhật).
- Độ lớn của hợp lực $\vec{F}$ là:
  $$|\vec{F}| = \sqrt{|\vec{F}_1|^2 + |\vec{F}_2|^2 + |\vec{F}_3|^2} = \sqrt{6^2 + 8^2 + 24^2} = \sqrt{36 + 64 + 576} = \sqrt{676} = 26\text{ (N)}$$
- **Đáp số:** `26` *(Bẫy: cộng thẳng $6 + 8 + 24 = 38$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Ba lực hợp với nhau đôi một góc $60^\circ$ — Bài 2.7 SGK)
Một chất điểm $A$ chịu tác dụng đồng thời của ba lực $\vec{F}_1,\; \vec{F}_2,\; \vec{F}_3$ có cùng độ lớn bằng $10\text{ N}$ và đôi một tạo với nhau một góc $60^\circ$. Biết độ lớn của hợp lực $\vec{F} = \vec{F}_1 + \vec{F}_2 + \vec{F}_3$ viết được dưới dạng $k\sqrt{6}\text{ (N)}$. Tìm giá trị $k$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính bình phương độ lớn hợp lực $|\vec{F}|^2$:
  $$|\vec{F}|^2 = \left(\vec{F}_1 + \vec{F}_2 + \vec{F}_3\right)^2 = |\vec{F}_1|^2 + |\vec{F}_2|^2 + |\vec{F}_3|^2 + 2\left(\vec{F}_1\cdot\vec{F}_2 + \vec{F}_2\cdot\vec{F}_3 + \vec{F}_3\cdot\vec{F}_1\right)$$
- Mỗi tích vô hướng đều bằng $10 \cdot 10 \cdot \cos 60^\circ = 50$, nên:
  $$|\vec{F}|^2 = 10^2 + 10^2 + 10^2 + 2(50 + 50 + 50) = 300 + 300 = 600$$
- Suy ra $|\vec{F}| = \sqrt{600} = 10\sqrt{6}\text{ (N)}$, nên $k = 10$.
- **Đáp số:** `10`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Ba sợi dây cáp treo đèn cân bằng trọng lực — Bài 2.8 SGK)
Một chiếc đèn chùm nặng có trọng lượng $P = 240\text{ N}$ được treo cân bằng bởi ba sợi dây cáp nhẹ không dãn $SA, SB, SC$ có độ dài bằng nhau, gắn vào $3$ điểm $A, B, C$ trên trần nhà nằm ngang tạo thành tam giác đều (sao cho mỗi sợi dây đều hợp với phương thẳng đứng $SO$ một góc bằng $60^\circ$, với $O$ là tâm tam giác đều $ABC$). Tính độ lớn lực căng $T$ của mỗi sợi dây cáp (đơn vị Newton).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $\vec{F}_1, \vec{F}_2, \vec{F}_3$ là các lực căng của ba sợi dây dọc theo các tia $\overrightarrow{SA}, \overrightarrow{SB}, \overrightarrow{SC}$ với cùng độ lớn $|\vec{F}_1| = |\vec{F}_2| = |\vec{F}_3| = T$.
- Vì hệ treo cân bằng nên:
  $$\vec{F}_1 + \vec{F}_2 + \vec{F}_3 + \vec{P} = \vec{0} \Leftrightarrow \vec{F}_1 + \vec{F}_2 + \vec{F}_3 = -\vec{P}$$
- Chiếu đẳng thức vectơ lên phương thẳng đứng hướng lên trên (nhờ tính đối xứng đều của $\triangle ABC$, các thành phần lực theo phương nằm ngang tự triệt tiêu hoàn toàn):
  + Thành phần thẳng đứng của mỗi lực căng dây hướng lên trên là $T \cos 60^\circ = \dfrac{T}{2}$.
  + Tổng độ lớn hướng lên cân bằng với trọng lượng $P = 240\text{ N}$ hướng xuống:
    $$3 \cdot \left(T \cos 60^\circ\right) = 240 \Leftrightarrow 3 \cdot \frac{T}{2} = 240 \Leftrightarrow 1{,}5 T = 240 \Leftrightarrow T = 160\text{ (N)}$$
- *(Hoặc bình phương vectơ trực tiếp nếu biết góc giữa từng cặp dây $\widehat{ASB}$).*
- **Đáp số:** `160`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 6 – Dạng 04: Hợp lực & Công cơ học (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có khai triển đủ cả 3 cặp tích vô hướng nhân 2 không, và ở Câu 4 có sử dụng đúng cos 60° theo phương thẳng đứng để cân bằng với trọng lực P = 240 N không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu người ta kéo dài dây để góc giữa mỗi dây và phương thẳng đứng giảm xuống còn 30° (thay vì 60°) thì lực căng dây T tăng lên hay giảm đi và bằng bao nhiêu Newton?
```

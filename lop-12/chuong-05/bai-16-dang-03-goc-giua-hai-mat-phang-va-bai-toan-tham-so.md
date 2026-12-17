# 🔹 Bài 16 (Lớp 12) – Dạng 03: Góc giữa hai mặt phẳng trong $Oxyz$ & Gắn trục hình chóp, lập phương

> **Mục tiêu:** Thành thạo công thức $\cos\big((P), (Q)\big) = \dfrac{|\vec{n}_1 \cdot \vec{n}_2|}{|\vec{n}_1|\cdot |\vec{n}_2|}$ trong tính toán trực tiếp, giải phương trình tham số $m$, và sử dụng phương pháp tọa độ $Oxyz$ tính góc giữa hai mặt phẳng trong hình lập phương và hình chóp.

---

## 1. Bảng công thức chuẩn Góc giữa Hai mặt phẳng

Cho $(P)$ có VTPT $\vec{n}_1 = (A_1; B_1; C_1)$ và $(Q)$ có VTPT $\vec{n}_2 = (A_2; B_2; C_2)$:

| Bài toán | Công thức chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Góc $\varphi = \big((P), (Q)\big)$** *($0^\circ \le \varphi \le 90^\circ$)* | $$\cos\varphi = \frac{|\vec{n}_1 \cdot \vec{n}_2|}{|\vec{n}_1|\cdot |\vec{n}_2|} = \frac{|A_1 A_2 + B_1 B_2 + C_1 C_2|}{\sqrt{A_1^2+B_1^2+C_1^2}\cdot\sqrt{A_2^2+B_2^2+C_2^2}}$$ | **Luôn có dấu trị tuyệt đối** ở tử số; dùng hàm **$\cos$**! |
| **Góc hai mặt bên trong hình lập phương / hình chóp** | Gắn $Oxyz$ tại đỉnh vuông góc, dùng PT đoạn chắn tìm nhanh $\vec{n}_1, \vec{n}_2$ | Phương trình đoạn chắn giúp đọc ngay VTPT mà không cần tính tích có hướng! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm công thức sang $\sin$** (lẫn với góc giữa đường thẳng và mặt phẳng ở Dạng 02!).
2. **Đọc thiếu hệ số $0$ trong VTPT** khi phương trình mặt phẳng bị khuyết $1$ biến (ví dụ $x + \sqrt{3}y - 1 = 0$ có $\vec{n} = (1; \sqrt{3}; 0)$, không phải $(1; \sqrt{3}; -1)$!).
3. **Trong phương pháp gắn trục cho chóp $S.ABCD$:** Quên viết phương trình $(SBC)$ và $(SCD)$ dưới dạng mặt phẳng song song với $Oy, Ox$ (ví dụ qua $B(2;0;0), S(0;0;2)$ song song $Oy$ là $\frac{x}{2} + \frac{z}{2} = 1$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tính góc giữa hai mặt phẳng trong $Oxyz$)
Trong không gian $Oxyz$, cho hai mặt phẳng $(P): x + \sqrt{3}y - 1 = 0$ và $(Q): \sqrt{3}x + y + 2 = 0$. Tính số đo góc giữa hai mặt phẳng $(P)$ và $(Q)$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Đọc đúng VTPT của hai mặt phẳng (khuyết $z$ nên cao độ bằng $0$):
  + $\vec{n}_P = (1; \sqrt{3}; 0) \Rightarrow |\vec{n}_P| = \sqrt{1 + 3 + 0} = 2$.
  + $\vec{n}_Q = (\sqrt{3}; 1; 0) \Rightarrow |\vec{n}_Q| = \sqrt{3 + 1 + 0} = 2$.
- Áp dụng công thức $\cos$ góc giữa hai mặt phẳng:
  $$\cos\big((P), (Q)\big) = \frac{|1\cdot \sqrt{3} + \sqrt{3}\cdot 1 + 0\cdot 0|}{2 \cdot 2} = \frac{2\sqrt{3}}{4} = \frac{\sqrt{3}}{2}$$
- Suy ra góc giữa $(P)$ và $(Q)$ bằng $30^\circ$.
- **Đáp số:** `30` *(Bẫy: lấy nhầm hằng số $-1$ và $+2$ làm cao độ VTPT).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Tìm tham số $m$ khi biết góc giữa hai mặt phẳng bằng $45^\circ$)
Trong không gian $Oxyz$, cho hai mặt phẳng $(P): x + y + mz - 1 = 0$ và $(Q): 2x - y + 2z + 3 = 0$. Tìm giá trị của tham số $m$ để góc giữa hai mặt phẳng $(P)$ và $(Q)$ bằng $45^\circ$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Hai VTPT là $\vec{n}_P = (1; 1; m)$ và $\vec{n}_Q = (2; -1; 2)$ ($|\vec{n}_Q| = 3$).
- Theo giả thiết $\cos\big((P), (Q)\big) = \cos 45^\circ = \dfrac{1}{\sqrt{2}}$:
  $$\frac{|1\cdot 2 + 1\cdot (-1) + m\cdot 2|}{\sqrt{m^2 + 2} \cdot 3} = \frac{1}{\sqrt{2}} \Leftrightarrow \frac{|2m + 1|}{3\sqrt{m^2 + 2}} = \frac{1}{\sqrt{2}}$$
- Bình phương hai vế:
  $$2(2m + 1)^2 = 9(m^2 + 2) \Leftrightarrow 8m^2 + 8m + 2 = 9m^2 + 18 \Leftrightarrow m^2 - 8m + 16 = 0 \Leftrightarrow (m - 4)^2 = 0 \Leftrightarrow m = 4$$
- **Đáp số:** `4`

</details>

---

### 🟠 Câu 3 (Mức 3 — Gắn trục $Oxyz$ tính góc giữa $(A'BD)$ và $(C'BD)$ trong Hình lập phương)
Cho hình lập phương $ABCD.A'B'C'D'$ có cạnh bằng $a$. Gọi $\varphi$ là góc giữa hai mặt phẳng $(A'BD)$ và $(C'BD)$. Sử dụng phương pháp tọa độ $Oxyz$, tính giá trị biểu thức $3\cos\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Chọn $a = 1$ (do góc không phụ thuộc kích thước cạnh), gắn hệ trục $Oxyz$ với $O \equiv A$, tia $Ox \equiv AB,\; Oy \equiv AD,\; Oz \equiv AA'$.
- Tọa độ các đỉnh: $B(1; 0; 0),\; D(0; 1; 0),\; A'(0; 0; 1),\; C'(1; 1; 1)$.
- Tìm VTPT của hai mặt phẳng:
  + Mặt $(A'BD)$ qua $B, D, A'$ trên $3$ trục có PT đoạn chắn $x + y + z - 1 = 0 \Rightarrow \vec{n}_1 = (1; 1; 1)$.
  + Mặt $(C'BD)$ có $\overrightarrow{BD} = (-1; 1; 0),\; \overrightarrow{BC'} = (0; 1; 1) \Rightarrow \vec{n}_2 = \left[\overrightarrow{BD},\; \overrightarrow{BC'}\right] = (1; 1; -1)$.
- Tính $\cos\varphi$:
  $$\cos\varphi = \frac{|\vec{n}_1 \cdot \vec{n}_2|}{|\vec{n}_1|\cdot |\vec{n}_2|} = \frac{|1\cdot 1 + 1\cdot 1 + 1\cdot (-1)|}{\sqrt{3}\cdot \sqrt{3}} = \frac{1}{3}$$
- Vậy $3\cos\varphi = 3 \cdot \dfrac{1}{3} = 1$.
- **Đáp số:** `1`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Gắn trục $Oxyz$ tính góc giữa hai mặt bên $(SBC)$ và $(SCD)$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh bằng $2$, cạnh bên $SA \perp (ABCD)$ và $SA = 2$. Sử dụng phương pháp tọa độ $Oxyz$, tính số đo góc giữa hai mặt phẳng $(SBC)$ và $(SCD)$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gắn hệ trục $Oxyz$ với gốc $O \equiv A$, các tia $Ox \equiv AB,\; Oy \equiv AD,\; Oz \equiv AS$.
- Tọa độ các đỉnh: $B(2; 0; 0),\; D(0; 2; 0),\; C(2; 2; 0),\; S(0; 0; 2)$.
- Tìm nhanh VTPT hai mặt phẳng:
  + Mặt $(SBC)$ chứa $BC \parallel Oy$ (khuyết $y$) và qua $B(2; 0; 0),\; S(0; 0; 2)$ nên có phương trình $x + z - 2 = 0 \Rightarrow \vec{n}_1 = (1; 0; 1)$.
  + Mặt $(SCD)$ chứa $CD \parallel Ox$ (khuyết $x$) và qua $D(0; 2; 0),\; S(0; 0; 2)$ nên có phương trình $y + z - 2 = 0 \Rightarrow \vec{n}_2 = (0; 1; 1)$.
- Tính $\cos$ góc giữa $(SBC)$ và $(SCD)$:
  $$\cos\big((SBC), (SCD)\big) = \frac{|1\cdot 0 + 0\cdot 1 + 1\cdot 1|}{\sqrt{2}\cdot \sqrt{2}} = \frac{1}{2}$$
- Suy ra góc giữa hai mặt phẳng bằng $60^\circ$.
- **Đáp số:** `60`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 16 – Dạng 03: Góc giữa 2 mặt phẳng Oxyz (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có đặt đúng cao độ VTPT bằng 0 không, và ở Câu 4 có nhận ra nhanh phương trình hai mặt phẳng (SBC) và (SCD) lần lượt khuyết biến y và biến x không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, kiểm chứng xem góc nhị diện [B, SC, D] bằng bao nhiêu độ (60° hay 120°) và vì sao?
```

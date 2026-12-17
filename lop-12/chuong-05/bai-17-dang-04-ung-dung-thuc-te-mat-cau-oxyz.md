# 🔹 Bài 17 (Lớp 12) – Dạng 04: Ứng dụng thực tế Phương trình mặt cầu (`Bài 5.29 – 5.31` SGK)

> **Mục tiêu:** Giải quyết trọn vẹn các bài toán thực tế gắn với mặt cầu trong SGK Kết nối tri thức (`Bài 5.29 – 5.31`): **vùng phủ sóng WiFi/5G**, **diện tích vùng radar quét trên mặt đất**, **công trình hình cầu chôn móng xuống đất**, và bài toán **định vị GPS bằng giao của $3$ mặt cầu**.

---

## 1. Bảng chuyển hóa mô hình thực tế Mặt cầu $Oxyz$

| Tình huống thực tế (SGK KNTT) | Mô hình Toán học | Công thức tính nhanh |
|---|---|---|
| **Vùng phủ sóng WiFi / 5G** (`Bài 5.29`) | Mặt cầu tâm $I$, bán kính $R$ | $IM \le R$: bắt được sóng; khoảng cách tới biên $= |R - IM|$. |
| **Vùng radar quét trên mặt đất $(Oxy)$** (`Bài 5.30`) | Giao tuyến của mặt cầu $(I, R)$ với $z = 0$ | $d = z_I \Rightarrow r = \sqrt{R^2 - z_I^2}$, $S = \pi r^2$. |
| **Quả cầu kiến trúc chôn móng** (`Bài 5.31`) | Tâm $I(0; 0; z_I)$ ($0 < z_I < R$) | • Bán kính móng: $r = \sqrt{R^2 - z_I^2}$<br>• Chiều cao phần nổi trên đất: $h = z_I + R$. |
| **Định vị GPS qua $3$ trạm thu phát** | Giao $3$ mặt cầu $(A, r_1),\; (B, r_2),\; (C, r_3)$ | **Trừ vế theo vế** PT $(2) - (1)$ và $(3) - (1)$ để khử hết $x^2, y^2, z^2$, tìm ra $x, y$ rồi thế ngược tìm $z$! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Ở bài toán radar / quả cầu chôn móng:** Lấy nhầm bán kính quét trên mặt đất bằng luôn $R$ thay vì $r = \sqrt{R^2 - z_I^2}$.
2. **Ở bài toán chiều cao phần nổi của quả cầu tâm $I(0; 0; 3)$, $R = 5$:** Chỉ lấy $R = 5$ mà quên cộng thêm cao độ tâm $z_I = 3$ ($h_{\text{nổi}} = 3 + 5 = 8\text{ m}$!).
3. **Ở bài toán định vị GPS $3$ mặt cầu:** Khai triển sai $(x - 12)^2 = x^2 - 12x + 144$ (thiếu hệ số $2$ của $24x$) hoặc quên dấu trừ khi trừ phương trình $(2) - (1)$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Vùng phủ sóng trạm phát WiFi — Bài 5.29 SGK)
Trong không gian $Oxyz$ (đơn vị mét), một trạm phát sóng WiFi đặt tại vị trí $I(2; -3; 4)$ có vùng phủ sóng là hình cầu bán kính tối đa $R = 15\text{ m}$. Một chiếc điện thoại nằm tại điểm $M(5; 1; 16)$ (nằm bên trong vùng phủ sóng). Hỏi người dùng điện thoại cách ranh giới ngoài cùng của vùng phủ sóng theo đường nối tâm một khoảng bằng bao nhiêu mét (tức tính $R - IM$)?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính khoảng cách từ trạm phát $I(2; -3; 4)$ đến điện thoại $M(5; 1; 16)$:
  $$IM = \sqrt{(5 - 2)^2 + (1 - (-3))^2 + (16 - 4)^2} = \sqrt{3^2 + 4^2 + 12^2} = \sqrt{169} = 13\text{ (m)}$$
- Khoảng cách từ điện thoại đến mặt cầu ranh giới vùng phủ sóng là:
  $$R - IM = 15 - 13 = 2\text{ (m)}$$
- **Đáp số:** `2`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Diện tích vùng mặt đất radar quét được — Bài 5.30 SGK)
Một trạm radar đặt trên đỉnh tháp tại tọa độ $I(10; 20; 5)$ trong không gian $Oxyz$ (đơn vị $\text{km}$, với mặt đất phẳng là $(Oxy): z = 0$). Trạm radar có tầm quét hình cầu bán kính $R = 13\text{ km}$. Biết diện tích vùng mặt đất phẳng mà radar quét phủ được viết dưới dạng $k\pi$ ($\text{km}^2$). Tìm giá trị $k$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Khoảng cách từ tâm radar $I(10; 20; 5)$ đến mặt đất $(Oxy)$ ($z = 0$) là $d = |z_I| = 5\text{ km}$.
- Vùng phủ sóng trên mặt đất $(Oxy)$ là hình tròn giao tuyến có bán kính:
  $$r = \sqrt{R^2 - d^2} = \sqrt{13^2 - 5^2} = 12\text{ (km)}$$
- Diện tích hình tròn phủ sóng trên mặt đất là:
  $$S = \pi r^2 = \pi \cdot 12^2 = 144\pi\text{ (km}^2) \Rightarrow k = 144$$
- **Đáp số:** `144`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Công trình kiến trúc hình cầu chôn móng — Bài 5.31 SGK)
Một công trình kiến trúc hình cầu có tâm $I(0; 0; 3)$ và bán kính $R = 5\text{ m}$ đặt trên nền đất phẳng $(Oxy): z = 0$ (phần dưới $z < 0$ chôn ngầm làm móng). Gọi $r$ ($\text{m}$) là bán kính đường tròn chân móng nằm trên mặt đất $(Oxy)$ và $h$ ($\text{m}$) là chiều cao của điểm cao nhất trên quả cầu so với mặt đất. Tính tổng $r + h$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Khoảng cách từ tâm $I(0; 0; 3)$ đến mặt đất $(Oxy)$ ($z = 0$) là $d = 3\text{ m}$.
- Bán kính đường tròn chân móng trên mặt đất là:
  $$r = \sqrt{R^2 - d^2} = \sqrt{5^2 - 3^2} = 4\text{ (m)}$$
- Vì tâm $I$ nằm ở độ cao $3\text{ m}$ so với mặt đất và bán kính quả cầu là $5\text{ m}$, nên đỉnh cao nhất của quả cầu nằm ở cao độ:
  $$h = z_I + R = 3 + 5 = 8\text{ (m)}$$
- Vậy $r + h = 4 + 8 = 12\text{ (m)}$.
- **Đáp số:** `12` *(Bẫy: quên cộng $z_I = 3$ khi tính $h$, lấy $h = R = 5$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Định vị GPS giao $3$ mặt cầu tìm tọa độ vật thể)
Trong không gian $Oxyz$ (đơn vị $\text{km}$, với $(Oxy)$ là mặt đất và $z > 0$ là không phận phía trên), ba trạm thu phát tín hiệu đặt tại $A(0; 0; 0)$, $B(12; 0; 0)$ và $C(0; 8; 0)$. Một thiết bị bay ở tọa độ $M(x; y; z)$ ($z > 0$) đo được khoảng cách đến ba trạm lần lượt là $MA = 7\text{ km}$, $MB = 11\text{ km}$ và $MC = 9\text{ km}$. Tính tổng tọa độ $x + y + z$ của thiết bị bay $M$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $M$ đồng thời nằm trên $3$ mặt cầu tâm $A, B, C$ bán kính $7, 11, 9$, ta có hệ $3$ phương trình:
  $$\begin{cases} x^2 + y^2 + z^2 = 7^2 = 49 & (1) \\ (x - 12)^2 + y^2 + z^2 = 11^2 = 121 & (2) \\ x^2 + (y - 8)^2 + z^2 = 9^2 = 81 & (3) \end{cases}$$
- **Lấy $(2) - (1)$** (khử hoàn toàn $x^2, y^2, z^2$!):
  $$(x - 12)^2 - x^2 = 121 - 49 \Leftrightarrow -24x + 144 = 72 \Leftrightarrow 24x = 72 \Leftrightarrow x = 3$$
- **Lấy $(3) - (1)$** (khử hoàn toàn $x^2, y^2, z^2$!):
  $$(y - 8)^2 - y^2 = 81 - 49 \Leftrightarrow -16y + 64 = 32 \Leftrightarrow 16y = 32 \Leftrightarrow y = 2$$
- Thay $x = 3,\; y = 2$ vào phương trình $(1)$:
  $$3^2 + 2^2 + z^2 = 49 \Leftrightarrow 13 + z^2 = 49 \Leftrightarrow z^2 = 36 \Leftrightarrow z = 6\text{ (vì } z > 0\text{)}$$
- Vậy tọa độ thiết bị bay là $M(3; 2; 6)$, tổng $x + y + z = 3 + 2 + 6 = 11$.
- **Đáp số:** `11`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 17 – Dạng 04: Thực tế Phương trình mặt cầu (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có nhớ cộng cao độ tâm I (z_I = 3) vào bán kính R để ra chiều cao phần nổi không, và ở Câu 4 có dùng kỹ thuật trừ vế theo vế các phương trình mặt cầu để khử x², y², z² trước khi tìm z không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: ở Câu 4, nếu bỏ điều kiện z > 0 (ví dụ thiết bị lặn hoặc tọa độ đối xứng) thì có thêm điểm nào khác thỏa mãn ba khoảng cách 7, 11, 9 đó không?
```

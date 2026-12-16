# 🔹 Bài 14 (Lớp 12) – Dạng 03: Khoảng cách điểm đến mặt phẳng, Hai mặt phẳng song song & Cực trị

> **Mục tiêu:** Áp dụng chính xác công thức $d(M, (P))$, biết **đồng bộ hóa VTPT $(A; B; C)$** trước khi tính khoảng cách giữa hai mặt phẳng song song, và giải thành thạo bài toán tìm mặt phẳng song song cách đều hoặc tối thiểu thể tích tứ diện $OABC$.

---

## 1. Bảng công thức chuẩn Khoảng cách trong $Oxyz$

| Bài toán khoảng cách | Công thức chuẩn | Lưu ý chống sai sót |
|---|---|---|
| **Từ $M_0(x_0; y_0; z_0)$ đến $(P): Ax + By + Cz + D = 0$** | $$d\big(M_0, (P)\big) = \frac{|A x_0 + B y_0 + C z_0 + D|}{\sqrt{A^2 + B^2 + C^2}}$$ | Tử số luôn có **dấu trị tuyệt đối**, mẫu số là **độ dài VTPT** (không phải tọa độ $M_0$!). |
| **Giữa $2$ mặt phẳng song song $(P)$ và $(Q)$** | Quy đồng hai PT về **cùng bộ hệ số $(A; B; C)$**:<br>$(P): Ax + By + Cz + D_1 = 0$<br>$(Q): Ax + By + Cz + D_2 = 0$<br>$$\Rightarrow d\big((P), (Q)\big) = \frac{|D_1 - D_2|}{\sqrt{A^2 + B^2 + C^2}}$$ | **BẮT BUỘC đồng bộ $(A; B; C)$** giống hệt nhau trước khi trừ $|D_1 - D_2|$! |
| **Mặt phẳng $(P)$ qua $M_0(x_0;y_0;z_0)$ cắt $Ox, Oy, Oz$ tại $A, B, C$ ($a, b, c > 0$) có $V_{OABC}$ nhỏ nhất** | $\dfrac{x_0}{a} + \dfrac{y_0}{b} + \dfrac{z_0}{c} = 1$ | Dùng BĐT Cô-si $3$ số: $V_{OABC} = \dfrac{1}{6}abc$ nhỏ nhất khi $\mathbf{\dfrac{x_0}{a} = \dfrac{y_0}{b} = \dfrac{z_0}{c} = \dfrac{1}{3}}$! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên đồng bộ bộ hệ số $(A; B; C)$** khi tính khoảng cách giữa hai mặt phẳng song song $(P): x - 2y + 2z - 5 = 0$ và $(Q): 2x - 4y + 4z + 14 = 0$ (phải chia $(Q)$ cho $2$ trước khi lấy $|-5 - 7|$!).
2. **Bỏ quên dấu trị tuyệt đối $|...|$** trên tử số khi giải phương trình $d(A, (Q)) = 4$, dẫn đến thiếu $1$ nghiệm (dù đề có thể chỉ chọn $d > 0$).
3. **Thay nhầm tọa độ $M_0$ vào mẫu số $\sqrt{x_0^2 + y_0^2 + z_0^2}$** thay vì $\sqrt{A^2 + B^2 + C^2}$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Khoảng cách từ điểm đến mặt phẳng)
Trong không gian $Oxyz$, tính khoảng cách từ điểm $M(2; -1; 4)$ đến mặt phẳng $(P): 2x - 2y + z - 1 = 0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức khoảng cách từ $M(2; -1; 4)$ đến $(P): 2x - 2y + z - 1 = 0$:
  $$d\big(M, (P)\big) = \frac{|2\cdot 2 - 2\cdot (-1) + 1\cdot 4 - 1|}{\sqrt{2^2 + (-2)^2 + 1^2}} = \frac{|4 + 2 + 4 - 1|}{\sqrt{9}} = \frac{9}{3} = 3$$
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy đồng bộ hệ số tính khoảng cách hai mặt phẳng song song)
Trong không gian $Oxyz$, tính khoảng cách giữa hai mặt phẳng song song $(P): x - 2y + 2z - 5 = 0$ và $(Q): 2x - 4y + 4z + 14 = 0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Chia cả hai vế phương trình $(Q)$ cho $2$ để đồng bộ cùng bộ VTPT $(1; -2; 2)$ với $(P)$:
  $$(Q): x - 2y + 2z + 7 = 0$$
- Áp dụng công thức khoảng cách giữa hai mặt phẳng song song:
  $$d\big((P), (Q)\big) = \frac{|-5 - 7|}{\sqrt{1^2 + (-2)^2 + 2^2}} = \frac{|-12|}{3} = \frac{12}{3} = 4$$
  *(Hoặc lấy $1$ điểm bất kỳ trên $(P)$, ví dụ $A(5; 0; 0)$, rồi tính $d(A, (Q))$ cũng ra $4$!).*
- **Đáp số:** `4` *(Bẫy: không chia $(Q)$ cho $2$ mà lấy $|-5 - 14|/3$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Mặt phẳng song song $(P)$ cách điểm $A$ một khoảng cho trước)
Trong không gian $Oxyz$, cho điểm $A(1; 2; -1)$ và mặt phẳng $(P): 2x + y - 2z + 2 = 0$. Biết mặt phẳng $(Q)$ song song với $(P)$ và cách điểm $A$ một khoảng bằng $4$, có phương trình dạng $2x + y - 2z + d = 0$ (với $d > 0$). Tìm giá trị của $d$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Do $(Q) \parallel (P)$ nên $d \ne 2$. Từ giả thiết $d(A, (Q)) = 4$:
  $$\frac{|2\cdot 1 + 1\cdot 2 - 2\cdot (-1) + d|}{\sqrt{2^2 + 1^2 + (-2)^2}} = 4 \Leftrightarrow \frac{|6 + d|}{3} = 4 \Leftrightarrow |d + 6| = 12$$
- Giải phương trình trị tuyệt đối:
  $$\left[\begin{array}{l} d + 6 = 12 \Leftrightarrow d = 6\text{ (nhận vì } d > 0 \text{ và } d \ne 2\text{)} \\ d + 6 = -12 \Leftrightarrow d = -18\text{ (loại vì } d > 0\text{)} \end{array}\right.$$
- **Đáp số:** `6`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Mặt phẳng qua $M$ cắt $3$ tia $Ox, Oy, Oz$ tạo tứ diện $OABC$ thể tích nhỏ nhất)
Trong không gian $Oxyz$, cho điểm $M(1; 2; 2)$. Mặt phẳng $(P)$ thay đổi đi qua $M$ và cắt ba tia $Ox, Oy, Oz$ lần lượt tại $A(a; 0; 0),\; B(0; b; 0),\; C(0; 0; c)$ với $a, b, c > 0$. Tính tổng $a + b + c$ khi thể tích khối tứ diện $OABC$ đạt **giá trị nhỏ nhất**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Phương trình mặt phẳng $(P)$ theo đoạn chắn là $\dfrac{x}{a} + \dfrac{y}{b} + \dfrac{z}{c} = 1$.
- Vì $M(1; 2; 2) \in (P)$ nên $\dfrac{1}{a} + \dfrac{2}{b} + \dfrac{2}{c} = 1$.
- Thể tích khối tứ diện vuông $OABC$ là $V = \dfrac{1}{6}abc$. Để $V$ nhỏ nhất thì tích $abc$ phải nhỏ nhất.
- Áp dụng bất đẳng thức Cô-si cho $3$ số dương $\dfrac{1}{a},\; \dfrac{2}{b},\; \dfrac{2}{c}$:
  $$1 = \frac{1}{a} + \frac{2}{b} + \frac{2}{c} \ge 3\sqrt[3]{\frac{1}{a}\cdot \frac{2}{b}\cdot \frac{2}{c}} = 3\sqrt[3]{\frac{4}{abc}} \Rightarrow abc \ge 27\cdot 4 = 108 \Rightarrow V_{\min} = \frac{108}{6} = 18$$
- Dấu bằng xảy ra khi và chỉ khi:
  $$\frac{1}{a} = \frac{2}{b} = \frac{2}{c} = \frac{1}{3} \Rightarrow \begin{cases} a = 3 \\ b = 6 \\ c = 6 \end{cases}$$
- Tổng $a + b + c = 3 + 6 + 6 = 15$.
- **Đáp số:** `15`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 14 – Dạng 03: Khoảng cách điểm đến mặt phẳng (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có đưa hai phương trình về cùng bộ hệ số (1; -2; 2) trước khi tính khoảng cách không, và ở Câu 4 có thiết lập đúng dấu bằng Cô-si tại 1/a = 2/b = 2/c = 1/3 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, khi mặt phẳng (P) đạt thể tích OABC nhỏ nhất (với a = 3, b = 6, c = 6) thì khoảng cách từ gốc tọa độ O đến mặt phẳng (P) bằng bao nhiêu (làm tròn đến hàng phần trăm)?
```

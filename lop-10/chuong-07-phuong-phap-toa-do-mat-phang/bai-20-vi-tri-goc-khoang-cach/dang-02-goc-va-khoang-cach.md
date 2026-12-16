# 🔹 Bài 20 – Dạng 02: Góc giữa hai đường thẳng & Khoảng cách

> **Mục tiêu:** Áp dụng chính xác công thức tính góc $\cos\varphi$ (luôn có trị tuyệt đối), khoảng cách từ điểm đến đường thẳng, khoảng cách hai đường song song và viết được phương trình đường thẳng thỏa điều kiện góc hoặc khoảng cách (không làm mất đường thẳng đứng $x = c$).

---

## 1. Bộ công thức chuẩn & Quy trình giải
- **Góc $\varphi$ giữa hai đường thẳng $\Delta_1, \Delta_2$ ($0^\circ \le \varphi \le 90^\circ$):**
  $$\cos\varphi = \frac{|\vec{n}_1 \cdot \vec{n}_2|}{|\vec{n}_1|\cdot|\vec{n}_2|} = \frac{|a_1a_2 + b_1b_2|}{\sqrt{a_1^2 + b_1^2}\sqrt{a_2^2 + b_2^2}}$$
  *(Hoặc thay $\vec{n}_1, \vec{n}_2$ bằng hai VTCP $\vec{u}_1, \vec{u}_2$; kết quả **luôn $\ge 0$** nhờ dấu trị tuyệt đối).*
- **Khoảng cách từ điểm $M_0(x_0; y_0)$ đến đường thẳng $\Delta: ax + by + c = 0$:**
  $$d(M_0, \Delta) = \frac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}$$
- **Khoảng cách giữa hai đường thẳng song song $d_1, d_2$:**
  + **Bước 1:** Chia/nhân hệ số để đưa $d_1$ và $d_2$ về **cùng cặp $(a; b)$**: $d_1: ax + by + c_1 = 0$ và $d_2: ax + by + c_2 = 0$.
  + **Bước 2:** Tính $d(d_1, d_2) = \dfrac{|c_1 - c_2|}{\sqrt{a^2 + b^2}}$ *(hoặc lấy $1$ điểm bất kỳ trên $d_1$ rồi tính khoảng cách tới $d_2$)*.
- **Viết phương trình đường thẳng qua $A(x_A; y_A)$ biết góc hoặc khoảng cách:** Đặt VTPT $\vec{n} = (a; b)$ với $a^2 + b^2 \ne 0$, lập phương trình bậc hai đẳng cấp theo $a, b$ — chú ý giữ cả nghiệm **$b = 0$** (tức đường thẳng đứng $x = x_A$) hoặc **$a = 0$** (đường nằm ngang $y = y_A$)!

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên đồng bộ cặp $(a; b)$ khi tính khoảng cách hai đường thẳng song song:** Ví dụ $3x - 4y + 5 = 0$ và $6x - 8y - 40 = 0$ mà lấy luôn $|5 - (-40)| / 5$ là **sai hoàn toàn** (phải chia đường thứ hai cho $2$ về $3x - 4y - 20 = 0$ trước!).
2. **Quên dấu trị tuyệt đối `|...|` ở tử số:** Khi tính khoảng cách ra số âm hoặc tính góc giữa hai đường thẳng ra góc tù (`> 90°`) là dấu hiệu chắc chắn đã quên trị tuyệt đối!
3. **Đánh mất nghiệm đường thẳng đứng ($b = 0$) khi giả sử $b = 1$ (hoặc dùng hệ số góc $y = kx + m$):** Khi giải phương trình $b(24a + 7b) = 0$, nếu vội chia cho $b$ sẽ mất ngay đường thẳng $x = x_A$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Trong mặt phẳng tọa độ $Oxy$, tính khoảng cách từ điểm $A(2; -3)$ đến đường thẳng $\Delta: 5x - 12y + 6 = 0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức khoảng cách từ điểm $A(2; -3)$ đến $\Delta: 5x - 12y + 6 = 0$:
  $$d(A, \Delta) = \frac{|5\cdot 2 - 12\cdot (-3) + 6|}{\sqrt{5^2 + (-12)^2}} = \frac{|10 + 36 + 6|}{\sqrt{25 + 144}} = \frac{52}{13} = 4$$
- **Đáp số:** `4`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy khoảng cách hai đường song song chưa đồng bộ hệ số)
Tính khoảng cách giữa hai đường thẳng song song sau:
$$d_1: 3x - 4y + 5 = 0 \quad \text{và} \quad d_2: 6x - 8y - 40 = 0$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Trước hết, chia hai vế của phương trình $d_2$ cho $2$ để đưa về cùng bộ hệ số $(a; b) = (3; -4)$ như $d_1$:
  $$d_2: 3x - 4y - 20 = 0$$
- Áp dụng công thức khoảng cách giữa hai đường thẳng song song:
  $$d(d_1, d_2) = \frac{|5 - (-20)|}{\sqrt{3^2 + (-4)^2}} = \frac{|25|}{5} = 5$$
  *(Hoặc kiểm tra bằng cách chọn điểm $M(1; 2) \in d_1$, tính $d(M, d_2) = \dfrac{|6\cdot 1 - 8\cdot 2 - 40|}{\sqrt{6^2 + (-8)^2}} = \dfrac{|-50|}{10} = 5$).*
- **Đáp số:** `5` *(Bẫy: không đồng bộ hệ số mà tính $\dfrac{|5 - (-40)|}{5} = 9$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Thiết kế tuyến đường tạo góc $45^\circ$)
Trên bản đồ hàng không gắn hệ trục tọa độ $Oxy$, một tuyến bay đang đi theo đường thẳng $d_1: 2x - y + 4 = 0$. Kỹ sư cần thiết kế tuyến bay phụ $d_2$ đi qua trạm $M(1; 3)$ và tạo với $d_1$ một góc bằng $45^\circ$. Biết phương trình tổng quát của $d_2$ có dạng $ax + y + c = 0$ với $a > 0$. Tính giá trị biểu thức $T = a + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Đường thẳng $d_1$ có VTPT $\vec{n}_1 = (2; -1)$. Đường thẳng $d_2: ax + y + c = 0$ có VTPT $\vec{n}_2 = (a; 1)$.
- Theo công thức góc giữa hai đường thẳng bằng $45^\circ$:
  $$\cos 45^\circ = \frac{|2a + (-1)\cdot 1|}{\sqrt{2^2 + (-1)^2}\cdot \sqrt{a^2 + 1^2}} \Leftrightarrow \frac{1}{\sqrt{2}} = \frac{|2a - 1|}{\sqrt{5}\sqrt{a^2 + 1}}$$
- Bình phương hai vế và quy đồng:
  $$2(2a - 1)^2 = 5(a^2 + 1) \Leftrightarrow 8a^2 - 8a + 2 = 5a^2 + 5 \Leftrightarrow 3a^2 - 8a - 3 = 0 \Leftrightarrow a = 3 \text{ hoặc } a = -\frac{1}{3}$$
- Vì đề bài cho $a > 0$, ta chọn $a = 3 \Rightarrow \vec{n}_2 = (3; 1)$.
- Đường thẳng $d_2$ đi qua $M(1; 3)$ nên: $3(x - 1) + 1(y - 3) = 0 \Leftrightarrow 3x + y - 6 = 0$.
- Suy ra $a = 3$ và $c = -6$, nên $T = 3 + (-6) = -3$.
- **Đáp số:** `-3`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Đường thẳng qua điểm cách điểm kia một khoảng cho trước)
Trong mặt phẳng tọa độ $Oxy$, cho hai điểm $A(1; 2)$ và $B(4; 6)$. Biết $\Delta$ là đường thẳng đi qua $A(1; 2)$, cách $B(4; 6)$ một khoảng đúng bằng $3$ và **cắt trục hoành** tại điểm có hoành độ khác $1$. Phương trình tổng quát của $\Delta$ có dạng $7x + by + c = 0$. Tính giá trị biểu thức $S = b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi VTPT của $\Delta$ là $\vec{n} = (a; b)$ ($a^2 + b^2 > 0$). Vì $\Delta$ đi qua $A(1; 2)$ nên có phương trình:
  $$a(x - 1) + b(y - 2) = 0 \Leftrightarrow ax + by - (a + 2b) = 0$$
- Theo giả thiết $d(B, \Delta) = 3$:
  $$\frac{|4a + 6b - (a + 2b)|}{\sqrt{a^2 + b^2}} = 3 \Leftrightarrow |3a + 4b| = 3\sqrt{a^2 + b^2}$$
- Bình phương hai vế:
  $$9a^2 + 24ab + 16b^2 = 9a^2 + 9b^2 \Leftrightarrow 24ab + 7b^2 = 0 \Leftrightarrow b(24a + 7b) = 0$$
- Ta có hai trường hợp:
  + Nếu $b = 0$: chọn $a = 1 \Rightarrow \Delta_1: x - 1 = 0$, cắt trục hoành tại $(1; 0)$ (có hoành độ bằng $1$, **loại** theo điều kiện đề bài).
  + Nếu $24a + 7b = 0$: chọn $a = 7,\; b = -24$ $\Rightarrow \Delta: 7(x - 1) - 24(y - 2) = 0 \Leftrightarrow 7x - 24y + 41 = 0$ *(cắt $Ox$ tại $x = -\frac{41}{7} \ne 1$, thỏa mãn!)*.
- Đối chiếu với $7x + by + c = 0$, ta có $b = -24$ và $c = 41$. Vậy $S = -24 + 41 = 17$.
- **Đáp số:** `17`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 20 – Dạng 02: Góc & Khoảng cách (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có quên đồng bộ hệ số (a; b) khi tính khoảng cách hai đường thẳng song song không, có đặt dấu trị tuyệt đối vào công thức cos φ không, hay ở Câu 4 có quên xét trường hợp b = 0 trước khi rút gọn không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm điểm M nằm trên đường thẳng d có khoảng cách đến Δ bằng k cho trước để tôi luyện tiếp.
```

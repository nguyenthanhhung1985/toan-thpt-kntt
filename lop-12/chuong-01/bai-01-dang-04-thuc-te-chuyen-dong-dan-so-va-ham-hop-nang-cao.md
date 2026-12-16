# 🔹 Bài 1 (Lớp 12) – Dạng 04: Thực tế (Chuyển động, Dân số, Y học) & Cực trị hàm hợp nâng cao

> **Mục tiêu:** Mô hình hóa chuẩn xác tốc độ thay đổi (đạo hàm) trong các bài toán thực tế SGK Kết nối tri thức (vận tốc chất điểm, tốc độ tăng dân số `Bài 1.5`, nồng độ thuốc `Bài 1.4b`), đồng thời nắm vững kỹ thuật giải **cực trị hàm hợp $g(x) = f(u(x))$** không bị bẫy gộp nghiệm.

---

## 1. Bảng ý nghĩa Đạo hàm trong Thực tế & Công thức Hàm hợp

| Mô hình thực tế / Hàm hợp | Công thức chuẩn | Dấu hiệu đọc đề chính xác |
|---|---|---|
| **Chuyển động chất điểm** *(Mở đầu tr. 5)* | Vận tốc $v(t) = s'(t)$ | • $v(t) > 0$: đi theo chiều dương.<br>• $v(t) < 0$: đi theo chiều âm (lùi lại). |
| **Dân số / Chi phí / Nồng độ** (`Bài 1.5`) | Tốc độ tăng trưởng tức thời tại $t_0$ là **$N'(t_0)$** | Cẩn thận phân biệt *"Dân số tại năm $2005$"* ($N(5)$) với *"Tốc độ tăng dân số năm $2005$"* ($N'(5)$)! |
| **Cực trị hàm hợp $g(x) = f(u(x))$** | **$g'(x) = u'(x) \cdot f'\big(u(x)\big)$** | Phải giải đồng thời **$u'(x) = 0$** VÀ **$f'(u(x)) = 0$**, sau đó **gộp các nhân tử trùng nghiệm** để kiểm tra tổng số mũ là chẵn hay lẻ! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Trong hàm hợp $g(x) = f(u(x))$, thấy nghiệm bội $2$ ở $f'(u(x))$ rồi vội loại luôn** mà quên kiểm tra xem nghiệm đó có xuất hiện thêm $1$ lần trong $u'(x)$ hay không (bội $1 +$ bội $2 =$ bội **$3$** là cực trị!).
2. **Đọc nhầm mốc thời gian $t$:** Ví dụ "kể từ năm $2000$" thì năm $2005$ ứng với **$t = 5$**, chứ không phải $t = 2005$.
3. **Ở bài toán nồng độ thuốc $C(t) = \dfrac{6t}{t^2 + 4}$:** Tính xong $t = \pm 2$ lại lấy cả nghiệm âm $t = -2$ (vô lý vì $t \ge 0$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Chuyển động chất điểm — Mở đầu SGK tr. 5)
Một chất điểm chuyển động trên trục số nằm ngang có tọa độ tại thời điểm $t$ giây ($t \ge 0$) là $s(t) = t^3 - 6t^2 + 9t + 2$ (mét). Biết chất điểm chuyển động theo **chiều âm** trong khoảng thời gian từ giây thứ $a$ đến giây thứ $b$. Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vận tốc tức thời của chất điểm là đạo hàm của tọa độ theo thời gian:
  $$v(t) = s'(t) = 3t^2 - 12t + 9$$
- Chất điểm chuyển động theo chiều âm khi $v(t) < 0$:
  $$3t^2 - 12t + 9 < 0 \Leftrightarrow t^2 - 4t + 3 < 0 \Leftrightarrow 1 < t < 3$$
- Vậy chất điểm đi theo chiều âm từ giây thứ $a = 1$ đến giây thứ $b = 3$, suy ra $a + b = 1 + 3 = 4$.
- **Đáp số:** `4`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Tốc độ tăng dân số thị trấn — Bài 1.5 SGK)
Giả sử số dân của một thị trấn sau $t$ năm kể từ năm $2000$ được mô tả bởi hàm số $N(t) = \dfrac{25t + 10}{t + 5}$ ($t \ge 0$), trong đó $N(t)$ tính bằng **nghìn người**. Tính tốc độ tăng dân số của thị trấn đó vào năm $2005$ (đơn vị nghìn người/năm — viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Mốc $t = 0$ ứng với năm $2000$, nên năm $2005$ ứng với $t = 2005 - 2000 = 5$.
- Tốc độ tăng dân số tại thời điểm $t$ chính là đạo hàm $N'(t)$:
  $$N'(t) = \frac{25 \cdot 5 - 10 \cdot 1}{(t + 5)^2} = \frac{115}{(t + 5)^2}$$
- Thay $t = 5$ vào $N'(t)$:
  $$N'(5) = \frac{115}{(5 + 5)^2} = \frac{115}{100} = 1{,}15\text{ (nghìn người/năm)}$$
- **Đáp số:** `1,15` *(Bẫy: tính nhầm $N(5) = 13{,}5$ là số dân chứ không phải tốc độ tăng dân số).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Nồng độ thuốc trong máu đạt cực đại — Bài 1.4b biến thể)
Nồng độ một loại thuốc trong máu của bệnh nhân sau khi tiêm $t$ giờ ($t \ge 0$) được mô hình hóa bởi công thức $C(t) = \dfrac{6t}{t^2 + 4}$ (mg/L). Hỏi sau khi tiêm bao nhiêu giờ thì nồng độ thuốc trong máu đạt **cực đại**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tập xác định thực tế: $t \in [0; +\infty)$. Đạo hàm theo biến $t$:
  $$C'(t) = \frac{6(t^2 + 4) - 6t(2t)}{(t^2 + 4)^2} = \frac{24 - 6t^2}{(t^2 + 4)^2}$$
- Cho $C'(t) = 0 \Leftrightarrow 24 - 6t^2 = 0 \Leftrightarrow t^2 = 4 \Leftrightarrow t = 2$ (loại $t = -2$ vì $t \ge 0$).
- Xét dấu $C'(t)$ trên $[0; +\infty)$:
  + Trên $(0; 2)$: $C'(t) > 0$ (nồng độ tăng).
  + Trên $(2; +\infty)$: $C'(t) < 0$ (nồng độ giảm).
- Do đó nồng độ thuốc trong máu đạt cực đại sau $2$ giờ kể từ lúc tiêm.
- **Đáp số:** `2`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Cực trị hàm hợp có gộp bội nghiệm)
Cho hàm số $y = f(x)$ có đạo hàm trên $\mathbb{R}$ là $f'(x) = (x - 3)(x + 1)$. Hỏi hàm số hợp $g(x) = f(x^2 - 2x)$ có bao nhiêu điểm cực trị?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tính đạo hàm hàm hợp $g(x) = f(u)$ với $u = x^2 - 2x$:
  $$g'(x) = u'(x) \cdot f'\big(u(x)\big) = (2x - 2) \cdot \big(x^2 - 2x - 3\big)\big(x^2 - 2x + 1\big)$$
- Phân tích triệt để tất cả các nhân tử bậc nhất:
  + $2x - 2 = 2(x - 1)$
  + $x^2 - 2x - 3 = (x + 1)(x - 3)$
  + $x^2 - 2x + 1 = (x - 1)^2$
- **Gộp các nhân tử cùng nghiệm $x = 1$ lại:**
  $$g'(x) = 2(x - 1)\cdot (x - 1)^2 \cdot (x + 1)(x - 3) = 2(x - 1)^3 (x + 1)(x - 3)$$
- Phương trình $g'(x) = 0$ có $3$ nghiệm phân biệt là $x = -1$ (bội $1$), $x = 1$ (**bội $3$ — bội lẻ!**) và $x = 3$ (bội $1$). Cả $3$ điểm này đều đổi dấu đạo hàm!
- Vậy hàm số $g(x)$ có $3$ điểm cực trị.
- **Đáp số:** `3` *(Bẫy: nhìn $(x - 1)^2$ rồi loại luôn $x = 1$, quên nhân thêm $(x - 1)$ từ $u'(x)$ nên ra sai là `2`!).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 1 – Dạng 04: Thực tế & Cực trị hàm hợp (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có lấy đạo hàm N'(5) thay vì N(5) không, và ở Câu 4 có gộp đúng bậc của nhân tử (x - 1) từ u'(x) với (x - 1)² từ f'(u) thành (x - 1)³ không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 2 (Bài 1.5 SGK), khi t tiến ra +∞ thì giới hạn N(t) bằng bao nhiêu và điều đó có ý nghĩa thực tế gì với dân số thị trấn?
```

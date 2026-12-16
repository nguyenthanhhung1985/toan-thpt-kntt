# 🔹 Bài 21 (Lớp 11) – Dạng 02: Phương trình lôgarit

> **Mục tiêu:** Thành thạo giải phương trình lôgarit cơ bản, đưa về cùng cơ số kèm đối chiếu điều kiện xác định chặt, sử dụng thành thạo công thức biến đổi lôgarit khi đặt ẩn phụ và giải bài toán độ pH / cường độ âm thực tế.

---

## 1. Quy trình giải chuẩn Phương trình lôgarit ($a > 0,\; a \ne 1$)

| Dạng phương trình | Điều kiện & Cách giải chuẩn | Lưu ý bắt buộc |
|---|---|---|
| **Cơ bản:** $\log_a f(x) = b$ | $\Leftrightarrow f(x) = a^b$ | Vì $a^b > 0$ sẵn nên chỉ cần $f(x)$ xác định (nếu có căn/mẫu). |
| **Cùng cơ số:** $\log_a f(x) = \log_a g(x)$ | $\Leftrightarrow \begin{cases} f(x) > 0 \text{ (hoặc } g(x) > 0\text{)} \\ f(x) = g(x) \end{cases}$ | **Phải thử lại nghiệm** vào điều kiện $> 0$ của tất cả biểu thức dưới dấu $\log$. |
| **Gộp tổng/hiệu:** $\log_a u + \log_a v = c$ | **Đặt ĐK trước khi gộp:** $\begin{cases} u > 0 \\ v > 0 \end{cases}$ rồi mới gộp $\log_a(u\cdot v) = c$ | Gộp $\log_a(uv)$ trước khi đặt ĐK sẽ bị **dư nghiệm ngoại lai** khi $u < 0, v < 0$. |
| **Đặt ẩn phụ:** $P(\log_a x) = 0$ | ĐK: $x > 0$. Đặt **$t = \log_a x \in \mathbb{R}$** | Biến $t$ nhận mọi giá trị thực $\mathbb{R}$ (không bị chặn $t > 0$ như hàm mũ!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên thử điều kiện khi giải $\log_a f(x) = \log_a g(x)$:** Giải ra hai nghiệm của $f(x) = g(x)$ rồi kết luận cả hai mà không loại nghiệm làm $f(x) \le 0$.
2. **Gộp $\log_2(x - 1) + \log_2(x - 3) = \log_2[(x - 1)(x - 3)]$ trước khi đặt điều kiện:** Làm sót điều kiện $x > 3$, dẫn đến nhận nhầm nghiệm làm cả hai ngoặc cùng âm!
3. **Tách sai $\log_2^2(2x)$:** Nhiều bạn nhầm $\log_2(2x) = 2\log_2 x$, đúng phải là $\log_2(2x) = 1 + \log_2 x$, sau đó mới bình phương $(1 + \log_2 x)^2$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Phương trình lôgarit cơ bản)
Tìm nghiệm thực của phương trình:
$$\log_3(2x - 1) = 2$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng định nghĩa lôgarit (vì $3^2 = 9 > 0$ nên $2x - 1 > 0$ tự động thỏa mãn):
  $$2x - 1 = 3^2 \Leftrightarrow 2x - 1 = 9 \Leftrightarrow 2x = 10 \Leftrightarrow x = 5$$
- **Đáp số:** `5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy điều kiện xác định khi đưa về cùng cơ số)
Tính **tổng** tất cả các nghiệm thực của phương trình:
$$\log_2(x^2 - 4x + 3) = \log_2(2x - 5)$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đặt điều kiện xác định:
  $$\begin{cases} x^2 - 4x + 3 > 0 \\ 2x - 5 > 0 \end{cases} \Leftrightarrow \begin{cases} x < 1 \text{ hoặc } x > 3 \\ x > \dfrac{5}{2} \end{cases} \Leftrightarrow x > 3$$
- Khi đó phương trình tương đương với:
  $$x^2 - 4x + 3 = 2x - 5 \Leftrightarrow x^2 - 6x + 8 = 0 \Leftrightarrow \left[\begin{array}{l} x = 2 \text{ (loại vì } 2 \ngtr 3\text{)} \\ x = 4 \text{ (nhận)} \end{array}\right.$$
- Phương trình có duy nhất nghiệm $x = 4$, nên tổng các nghiệm bằng $4$.
- **Đáp số:** `4` *(Bẫy: không đặt điều kiện sẽ lấy $2 + 4 = 6$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Hóa học & Độ pH)
Trong hóa học, độ pH của một dung dịch được tính theo công thức $\text{pH} = -\log[\text{H}^+]$, với $[\text{H}^+]$ là nồng độ ion hydro (đơn vị mol/L). Biết dung dịch A có $\text{pH} = 3$ và dung dịch B có $\text{pH} = 5$. Hỏi nồng độ ion hydro $[\text{H}^+]$ của dung dịch A **gấp bao nhiêu lần** nồng độ ion hydro của dung dịch B?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Với dung dịch A: $-\log[\text{H}^+]_A = 3 \Leftrightarrow \log[\text{H}^+]_A = -3 \Leftrightarrow [\text{H}^+]_A = 10^{-3}\text{ (mol/L)}$.
- Với dung dịch B: $-\log[\text{H}^+]_B = 5 \Leftrightarrow \log[\text{H}^+]_B = -5 \Leftrightarrow [\text{H}^+]_B = 10^{-5}\text{ (mol/L)}$.
- Tỉ số nồng độ là:
  $$\frac{[\text{H}^+]_A}{[\text{H}^+]_B} = \frac{10^{-3}}{10^{-5}} = 10^{-3 - (-5)} = 10^2 = 100$$
- **Đáp số:** `100`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Đặt ẩn phụ phương trình lôgarit)
Biết phương trình:
$$\log_2^2(2x) - 5\log_2 x - 5 = 0$$
có hai nghiệm thực phân biệt $x_1, x_2$. Tính **tích** $x_1 \cdot x_2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Điều kiện xác định: $x > 0$.
- Ta tách $\log_2(2x) = \log_2 2 + \log_2 x = 1 + \log_2 x$.
- Đặt $t = \log_2 x$ ($t \in \mathbb{R}$), phương trình trở thành:
  $$(1 + t)^2 - 5t - 5 = 0 \Leftrightarrow t^2 - 3t - 4 = 0 \Leftrightarrow \left[\begin{array}{l} t = 4 \\ t = -1 \end{array}\right.$$
- Suy ra hai nghiệm:
  + $t = 4 \Rightarrow \log_2 x = 4 \Leftrightarrow x_1 = 2^4 = 16$.
  + $t = -1 \Rightarrow \log_2 x = -1 \Leftrightarrow x_2 = 2^{-1} = \dfrac{1}{2}$.
- Tích hai nghiệm là: $x_1 \cdot x_2 = 16 \cdot \dfrac{1}{2} = 8$ *(Hoặc dùng Vi-ét: $x_1 x_2 = 2^{t_1 + t_2} = 2^3 = 8$)*.
- **Đáp số:** `8`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 21 – Dạng 02: Phương trình lôgarit (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi đã đặt điều kiện biểu thức dưới dấu log lớn hơn 0 trước khi biến đổi chưa, có thử lại nghiệm không, và ở Câu 4 có tách đúng log_2(2x) = 1 + log_2(x) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 phương trình dạng log_3(x - 1) + log_3(x - 3) = 1 để tôi tự luyện tránh bẫy nghiệm ngoại lai.
```

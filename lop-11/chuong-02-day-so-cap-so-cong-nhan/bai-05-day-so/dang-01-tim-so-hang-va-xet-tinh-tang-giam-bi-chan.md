# 🔹 Bài 05 (Lớp 11) – Dạng 01: Tìm số hạng, Xét tăng–giảm & Tính bị chặn

> **Mục tiêu:** Tính chính xác các số hạng từ công thức tổng quát và hệ thức truy hồi, xét chuẩn xác tính tăng–giảm (dấu chặt `>` hay `<`) và phân biệt rõ dãy bị chặn với dãy không bị chặn (kể cả dãy đan dấu hay dãy chứa giai thừa).

---

## 1. Quy trình giải chuẩn cho $3$ tính chất của dãy số $(u_n)$ ($n \in \mathbb{N}^*$)
- **Tính số hạng theo hệ thức truy hồi:** Thay lần lượt $n = 1, 2, 3\dots$ vào hệ thức nối tiếp từ $u_1$ *(hoặc $u_0$ trong bài toán thực tế)* để tìm $u_k$.
- **Xét tính tăng / giảm (2 cách chuẩn):**
  + **Cách 1 (Xét hiệu — dùng cho mọi dãy số):** Lập hiệu $H = u_{n+1} - u_n$:
    - $u_{n+1} - u_n > 0,\; \forall n \in \mathbb{N}^* \Longrightarrow$ **Dãy số tăng**.
    - $u_{n+1} - u_n < 0,\; \forall n \in \mathbb{N}^* \Longrightarrow$ **Dãy số giảm**.
  + **Cách 2 (Xét thương — chỉ dùng khi $u_n > 0,\; \forall n \in \mathbb{N}^*$):** Lập tỉ số $\dfrac{u_{n+1}}{u_n}$ rồi so sánh với $1$ ($> 1$ là tăng, $< 1$ là giảm).
- **Xét tính bị chặn:**
  + **Bị chặn trên:** $\exists M \in \mathbb{R}$ sao cho $u_n \le M,\; \forall n \in \mathbb{N}^*$.
  + **Bị chặn dưới:** $\exists m \in \mathbb{R}$ sao cho $u_n \ge m,\; \forall n \in \mathbb{N}^*$.
  + **Bị chặn:** Phải **vừa bị chặn trên, vừa bị chặn dưới** ($\exists m, M: m \le u_n \le M,\; \forall n \in \mathbb{N}^*$).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Tưởng dãy đan dấu (không tăng, không giảm) thì cũng không bị chặn:** Ví dụ $u_n = \dfrac{(-1)^n}{n}$ không tăng cũng không giảm, nhưng luôn thỏa $-1 \le u_n \le \dfrac{1}{2}$ nên **vẫn là dãy bị chặn**!
2. **Nhầm tốc độ tăng giữa $2^n$ và $n!$:** Khi $n$ tăng lớn, giai thừa $n!$ tăng **nhanh hơn rất nhiều** so với hàm mũ $2^n$, nên dãy $u_n = \dfrac{2^n}{n!}$ giảm dần về $0$ và bị chặn trong $(0; 2]$.
3. **Dùng nhầm dấu `>=` thay vì `>` cho dãy số tăng (hoặc nhầm $u_0$ với $u_1$ ở bài toán thực tế):** Dãy hằng $u_n = c$ ($u_{n+1} - u_n = 0$) **không phải** dãy tăng cũng không phải dãy giảm; và trong bài toán thực tế, giá trị ban đầu lúc mới thả thường ký hiệu $u_0$, còn sau $1$ tháng mới là $u_1$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Hệ thức truy hồi)
Cho dãy số $(u_n)$ xác định bởi hệ thức truy hồi: $u_1 = 2$ và $u_{n+1} = 2u_n + 1$ với mọi $n \ge 1$. Tính giá trị của số hạng $u_5$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính lần lượt từng số hạng từ $u_1 = 2$:
  + $u_2 = 2u_1 + 1 = 2\cdot 2 + 1 = 5$
  + $u_3 = 2u_2 + 1 = 2\cdot 5 + 1 = 11$
  + $u_4 = 2u_3 + 1 = 2\cdot 11 + 1 = 23$
  + $u_5 = 2u_4 + 1 = 2\cdot 23 + 1 = 47$
- **Đáp số:** `47`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy xét tính bị chặn)
Xét $4$ dãy số $(u_n)$ với $n \in \mathbb{N}^*$ dưới đây:
(1) $u_n = \dfrac{2n + 1}{n + 2}$ $\qquad$ (2) $u_n = \dfrac{(-1)^n}{n}$ $\qquad$ (3) $u_n = \dfrac{n^2}{n + 1}$ $\qquad$ (4) $u_n = \dfrac{2^n}{n!}$
Hỏi có bao nhiêu dãy số là **dãy số bị chặn**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) Viết lại $u_n = \dfrac{2(n + 2) - 3}{n + 2} = 2 - \dfrac{3}{n + 2}$. Vì $n \ge 1$ nên $0 < \dfrac{3}{n + 2} \le 1 \Rightarrow 1 \le u_n < 2$ $\rightarrow$ **Bị chặn**.
- (2) Với mọi $n \ge 1$, ta có $|u_n| = \dfrac{1}{n} \le 1$, suy ra $-1 \le u_n \le 1$ (chính xác là $-1 \le u_n \le \dfrac{1}{2}$) $\rightarrow$ **Bị chặn**.
- (3) Chia tử cho mẫu: $u_n = n - 1 + \dfrac{1}{n + 1} > n - 1$. Khi $n$ tăng lớn tùy ý thì $u_n$ vượt quá mọi số thực $M$ nên không bị chặn trên $\rightarrow$ Không bị chặn (Loại).
- (4) Rõ ràng $u_n = \dfrac{2^n}{n!} > 0,\; \forall n \ge 1$. Xét tỉ số $\dfrac{u_{n+1}}{u_n} = \dfrac{2^{n+1}}{(n + 1)!} : \dfrac{2^n}{n!} = \dfrac{2}{n + 1}$:
  + Khi $n = 1$: $u_1 = 2,\; u_2 = 2$.
  + Khi $n \ge 2$: $\dfrac{u_{n+1}}{u_n} = \dfrac{2}{n + 1} < 1 \Rightarrow u_{n+1} < u_n$, suy ra $u_n$ giảm từ $u_2 = 2$ trở đi.
  Do đó $0 < u_n \le 2,\; \forall n \in \mathbb{N}^*$ $\rightarrow$ **Bị chặn**.
- Có $3$ dãy số bị chặn là (1), (2) và (4).
- **Đáp số:** `3`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Mô hình tăng trưởng truy hồi)
Một hồ nuôi thủy sản ban đầu thả $1\,000$ con cá giống ($u_0 = 1\,000$). Cuối mỗi tháng, số cá trong hồ tăng thêm $20\%$ so với số cá đầu tháng đó, rồi ngay sau đó người ta thu hoạch bán bớt $150$ con. Gọi $u_n$ là số cá còn lại trong hồ sau $n$ tháng ($u_n = 1{,}2\,u_{n-1} - 150$ với $n \ge 1$). Hỏi sau $3$ tháng ($u_3$), trong hồ có bao nhiêu con cá?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính lần lượt qua từng tháng từ mốc ban đầu $u_0 = 1\,000$:
  + Sau $1$ tháng: $u_1 = 1{,}2 \cdot 1\,000 - 150 = 1\,200 - 150 = 1\,050$ (con).
  + Sau $2$ tháng: $u_2 = 1{,}2 \cdot 1\,050 - 150 = 1\,260 - 150 = 1\,110$ (con).
  + Sau $3$ tháng: $u_3 = 1{,}2 \cdot 1\,110 - 150 = 1\,332 - 150 = 1\,182$ (con).
- **Đáp số:** `1182` *(Bẫy: nhầm $u_1 = 1\,000$ dẫn tới tính thiếu $1$ tháng thành `1110`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tham số $m$ để dãy số tăng)
Cho dãy số $(u_n)$ xác định bởi $u_n = \dfrac{mn - 4}{n + 2}$ với $n \in \mathbb{N}^*$. Có bao nhiêu giá trị **nguyên** của tham số $m$ thuộc đoạn $[-10; 10]$ sao cho $(u_n)$ là một **dãy số tăng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Xét hiệu $u_{n+1} - u_n$ với $n \in \mathbb{N}^*$:
  $$u_{n+1} - u_n = \frac{m(n + 1) - 4}{n + 3} - \frac{mn - 4}{n + 2} = \frac{[m(n + 1) - 4](n + 2) - (mn - 4)(n + 3)}{(n + 3)(n + 2)}$$
- Khai triển và thu gọn tử số:
  $$\text{Tử} = \left[mn^2 + (3m - 4)n + 2m - 8\right] - \left[mn^2 + (3m - 4)n - 12\right] = 2m + 4$$
- Suy ra $u_{n+1} - u_n = \dfrac{2(m + 2)}{(n + 3)(n + 2)}$.
- Vì $(n + 3)(n + 2) > 0,\; \forall n \in \mathbb{N}^*$, nên $(u_n)$ là dãy số tăng khi và chỉ khi:
  $$u_{n+1} - u_n > 0 \Leftrightarrow 2m + 4 > 0 \Leftrightarrow m > -2$$
  *(Lưu ý tại $m = -2$: $u_n = \dfrac{-2n - 4}{n + 2} = -2$ là dãy hằng, không phải dãy số tăng!).*
- Kết hợp $m \in \mathbb{Z} \cap [-10; 10]$, ta được $m \in \{-1; 0; 1; 2; \dots; 10\}$, gồm $10 - (-1) + 1 = 12$ giá trị nguyên.
- **Đáp số:** `12` *(Bẫy: đặt điều kiện $2m + 4 \ge 0$ sẽ lấy thêm $m = -2$ thành `13`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 05 – Dạng 01: Dãy số, Tăng–giảm & Bị chặn (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phân biệt được dãy đan dấu vẫn có thể bị chặn không, có biết cách rút gọn hiệu u_{n+1} - u_n để xét tăng giảm không, hay ở Câu 4 có loại bỏ giá trị m làm dãy trở thành dãy hằng không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán xét tính tăng giảm và bị chặn của dãy phân thức (3n - 1)/(2n + 5) để tôi luyện tiếp.
```

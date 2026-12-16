# 🔹 Bài 07 (Lớp 11) – Dạng 01: Tìm $u_1, q, u_n$, Tổng $S_n$ & Tính chất Cấp số nhân

> **Mục tiêu:** Thành thạo hai công thức $u_n$ và $S_n$ của cấp số nhân, cẩn thận dấu khi công bội $q < 0$ (cũng như trường hợp đặc biệt $q = 1$), phối hợp linh hoạt cấp số cộng – cấp số nhân và biết tách các dãy số dạng $6 + 66 + 666 + \dots$ về cấp số nhân.

---

## 1. Bộ công thức nền tảng & Quy trình giải nhanh
Cho cấp số nhân $(u_n)$ có số hạng đầu $u_1$ và công bội $q$:
- **Số hạng tổng quát ($n \ge 1$):** $u_n = u_1 \cdot q^{n - 1}$ *(mở rộng khi $u_k \ne 0$: $\dfrac{u_m}{u_k} = q^{m - k}$)*.
- **Tính chất đặc trưng:** Ba số $a, b, c$ theo thứ tự lập thành cấp số nhân $\Longleftrightarrow a \cdot c = b^2$.
- **Tổng $n$ số hạng đầu tiên ($S_n = u_1 + u_2 + \dots + u_n$):**
  + Khi **$q \ne 1$**: $S_n = u_1 \cdot \dfrac{1 - q^n}{1 - q} = u_1 \cdot \dfrac{q^n - 1}{q - 1}$.
  + Khi **$q = 1$**: $S_n = n \cdot u_1$ *(tất cả số hạng đều bằng $u_1$, không được dùng công thức chia $1 - q$!)*.
- **Mẹo xử lý tổng dạng $d + dd + ddd + \dots$ ($n$ số hạng):**
  + Đặt thừa số $\dfrac{d}{9}$ ra ngoài để biến thành tổng các số $9, 99, 999, \dots$
  + Viết mỗi số thành $(10^k - 1)$, rồi tách riêng cấp số nhân $(10 + 10^2 + \dots + 10^n)$ và trừ đi $n\cdot 1$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Bỏ sót công bội âm ($q < 0$) khi khai căn bậc chẵn (như $q^2 = 9 \Rightarrow q = \pm 3$):** Nếu đề không cho $q > 0$ (hoặc không cho dãy tăng / các số hạng dương), phải xét đủ cả $q > 0$ và $q < 0$!
2. **Sai dấu khi tính $S_n$ với $q < 0$:** Ví dụ với $q = -2$, mẫu $1 - q$ phải là $1 - (-2) = 3$, và $(-2)^6 = +64$ (rất hay bấm nhầm thành $-64$ nếu không đóng ngoặc `(-2)^6` trên máy tính!).
3. **Nhầm số mũ ở công thức số hạng tổng quát:** Quên trừ $1$ ở số mũ (viết nhầm $u_4 = u_1 \cdot q^4$ thay vì $u_1 \cdot q^3$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho cấp số nhân $(u_n)$ có công bội $q > 0$, biết $u_2 = 6$ và $u_4 = 54$. Tính tổng $5$ số hạng đầu tiên $S_5$ của cấp số nhân đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức số hạng tổng quát: $\dfrac{u_4}{u_2} = \dfrac{u_1 q^3}{u_1 q} = q^2 = \dfrac{54}{6} = 9$.
- Vì $q > 0$ nên $q = 3$. Thay vào $u_2 = u_1 \cdot q = 6 \Rightarrow u_1 = \dfrac{6}{3} = 2$.
- Tính tổng $5$ số hạng đầu tiên:
  $$S_5 = u_1 \cdot \frac{q^5 - 1}{q - 1} = 2 \cdot \frac{3^5 - 1}{3 - 1} = 2 \cdot \frac{243 - 1}{2} = 242$$
- **Đáp số:** `242`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy công bội âm $q < 0$ trong tổng $S_n$)
Cho cấp số nhân $(u_n)$ thỏa mãn hệ phương trình $\begin{cases} u_1 + u_3 = 10 \\ u_2 + u_4 = -20 \end{cases}$. Tính tổng $6$ số hạng đầu tiên $S_6$ của cấp số nhân đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Biểu diễn theo $u_1$ và $q$ (với $u_1 \ne 0,\; 1 + q^2 > 0$):
  $$\begin{cases} u_1(1 + q^2) = 10 \\ u_1 q(1 + q^2) = -20 \end{cases}$$
- Chia vế theo vế phương trình dưới cho phương trình trên, ta được $q = \dfrac{-20}{10} = -2$.
- Thay $q = -2$ vào phương trình đầu: $u_1(1 + (-2)^2) = 10 \Leftrightarrow 5u_1 = 10 \Leftrightarrow u_1 = 2$.
- Tính tổng $6$ số hạng đầu tiên (cẩn thận đóng ngoặc cho $(-2)^6$ và mẫu $1 - (-2)$):
  $$S_6 = u_1 \cdot \frac{1 - q^6}{1 - q} = 2 \cdot \frac{1 - (-2)^6}{1 - (-2)} = 2 \cdot \frac{1 - 64}{3} = 2 \cdot (-21) = -42$$
- **Đáp số:** `-42` *(Bẫy: tính $(-2)^6 = -64$ sẽ ra sai thành $\dfrac{130}{3}$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Vận dụng / Kết hợp Cấp số cộng và Cấp số nhân)
Ba số $a, b, c$ theo thứ tự lập thành một **cấp số cộng** có tổng bằng $18$. Nếu cộng thêm vào số thứ ba $8$ đơn vị (giữ nguyên hai số đầu) thì ba số $a;\; b;\; c + 8$ theo thứ tự lập thành một **cấp số nhân** với công bội $q > 1$. Tính tích $P = a \cdot b \cdot c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì $a, b, c$ là cấp số cộng nên $a + c = 2b$. Kết hợp $a + b + c = 18 \Rightarrow 3b = 18 \Leftrightarrow b = 6$, và $a + c = 12 \Rightarrow a = 12 - c$.
- Vì $a;\; 6;\; c + 8$ là cấp số nhân nên $a(c + 8) = 6^2$:
  $$(12 - c)(c + 8) = 36 \Leftrightarrow 12c + 96 - c^2 - 8c = 36 \Leftrightarrow c^2 - 4c - 60 = 0 \Leftrightarrow c = 10 \text{ hoặc } c = -6$$
- Thử lại điều kiện công bội $q > 1$:
  + Với $c = 10$: ta có $a = 2, b = 6, c = 10$; ba số cấp số nhân là $2;\; 6;\; 18$ có $q = \dfrac{6}{2} = 3 > 1$ (**Nhận**).
  + Với $c = -6$: ta có $a = 18, b = 6, c = -6$; ba số cấp số nhân là $18;\; 6;\; 2$ có $q = \dfrac{6}{18} = \dfrac{1}{3} < 1$ (**Loại**).
- Vậy $P = a \cdot b \cdot c = 2 \cdot 6 \cdot 10 = 120$.
- **Đáp số:** `120`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tổng dãy $6 + 66 + 666 + \dots$)
Xét tổng gồm $10$ số hạng:
$$S = 6 + 66 + 666 + \dots + \underbrace{666\dots 6}_{10\text{ chữ số }6}$$
Biết kết quả có thể viết gọn dưới dạng $S = \dfrac{a(10^{11} - b)}{27}$ với $a, b$ là các số nguyên dương ($a < 10$). Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đưa thừa số chung $\dfrac{6}{9} = \dfrac{2}{3}$ ra ngoài để xuất hiện dãy số toàn chữ số $9$:
  $$S = \frac{6}{9}\left(9 + 99 + 999 + \dots + \underbrace{999\dots 9}_{10\text{ chữ số }9}\right)$$
  $$= \frac{2}{3}\left[(10 - 1) + (10^2 - 1) + (10^3 - 1) + \dots + (10^{10} - 1)\right]$$
- Tách thành tổng cấp số nhân ($u_1 = 10, q = 10, n = 10$) trừ đi $10$ số $1$:
  $$S = \frac{2}{3}\left[(10 + 10^2 + \dots + 10^{10}) - 10\right] = \frac{2}{3}\left[10 \cdot \frac{10^{10} - 1}{10 - 1} - 10\right]$$
  $$= \frac{2}{3} \cdot \frac{10^{11} - 10 - 90}{9} = \frac{2(10^{11} - 100)}{27}$$
- Đối chiếu với dạng $\dfrac{a(10^{11} - b)}{27}$, ta được $a = 2$ và $b = 100$. Vậy $a + b = 2 + 100 = 102$.
- **Đáp số:** `102`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 07 – Dạng 01: Tìm u1, q, un & Tổng Sn của CSN (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có xét đủ dấu âm/dương khi giải q^(2k) không, có đóng ngoặc đúng cho q < 0 khi tính S_n không, hay ở Câu 3 có kiểm tra lại điều kiện q > 1 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính tổng S = 5 + 55 + 555 + ... (gồm 8 số hạng) để tôi luyện tiếp.
```

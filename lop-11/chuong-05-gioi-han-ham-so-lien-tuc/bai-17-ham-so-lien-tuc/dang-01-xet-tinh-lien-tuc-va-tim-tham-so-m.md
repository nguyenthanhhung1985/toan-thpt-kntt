# 🔹 Bài 17 (Lớp 11) – Dạng 01: Hàm số liên tục, Tìm tham số $m$ & Định lí có nghiệm

> **Mục tiêu:** Kiểm tra đúng đủ $3$ điều kiện liên tục tại một điểm $x_0$, phân biệt rõ dạng $x \ne x_0$ với dạng hai phía ($x > x_0,\; x \le x_0$), nhận biết hàm gián đoạn trong thực tế và dùng chính xác Định lí giá trị trung gian để đếm số nghiệm tối thiểu.

---

## 1. Quy trình chuẩn kiểm tra liên tục & chứng minh phương trình có nghiệm
- **Điều kiện để $f(x)$ liên tục tại $x_0$:** Phải thỏa mãn **$\lim_{x \to x_0} f(x) = f(x_0)$**, cụ thể:
  + Nếu hàm cho theo kiểu $x \ne x_0$ và $x = x_0$: chỉ cần tính một giới hạn $\lim_{x \to x_0} f(x)$ rồi cho bằng $f(x_0)$.
  + Nếu hàm cho theo hai phía ($x > x_0$ và $x \le x_0$): bắt buộc phải kiểm tra **cả giới hạn phải và giới hạn trái bằng $f(x_0)$**:
    $$\lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = f(x_0)$$
- **Hàm số liên tục trên từng khoảng xác định:** Hàm đa thức liên tục trên $\mathbb{R}$; hàm phân thức hữu tỉ, lượng giác, căn thức liên tục trên **từng khoảng** thuộc tập xác định của chúng (nhưng **không** liên tục tại điểm làm mẫu $= 0$).
- **Định lí giá trị trung gian (Chứng minh phương trình $f(x) = 0$ có nghiệm):**
  + Nếu $f(x)$ **liên tục trên đoạn $[a; b]$** và **$f(a)\cdot f(b) < 0$** (trái dấu ở hai đầu mút), thì phương trình $f(x) = 0$ có **ít nhất $1$ nghiệm** thuộc khoảng $(a; b)$.
  + Để chứng minh có ít nhất $k$ nghiệm trên $(A; B)$, hãy chọn $k + 1$ mốc tăng dần $x_0 < x_1 < \dots < x_k$ trong $[A; B]$ sao cho $f(x_i)$ **đổi dấu liên tiếp** qua từng đoạn nhỏ $[x_{i-1}; x_i]$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm hàm phân thức liên tục trên $\mathbb{R}$ (hoặc viết "liên tục trên $(-\infty; 3) \cup (3; +\infty)$"):** Hàm số $y = \dfrac{2x + 1}{x - 3}$ bị **gián đoạn tại $x = 3$**, chỉ được nói liên tục trên từng khoảng $(-\infty; 3)$ và $(3; +\infty)$.
2. **Đọc sai kết luận của Định lí giá trị trung gian thành "có ĐÚNG $k$ nghiệm":** Điều kiện $f(a)\cdot f(b) < 0$ chỉ đảm bảo phương trình có **ÍT NHẤT** $1$ nghiệm trên $(a; b)$ (có thể có $3, 5\dots$ nghiệm chứ không chắc chỉ có đúng $1$ nghiệm!).
3. **Chỉ xét $1$ đầu nối khi hàm cho bởi $3$ nhánh trên hai điểm tách:** Với hàm phân chia tại cả $x = -1$ và $x = 1$, hàm liên tục trên $\mathbb{R}$ khi và chỉ khi nó phải liên tục tại **CẢ HAI điểm nối** $x = -1$ và $x = 1$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Hàm $2$ nhánh $x \ne x_0$ và $x = x_0$)
Cho hàm số $f(x) = \begin{cases} \dfrac{x^2 - 5x + 6}{x - 2} & \text{khi } x \ne 2 \\ 3m - 4 & \text{khi } x = 2 \end{cases}$. Tìm giá trị của tham số $m$ để hàm số $f(x)$ liên tục tại điểm $x_0 = 2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính giới hạn của hàm số khi $x \to 2$:
  $$\lim_{x \to 2} f(x) = \lim_{x \to 2} \frac{(x - 2)(x - 3)}{x - 2} = \lim_{x \to 2} (x - 3) = 2 - 3 = -1$$
- Giá trị hàm số tại $x = 2$ là $f(2) = 3m - 4$.
- Để $f(x)$ liên tục tại $x_0 = 2$ thì $\lim_{x \to 2} f(x) = f(2)$:
  $$3m - 4 = -1 \Leftrightarrow 3m = 3 \Leftrightarrow m = 1$$
- **Đáp số:** `1`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy hàm $2$ phía chứa căn thức)
Cho hàm số $f(x) = \begin{cases} \dfrac{6(\sqrt{x + 5} - 3)}{x - 4} & \text{khi } x > 4 \\ m^2 x - 3m & \text{khi } x \le 4 \end{cases}$. Tính **tổng tất cả các giá trị** của tham số $m$ để hàm số $f(x)$ liên tục trên $\mathbb{R}$ (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Trên hai khoảng $(4; +\infty)$ và $(-\infty; 4)$, các biểu thức đều liên tục với mọi $m$, nên $f(x)$ liên tục trên $\mathbb{R}$ khi và chỉ khi $f(x)$ liên tục tại điểm nối $x_0 = 4$.
- Tính giới hạn bên phải tại $x = 4$ bằng cách nhân lượng liên hợp:
  $$\lim_{x \to 4^+} f(x) = \lim_{x \to 4^+} \frac{6\left[(x + 5) - 9\right]}{(x - 4)(\sqrt{x + 5} + 3)} = \lim_{x \to 4^+} \frac{6}{\sqrt{x + 5} + 3} = \frac{6}{3 + 3} = 1$$
- Tính giới hạn bên trái và giá trị tại $x = 4$:
  $$\lim_{x \to 4^-} f(x) = f(4) = 4m^2 - 3m$$
- Để hàm số liên tục tại $x_0 = 4$:
  $$4m^2 - 3m = 1 \Leftrightarrow 4m^2 - 3m - 1 = 0 \Leftrightarrow m = 1 \text{ hoặc } m = -\frac{1}{4}$$
- Tổng tất cả các giá trị của $m$ là $1 + \left(-\dfrac{1}{4}\right) = \dfrac{3}{4} = 0{,}75$.
- **Đáp số:** `0,75`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Hàm bậc thang gián đoạn & Định lí có nghiệm)
Xét $4$ khẳng định sau đây về tính liên tục của hàm số:
(1) Hàm số $y = \dfrac{2x + 1}{x - 3}$ liên tục trên toàn bộ tập số thực $\mathbb{R}$.
(2) Phương trình $x^5 - 5x + 1 = 0$ có ít nhất $2$ nghiệm thực thuộc khoảng $(-2; 2)$.
(3) Trong thực tế, hàm số biểu thị số tiền gửi xe theo thời gian $t$ (giờ) quy định *"dưới $2$ giờ thu $5$ nghìn đồng, từ $2$ giờ đến dưới $5$ giờ thu $10$ nghìn đồng"* là một hàm số **gián đoạn** tại $t = 2$.
(4) Nếu hàm số $g(x)$ liên tục trên đoạn $[0; 4]$ và thỏa mãn $g(0) = 2,\; g(2) = -1,\; g(4) = 3$ thì phương trình $g(x) = 0$ có **đúng** $2$ nghiệm trên đoạn $[0; 4]$.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- (1) Hàm phân thức không xác định tại $x = 3$, nên bị gián đoạn tại $x = 3$ (chỉ liên tục trên $(-\infty; 3)$ và $(3; +\infty)$) $\rightarrow$ **Sai**.
- (2) Đặt $f(x) = x^5 - 5x + 1$ (hàm đa thức liên tục trên $\mathbb{R}$). Tính tại các mốc trong $[-2; 2]$:
  $f(-2) = -21 < 0;\; f(0) = 1 > 0;\; f(1) = -3 < 0;\; f(2) = 23 > 0$.
  Vì hàm đổi dấu trên cả $3$ khoảng $(-2; 0)$, $(0; 1)$ và $(1; 2)$, phương trình có ít nhất $3$ nghiệm thực thuộc $(-2; 2)$ (nên chắc chắn có ít nhất $2$ nghiệm) $\rightarrow$ **Đúng**.
- (3) Khi $t \to 2^-$ ($t < 2$), tiền gửi xe là $5$ nghìn đồng; khi $t \to 2^+$ ($t > 2$) và tại $t = 2$, tiền gửi xe nhảy vọt lên $10$ nghìn đồng. Do $\lim_{t \to 2^-} T(t) = 5 \ne 10 = T(2)$ nên hàm gián đoạn tại $t = 2$ $\rightarrow$ **Đúng**.
- (4) Theo Định lí giá trị trung gian, phương trình $g(x) = 0$ chỉ chắc chắn có **ít nhất** $2$ nghiệm trên $[0; 4]$, hoàn toàn có thể có nhiều hơn $2$ nghiệm $\rightarrow$ **Sai**.
- Có $2$ khẳng định đúng là (2) và (3).
- **Đáp số:** `2`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Hàm $3$ nhánh liên tục trên $\mathbb{R}$)
Cho hàm số:
$$f(x) = \begin{cases} \dfrac{\sqrt{x^2 + 3} - 2}{x - 1} & \text{khi } x > 1 \\ ax + b & \text{khi } -1 \le x \le 1 \\ \dfrac{x^2 + 3x + 2}{x + 1} & \text{khi } x < -1 \end{cases}$$
Biết rằng hàm số $f(x)$ liên tục trên toàn bộ tập số thực $\mathbb{R}$. Tính giá trị biểu thức $S = 4a - 8b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Trên từng khoảng $(-\infty; -1)$, $(-1; 1)$ và $(1; +\infty)$, hàm số hiển nhiên liên tục. Để hàm số liên tục trên $\mathbb{R}$, hàm số phải liên tục tại cả hai điểm nối $x = 1$ và $x = -1$:
- **Điều kiện liên tục tại $x = 1$:**
  + $\lim_{x \to 1^+} f(x) = \lim_{x \to 1^+} \dfrac{(x^2 + 3) - 4}{(x - 1)(\sqrt{x^2 + 3} + 2)} = \lim_{x \to 1^+} \dfrac{(x - 1)(x + 1)}{(x - 1)(\sqrt{x^2 + 3} + 2)} = \dfrac{1 + 1}{2 + 2} = \dfrac{1}{2}$.
  + $\lim_{x \to 1^-} f(x) = f(1) = a\cdot 1 + b = a + b$.
  + Suy ra $a + b = \dfrac{1}{2}$ $\quad (1)$.
- **Điều kiện liên tục tại $x = -1$:**
  + $\lim_{x \to -1^-} f(x) = \lim_{x \to -1^-} \dfrac{(x + 1)(x + 2)}{x + 1} = \lim_{x \to -1^-} (x + 2) = -1 + 2 = 1$.
  + $\lim_{x \to -1^+} f(x) = f(-1) = a\cdot (-1) + b = -a + b$.
  + Suy ra $-a + b = 1$ $\quad (2)$.
- Giải hệ $(1)$ và $(2)$:
  $$\begin{cases} a + b = \dfrac{1}{2} \\ -a + b = 1 \end{cases} \Leftrightarrow \begin{cases} 2b = \dfrac{3}{2} \\ a = \dfrac{1}{2} - b \end{cases} \Leftrightarrow \begin{cases} b = \dfrac{3}{4} \\ a = -\dfrac{1}{4} \end{cases}$$
- Thay vào $S = 4a - 8b = 4\cdot \left(-\dfrac{1}{4}\right) - 8\cdot \dfrac{3}{4} = -1 - 6 = -7$.
- **Đáp số:** `-7`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 17 – Dạng 01: Hàm số liên tục & Định lí có nghiệm (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có kiểm tra đủ cả giới hạn phải, giới hạn trái và f(x0) khi xét liên tục tại điểm nối không, có nhớ định lí giá trị trung gian chỉ khẳng định "ít nhất" chứ không phải "duy nhất/đúng" số nghiệm không, hay ở Câu 4 có thiết lập đủ phương trình tại cả x = 1 và x = -1 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán chứng minh phương trình x^3 - 3x + 1 = 0 có 3 nghiệm phân biệt trên đoạn [-2; 2] để tôi luyện tiếp.
```

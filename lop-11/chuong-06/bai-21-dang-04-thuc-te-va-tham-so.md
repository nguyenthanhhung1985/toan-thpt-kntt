# 🔹 Bài 21 (Lớp 11) – Dạng 04: Mô hình thực tế (Lãi kép, Khấu hao) & Tham số $m$

> **Mục tiêu:** Thiết lập đúng phương trình/bất phương trình từ bài toán lãi kép ngân hàng, khấu hao tài sản theo công thức SGK Kết nối tri thức và giải được bài toán chứa tham số $m$ nghiệm đúng trên $\mathbb{R}$.

---

## 1. Bảng công thức Mô hình thực tế chuẩn

| Mô hình thực tế | Công thức chuẩn | Công thức tìm thời gian $n$ hoặc $t$ |
|---|---|---|
| **Lãi kép** *(gửi 1 lần $P$, lãi suất $r$/kỳ)* | $A = P\cdot (1 + r)^n$ | $n = \log_{1+r}\left(\dfrac{A}{P}\right)$ |
| **Khấu hao / Giảm giá trị** *(giảm $r$/năm)* | $V(t) = V_0 \cdot (1 - r)^t$ | $V(t) \le V_{\text{ngưỡng}} \Leftrightarrow t \ge \log_{1-r}\left(\dfrac{V_{\text{ngưỡng}}}{V_0}\right)$ *(đổi chiều!)* |
| **Tăng trưởng dân số / Vi khuẩn** | $N(t) = N_0 \cdot (1 + r)^t$ | $t = \log_{1+r}\left(\dfrac{N(t)}{N_0}\right)$ |

**Quy tắc giải Bất phương trình mũ chứa tham số $m$ nghiệm đúng $\forall x \in \mathbb{R}$:**
- Đặt $t = a^x$ với miền điều kiện **$t > 0$**.
- Bài toán trở thành: $t^2 + bt + c \ge 0,\; \forall t > 0$ (hoặc cô lập $m$ nếu tách được $m$ sang một vế).
- Lưu ý: Tam thức bậc hai $f(t) = t^2 + bt + c \ge 0,\; \forall t > 0$ xảy ra trong **2 trường hợp**:
  1. $\Delta \le 0$ (khi đó $f(t) \ge 0,\; \forall t \in \mathbb{R}$ nên hiển nhiên đúng $\forall t > 0$).
  2. $\Delta > 0$ nhưng cả hai nghiệm đều không dương ($t_1 < t_2 \le 0 \Leftrightarrow S \le 0$ và $P \ge 0$).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm số kỳ $n$ trong lãi kép:** Nếu lãi suất tính theo **năm** ($r = 6\%/\text{năm}$) thì $n$ là số năm; nếu tính theo **quý/tháng** thì phải đổi đồng bộ cả lãi suất $r$ lẫn số kỳ $n$.
2. **Làm tròn sai số năm nguyên khi giải bất phương trình thực tế:** Ví dụ giải ra $t \ge 6{,}2$ năm để đạt ngưỡng mong muốn thì phải chọn $t = 7$ năm (nếu làm tròn thông thường thành $6$ năm thì chưa đạt ngưỡng!).
3. **Chỉ xét $\Delta \le 0$ mà quên Trường hợp 2 ($t_1 < t_2 \le 0$)** khi tìm $m$ để $t^2 + bt + c \ge 0,\; \forall t > 0$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Lãi kép ngân hàng cơ bản)
Bác An gửi tiết kiệm $100$ triệu đồng vào ngân hàng theo thể thức lãi kép kỳ hạn $1$ năm với lãi suất $6\%$/năm. Hỏi sau $3$ năm, tổng số tiền cả vốn lẫn lãi bác An nhận được là bao nhiêu triệu đồng *(làm tròn kết quả đến hàng phần mười)*?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức lãi kép $A = P(1 + r)^n$ với $P = 100$, $r = 6\% = 0{,}06$, $n = 3$:
  $$A = 100 \cdot (1 + 0{,}06)^3 = 100 \cdot 1{,}06^3 = 119{,}1016\text{ (triệu đồng)}$$
- Làm tròn đến hàng phần mười ta được $119{,}1$ triệu đồng.
- **Đáp số:** `119,1`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Khấu hao tài sản kết hợp BPT đổi chiều)
Một chiếc ô tô mới mua có giá $800$ triệu đồng. Giá trị còn lại của xe sau $t$ năm sử dụng được ước tính theo công thức $V(t) = 800 \cdot (0{,}9)^t$ (triệu đồng). Hỏi sau ít nhất bao nhiêu **năm nguyên**, giá trị của chiếc xe còn lại **không quá** $400$ triệu đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Theo đề bài ta cần:
  $$800 \cdot (0{,}9)^t \le 400 \Leftrightarrow (0{,}9)^t \le 0{,}5$$
- Vì cơ số $0 < 0{,}9 < 1$ nên lấy $\log_{0{,}9}$ hai vế phải **đổi chiều**:
  $$t \ge \log_{0{,}9}(0{,}5) \approx 6{,}58$$
- Số năm nguyên ít nhất thỏa mãn $t \ge 6{,}58$ là $t = 7$ (năm). *(Kiểm tra: sau $6$ năm xe còn $\approx 425{,}2$ triệu $> 400$; sau $7$ năm còn $\approx 382{,}6$ triệu $\le 400$).*
- **Đáp số:** `7`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tìm số năm gửi tiết kiệm gấp đôi vốn)
Một người gửi $200$ triệu đồng vào ngân hàng với lãi suất không đổi $7\%$/năm theo thể thức lãi kép, kỳ hạn $1$ năm. Hỏi sau ít nhất bao nhiêu **năm nguyên** thì tổng số tiền người đó nhận được (cả vốn lẫn lãi) **vượt quá** $400$ triệu đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $n$ là số năm gửi ($n \in \mathbb{Z}^+$). Theo giả thiết:
  $$200 \cdot (1 + 0{,}07)^n > 400 \Leftrightarrow (1{,}07)^n > 2$$
- Vì cơ số $1{,}07 > 1$ nên giữ nguyên chiều:
  $$n > \log_{1{,}07} 2 \approx 10{,}24$$
- Vậy cần ít nhất $n = 11$ năm *(Bẫy: vội làm tròn xuống $10$ năm sẽ chỉ được $\approx 393{,}4$ triệu $< 400$ triệu).*
- **Đáp số:** `11`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / BPT mũ chứa tham số $m$ nghiệm đúng $\forall x \in \mathbb{R}$)
Có bao nhiêu giá trị **nguyên** của tham số $m \in [-10; 10]$ để bất phương trình:
$$4^x - m \cdot 2^{x + 1} + 2m + 3 \ge 0$$
nghiệm đúng với **mọi** $x \in \mathbb{R}$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt $t = 2^x$ (**điều kiện $t > 0$**). Bất phương trình trở thành:
  $$f(t) = t^2 - 2mt + 2m + 3 \ge 0,\quad \forall t > 0$$
- Tính $\Delta' = m^2 - 2m - 3$. Xét $2$ trường hợp:
  + **Trường hợp 1:** $\Delta' \le 0 \Leftrightarrow m^2 - 2m - 3 \le 0 \Leftrightarrow -1 \le m \le 3$. Khi đó $f(t) \ge 0,\; \forall t \in \mathbb{R}$ nên thỏa mãn $\forall t > 0$.
  + **Trường hợp 2:** $\Delta' > 0 \Leftrightarrow m < -1$ hoặc $m > 3$. Để $f(t) \ge 0,\; \forall t > 0$ thì hai nghiệm của $f(t) = 0$ phải cùng nhỏ hơn hoặc bằng $0$ ($t_1 < t_2 \le 0$):
    $$\begin{cases} S = 2m \le 0 \\ P = 2m + 3 \ge 0 \end{cases} \Leftrightarrow -\frac{3}{2} \le m \le 0$$
    Kết hợp với $\Delta' > 0$ được $-\dfrac{3}{2} \le m < -1$.
- Hợp cả hai trường hợp ta có: $-\dfrac{3}{2} \le m \le 3$.
- Các giá trị nguyên $m \in [-10; 10]$ thỏa mãn là: $m \in \{-1; 0; 1; 2; 3\}$. Có $5$ giá trị nguyên.
- **Đáp số:** `5`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 21 – Dạng 04: Mô hình thực tế & Tham số m (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở bài thực tế tôi có làm tròn lên đúng theo nghĩa "ít nhất bao nhiêu năm để vượt/không quá ngưỡng" chưa; ở Câu 4 tôi có xét đủ cả Trường hợp 2 (hai nghiệm t ≤ 0) ngoài điều kiện Δ' ≤ 0 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm m để bất phương trình 9^x + 4 > m·3^x nghiệm đúng với mọi x ∈ ℝ (gợi ý cô lập m và dùng bất đẳng thức Cô-si).
```

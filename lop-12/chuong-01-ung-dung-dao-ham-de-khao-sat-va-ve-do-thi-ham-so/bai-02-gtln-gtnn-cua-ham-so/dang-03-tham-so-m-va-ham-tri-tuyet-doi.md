# 🔹 Bài 2 (Lớp 12) – Dạng 03: Tham số $m$ & GTLN – GTNN của hàm $|f(x) + m|$

> **Mục tiêu:** Giải chuẩn xác bài toán tìm tham số $m$ để GTLN/GTNN trên đoạn bằng một hằng số (nhớ xét đủ $2$ trường hợp đơn điệu cho hàm phân thức!), và làm chủ công thức vàng cho hàm trị tuyệt đối $\max_{[a; b]} |f(x) + m|$.

---

## 1. Bảng công thức chuẩn Tham số $m$ & Hàm trị tuyệt đối

| Dạng bài toán | Công thức / Điều kiện chuẩn | Lưu ý tránh sai sót |
|---|---|---|
| **Hàm phân thức $y = \dfrac{x + m}{x + c}$ đạt $\max$ hoặc $\min$ trên $[a; b]$** | Phải xét **$2$ trường hợp** theo dấu tử $y'$:<br>• Đồng biến: $\max = y(b),\; \min = y(a)$<br>• Nghịch biến: $\max = y(a),\; \min = y(b)$ | **Bắt buộc thử lại $m$** vào điều kiện dấu đạo hàm của từng trường hợp! |
| **Tìm $\max_{[a; b]} |f(x) + m|$** *(đặt $M_0 = \max_{[a; b]} f,\; m_0 = \min_{[a; b]} f$)* | $$\max_{[a; b]} |f(x) + m| = \max\big\{|M_0 + m|,\; |m_0 + m|\big\}$$ | Muốn $\max_{[a; b]} |f(x) + m| \le K$ $\Leftrightarrow \begin{cases} M_0 + m \le K \\ m_0 + m \ge -K \end{cases}$ |
| **Tìm $m$ để $\max_{[a; b]} |f(x) + m|$ đạt GTNN** | • Giá trị nhỏ nhất đạt được là **$\dfrac{M_0 - m_0}{2}$**<br>• Đạt tại **$m = -\dfrac{M_0 + m_0}{2}$** *(trung điểm đối xứng!)* | Chỉ cần tìm $M_0, m_0$ của phần hàm không chứa $m$, rồi lắp thẳng công thức! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Ở hàm phân thức chứa $m$, giải ra $m$ từ hai trường hợp rồi nhận cả hai** mà không kiểm tra lại dấu của $y'$ (ví dụ $m = 5$ giải từ giả sử đồng biến $1 - m > 0$ là vô lý!).
2. **Với hàm $y = |f(x) + m|$, tưởng $\max_{[a; b]} |f(x) + m| = |\max f(x) + m|$:** Sai hoàn toàn! Nếu phần giá trị âm có trị tuyệt đối lớn hơn (ví dụ $m_0 = -6, M_0 = -2$) thì $\max|f(x)| = 6$, chứ không phải $2$.
3. **Nhầm công thức giá trị nhỏ nhất $\dfrac{M_0 - m_0}{2}$ với vị trí đạt là $m = -\dfrac{M_0 + m_0}{2}$:** Đọc kỹ đề hỏi *"tìm $m$"* hay *"GTLN nhỏ nhất đó bằng bao nhiêu"*.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tham số $m$ hàm phân thức trên đoạn)
Tìm giá trị của tham số thực $m$ để giá trị lớn nhất của hàm số $y = \dfrac{x + m}{x + 1}$ trên đoạn $[1; 3]$ bằng $2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tập xác định chứa $[1; 3]$. Đạo hàm: $y' = \dfrac{1 - m}{(x + 1)^2}$.
- Xét $2$ trường hợp (nếu $m = 1$ thì $y = 1$ hằng số, $\max = 1 \ne 2$):
  + **Trường hợp 1 ($1 - m > 0 \Leftrightarrow m < 1$, hàm đồng biến trên $[1; 3]$):**
    $$\max_{[1; 3]} y = y(3) = \frac{3 + m}{4} = 2 \Leftrightarrow m = 5\text{ (loại vì } 5 \not< 1\text{!)}$$
  + **Trường hợp 2 ($1 - m < 0 \Leftrightarrow m > 1$, hàm nghịch biến trên $[1; 3]$):**
    $$\max_{[1; 3]} y = y(1) = \frac{1 + m}{2} = 2 \Leftrightarrow m = 3\text{ (nhận vì } 3 > 1\text{)}$$
- Vậy $m = 3$.
- **Đáp số:** `3` *(Bẫy: không kiểm tra điều kiện $m < 1$ nên nhận nhầm $m = 5$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Tham số $m$ hàm đa thức bậc ba trên đoạn)
Cho hàm số $y = x^3 - 3x + m$. Tìm giá trị của tham số $m$ để giá trị lớn nhất của hàm số trên đoạn $[0; 2]$ bằng $7$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đạo hàm: $y' = 3x^2 - 3 = 0 \Leftrightarrow x = 1 \in [0; 2]$ hoặc $x = -1 \notin [0; 2]$ (loại).
- Tính giá trị tại các điểm thuộc $[0; 2]$:
  + $y(0) = m$
  + $y(1) = 1 - 3 + m = m - 2$
  + $y(2) = 8 - 6 + m = m + 2$
- Suy ra $\max_{[0; 2]} y = m + 2$. Theo đề bài: $m + 2 = 7 \Leftrightarrow m = 5$.
- **Đáp số:** `5`

</details>

---

### 🟠 Câu 3 (Mức 3 — Tìm $m$ để $\max_{[1; 3]} |f(x) + m|$ nhỏ nhất)
Tìm giá trị của tham số thực $m$ sao cho giá trị lớn nhất của hàm số $g(x) = |x^3 - 3x^2 - 2 + m|$ trên đoạn $[1; 3]$ đạt **giá trị nhỏ nhất**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Đặt $f(x) = x^3 - 3x^2 - 2$ xét trên đoạn $[1; 3]$.
- Đạo hàm: $f'(x) = 3x^2 - 6x = 0 \Leftrightarrow x = 0 \notin [1; 3]$ (loại) hoặc $x = 2 \in [1; 3]$.
- Tính $f$ tại $1, 2, 3$:
  + $f(1) = 1 - 3 - 2 = -4$
  + $f(2) = 8 - 12 - 2 = -6$
  + $f(3) = 27 - 27 - 2 = -2$
- Do đó $M_0 = \max_{[1; 3]} f(x) = -2$ và $m_0 = \min_{[1; 3]} f(x) = -6$.
- Ta có $\max_{[1; 3]} |f(x) + m| = \max\{|-2 + m|,\; |-6 + m|\} \ge \dfrac{M_0 - m_0}{2} = \dfrac{-2 - (-6)}{2} = 2$.
- Dấu bằng (giá trị nhỏ nhất bằng $2$) xảy ra khi hai đầu mút đối xứng nhau qua $0$:
  $$-2 + m = -(-6 + m) \Leftrightarrow 2m = 8 \Leftrightarrow m = 4$$
  *(Hoặc dùng công thức nhanh $m = -\dfrac{M_0 + m_0}{2} = -\dfrac{-2 + (-6)}{2} = 4$).*
- **Đáp số:** `4`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Bất phương trình GTLN hàm $|f(x) + m|$)
Có bao nhiêu giá trị **nguyên** của tham số $m \in [-10; 10]$ để giá trị lớn nhất của hàm số $y = |x^2 - 4x + m|$ trên đoạn $[0; 3]$ **không vượt quá $5$**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt $f(x) = x^2 - 4x$ trên đoạn $[0; 3]$. Có $f'(x) = 2x - 4 = 0 \Leftrightarrow x = 2 \in [0; 3]$.
- Tính giá trị: $f(0) = 0$, $f(2) = -4$, $f(3) = -3 \Rightarrow M_0 = 0$ và $m_0 = -4$.
- Yêu cầu $\max_{[0; 3]} |f(x) + m| \le 5$ tương đương với $-5 \le f(x) + m \le 5,\; \forall x \in [0; 3]$, nghĩa là:
  $$\begin{cases} M_0 + m \le 5 \\ m_0 + m \ge -5 \end{cases} \Leftrightarrow \begin{cases} 0 + m \le 5 \\ -4 + m \ge -5 \end{cases} \Leftrightarrow -1 \le m \le 5$$
- Các giá trị nguyên của $m$ là $\{-1; 0; 1; 2; 3; 4; 5\}$. Có $7$ giá trị nguyên.
- **Đáp số:** `7`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 2 – Dạng 03: Tham số m & Hàm trị tuyệt đối (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có thử lại m vào điều kiện dấu đạo hàm không, và ở Câu 3, 4 có tìm đúng cả M₀ và m₀ của hàm bên trong trước khi xử lý giá trị tuyệt đối không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: ở Câu 3, giá trị nhỏ nhất của max_{[1; 3]} |g(x)| mà ta đạt được khi chọn m = 4 là bằng bao nhiêu?
```

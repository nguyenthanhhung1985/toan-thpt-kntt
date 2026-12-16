# 🔹 Bài 16 – Dạng 03: GTLN & GTNN của hàm số bậc hai trên đoạn $[m; n]$

> **Mục tiêu:** Thành thạo kỹ năng tìm giá trị lớn nhất, giá trị nhỏ nhất của $y = ax^2 + bx + c$ ($a \ne 0$) trên đoạn cho trước, tránh bẫy đỉnh nằm ngoài đoạn và giải quyết bài toán tối ưu thực tế.

---

## 1. Quy trình giải chuẩn (4 bước)
Để tìm GTLN ($\max$) và GTNN ($\min$) của hàm số $y = f(x) = ax^2 + bx + c$ ($a \ne 0$) trên đoạn $[m; n]$:
- **Bước 1 (Tìm hoành độ đỉnh):** Tính $x_I = -\dfrac{b}{2a}$.
- **Bước 2 (Kiểm tra đỉnh có nằm trong đoạn không):**
  + Nếu $x_I \in [m; n]$: tính cả **3 giá trị** $f(m)$, $f(n)$ và $f(x_I)$.
  + Nếu $x_I \notin [m; n]$: **bỏ qua đỉnh**, chỉ tính **2 giá trị** ở hai đầu mút là $f(m)$ và $f(n)$.
- **Bước 3 (So sánh và kết luận):** Số lớn nhất trong các giá trị vừa tính là $\max_{[m;n]} f(x)$, số nhỏ nhất là $\min_{[m;n]} f(x)$.
- **Bước 4 (Với bài toán chứa tham số $m$):**
  + Xác định chiều bề lõm (nếu $a > 0$, $\max$ luôn rơi vào 1 trong 2 đầu mút; nếu $a < 0$, $\min$ luôn rơi vào 1 trong 2 đầu mút).
  + Chia trường hợp vị trí đỉnh $x_I$ so với trung điểm $\dfrac{m + n}{2}$ (hoặc so với hai đầu đoạn) rồi thử lại điều kiện.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Đỉnh $x_I$ nằm NGOÀI đoạn $[m; n]$ nhưng vẫn lấy tung độ đỉnh $y_I$:** Quên kiểm tra điều kiện $m \le x_I \le n$ mà mặc định lấy ngay $y_I$ làm GTLN/GTNN.
2. **Trả lời nhầm đại lượng trong bài toán thực tế:** Tìm ra số lần tăng/giảm giá $x$ nhưng lại điền luôn $x$ (hoặc doanh thu tối đa) vào đáp án khi đề hỏi **giá bán tối ưu**.
3. **Quên đối chiếu lại điều kiện của trường hợp ở bài toán tham số:** Giải ra 2 giá trị $m$, nhưng có 1 giá trị vi phạm miền đang xét ($m < 1$ hoặc $m \ge 1$) mà quên loại đi.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Tìm giá trị nhỏ nhất của hàm số $y = x^2 - 6x + 5$ trên đoạn $[1; 4]$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Hoành độ đỉnh của parabol là $x_I = -\dfrac{-6}{2\cdot 1} = 3$. Nhận thấy $3 \in [1; 4]$.
- Tính giá trị hàm số tại hai đầu mút và tại đỉnh:
  + $y(1) = 1^2 - 6\cdot 1 + 5 = 0$
  + $y(3) = 3^2 - 6\cdot 3 + 5 = -4$
  + $y(4) = 4^2 - 6\cdot 4 + 5 = -3$
- So sánh ba giá trị $0;\; -4;\; -3$, giá trị nhỏ nhất là $-4$ (đạt tại $x = 3$).
- **Đáp số:** `-4`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy)
Tìm giá trị lớn nhất của hàm số $y = -x^2 + 2x + 7$ trên đoạn $[2; 5]$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Hoành độ đỉnh của parabol là $x_I = -\dfrac{2}{2\cdot (-1)} = 1$.
- Kiểm tra thấy $1 \notin [2; 5]$, nên **không lấy** giá trị tại đỉnh $y(1) = 8$.
- Chỉ tính giá trị tại hai đầu mút đoạn $[2; 5]$:
  + $y(2) = -2^2 + 2\cdot 2 + 7 = 7$
  + $y(5) = -5^2 + 2\cdot 5 + 7 = -8$
  *(Kiểm tra theo chiều biến thiên: vì $a = -1 < 0$ nên hàm số nghịch biến trên $(1; +\infty) \supset [2; 5]$, đạt GTLN tại đầu mút trái $x = 2$).*
- **Đáp số:** `7` *(Bẫy: học sinh quên kiểm tra $1 \notin [2; 5]$ sẽ lấy nhầm tung độ đỉnh là `8`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Vận dụng)
Một rạp chiếu phim bán vé với giá $80$ nghìn đồng/vé thì trung bình mỗi suất có $100$ khán giả. Người ta ước tính rằng cứ **giảm giá vé $5$ nghìn đồng** thì mỗi suất có thêm $10$ khán giả. Hỏi rạp nên bán với giá bao nhiêu nghìn đồng mỗi vé để tổng doanh thu mỗi suất là lớn nhất?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $x$ là số lần giảm $5$ nghìn đồng giá vé (điều kiện $0 \le x < 16$).
- Khi đó:
  + Giá mỗi vé là $80 - 5x$ (nghìn đồng).
  + Số khán giả mỗi suất là $100 + 10x$ (người).
- Hàm doanh thu theo $x$ là:
  $$R(x) = (80 - 5x)(100 + 10x) = -50x^2 + 300x + 8000$$
- Đây là hàm bậc hai có $a = -50 < 0$ nên đạt giá trị lớn nhất tại đỉnh:
  $$x_I = -\frac{300}{2\cdot (-50)} = 3 \quad (\text{thỏa } 0 \le 3 < 16)$$
- Với $x = 3$, giá vé để doanh thu lớn nhất là: $80 - 5\cdot 3 = 65$ (nghìn đồng).
- **Đáp số:** `65` *(Bẫy: vội vàng kết luận $x = 3$ hoặc tính doanh thu cực đại `8450` thay vì hỏi giá vé).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tham số)
Cho hàm số $y = x^2 - 2mx + m^2 - 1$ trên đoạn $[0; 2]$. Tìm tổng tất cả các giá trị của tham số $m$ để giá trị lớn nhất của hàm số trên đoạn $[0; 2]$ bằng $3$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Hàm số có $a = 1 > 0$ (bề lõm quay lên trên), hoành độ đỉnh là $x_I = m$.
- Vì $a > 0$, giá trị lớn nhất trên đoạn $[0; 2]$ luôn đạt tại một trong hai đầu mút $x = 0$ hoặc $x = 2$:
  + $y(0) = m^2 - 1$
  + $y(2) = 4 - 4m + m^2 - 1 = m^2 - 4m + 3$
- Xét hai trường hợp theo vị trí của đỉnh $x_I = m$ so với trung điểm đoạn $[0; 2]$ là $x = 1$:
  + **Trường hợp 1 ($m \ge 1$):** Điểm $0$ nằm xa trục đối xứng $x = m$ hơn điểm $2$, nên $\max_{[0;2]} y = y(0) = m^2 - 1$.
    Cho $m^2 - 1 = 3 \Leftrightarrow m^2 = 4 \Leftrightarrow m = 2$ (nhận vì $2 \ge 1$) hoặc $m = -2$ (loại vì $-2 < 1$).
  + **Trường hợp 2 ($m < 1$):** Điểm $2$ nằm xa trục đối xứng $x = m$ hơn điểm $0$, nên $\max_{[0;2]} y = y(2) = m^2 - 4m + 3$.
    Cho $m^2 - 4m + 3 = 3 \Leftrightarrow m(m - 4) = 0 \Leftrightarrow m = 0$ (nhận vì $0 < 1$) hoặc $m = 4$ (loại vì $4 \ge 1$).
- Vậy các giá trị thỏa mãn là $m \in \{0; 2\}$, tổng của chúng bằng $0 + 2 = 2$.
- **Đáp số:** `2` *(Bẫy: quên loại $m = -2$ và $m = 4$ sẽ tính nhầm tổng thành $4$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Dạng: GTLN & GTNN của hàm số bậc hai trên đoạn [m; n] (Bài 16 - Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi bài làm nháp của 1 trong 4 câu trên (hoặc bài ngoài tương tự), TUYỆT ĐỐI KHÔNG giải hết hộ tôi.
2. Kiểm tra ngay xem tôi có quên xét đỉnh x_I có thuộc đoạn [m; n] hay không, có trả lời nhầm đại lượng trong bài toán thực tế không, hoặc có quên đối chiếu điều kiện chia trường hợp của tham số m không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm xong cả 4 câu đúng hết, hãy hỏi tôi muốn luyện thêm câu tương ứng mức độ nào (1, 2, 3 hay 4) rồi ra đúng 1 bài mới ở mức đó.
```

# 🔹 Bài 16 – Dạng 01: Đỉnh, Trục đối xứng, Chiều biến thiên & Đồ thị Parabol

> **Mục tiêu:** Tìm nhanh đỉnh và trục đối xứng của parabol $y = ax^2 + bx + c$, xác định đúng dấu $a, b, c$ từ đồ thị, và dùng bảng biến thiên để biện luận số nghiệm phương trình (kể cả chứa dấu giá trị tuyệt đối).

---

## 1. Quy trình khảo sát nhanh Parabol $y = ax^2 + bx + c$ ($a \ne 0$)
- **Bước 1 (Tọa độ đỉnh & Trục đối xứng):**
  + Hoành độ đỉnh: $x_I = -\dfrac{b}{2a}$ *(đồng thời trục đối xứng là đường thẳng $x = -\dfrac{b}{2a}$)*.
  + Tung độ đỉnh: thay $x_I$ vào công thức $y_I = f(x_I) = -\dfrac{\Delta}{4a}$.
- **Bước 2 (Chiều bề lõm & Bảng biến thiên):**
  + **$a > 0$:** Bề lõm quay **lên** (`∪`) $\rightarrow$ nghịch biến trên $\left(-\infty; -\dfrac{b}{2a}\right)$, đồng biến trên $\left(-\dfrac{b}{2a}; +\infty\right)$.
  + **$a < 0$:** Bề lõm quay **xuống** (`∩`) $\rightarrow$ đồng biến trên $\left(-\infty; -\dfrac{b}{2a}\right)$, nghịch biến trên $\left(-\dfrac{b}{2a}; +\infty\right)$.
- **Bước 3 (Đọc dấu hệ số $a, b, c$ & Biện luận số nghiệm $|f(x)| = m$):**
  + **Dấu $a$:** Nhìn bề lõm (`∪` $\Rightarrow a > 0$; `∩` $\Rightarrow a < 0$).
  + **Dấu $c$:** Nhìn giao điểm với trục tung $Oy$ (tại $x = 0$ thì $y = c$).
  + **Dấu $b$:** Dựa vào $x_I = -\dfrac{b}{2a}$ *(nếu $a$ và $b$ **cùng dấu** thì $x_I < 0$; **trái dấu** thì $x_I > 0$)*.
  + **Đồ thị $y = |f(x)|$:** Giữ nguyên phần đồ thị $y = f(x)$ nằm **phía trên** trục $Ox$, và lấy **đối xứng qua $Ox$** phần nằm dưới $Ox$ lật lên trên.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm dấu hệ số $b$ khi đọc hoành độ đỉnh $x_I = -\dfrac{b}{2a}$:** Thấy $a < 0$ và $x_I > 0$ liền tưởng $b < 0$ (sai! Vì có dấu `-` ở công thức nên khi $a < 0$ và $x_I > 0$ thì $b$ phải **dương**!).
2. **Đảo nhầm khoảng đồng biến – nghịch biến khi $a < 0$:** Quên rằng với $a < 0$, đồ thị đi **lên** trước rồi mới đi **xuống** sau đỉnh $x_I$.
3. **Quên điều kiện nghiệm kép / nghiệm bằng $0$ khi biện luận đồ thị cắt $y = m$:** Đường thẳng $y = m$ đi qua điểm cực trị/đỉnh chỉ cắt tại $1$ điểm (nghiệm kép), và đi qua giao điểm với $Oy$ sẽ cho một nghiệm $x = 0$ (không phải $x > 0$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho parabol $(P): y = 2x^2 - 8x + 3$ có tọa độ đỉnh là $I(x_I; y_I)$. Tính giá trị biểu thức $T = x_I + y_I$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Hoành độ đỉnh của parabol là:
  $$x_I = -\frac{b}{2a} = -\frac{-8}{2\cdot 2} = 2$$
- Thay $x = 2$ vào phương trình để tìm tung độ đỉnh:
  $$y_I = 2\cdot 2^2 - 8\cdot 2 + 3 = 8 - 16 + 3 = -5$$
- Vậy $I(2; -5)$ và $T = 2 + (-5) = -3$.
- **Đáp số:** `-3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy dấu $a, b, c$ và chiều biến thiên)
Cho hàm số bậc hai $y = ax^2 + bx + c$ ($a \ne 0$) có đồ thị là parabol $(P)$ nhận điểm $I(2; 1)$ làm đỉnh và đi qua điểm $A(0; -3)$. Xét $4$ khẳng định sau:
(1) $a < 0$ và $c = -3$.
(2) $b < 0$.
(3) Hàm số đồng biến trên khoảng $(-\infty; 2)$.
(4) $a + b + c = 0$.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $(P)$ có đỉnh $I(2; 1)$ nằm cao hơn điểm $A(0; -3)$ nên bề lõm quay xuống dưới $\Rightarrow a < 0$. Khi $x = 0 \Rightarrow y = c = -3$. Vậy **(1) Đúng**.
- Từ $x_I = -\dfrac{b}{2a} = 2 > 0$ và $a < 0$ (nên $-2a > 0$), suy ra **$b > 0$**. Vậy **(2) Sai**.
- Do $a < 0$ và $x_I = 2$, hàm số đồng biến trên khoảng $(-\infty; 2)$. Vậy **(3) Đúng**.
- Tìm cụ thể công thức $(P)$: $y = a(x - 2)^2 + 1$; qua $A(0; -3) \Rightarrow 4a + 1 = -3 \Leftrightarrow a = -1$.
  Suy ra $y = -(x - 2)^2 + 1 = -x^2 + 4x - 3$, nên $a + b + c = -1 + 4 - 3 = 0$. Vậy **(4) Đúng**.
- Có $3$ khẳng định đúng là (1), (3), (4).
- **Đáp số:** `3` *(Bẫy: nhìn thấy $a < 0$ và dấu trừ trong $-\dfrac{b}{2a}$ dễ kết luận nhầm $b < 0$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Vận dụng / Biện luận cắt tại hai nghiệm dương)
Cho hàm số bậc hai $y = x^2 - 6x + 5$ có đồ thị $(P)$. Có bao nhiêu giá trị **nguyên** của tham số $m$ thuộc đoạn $[-10; 10]$ sao cho đường thẳng $d: y = m$ cắt $(P)$ tại **hai điểm phân biệt** đều có hoành độ dương ($x > 0$)?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Parabol $(P): y = x^2 - 6x + 5$ có $a = 1 > 0$, đỉnh $I(3; -4)$ và cắt trục tung $Oy$ tại điểm $(0; 5)$.
- Trên nửa khoảng $(0; +\infty)$, đồ thị đi từ $y = 5$ (không lấy tại $x = 0$) xuống đến đỉnh $(3; -4)$ rồi tăng lên $+\infty$.
- Để đường thẳng ngang $y = m$ cắt phần đồ thị ứng với $x > 0$ tại $2$ điểm phân biệt, đường thẳng $y = m$ phải nằm hẳn giữa tung độ đỉnh ($-4$) và giao điểm với trục tung ($5$):
  $$-4 < m < 5$$
  *(Kiểm tra bằng phương trình $x^2 - 6x + 5 - m = 0$: $\Delta' = 4 + m > 0 \Leftrightarrow m > -4$, $x_1 + x_2 = 6 > 0$, $x_1x_2 = 5 - m > 0 \Leftrightarrow m < 5$).*
- Vì $m \in \mathbb{Z}$ nên $m \in \{-3; -2; -1; 0; 1; 2; 3; 4\}$ (gồm $8$ giá trị).
- **Đáp số:** `8` *(Bẫy: lấy thêm $m = 5$ sẽ có một nghiệm $x = 0$ không dương; lấy thêm $m = -4$ chỉ có 1 nghiệm kép).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Biện luận đồ thị trị tuyệt đối)
Có bao nhiêu giá trị **nguyên** của tham số $m$ sao cho phương trình $|x^2 - 6x + 4| = m$ có đúng **$4$ nghiệm thực phân biệt**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Xét hàm số $g(x) = x^2 - 6x + 4$: có $a = 1 > 0$, đỉnh $I(3; -5)$ (nằm dưới trục $Ox$) và cắt trục $Ox$ tại hai điểm phân biệt ($x = 3 \pm \sqrt{5}$).
- Để vẽ đồ thị $y = |x^2 - 6x + 4|$, ta giữ nguyên phần đồ thị $g(x)$ phía trên $Ox$ và **lấy đối xứng phần nằm dưới $Ox$ qua trục $Ox$ lật lên trên**. Khi đó điểm đỉnh $I(3; -5)$ được lật lên thành $(3; 5)$, còn hai giao điểm trên $Ox$ có tung độ bằng $0$.
- Quan sát sự tương giao của đường thẳng ngang $y = m$ với đồ thị $y = |g(x)|$:
  + $m < 0$: $0$ nghiệm.
  + $m = 0$: $2$ nghiệm.
  + **$0 < m < 5$:** đường thẳng $y = m$ cắt đồ thị tại **$4$ điểm phân biệt**.
  + $m = 5$: $3$ nghiệm (đi qua đỉnh lật $(3; 5)$).
  + $m > 5$: $2$ nghiệm.
- Vì $m \in \mathbb{Z}$ và $0 < m < 5$ nên $m \in \{1; 2; 3; 4\}$.
- **Đáp số:** `4`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 16 – Dạng 01: Đỉnh, Trục đối xứng, Chiều biến thiên & Đồ thị Parabol (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có đọc đúng dấu b từ hoành độ đỉnh -b/(2a) không, có nhớ đúng chiều biến thiên khi a < 0 không, hay ở Câu 3 và Câu 4 có kiểm tra đúng dấu chặt tại các điểm biên (đỉnh hoặc trục tung/hoành) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán nhận diện dấu a, b, c từ đồ thị hoặc biện luận số nghiệm của |x^2 - 4x + 3| = m để tôi luyện tiếp.
```

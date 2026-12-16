# 🔹 Bài 03 (Lớp 11) – Dạng 01: Tập xác định, Tính chẵn–lẻ & Chu kỳ tuần hoàn

> **Mục tiêu:** Đặt chuẩn điều kiện xác định của $4$ hàm lượng giác (đặc biệt $\tan u, \cot u$ và căn ở mẫu), kiểm tra chặt chẽ tính đối xứng của tập xác định trước khi kết luận chẵn/lẻ và tính chính xác chu kỳ tuần hoàn.

---

## 1. Quy trình giải chuẩn cho 3 tính chất
- **Tìm Tập xác định ($D$):**
  + $y = \tan u(x)$ xác định $\Leftrightarrow \cos u(x) \ne 0 \Leftrightarrow u(x) \ne \dfrac{\pi}{2} + k\pi\;\; (k \in \mathbb{Z})$.
  + $y = \cot u(x)$ xác định $\Leftrightarrow \sin u(x) \ne 0 \Leftrightarrow u(x) \ne k\pi\;\; (k \in \mathbb{Z})$.
  + Mẫu thức $B(x) \ne 0$; căn bậc hai trên tử $\sqrt{A(x)} \rightarrow A(x) \ge 0$; căn nằm ở mẫu $\dfrac{1}{\sqrt{A(x)}} \rightarrow A(x) > 0$.
- **Xét tính chẵn, lẻ (2 bước bắt buộc):**
  1. **Bước 1:** Kiểm tra tập $D$ có **tính đối xứng** hay không ($\forall x \in D \Rightarrow -x \in D$). Nếu không đối xứng $\Rightarrow$ kết luận ngay **không chẵn, không lẻ**!
  2. **Bước 2:** Tính $f(-x)$ (nhớ: $\cos(-x) = \cos x$; còn $\sin(-x) = -\sin x$, $\tan(-x) = -\tan x$, $\cot(-x) = -\cot x$):
     - $f(-x) = f(x),\; \forall x \in D \Rightarrow$ **Hàm số chẵn** *(đồ thị đối xứng qua $Oy$)*.
     - $f(-x) = -f(x),\; \forall x \in D \Rightarrow$ **Hàm số lẻ** *(đồ thị đối xứng qua $O$)*.
- **Tính chu kỳ tuần hoàn dương nhỏ nhất ($T$):**
  + $y = \sin(ax + b)$ hoặc $\cos(ax + b)$ ($a \ne 0$) $\longrightarrow T = \dfrac{2\pi}{|a|}$.
  + $y = \tan(ax + b)$ hoặc $\cot(ax + b)$ ($a \ne 0$) $\longrightarrow T = \dfrac{\pi}{|a|}$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm chu kỳ của $\tan(ax + b)$ và $\cot(ax + b)$ cũng lấy $\dfrac{2\pi}{|a|}$:** Chu kỳ cơ sở của $\tan x$ và $\cot x$ chỉ là **$\pi$**, nên công thức phải là $\dfrac{\pi}{|a|}$!
2. **Quên kiểm tra tập xác định đối xứng trước khi xét chẵn/lẻ:** Ví dụ $y = \dfrac{\cos x}{x - 1}$ có tử chẵn, nhưng $x = 1 \notin D$ còn $x = -1 \in D$ nên không thể là hàm chẵn hay hàm lẻ!
3. **Thấy $\sin x$ hoặc $\tan x$ là kết luận vội hàm lẻ:** Khi có lũy thừa bậc chẵn ($\sin^2 x$) hoặc nhân với hàm lẻ khác ($x\cdot\sin x$), kết quả lại trở thành **hàm chẵn**!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Chu kỳ tuần hoàn)
Cho hai hàm số $f(x) = 3\sin\left(2x - \dfrac{\pi}{4}\right)$ và $g(x) = \tan\left(\dfrac{x}{2} + \dfrac{\pi}{6}\right)$. Gọi $T_1 = a\pi$ và $T_2 = b\pi$ lần lượt là chu kỳ tuần hoàn dương nhỏ nhất của $f(x)$ và $g(x)$. Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Chu kỳ của $f(x) = 3\sin\left(2x - \dfrac{\pi}{4}\right)$ là $T_1 = \dfrac{2\pi}{|2|} = \pi \Rightarrow a = 1$.
- Chu kỳ của $g(x) = \tan\left(\dfrac{1}{2}x + \dfrac{\pi}{6}\right)$ là $T_2 = \dfrac{\pi}{|1/2|} = 2\pi \Rightarrow b = 2$.
- Vậy $a + b = 1 + 2 = 3$.
- **Đáp số:** `3` *(Bẫy: lấy $\dfrac{2\pi}{1/2} = 4\pi$ cho hàm $\tan$ sẽ ra sai thành `5`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy tính chẵn–lẻ hàm lượng giác)
Xét $4$ hàm số sau:
(1) $y = \tan x$ $\qquad$ (2) $y = x\cdot \sin x$ $\qquad$ (3) $y = \dfrac{\cos x}{x - 1}$ $\qquad$ (4) $y = \sin^2 x + \cos x$
Hỏi có bao nhiêu hàm số là **hàm số chẵn** trong $4$ hàm số trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) $y = \tan x$: $\tan(-x) = -\tan x \Rightarrow$ hàm **lẻ** (Loại).
- (2) $y = f(x) = x\sin x$: TXĐ $D = \mathbb{R}$ đối xứng; $f(-x) = (-x)\sin(-x) = (-x)(-\sin x) = x\sin x = f(x) \Rightarrow$ **Hàm số chẵn**.
- (3) $y = \dfrac{\cos x}{x - 1}$: TXĐ $D = \mathbb{R} \setminus \{1\}$ **không đối xứng** (vì $-1 \in D$ nhưng $1 \notin D$) $\Rightarrow$ không chẵn, không lẻ (Loại).
- (4) $y = f(x) = \sin^2 x + \cos x$: TXĐ $D = \mathbb{R}$ đối xứng; $f(-x) = [\sin(-x)]^2 + \cos(-x) = (-\sin x)^2 + \cos x = \sin^2 x + \cos x = f(x) \Rightarrow$ **Hàm số chẵn**.
- Có $2$ hàm số chẵn là (2) và (4).
- **Đáp số:** `2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Vận dụng / Đếm điểm không xác định trên đoạn $[0; 2\pi]$)
Cho hàm số $y = \dfrac{1}{\sin x \cdot \cos 2x}$. Hỏi trên đoạn $[0; 2\pi]$, có tất cả bao nhiêu giá trị của $x$ làm cho hàm số **không xác định**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Hàm số không xác định khi mẫu số bằng $0$, tức là $\sin x = 0$ hoặc $\cos 2x = 0$:
  + $\sin x = 0 \Leftrightarrow x = k\pi$ ($k \in \mathbb{Z}$). Trên đoạn $[0; 2\pi]$ có $3$ giá trị là: $x \in \{0;\; \pi;\; 2\pi\}$.
  + $\cos 2x = 0 \Leftrightarrow 2x = \dfrac{\pi}{2} + k\pi \Leftrightarrow x = \dfrac{\pi}{4} + \dfrac{k\pi}{2}$ ($k \in \mathbb{Z}$). Trên đoạn $[0; 2\pi]$ có $4$ giá trị là: $x \in \left\{\dfrac{\pi}{4};\; \dfrac{3\pi}{4};\; \dfrac{5\pi}{4};\; \dfrac{7\pi}{4}\right\}$.
- Vì hai tập giá trị trên không có phần tử nào trùng nhau, tổng số giá trị làm hàm không xác định trên $[0; 2\pi]$ là $3 + 4 = 7$.
- **Đáp số:** `7` *(Bẫy: quên đếm hai đầu mút $0$ và $2\pi$ sẽ bị thiếu còn `5`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tham số $m$ để hàm số xác định trên $\mathbb{R}$)
Có bao nhiêu giá trị **nguyên** của tham số $m$ thuộc đoạn $[-10; 10]$ sao cho hàm số:
$$y = \frac{1}{\sqrt{2\sin^2 x + 4\cos x + m}}$$
có **tập xác định là $\mathbb{R}$**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì căn nằm ở mẫu, hàm số xác định trên $\mathbb{R}$ khi và chỉ khi:
  $$2\sin^2 x + 4\cos x + m > 0, \quad \forall x \in \mathbb{R}$$
- Thay $\sin^2 x = 1 - \cos^2 x$ để đưa về cùng một hàm $\cos x$:
  $$2(1 - \cos^2 x) + 4\cos x + m > 0 \Leftrightarrow m > 2\cos^2 x - 4\cos x - 2, \quad \forall x \in \mathbb{R}$$
- Đặt $t = \cos x$, khi $x$ chạy trên $\mathbb{R}$ thì $t$ nhận mọi giá trị trên đoạn $[-1; 1]$. Bài toán trở thành:
  $$m > g(t) = 2t^2 - 4t - 2, \quad \forall t \in [-1; 1] \Longleftrightarrow m > \max_{t \in [-1; 1]} g(t)$$
- Xét hàm bậc hai $g(t) = 2t^2 - 4t - 2$ trên $[-1; 1]$: có $a = 2 > 0$ và hoành độ đỉnh $t_I = 1 \in [-1; 1]$; tính $g(1) = -4$ và $g(-1) = 2(-1)^2 - 4(-1) - 2 = 4$.
- Do đó $\max_{t \in [-1; 1]} g(t) = 4$, suy ra điều kiện cần và đủ là $m > 4$.
- Vì $m \in \mathbb{Z} \cap [-10; 10]$ nên $m \in \{5; 6; 7; 8; 9; 10\}$ (gồm $6$ giá trị).
- **Đáp số:** `6` *(Bẫy: đặt điều kiện $\ge 0$ thay vì $> 0$ sẽ lấy thêm $m = 4$ thành `7`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 03 – Dạng 01: Tập xác định, Chẵn-lẻ & Chu kỳ (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhớ chu kỳ của tan/cot là π/|a| không, có kiểm tra tính đối xứng của tập xác định trước khi xét chẵn lẻ không, hay ở Câu 4 có đổi sin^2 x = 1 - cos^2 x và đặt đúng miền t ∈ [-1; 1] không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm tập xác định của hàm chứa tan(2x - π/3) trên đoạn [0; π] để tôi luyện tiếp.
```

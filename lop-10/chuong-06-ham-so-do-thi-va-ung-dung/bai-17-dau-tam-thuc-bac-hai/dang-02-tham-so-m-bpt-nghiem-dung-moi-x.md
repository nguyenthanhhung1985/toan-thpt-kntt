# 🔹 Bài 17 – Dạng 02: Bài toán tham số $m$ (BPT nghiệm đúng với mọi $x \in \mathbb{R}$)

> **Mục tiêu:** Thành thạo công thức điều kiện để $ax^2 + bx + c$ luôn dương hoặc luôn âm trên $\mathbb{R}$, luôn nhớ kiểm tra trường hợp $a = 0$ trước và xử lý được dạng phân thức luôn có mẫu dương.

---

## 1. Quy trình giải chuẩn 2 bước cho biểu thức $f(x) = ax^2 + bx + c$
- **Bước 1 (BẮT BUỘC nếu $a$ chứa tham số $m$ và đề KHÔNG ghi chữ "tam thức bậc hai"):**
  + Xét riêng trường hợp **$a = 0$**: thay thẳng giá trị $m$ đó vào bất phương trình xem bất phương trình thu được có **luôn đúng với mọi $x \in \mathbb{R}$** hay không (nếu có thì **nhận**, nếu sai thì **loại**).
- **Bước 2 (Xét $a \ne 0$):** Áp dụng chuẩn bộ $4$ điều kiện (lưu ý **$\Delta$ luôn dùng `< 0` hoặc `<= 0`**, tuyệt đối không bao giờ dùng $\Delta > 0$!):
  + $ax^2 + bx + c > 0,\; \forall x \in \mathbb{R} \quad \Longleftrightarrow \quad \begin{cases} a > 0 \\ \Delta < 0 \end{cases}$
  + $ax^2 + bx + c \ge 0,\; \forall x \in \mathbb{R} \quad \Longleftrightarrow \quad \begin{cases} a > 0 \\ \Delta \le 0 \end{cases}$
  + $ax^2 + bx + c < 0,\; \forall x \in \mathbb{R} \quad \Longleftrightarrow \quad \begin{cases} a < 0 \\ \Delta < 0 \end{cases}$
  + $ax^2 + bx + c \le 0,\; \forall x \in \mathbb{R} \quad \Longleftrightarrow \quad \begin{cases} a < 0 \\ \Delta \le 0 \end{cases}$
- **Mẹo chuyển dạng câu hỏi:**
  + *"Bất phương trình $f(x) \le 0$ **vô nghiệm**"* $\Longleftrightarrow$ *"$f(x) > 0,\; \forall x \in \mathbb{R}$"*.
  + *"Phân thức $\dfrac{A(x)}{B(x)} < k,\; \forall x \in \mathbb{R}$"* $\longrightarrow$ kiểm tra mẫu $B(x) > 0,\; \forall x \in \mathbb{R}$ trước, rồi **nhân chéo không đổi chiều** để đưa về bất phương trình bậc hai!

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên xét trường hợp $a = 0$ khi hệ số của $x^2$ chứa tham số $m$:** Đây là lỗi mất điểm phổ biến nhất!
2. **Đảo nhầm chiều $\Delta$ thành $\Delta > 0$ khi gặp dấu `< 0` hay `<= 0`:** Chỉ có hệ số $a$ đổi chiều theo dấu BPT ($a < 0$), còn biệt thức **$\Delta$ luôn phải `< 0` hoặc `<= 0`** (để tam thức vô nghiệm hoặc có nghiệm kép, không bị đổi dấu!).
3. **Nhầm lẫn dấu `< 0` với `<= 0` ở $\Delta$:** Đặc biệt khi tìm tập xác định của hàm chứa **căn nằm dưới mẫu** $\dfrac{1}{\sqrt{f(x)}}$ trên $\mathbb{R}$, điều kiện phải là $f(x) > 0 \Rightarrow \Delta < 0$ (chứ không phải $\Delta \le 0$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Có bao nhiêu giá trị **nguyên** của tham số $m$ thuộc đoạn $[-10; 10]$ sao cho tam thức bậc hai $f(x) = x^2 - 2(m - 1)x + m + 5$ luôn dương với mọi $x \in \mathbb{R}$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tam thức $f(x)$ đã có hệ số $a = 1 > 0$.
- Để $f(x) > 0,\; \forall x \in \mathbb{R}$, điều kiện cần và đủ là $\Delta' < 0$:
  $$\Delta' = [-(m - 1)]^2 - 1\cdot (m + 5) < 0 \Leftrightarrow m^2 - 2m + 1 - m - 5 < 0$$
  $$\Leftrightarrow m^2 - 3m - 4 < 0 \Leftrightarrow -1 < m < 4$$
- Vì $m \in \mathbb{Z} \cap [-10; 10]$ nên $m \in \{0; 1; 2; 3\}$.
- **Đáp số:** `4` *(Bẫy: đặt nhầm $\Delta' \le 0$ sẽ lấy thêm $m = -1$ và $m = 4$ thành `6`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy xét $a = 0$ & dấu $\Delta \le 0$)
Có bao nhiêu giá trị **nguyên** của tham số $m$ thuộc đoạn $[-10; 10]$ để bất phương trình:
$$(m + 1)x^2 - 2(m + 1)x - 4 \le 0$$
nghiệm đúng với mọi $x \in \mathbb{R}$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- **Trường hợp 1 ($a = 0$):** $m + 1 = 0 \Leftrightarrow m = -1$. Thay vào bất phương trình ta được:
  $$0x^2 - 0x - 4 \le 0 \Leftrightarrow -4 \le 0 \quad (\text{luôn đúng }\forall x \in \mathbb{R})$$
  Vậy **nhận $m = -1$**.
- **Trường hợp 2 ($a \ne 0 \Leftrightarrow m \ne -1$):** Bất phương trình đúng với mọi $x \in \mathbb{R}$ khi và chỉ khi:
  $$\begin{cases} a = m + 1 < 0 \\ \Delta' = (m + 1)^2 - (m + 1)\cdot (-4) \le 0 \end{cases} \Leftrightarrow \begin{cases} m < -1 \\ (m + 1)(m + 5) \le 0 \end{cases}$$
  $$\Leftrightarrow \begin{cases} m < -1 \\ -5 \le m \le -1 \end{cases} \Leftrightarrow -5 \le m < -1$$
- Kết hợp cả hai trường hợp, ta có $-5 \le m \le -1$. Vì $m \in \mathbb{Z}$ nên $m \in \{-5; -4; -3; -2; -1\}$.
- **Đáp số:** `5` *(Bẫy: quên xét $m = -1$ sẽ mất 1 giá trị còn `4`; dùng nhầm $\Delta' < 0$ sẽ mất thêm $m = -5$ còn `3`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Điều kiện an toàn tập xác định trên $\mathbb{R}$)
Một kỹ sư kiểm tra điều kiện tham số $m$ để hàm số $y = \dfrac{2026}{\sqrt{x^2 - 2mx + 4m + 12}}$ có tập xác định là $\mathbb{R}$. Có bao nhiêu giá trị **nguyên** của $m$ thỏa mãn điều kiện trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì căn thức nằm ở mẫu, hàm số xác định với mọi $x \in \mathbb{R}$ khi và chỉ khi biểu thức trong căn **dương chặt** với mọi $x \in \mathbb{R}$:
  $$x^2 - 2mx + 4m + 12 > 0, \quad \forall x \in \mathbb{R}$$
- Vì $a = 1 > 0$, điều kiện tương đương với $\Delta' < 0$:
  $$\Delta' = (-m)^2 - (4m + 12) < 0 \Leftrightarrow m^2 - 4m - 12 < 0 \Leftrightarrow -2 < m < 6$$
- Vì $m \in \mathbb{Z}$ nên $m \in \{-1; 0; 1; 2; 3; 4; 5\}$.
- **Đáp số:** `7` *(Bẫy: đặt điều kiện $\ge 0$ như căn trên tử sẽ viết nhầm $\Delta' \le 0$ và đếm dư thành `9`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / BPT phân thức luôn đúng $\forall x \in \mathbb{R}$)
Có bao nhiêu giá trị **nguyên** của tham số $m$ để bất phương trình:
$$\frac{x^2 + mx + 1}{x^2 - x + 1} < 4$$
nghiệm đúng với mọi $x \in \mathbb{R}$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Xét mẫu thức $x^2 - x + 1 = \left(x - \dfrac{1}{2}\right)^2 + \dfrac{3}{4} > 0$ với mọi $x \in \mathbb{R}$ (luôn dương).
- Do mẫu luôn dương, ta nhân hai vế với $x^2 - x + 1$ mà **không đổi chiều** bất phương trình:
  $$x^2 + mx + 1 < 4(x^2 - x + 1), \quad \forall x \in \mathbb{R}$$
  $$\Leftrightarrow 3x^2 - (m + 4)x + 3 > 0, \quad \forall x \in \mathbb{R}$$
- Vì hệ số $a = 3 > 0$, bất phương trình đúng với mọi $x \in \mathbb{R}$ khi và chỉ khi $\Delta < 0$:
  $$\Delta = [-(m + 4)]^2 - 4\cdot 3\cdot 3 < 0 \Leftrightarrow (m + 4)^2 - 36 < 0 \Leftrightarrow (m + 4)^2 < 36$$
  $$\Leftrightarrow -6 < m + 4 < 6 \Leftrightarrow -10 < m < 2$$
- Vì $m \in \mathbb{Z}$ nên $m \in \{-9; -8; -7; \dots; 0; 1\}$, gồm $1 - (-9) + 1 = 11$ giá trị nguyên.
- **Đáp số:** `11`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 17 – Dạng 02: Tham số m để BPT nghiệm đúng mọi x (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có xét trường hợp a = 0 trước không, có giữ đúng chiều Δ < 0 (hoặc <= 0) kể cả khi a < 0 không, hay ở Câu 3 và Câu 4 có kiểm tra đúng dấu chặt và dấu mẫu luôn dương không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm m để một BPT bậc hai vô nghiệm (chú ý chuyển sang BPT ngược dấu nghiệm đúng với mọi x) để tôi luyện tiếp.
```

# 🔹 Bài 30 (Lớp 11) – Dạng 02: Kết hợp Công thức nhân & Công thức cộng (Bài toán tìm ngược)

> **Mục tiêu:** Phối hợp nhuần nhuyễn công thức nhân ($P(AB) = P(A)P(B)$) và công thức cộng ($P(A \cup B) = P(A)+P(B)-P(AB)$) để giải các bài toán **tìm ngược xác suất thành phần** $P(A),\; P(B)$ hoặc $p$ qua phương trình bậc nhất, hệ Vi-ét.

---

## 1. Bảng công thức Phối hợp Nhân – Cộng cho $A, B$ độc lập

| Dữ kiện đã biết | Biến đổi chuẩn | Lưu ý giải tìm ẩn $p$ |
|---|---|---|
| Biết $P(A)$ và $P(A \cup B)$ | $P(A \cup B) = P(A) + P(B) - P(A)P(B)$ | Hoặc dùng biến cố đối: $1 - P(A \cup B) = \big(1 - P(A)\big)\big(1 - P(B)\big)$ nhanh hơn! |
| Biết $P(AB)$ và $P(\bar{A}\bar{B})$ | $\begin{cases} xy = P(AB) \\ (1-x)(1-y) = P(\bar{A}\bar{B}) \end{cases}$ | Khai triển vế dưới để rút tổng **$x + y = 1 + P(AB) - P(\bar{A}\bar{B})$**, rồi dùng **Vi-ét**! |
| Hai nguồn giống nhau cùng xác suất $p$, biết $P(\text{đúng 1 nguồn})$ | **$2 \cdot p(1 - p) = P(\text{đúng 1})$** | Đừng quên hệ số **$2$** phía trước, và nhớ đối chiếu điều kiện $p$ (lớn/nhỏ hơn $0{,}5$). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lấy $P(A \cup B) - P(A)$ ra $P(B)$:** Lỗi này xảy ra do nhầm hai biến cố **độc lập** thành **xung khắc** (quên mất phần $-P(A)P(B)$).
2. **Quên hệ số $2$ ở phương trình $P(\text{đúng 1 thành công}) = 2p(1-p)$** khi hai chủ thể độc lập có cùng xác suất $p$.
3. **Chọn nhầm nghiệm phương trình bậc hai của $p$** khi đề đã cho điều kiện phụ (như $P(A) < P(B)$ hay $p > 0{,}5$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Phối hợp xuôi Nhân và Cộng)
Cho hai biến cố độc lập $A$ và $B$ với $P(A) = 0{,}4$ và $P(B) = 0{,}6$. Tính $P(A \cup B)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì $A$ và $B$ độc lập nên $P(AB) = P(A) \cdot P(B) = 0{,}4 \cdot 0{,}6 = 0{,}24$.
- Áp dụng công thức cộng xác suất:
  $$P(A \cup B) = P(A) + P(B) - P(AB) = 0{,}4 + 0{,}6 - 0{,}24 = 0{,}76$$
- **Đáp số:** `0,76`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tìm ngược $P(B)$ khi biết $P(A)$ và $P(A \cup B)$)
Cho hai biến cố độc lập $A$ và $B$ thỏa mãn $P(A) = 0{,}5$ và $P(A \cup B) = 0{,}8$. Tính $P(B)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- **Cách 1 (Phối hợp Cộng – Nhân):**
  $$P(A \cup B) = P(A) + P(B) - P(A)\cdot P(B) \Leftrightarrow 0{,}8 = 0{,}5 + P(B) - 0{,}5\cdot P(B)$$
  $$\Leftrightarrow 0{,}5 \cdot P(B) = 0{,}3 \Leftrightarrow P(B) = 0{,}6$$
- **Cách 2 (Dùng biến cố đối $\bar{A}\bar{B}$):**
  $$P(\bar{A}\bar{B}) = 1 - P(A \cup B) = 0{,}2 \Leftrightarrow (1 - 0{,}5)\cdot P(\bar{B}) = 0{,}2 \Rightarrow P(\bar{B}) = 0{,}4 \Rightarrow P(B) = 0{,}6$$
- **Đáp số:** `0,6` *(Bẫy: trừ thẳng $0{,}8 - 0{,}5 = 0{,}3$ vì nhầm sang biến cố xung khắc).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Hệ phương trình Vi-ét tìm xác suất thành phần)
Cho hai biến cố độc lập $A$ và $B$ thỏa mãn xác suất cả hai cùng xảy ra là $P(AB) = 0{,}12$ và xác suất cả hai cùng **không** xảy ra là $P(\bar{A}\bar{B}) = 0{,}42$. Biết rằng $P(A) < P(B)$. Tính $P(B)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Đặt $x = P(A)$ và $y = P(B)$ ($0 < x < y < 1$).
- Vì $A, B$ độc lập nên $\bar{A}, \bar{B}$ cũng độc lập, do đó ta có hệ:
  $$\begin{cases} xy = 0{,}12 \\ (1 - x)(1 - y) = 0{,}42 \end{cases}$$
- Khai triển phương trình thứ hai:
  $$1 - (x + y) + xy = 0{,}42 \Rightarrow x + y = 1 + 0{,}12 - 0{,}42 = 0{,}7$$
- Khi đó $x$ và $y$ là hai nghiệm của phương trình:
  $$t^2 - 0{,}7t + 0{,}12 = 0 \Leftrightarrow \left[\begin{array}{l} t = 0{,}3 \\ t = 0{,}4 \end{array}\right.$$
- Do $P(A) < P(B)$ nên $P(A) = 0{,}3$ và $P(B) = 0{,}4$.
- **Đáp số:** `0,4`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm ngược xác suất $p$ khi biết xác suất đúng $1$ thiết bị)
Hai thiết bị radar hoạt động độc lập nhau, có cùng xác suất phát hiện mục tiêu là $p$ ($0 < p < 1$). Biết xác suất để **có đúng $1$ trong $2$ thiết bị** phát hiện được mục tiêu bằng $0{,}42$ và biết rằng $p > 0{,}5$. Tính $p$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $A, B$ lần lượt là biến cố thiết bị $1$ và thiết bị $2$ phát hiện được mục tiêu ($P(A) = P(B) = p$).
- Biến cố *"Có đúng $1$ thiết bị phát hiện được mục tiêu"* gồm $2$ trường hợp xung khắc: $(A\bar{B})$ và $(\bar{A}B)$:
  $$P(\text{đúng 1}) = p(1 - p) + (1 - p)p = 2p(1 - p)$$
- Theo giả thiết:
  $$2p(1 - p) = 0{,}42 \Leftrightarrow p(1 - p) = 0{,}21 \Leftrightarrow p^2 - p + 0{,}21 = 0 \Leftrightarrow \left[\begin{array}{l} p = 0{,}3 \\ p = 0{,}7 \end{array}\right.$$
- Kết hợp điều kiện $p > 0{,}5$ ta nhận $p = 0{,}7$.
- **Đáp số:** `0,7` *(Bẫy: thiếu hệ số $2$ lập thành $p(1-p) = 0{,}42$ dẫn đến vô nghiệm!).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 30 – Dạng 02: Phối hợp Công thức nhân & cộng (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có nhớ trừ P(A)·P(B) thay vì xem A, B như xung khắc không, và ở Câu 3, 4 có lập đúng phương trình tổng-tích và đối chiếu điều kiện chọn nghiệm không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, nếu bỏ điều kiện P(A) < P(B) và thay bằng yêu cầu tính P(A ∪ B) thì kết quả bằng bao nhiêu?
```

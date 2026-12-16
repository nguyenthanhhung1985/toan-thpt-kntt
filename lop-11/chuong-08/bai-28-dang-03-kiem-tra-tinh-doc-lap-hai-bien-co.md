# 🔹 Bài 28 (Lớp 11) – Dạng 03: Kiểm tra tính độc lập của hai biến cố

> **Mục tiêu:** Hiểu bản chất của biến cố độc lập (việc xảy ra biến cố này không làm thay đổi xác suất biến cố kia), sử dụng thuần thục tiêu chuẩn kiểm tra định lượng **$P(AB) = P(A) \cdot P(B)$** cho các bài toán chọn số, gieo xúc xắc (`Bài 8.3, 8.5` SGK).

---

## 1. Bảng quy tắc kiểm tra Tính độc lập của $A$ và $B$

| Cách kiểm tra | Tiêu chuẩn kết luận | Ví dụ điển hình |
|---|---|---|
| **1. Định tính (hai phép thử riêng / có hoàn lại)** | Kết quả của phép thử này **không ảnh hưởng** đến không gian mẫu hay xác suất của phép thử kia $\Rightarrow$ **Độc lập**. | • Tung đồng xu và gieo xúc xắc.<br>• Rút thẻ/bi **có hoàn lại**. |
| **2. Rút KHÔNG hoàn lại** | Lần rút $1$ làm thay đổi số lượng phần tử còn lại cho lần rút $2$ $\Rightarrow$ **Không độc lập**. | Rút lần lượt $2$ viên bi không hoàn lại từ $1$ hộp. |
| **3. Định lượng (trên cùng $1$ phép thử — Bắt buộc tính!)** | Tính $P(A),\; P(B),\; P(AB)$ rồi kiểm tra:<br>• **$P(AB) = P(A) \cdot P(B)$** $\Rightarrow$ **Độc lập**.<br>• **$P(AB) \ne P(A) \cdot P(B)$** $\Rightarrow$ **Không độc lập**. | • Chọn số $1..20$ (`Bài 8.3`): chia hết cho $2$ và $3$ **là độc lập**.<br>• Gieo $2$ xúc xắc (`Bài 8.5`): tổng $= 8$ và mặt $1$ chẵn **không độc lập**. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Cảm tính đoán bừa "cùng trên một phép thử thì không độc lập":** Ví dụ chọn $1$ số từ $1..20$, cả $A$ (chia hết cho $2$) và $B$ (chia hết cho $3$) cùng trên $1$ lần chọn, nhưng $\frac{10}{20}\cdot\frac{6}{20} = \frac{3}{20} = P(AB)$ nên chúng **vẫn độc lập**!
2. **Cảm tính đoán ngược lại "hai ước nguyên tố cùng nhau thì luôn độc lập":** Nếu chọn số từ $1..30$, biến cố chia hết cho $3$ ($10$ số) và chia hết cho $4$ ($7$ số) **KHÔNG độc lập**, vì $30$ không chia hết cho $4$! Luôn phải tính $P(AB)$ và $P(A)P(B)$ để kiểm chứng.
3. **Nhầm lẫn "Rút có hoàn lại" và "Rút không hoàn lại"** khi xét tính độc lập của $2$ lần rút.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Nhận diện tình huống độc lập)
Xét $4$ cặp biến cố sau:
(1) Tung $1$ đồng xu và gieo $1$ con xúc xắc: $A$ *"Đồng xu ra mặt sấp"*, $B$ *"Xúc xắc ra mặt $6$ chấm"*.
(2) Trong hộp có $3$ bi xanh và $2$ bi đỏ; lấy lần lượt **không hoàn lại** $2$ viên bi: $A$ *"Lần $1$ lấy được bi xanh"*, $B$ *"Lần $2$ lấy được bi đỏ"*.
(3) Trong hộp có $3$ bi xanh và $2$ bi đỏ; lấy lần lượt **có hoàn lại** $2$ viên bi: $A$ *"Lần $1$ lấy được bi xanh"*, $B$ *"Lần $2$ lấy được bi đỏ"*.
(4) Chọn ngẫu nhiên $1$ số tự nhiên từ $1$ đến $20$: $A$ *"Số chia hết cho $2$"*, $B$ *"Số chia hết cho $3$"*.
Hỏi có bao nhiêu cặp biến cố **độc lập** với nhau?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) Hai phép thử tách biệt hoàn toàn $\Rightarrow$ **Độc lập**.
- (2) Lấy **không hoàn lại** nên xác suất lấy bi đỏ ở lần $2$ bị thay đổi tùy vào lần $1$ (nếu lần $1$ lấy bi xanh thì còn $4$ bi với $2$ đỏ, xác suất $\frac{2}{4}$; nếu lần $1$ lấy bi đỏ thì chỉ còn $1$ đỏ, xác suất $\frac{1}{4}$) $\Rightarrow$ Không độc lập.
- (3) Lấy **có hoàn lại** nên hộp trở lại trạng thái ban đầu $3$ xanh, $2$ đỏ $\Rightarrow$ **Độc lập**.
- (4) Kiểm tra công thức: $P(A) = \dfrac{10}{20} = \dfrac{1}{2}$, $P(B) = \dfrac{6}{20} = \dfrac{3}{10}$, $P(AB) = \dfrac{3}{20}$. Vì $P(A)\cdot P(B) = \dfrac{1}{2}\cdot\dfrac{3}{10} = \dfrac{3}{20} = P(AB) \Rightarrow$ **Độc lập**.
- Có $3$ cặp biến cố độc lập là (1), (3), (4).
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Kiểm tra độc lập trên phép thử Gieo 2 con xúc xắc — Bài 8.5 SGK)
Gieo đồng thời hai con xúc xắc cân đối đồng chất. Gọi $A$ là biến cố *"Tổng số chấm xuất hiện trên hai con xúc xắc bằng $8$"* và $B$ là biến cố *"Con xúc xắc thứ nhất xuất hiện mặt chẵn"*. Tính giá trị biểu thức $72 \cdot \big|P(AB) - P(A)\cdot P(B)\big|$ (từ đó suy ra $A$ và $B$ không độc lập).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Không gian mẫu có $36$ phần tử.
- $A = \{(2;6), (3;5), (4;4), (5;3), (6;2)\} \Rightarrow P(A) = \dfrac{5}{36}$.
- $B$: con thứ nhất $\in \{2; 4; 6\}$, con thứ hai tùy ý $\Rightarrow n(B) = 3 \cdot 6 = 18 \Rightarrow P(B) = \dfrac{18}{36} = \dfrac{1}{2}$.
- $AB = \{(2;6), (4;4), (6;2)\} \Rightarrow P(AB) = \dfrac{3}{36} = \dfrac{1}{12} = \dfrac{6}{72}$.
- Trong khi đó $P(A)\cdot P(B) = \dfrac{5}{36}\cdot\dfrac{1}{2} = \dfrac{5}{72} \ne P(AB)$ (nên $A$ và $B$ không độc lập).
- Giá trị biểu thức:
  $$72 \cdot \left|\frac{6}{72} - \frac{5}{72}\right| = 72 \cdot \frac{1}{72} = 1$$
- **Đáp số:** `1`

</details>

---

### 🟠 Câu 3 (Mức 3 — Tìm điều kiện số lượng để hai biến cố độc lập)
Một lớp có $36$ học sinh, gồm $18$ học sinh nam và $18$ học sinh nữ. Trong cả lớp có đúng $12$ học sinh giỏi Toán (gồm $x$ học sinh nam và $12 - x$ học sinh nữ). Chọn ngẫu nhiên $1$ học sinh của lớp. Gọi $A$ là biến cố *"Chọn được học sinh nam"* và $B$ là biến cố *"Chọn được học sinh giỏi Toán"*. Tìm giá trị $x$ để hai biến cố $A$ và $B$ **độc lập** với nhau.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Ta có:
  + $P(A) = \dfrac{18}{36} = \dfrac{1}{2}$.
  + $P(B) = \dfrac{12}{36} = \dfrac{1}{3}$.
  + $P(AB) = \dfrac{x}{36}$ (số học sinh vừa là nam vừa giỏi Toán).
- Để $A$ và $B$ độc lập thì:
  $$P(AB) = P(A)\cdot P(B) \Leftrightarrow \frac{x}{36} = \frac{1}{2}\cdot \frac{1}{3} = \frac{1}{6} \Leftrightarrow x = 6$$
- **Đáp số:** `6`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Gài bẫy kiểm tra $6$ cặp chia hết trên $\{1; \dots; 30\}$)
Chọn ngẫu nhiên một số tự nhiên từ $1$ đến $30$. Xét $4$ biến cố sau:
- $A$: *"Số được chọn chia hết cho $2$"*
- $B$: *"Số được chọn chia hết cho $3$"*
- $C$: *"Số được chọn chia hết cho $4$"*
- $D$: *"Số được chọn chia hết cho $5$"*
Trong $6$ cặp biến cố lập từ $4$ biến cố trên, hỏi có bao nhiêu cặp biến cố **độc lập** với nhau?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đếm số phần tử trong $\{1; \dots; 30\}$: $n(A) = 15$, $n(B) = 10$, $n(C) = 7$ ($\{4;8;12;16;20;24;28\}$), $n(D) = 6$.
- Kiểm tra $P(XY) \stackrel{?}{=} P(X)\cdot P(Y) \Leftrightarrow 30 \cdot n(XY) \stackrel{?}{=} n(X)\cdot n(Y)$ cho từng cặp:
  1. $(A, B)$: $n(AB) = 5$ (chia hết cho $6$). Có $30\cdot 5 = 150 = 15\cdot 10 \Rightarrow$ **Độc lập**.
  2. $(A, C)$: $n(AC) = 7$ (chia hết cho $4$). Có $30\cdot 7 = 210 \ne 15\cdot 7 \Rightarrow$ Không độc lập.
  3. $(A, D)$: $n(AD) = 3$ (chia hết cho $10$). Có $30\cdot 3 = 90 = 15\cdot 6 \Rightarrow$ **Độc lập**.
  4. $(B, C)$: $n(BC) = 2$ ($\{12; 24\}$). Có $30\cdot 2 = 60 \ne 10\cdot 7 = 70 \Rightarrow$ Không độc lập!
  5. $(B, D)$: $n(BD) = 2$ ($\{15; 30\}$). Có $30\cdot 2 = 60 = 10\cdot 6 \Rightarrow$ **Độc lập**.
  6. $(C, D)$: $n(CD) = 1$ ($\{20\}$). Có $30\cdot 1 = 30 \ne 7\cdot 6 = 42 \Rightarrow$ Không độc lập!
- Vậy có $3$ cặp độc lập là $(A, B)$, $(A, D)$, $(B, D)$.
- **Đáp số:** `3` *(Bẫy: tưởng $(B, C)$ và $(C, D)$ cũng độc lập vì $3, 4, 5$ nguyên tố cùng nhau).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 28 – Dạng 03: Kiểm tra tính độc lập (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có kiểm tra đủ điều kiện P(AB) = P(A)·P(B) thay vì đoán cảm tính không, và ở Câu 4 có nhận ra vì sao biến cố chia hết cho 4 lại làm phá vỡ tính độc lập trên tập {1..30} không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 2 (gieo 2 xúc xắc), nếu đổi A thành "Tổng số chấm bằng 7" và giữ nguyên B thì A và B có độc lập không?
```

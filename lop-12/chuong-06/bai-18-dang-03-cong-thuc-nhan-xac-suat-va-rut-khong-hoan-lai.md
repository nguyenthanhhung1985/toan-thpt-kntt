# 🔹 Bài 18 (Lớp 12) – Dạng 03: Công thức nhân xác suất tổng quát & Bài toán Rút không hoàn lại

> **Mục tiêu:** Vận dụng thành thạo công thức nhân xác suất tổng quát **$P(AB) = P(A)\cdot P(B \mid A)$** (áp dụng cho cả hai biến cố **phụ thuộc nhau**!) để giải bài toán rút không hoàn lại $2$ bước, $3$ bước và bài toán chuyển bi giữa hai hộp (`Bài 6.3` SGK).

---

## 1. Bảng công thức Nhân xác suất tổng quát

| Số bước | Công thức nhân chuẩn | Lưu ý khi rút không hoàn lại |
|---|---|---|
| **$2$ biến cố bất kỳ** | **$P(AB) = P(A)\cdot P(B \mid A) = P(B)\cdot P(A \mid B)$** | Sau lần rút $1$, tổng số phần tử trong hộp giảm đi $1$ (và số viên bi loại vừa rút cũng giảm đi $1$!). |
| **$3$ biến cố liên tiếp** | $P(ABC) = P(A)\cdot P(B \mid A)\cdot P(C \mid AB)$ | Giảm dần mẫu số theo từng bước: $n \rightarrow (n - 1) \rightarrow (n - 2)$! |
| **Chuyển $1$ bi từ Hộp $1$ sang Hộp $2$** | $P(\text{Đ}_1 \cap \text{X}_2) = P(\text{Đ}_1)\cdot P(\text{X}_2 \mid \text{Đ}_1)$ | Sau khi bỏ thêm $1$ bi vào Hộp $2$, tổng số bi ở Hộp $2$ **tăng thêm $1$**! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lấy không hoàn lại nhưng lại giữ nguyên mẫu số như có hoàn lại:** Ví dụ lần $1$ rút $9/16$ mà lần $2$ vẫn nhân $9/16$ thay vì $8/15$!
2. **Ở bài toán chuyển bi từ Hộp 1 sang Hộp 2:** Quên cộng thêm $1$ vào tổng số bi của Hộp 2 (hoặc quên cộng thêm $1$ vào đúng màu bi vừa chuyển sang).
3. **Ở bài toán tâm lý thi đấu (Câu 2):** Nhầm giữa $P(A_2 \mid \bar{A}_1) = 0{,}6$ (sút vào quả 2 khi quả 1 trượt) với xác suất sút trượt quả 2 ($1 - 0{,}6 = 0{,}4$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Rút lần lượt $2$ viên bi không hoàn lại — Bài 6.3 SGK)
Một hộp có $9$ viên bi đỏ và $7$ viên bi xanh ($16$ viên có cùng kích thước và khối lượng). Lấy ngẫu nhiên lần lượt từng viên **không hoàn lại** $2$ viên bi. Sử dụng công thức nhân xác suất, tính xác suất để **cả $2$ viên bi lấy ra đều có màu đỏ**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Gọi $A$ là biến cố *"Lần thứ nhất lấy được bi đỏ"* $\Rightarrow P(A) = \dfrac{9}{16}$.
- Gọi $B$ là biến cố *"Lần thứ hai lấy được bi đỏ"*. Khi $A$ đã xảy ra, trong hộp còn lại $15$ viên bi với $8$ viên màu đỏ $\Rightarrow P(B \mid A) = \dfrac{8}{15}$.
- Áp dụng công thức nhân xác suất:
  $$P(AB) = P(A) \cdot P(B \mid A) = \frac{9}{16} \cdot \frac{8}{15} = \frac{72}{240} = 0{,}3$$
- **Đáp số:** `0,3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Công thức nhân khi đề cho xác suất có điều kiện trực tiếp)
Một cầu thủ sút phạt đền $2$ quả liên tiếp. Xác suất sút thành công ở quả thứ nhất là $0{,}8$. Nếu quả thứ nhất thành công thì xác suất sút thành công ở quả thứ hai là $0{,}9$; còn nếu quả thứ nhất trượt thì xác suất sút thành công ở quả thứ hai chỉ là $0{,}6$. Tính xác suất để **quả thứ nhất trượt VÀ quả thứ hai thành công**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Gọi $A_1, A_2$ lần lượt là biến cố sút thành công ở quả thứ nhất và quả thứ hai.
- Xác suất quả thứ nhất trượt là: $P(\bar{A}_1) = 1 - 0{,}8 = 0{,}2$.
- Theo đề bài, khi quả thứ nhất trượt thì xác suất sút thành công ở quả thứ hai là $P(A_2 \mid \bar{A}_1) = 0{,}6$.
- Áp dụng công thức nhân xác suất:
  $$P(\bar{A}_1 A_2) = P(\bar{A}_1) \cdot P(A_2 \mid \bar{A}_1) = 0{,}2 \cdot 0{,}6 = 0{,}12$$
- **Đáp số:** `0,12`

</details>

---

### 🟠 Câu 3 (Mức 3 — Công thức nhân $3$ bước rút thăm không hoàn lại)
Trong một hộp có $10$ phiếu thăm, trong đó có $3$ phiếu trúng thưởng. Ba bạn An, Bình, Chi lần lượt rút ngẫu nhiên mỗi bạn $1$ phiếu **không hoàn lại** (An rút trước, đến Bình, rồi cuối cùng là Chi). Tính xác suất để **An và Bình đều không trúng thưởng, nhưng Chi trúng thưởng**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $A, B, C$ lần lượt là biến cố An, Bình, Chi rút được phiếu trúng thưởng. Ta cần tính $P(\bar{A}\bar{B}C)$.
- Tính tuần tự qua từng bước rút không hoàn lại ($7$ phiếu không trúng, $3$ phiếu trúng):
  + Bước 1 (An không trúng): $P(\bar{A}) = \dfrac{7}{10}$.
  + Bước 2 (Bình không trúng, khi hộp còn $9$ phiếu với $6$ không trúng): $P(\bar{B} \mid \bar{A}) = \dfrac{6}{9}$.
  + Bước 3 (Chi trúng, khi hộp còn $8$ phiếu với đủ $3$ phiếu trúng): $P(C \mid \bar{A}\bar{B}) = \dfrac{3}{8}$.
- Áp dụng công thức nhân xác suất $3$ bước:
  $$P(\bar{A}\bar{B}C) = \frac{7}{10} \cdot \frac{6}{9} \cdot \frac{3}{8} = \frac{7}{40} = 0{,}175$$
- **Đáp số:** `0,175`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Chuyển $1$ viên bi từ Hộp 1 sang Hộp 2)
Hộp thứ nhất chứa $4$ viên bi đỏ và $6$ viên bi xanh ($10$ viên). Hộp thứ hai chứa $4$ viên bi đỏ và $5$ viên bi xanh ($9$ viên). Lấy ngẫu nhiên $1$ viên bi từ Hộp 1 bỏ sang Hộp 2, sau đó lấy ngẫu nhiên $1$ viên bi từ Hộp 2. Tính xác suất để **viên bi lấy từ Hộp 1 màu đỏ VÀ viên bi lấy từ Hộp 2 màu xanh**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $\text{Đ}_1$ là biến cố lấy được bi đỏ ở Hộp 1; $\text{X}_2$ là biến cố lấy được bi xanh ở Hộp 2.
- Ở Hộp 1 ($10$ viên): $P(\text{Đ}_1) = \dfrac{4}{10} = 0{,}4$.
- Khi bỏ $1$ viên bi đỏ vừa lấy sang Hộp 2, Hộp 2 lúc này có tổng cộng $9 + 1 = 10$ viên bi (gồm $5$ đỏ và $5$ xanh), nên:
  $$P(\text{X}_2 \mid \text{Đ}_1) = \frac{5}{10} = 0{,}5$$
- Áp dụng công thức nhân xác suất:
  $$P(\text{Đ}_1 \cap \text{X}_2) = P(\text{Đ}_1) \cdot P(\text{X}_2 \mid \text{Đ}_1) = 0{,}4 \cdot 0{,}5 = 0{,}2$$
- **Đáp số:** `0,2`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 18 – Dạng 03: Công thức nhân tổng quát (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1, 3 tôi có giảm dần mẫu số (và tử số phù hợp) ở các lần rút không hoàn lại không, và ở Câu 4 có tăng tổng số bi của Hộp 2 lên 10 trước khi tính P(X₂ | Đ₁) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, xác suất để Bình trúng thưởng ngay ở lượt rút thứ hai (bất kể An có trúng hay không) bằng bao nhiêu?
```

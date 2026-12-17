# 🔹 Bài 19 (Lớp 12) – Dạng 03: Bài toán Chuyển bi giữa hai hộp (`Bài 6.9` SGK) & Hệ $3$ nhóm

> **Mục tiêu:** Giải quyết trọn vẹn bài toán kinh điển **chuyển $1$ hoặc $2$ viên bi từ Hộp I sang Hộp II** rồi tính cả chiều xuôi (xác suất toàn phần) lẫn chiều ngược (công thức Bayes — `Bài 6.9` SGK).

---

## 1. Bảng sơ đồ tư duy Bài toán Chuyển bi giữa $2$ hộp

| Bước | Hành động | Cần kiểm soát kỹ |
|---|---|---|
| **Bước 1: Xác định hệ đầy đủ ở Hộp I** | • Nếu chuyển **$1$ bi**: $\{Đ_1;\; X_1\}$.<br>• Nếu chuyển **$2$ bi**: $\{2Đ_1;\; 1Đ_1 1X_1;\; 2X_1\}$. | Tính chuẩn xác $P(H_i)$ ở Hộp I (tổng phải bằng $1$). |
| **Bước 2: Cập nhật số bi ở Hộp II theo từng nhánh** | Hộp II ban đầu có $N_2$ viên; sau khi nhận $k$ viên từ Hộp I thì tổng số bi ở Hộp II là **$N_2 + k$**! | Số bi từng màu ở Hộp II cũng **tăng tương ứng** theo đúng số bi màu đó vừa chuyển sang! |
| **Bước 3: Áp dụng Toàn phần hoặc Bayes** | • Chiều xuôi $P(Đ_2) = \sum P(H_i)P(Đ_2 \mid H_i)$<br>• Chiều ngược $P(H_k \mid Đ_2) = \dfrac{P(H_k)P(Đ_2 \mid H_k)}{P(Đ_2)}$ | Rất dễ nhầm: lấy $Đ_2$ mà lại tính ngược sang bi chuyển là **$X_1$** (phải lấy đúng nhánh $X_1$ đặt lên tử!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên tăng tổng số bi của Hộp II** sau khi chuyển từ Hộp I sang (chuyển $1$ bi $\to N_2 + 1$; chuyển $2$ bi $\to N_2 + 2$).
2. **Đọc nhầm câu hỏi Bayes ở Câu 3:** Lấy được bi **Đỏ** ở Hộp II, nhưng đề hỏi xác suất bi chuyển sang từ Hộp I là màu **Xanh** (phải đặt nhánh $X_1 \cap Đ_2$ lên tử số, chứ không phải $Đ_1 \cap Đ_2$!).
3. **Khi chuyển $2$ bi từ Hộp I ($3$ Đỏ, $2$ Xanh):** Tính sai xác suất nhánh hỗn hợp $1$ Đỏ – $1$ Xanh ($C_3^1 C_2^1 / C_5^2 = 0{,}6$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Chọn $1$ trong $2$ hộp đồng khả năng rồi tính Bayes)
Có hai hộp bi giống hệt nhau: Hộp I có $6$ bi trắng và $4$ bi đen; Hộp II có $2$ bi trắng và $8$ bi đen. Chọn ngẫu nhiên $1$ hộp rồi rút từ hộp đó $1$ viên bi thì được **viên bi màu trắng**. Tính xác suất để viên bi trắng đó được lấy từ **Hộp I**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Gọi $H_1, H_2$ là biến cố chọn được Hộp I, Hộp II $\Rightarrow P(H_1) = P(H_2) = 0{,}5$.
- Gọi $T$ là biến cố rút được bi trắng: $P(T \mid H_1) = 0{,}6$;\quad $P(T \mid H_2) = 0{,}2$.
- Xác suất toàn phần lấy được bi trắng:
  $$P(T) = 0{,}5\cdot 0{,}6 + 0{,}5\cdot 0{,}2 = 0{,}3 + 0{,}1 = 0{,}4$$
- Áp dụng công thức Bayes:
  $$P(H_1 \mid T) = \frac{0{,}5 \cdot 0{,}6}{0{,}4} = \frac{0{,}3}{0{,}4} = 0{,}75$$
- **Đáp số:** `0,75`

</details>

---

### 🟡 Câu 2 (Mức 2 — Chuyển $1$ viên bi từ Hộp I sang Hộp II — Bài 6.9a SGK)
Hộp I có $4$ bi đỏ và $6$ bi xanh ($10$ viên). Hộp II có $5$ bi đỏ và $4$ bi xanh ($9$ viên). Lấy ngẫu nhiên $1$ viên bi từ Hộp I bỏ sang Hộp II, sau đó lấy ngẫu nhiên $1$ viên bi từ Hộp II. Tính xác suất để viên bi lấy được ở Hộp II có **màu đỏ**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Ở Hộp I ($10$ viên): $P(Đ_1) = \dfrac{4}{10} = 0{,}4$ và $P(X_1) = \dfrac{6}{10} = 0{,}6$.
- Xét $2$ kịch bản cho Hộp II (sau khi nhận thêm $1$ viên sẽ có $9 + 1 = 10$ viên):
  + Nếu chuyển sang bi đỏ ($Đ_1$): Hộp II có $6$ đỏ, $4$ xanh $\Rightarrow P(Đ_2 \mid Đ_1) = \dfrac{6}{10} = 0{,}6$.
  + Nếu chuyển sang bi xanh ($X_1$): Hộp II có $5$ đỏ, $5$ xanh $\Rightarrow P(Đ_2 \mid X_1) = \dfrac{5}{10} = 0{,}5$.
- Áp dụng công thức xác suất toàn phần:
  $$P(Đ_2) = 0{,}4 \cdot 0{,}6 + 0{,}6 \cdot 0{,}5 = 0{,}24 + 0{,}30 = 0{,}54$$
- **Đáp số:** `0,54`

</details>

---

### 🟠 Câu 3 (Mức 3 — Chuyển $1$ bi & Tính ngược Bayes cho màu khác — Bài 6.9b SGK)
Hộp I có $6$ bi đỏ và $4$ bi xanh ($10$ viên). Hộp II có $1$ bi đỏ và $8$ bi xanh ($9$ viên). Lấy ngẫu nhiên $1$ viên bi từ Hộp I bỏ sang Hộp II, sau đó lấy ngẫu nhiên $1$ viên bi từ Hộp II thì thấy được **bi màu đỏ**. Tính xác suất để viên bi được chuyển từ Hộp I sang Hộp II trước đó là **bi màu xanh**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Ở Hộp I: $P(Đ_1) = 0{,}6$;\quad $P(X_1) = 0{,}4$.
- Cập nhật Hộp II ($10$ viên sau khi chuyển):
  + Nếu $Đ_1$ xảy ra: Hộp II có $2$ đỏ, $8$ xanh $\Rightarrow P(Đ_2 \mid Đ_1) = 0{,}2$.
  + Nếu $X_1$ xảy ra: Hộp II có $1$ đỏ, $9$ xanh $\Rightarrow P(Đ_2 \mid X_1) = 0{,}1$.
- Tính xác suất toàn phần lấy được bi đỏ ở Hộp II:
  $$P(Đ_2) = 0{,}6\cdot 0{,}2 + 0{,}4\cdot 0{,}1 = 0{,}12 + 0{,}04 = 0{,}16$$
- Áp dụng công thức Bayes tìm $P(X_1 \mid Đ_2)$ (chú ý tử số là nhánh **$X_1 \rightarrow Đ_2$**!):
  $$P(X_1 \mid Đ_2) = \frac{0{,}4\cdot 0{,}1}{0{,}16} = \frac{0{,}04}{0{,}16} = 0{,}25$$
- **Đáp số:** `0,25` *(Bẫy: đặt nhầm nhánh $0{,}12$ lên tử ra $0{,}75$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Chuyển đồng thời $2$ viên bi từ Hộp I sang Hộp II)
Hộp I có $3$ bi đỏ và $2$ bi xanh ($5$ viên). Hộp II có $4$ bi đỏ và $4$ bi xanh ($8$ viên). Lấy ngẫu nhiên đồng thời **$2$ viên bi** từ Hộp I bỏ sang Hộp II, sau đó lấy ngẫu nhiên $1$ viên bi từ Hộp II. Tính xác suất để viên bi lấy từ Hộp II có **màu đỏ**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Khi lấy $2$ bi từ Hộp I ($C_5^2 = 10$ cách), có $3$ biến cố đầy đủ $H_1, H_2, H_3$:
  + $H_1$ (chuyển $2$ đỏ): $P(H_1) = \dfrac{C_3^2}{10} = 0{,}3$. Khi đó Hộp II có $6$ đỏ, $4$ xanh ($10$ viên) $\Rightarrow P(Đ_2 \mid H_1) = 0{,}6$.
  + $H_2$ (chuyển $1$ đỏ, $1$ xanh): $P(H_2) = \dfrac{C_3^1 C_2^1}{10} = 0{,}6$. Khi đó Hộp II có $5$ đỏ, $5$ xanh ($10$ viên) $\Rightarrow P(Đ_2 \mid H_2) = 0{,}5$.
  + $H_3$ (chuyển $2$ xanh): $P(H_3) = \dfrac{C_2^2}{10} = 0{,}1$. Khi đó Hộp II có $4$ đỏ, $6$ xanh ($10$ viên) $\Rightarrow P(Đ_2 \mid H_3) = 0{,}4$.
- Áp dụng công thức xác suất toàn phần cho $3$ nhánh:
  $$P(Đ_2) = 0{,}3\cdot 0{,}6 + 0{,}6\cdot 0{,}5 + 0{,}1\cdot 0{,}4 = 0{,}18 + 0{,}30 + 0{,}04 = 0{,}52$$
- **Đáp số:** `0,52`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 19 – Dạng 03: Chuyển bi 2 hộp (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có lấy đúng nhánh X₁ → Đ₂ đặt lên tử số của công thức Bayes không, và ở Câu 4 có tính đủ cả 3 trường hợp (2Đ, 1Đ1X, 2X) và cộng thêm 2 vào mẫu số Hộp II không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu biết viên bi lấy ra từ Hộp II là màu đỏ thì xác suất để 2 viên chuyển từ Hộp I sang đều là màu đỏ bằng bao nhiêu (làm tròn đến hàng phần trăm)?
```

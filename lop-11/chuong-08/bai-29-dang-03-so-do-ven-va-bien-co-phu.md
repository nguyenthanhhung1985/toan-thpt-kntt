# 🔹 Bài 29 (Lớp 11) – Dạng 03: Sơ đồ Ven & Biến cố "Chỉ một", "Không cái nào" ($\bar{A}\bar{B}$)

> **Mục tiêu:** Thành thạo sử dụng sơ đồ Ven để bóc tách rành mạch $4$ vùng xác suất tách biệt: chỉ $A$ ($A\bar{B}$), chỉ $B$ ($\bar{A}B$), cả hai ($AB$), và không cái nào ($\bar{A}\bar{B}$); tránh triệt để nhầm lẫn giữa *"ít nhất $1$"* và *"đúng $1$"*.

---

## 1. Bảng bóc tách $4$ vùng Sơ đồ Ven chuẩn

| Vùng trên sơ đồ Ven | Ý nghĩa bằng lời | Công thức tính xác suất |
|---|---|---|
| **Chỉ $A$, không $B$** ($A\bar{B}$) | $A$ xảy ra nhưng $B$ **không** xảy ra | $P(A\bar{B}) = P(A) - P(AB)$ |
| **Chỉ $B$, không $A$** ($\bar{A}B$) | $B$ xảy ra nhưng $A$ **không** xảy ra | $P(\bar{A}B) = P(B) - P(AB)$ |
| **Đúng $1$ trong $2$ biến cố** | Chỉ $A$ hoặc chỉ $B$ xảy ra | **$P(A) + P(B) - 2P(AB)$** *(trừ **2 lần** $P(AB)$!)* |
| **Không cái nào xảy ra** ($\bar{A}\bar{B}$) | Cả $A$ và $B$ đều **không** xảy ra | $P(\bar{A}\bar{B}) = 1 - P(A \cup B)$ |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm *"Chỉ đúng $1$ trong $2$ biến cố"* với *"Ít nhất $1$ trong $2$ biến cố"*:**
   - Ít nhất $1$: $P(A) + P(B) - \mathbf{1}\cdot P(AB)$.
   - Chỉ đúng $1$: $P(A) + P(B) - \mathbf{2}\cdot P(AB)$ (vì bỏ hẳn phần cả hai cùng xảy ra!).
2. **Quên dùng $P(A \cup B) = 1 - P(\bar{A}\bar{B})$** khi đề cho trước tỷ lệ *"không làm gì cả"*.
3. **Cộng nhầm phần trăm mà quên đổi sang số thập phân** (ví dụ $12\% = 0{,}12$, đừng viết thành $12$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Không mắc lỗi nào — Bài 8.7 SGK)
Tại một dây chuyền sản xuất, người ta kiểm tra hai lỗi kỹ thuật $A$ và $B$ của sản phẩm. Xác suất sản phẩm mắc lỗi $A$ là $0{,}12$, mắc lỗi $B$ là $0{,}08$ và mắc **cả hai lỗi** là $0{,}03$. Chọn ngẫu nhiên $1$ sản phẩm. Tính xác suất để sản phẩm được chọn **đạt chuẩn** (không mắc lỗi nào trong hai lỗi trên).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Xác suất sản phẩm mắc **ít nhất $1$ trong $2$ lỗi** là:
  $$P(A \cup B) = P(A) + P(B) - P(AB) = 0{,}12 + 0{,}08 - 0{,}03 = 0{,}17$$
- Biến cố *"Sản phẩm không mắc lỗi nào"* là biến cố đối $\overline{A \cup B} = \bar{A}\bar{B}$, nên xác suất cần tìm là:
  $$P(\bar{A}\bar{B}) = 1 - P(A \cup B) = 1 - 0{,}17 = 0{,}83$$
- **Đáp số:** `0,83`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy "Chỉ đúng 1 trong 2 loại")
Một khảo sát cho thấy tỷ lệ người dân một khu phố đọc báo giấy là $35\%$, đọc báo mạng là $75\%$, và đọc **cả hai loại báo** là $25\%$. Chọn ngẫu nhiên $1$ người dân ở khu phố đó. Tính xác suất để người được chọn **chỉ đọc đúng $1$ trong $2$ loại báo** trên (chỉ đọc báo giấy hoặc chỉ đọc báo mạng).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Gọi $A$ là biến cố đọc báo giấy ($P(A) = 0{,}35$), $B$ là biến cố đọc báo mạng ($P(B) = 0{,}75$), có $P(AB) = 0{,}25$.
- Tách hai vùng xung khắc trên sơ đồ Ven:
  + Chỉ đọc báo giấy: $P(A\bar{B}) = 0{,}35 - 0{,}25 = 0{,}10$.
  + Chỉ đọc báo mạng: $P(\bar{A}B) = 0{,}75 - 0{,}25 = 0{,}50$.
- Xác suất người được chọn chỉ đọc đúng $1$ loại báo là:
  $$P = 0{,}10 + 0{,}50 = 0{,}6$$
  *(Hoặc dùng công thức nhanh: $0{,}35 + 0{,}75 - 2\cdot 0{,}25 = 0{,}6$).*
- **Đáp số:** `0,6` *(Bẫy: tính $0{,}35 + 0{,}75 - 0{,}25 = 0{,}85$ — đó là "ít nhất 1 loại").*

</details>

---

### 🟠 Câu 3 (Mức 3 — Cho biến cố $\bar{A}\bar{B}$, tìm biến cố "chỉ $B$ không $A$")
Trong một cuộc khảo sát sinh viên về thói quen học thêm ngoài giờ: có $30\%$ sinh viên **không** học thêm Ngoại ngữ và cũng **không** học thêm Tin học; có $40\%$ sinh viên học thêm Ngoại ngữ và $55\%$ sinh viên học thêm Tin học. Chọn ngẫu nhiên $1$ sinh viên. Tính xác suất để sinh viên được chọn **chỉ học thêm Tin học mà không học thêm Ngoại ngữ**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $A$ là biến cố học Ngoại ngữ ($P(A) = 0{,}40$) và $B$ là biến cố học Tin học ($P(B) = 0{,}55$).
- Tỷ lệ không học môn nào là $P(\bar{A}\bar{B}) = 0{,}30 \Rightarrow$ tỷ lệ học ít nhất $1$ môn là:
  $$P(A \cup B) = 1 - 0{,}30 = 0{,}70$$
- Tìm xác suất học cả hai môn:
  $$P(AB) = P(A) + P(B) - P(A \cup B) = 0{,}40 + 0{,}55 - 0{,}70 = 0{,}25$$
- Xác suất **chỉ học Tin học mà không học Ngoại ngữ** là:
  $$P(\bar{A}B) = P(B) - P(AB) = 0{,}55 - 0{,}25 = 0{,}3$$
- **Đáp số:** `0,3`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm giao sơ đồ Ven rồi chọn $2$ học sinh)
Một câu lạc bộ có $25$ thành viên, trong đó có $16$ bạn biết chơi cầu lông, $13$ bạn biết chơi cờ vua và $5$ bạn **không biết chơi môn nào**. Chọn ngẫu nhiên đồng thời $2$ bạn trong câu lạc bộ. Tính xác suất để cả $2$ bạn được chọn đều **biết chơi cả hai môn** cầu lông và cờ vua.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Số thành viên biết chơi ít nhất $1$ trong $2$ môn là: $n(A \cup B) = 25 - 5 = 20$.
- Số thành viên biết chơi **cả hai môn** là:
  $$n(AB) = n(A) + n(B) - n(A \cup B) = 16 + 13 - 20 = 9\text{ (bạn)}$$
- Không gian mẫu khi chọn $2$ bạn từ $25$ bạn: $n(\Omega) = C_{25}^2 = 300$.
- Số cách chọn $2$ bạn đều nằm trong nhóm $9$ bạn biết cả hai môn: $C_9^2 = 36$.
- Xác suất cần tìm:
  $$P = \frac{36}{300} = 0{,}12$$
- **Đáp số:** `0,12`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 29 – Dạng 03: Sơ đồ Ven & Biến cố phụ (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có trừ đủ 2 lần phần giao P(AB) cho biến cố "chỉ đọc đúng 1 loại" không, và ở Câu 3 có biến đổi đúng từ P(A̅B̅) sang P(A ∪ B) trước khi tìm P(AB) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, xác suất để sinh viên được chọn chỉ học đúng 1 trong 2 môn Ngoại ngữ hoặc Tin học bằng bao nhiêu?
```

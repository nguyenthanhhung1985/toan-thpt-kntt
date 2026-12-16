# 🔹 Bài 29 (Lớp 11) – Dạng 04: Bài toán thực tế & Công thức cộng mở rộng $3$ biến cố

> **Mục tiêu:** Giải quyết gọn gàng nhóm bài toán thực tế về khảo sát lớp học, thi tuyển sinh (`Bài 8.6, 8.7` SGK) và làm chủ **công thức cộng mở rộng cho $3$ biến cố** $A \cup B \cup C$ trong bài toán chia hết và khảo sát câu lạc bộ.

---

## 1. Bảng công thức cộng mở rộng cho $3$ biến cố $A, B, C$

$$P(A \cup B \cup C) = P(A) + P(B) + P(C) - P(AB) - P(BC) - P(CA) + P(ABC)$$

| Dạng bài | Mẹo nhớ dấu `+ / -` không bao giờ nhầm | Lưu ý thực tế |
|---|---|---|
| **Hợp $3$ biến cố $A \cup B \cup C$** | **Cộng lẻ, trừ chẵn:** $(+1\text{ vòng}) - (\text{giao } 2) + (\text{giao } 3)$. | Nếu $3$ biến cố đôi một xung khắc thì $P(A \cup B \cup C) = P(A)+P(B)+P(C)$. |
| **Bài toán chia hết cho $2, 3$ hoặc $5$** | Giao $2$ lấy $\text{BCNN}$ ($6, 10, 15$); giao $3$ lấy $\text{BCNN}(2,3,5) = 30$. | Nhớ cộng lại $+n(ABC)$ ở bước cuối vì phần tử chia hết cho $30$ đã bị trừ hết ở bước giao $2$! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Ở công thức $3$ biến cố, viết nhầm dấu cuối thành $-P(ABC)$** thay vì **$+P(ABC)$**: Mỗi phần tử thuộc cả $A, B, C$ được cộng $3$ lần ($P(A)+P(B)+P(C)$), bị trừ $3$ lần ($-P(AB)-P(BC)-P(CA)$) nên bằng $0$ $\rightarrow$ bắt buộc phải **cộng lại $1$ lần** $+P(ABC)$!
2. **Đọc nhầm câu hỏi "không đạt môn nào" với "trượt ít nhất $1$ môn":**
   - Trượt cả $2$ môn $= 1 - P(\text{đậu ít nhất 1 môn})$.
   - Trượt ít nhất $1$ môn $= 1 - P(\text{đậu cả 2 môn})$.
3. **Khi tìm số phần tử giao $3$ tập hợp ($n(ABC)$):** Chuyển vế sai dấu từ $n(A \cup B \cup C) = \dots + n(ABC)$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Khảo sát lớp 11A — Bài 8.6 SGK)
Lớp 11A có $40$ học sinh. Kết quả khảo sát sở thích cho thấy có $28$ bạn thích nghe nhạc, $24$ bạn thích đọc sách và chỉ có $2$ bạn không thích cả hai hoạt động này. Chọn ngẫu nhiên $1$ học sinh lớp 11A. Tính xác suất để học sinh được chọn thích **cả nghe nhạc và đọc sách** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Số học sinh thích ít nhất $1$ trong $2$ hoạt động là: $40 - 2 = 38$ (bạn).
- Gọi $A$ là biến cố thích nghe nhạc ($n(A) = 28$), $B$ là biến cố thích đọc sách ($n(B) = 24$).
- Số học sinh thích cả nghe nhạc và đọc sách là:
  $$n(AB) = n(A) + n(B) - n(A \cup B) = 28 + 24 - 38 = 14\text{ (bạn)}$$
- Xác suất cần tìm: $P(AB) = \dfrac{14}{40} = 0{,}35$.
- **Đáp số:** `0,35`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Thống kê thi tuyển sinh)
Một kỳ thi đánh giá gồm hai môn Toán và Tiếng Anh. Thống kê cho thấy $82\%$ thí sinh đạt điểm chuẩn môn Toán, $74\%$ thí sinh đạt điểm chuẩn môn Tiếng Anh, và $65\%$ thí sinh đạt điểm chuẩn **cả hai môn**. Chọn ngẫu nhiên $1$ thí sinh tham gia kỳ thi. Tính xác suất để thí sinh đó **không đạt chuẩn môn nào** (trượt cả hai môn).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Gọi $A, B$ lần lượt là biến cố thí sinh đạt chuẩn môn Toán và Tiếng Anh: $P(A) = 0{,}82,\; P(B) = 0{,}74,\; P(AB) = 0{,}65$.
- Xác suất thí sinh đạt chuẩn **ít nhất $1$ môn** là:
  $$P(A \cup B) = 0{,}82 + 0{,}74 - 0{,}65 = 0{,}91$$
- Xác suất thí sinh **không đạt chuẩn môn nào** là:
  $$P(\bar{A}\bar{B}) = 1 - P(A \cup B) = 1 - 0{,}91 = 0{,}09$$
- **Đáp số:** `0,09`

</details>

---

### 🟠 Câu 3 (Mức 3 — Công thức cộng $3$ biến cố: Chia hết cho $2, 3$ hoặc $5$)
Chọn ngẫu nhiên một số tự nhiên từ $1$ đến $100$. Tính xác suất để số được chọn **chia hết cho ít nhất một trong ba số $2,\; 3$ hoặc $5$** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $A, B, C$ lần lượt là biến cố chọn được số chia hết cho $2$, cho $3$, cho $5$ trong $\{1; \dots; 100\}$:
  + $n(A) = \lfloor 100/2 \rfloor = 50$;\quad $n(B) = \lfloor 100/3 \rfloor = 33$;\quad $n(C) = \lfloor 100/5 \rfloor = 20$.
  + $n(AB) = \lfloor 100/6 \rfloor = 16$;\quad $n(BC) = \lfloor 100/15 \rfloor = 6$;\quad $n(CA) = \lfloor 100/10 \rfloor = 10$.
  + $n(ABC) = \lfloor 100/30 \rfloor = 3$ (các số $\{30; 60; 90\}$ chia hết cho cả $2, 3$ và $5$).
- Áp dụng công thức cộng mở rộng cho $3$ biến cố:
  $$n(A \cup B \cup C) = 50 + 33 + 20 - 16 - 6 - 10 + 3 = 74$$
- Xác suất cần tìm: $P(A \cup B \cup C) = \dfrac{74}{100} = 0{,}74$.
- **Đáp số:** `0,74` *(Bẫy: trừ nhầm $3$ ở bước cuối ra `0,68`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm giao $3$ câu lạc bộ bằng công thức cộng $3$ biến cố)
Một trường THPT khảo sát $100$ học sinh về việc tham gia $3$ câu lạc bộ: Thể thao ($A$), Âm nhạc ($B$) và Tin học ($C$). Biết rằng mọi học sinh đều tham gia ít nhất $1$ câu lạc bộ; có $50$ bạn tham gia Thể thao, $45$ bạn tham gia Âm nhạc và $40$ bạn tham gia Tin học. Ngoài ra có $15$ bạn tham gia cả Thể thao và Âm nhạc, $12$ bạn tham gia cả Âm nhạc và Tin học, $10$ bạn tham gia cả Thể thao và Tin học. Chọn ngẫu nhiên $1$ học sinh trong $100$ bạn đó. Tính xác suất để học sinh được chọn **tham gia cả $3$ câu lạc bộ**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì mọi học sinh đều tham gia ít nhất $1$ câu lạc bộ nên $n(A \cup B \cup C) = 100$.
- Áp dụng công thức bao hàm – loại trừ cho $3$ tập hợp:
  $$n(A \cup B \cup C) = n(A) + n(B) + n(C) - n(AB) - n(BC) - n(CA) + n(ABC)$$
- Thay số:
  $$100 = 50 + 45 + 40 - 15 - 12 - 10 + n(ABC) \Leftrightarrow 100 = 98 + n(ABC) \Leftrightarrow n(ABC) = 2$$
- Xác suất chọn được học sinh tham gia cả $3$ câu lạc bộ là:
  $$P(ABC) = \frac{2}{100} = 0{,}02$$
- **Đáp số:** `0,02`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 29 – Dạng 04: Thực tế & Công thức cộng 3 biến cố (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3, 4 tôi có nhớ cộng lại phần giao ba +P(ABC) thay vì trừ đi không, và ở Câu 2 có phân biệt đúng "trượt cả hai môn" với "trượt ít nhất một môn" không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, có bao nhiêu học sinh chỉ tham gia duy nhất 1 câu lạc bộ Thể thao?
```

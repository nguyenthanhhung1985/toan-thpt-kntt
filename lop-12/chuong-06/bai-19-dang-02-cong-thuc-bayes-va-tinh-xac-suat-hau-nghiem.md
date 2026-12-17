# 🔹 Bài 19 (Lớp 12) – Dạng 02: Công thức Bayes & Tính xác suất hậu nghiệm

> **Mục tiêu:** Thành thạo sử dụng **công thức Bayes** để "truy ngược nguyên nhân" $P(A \mid B)$ khi đã quan sát thấy kết quả $B$ xảy ra, giải chuẩn xác cho cả hệ $2$ biến cố lẫn hệ $3$ biến cố ($H_1, H_2, H_3$) và bài toán thi trắc nghiệm.

---

## 1. Bảng công thức chuẩn Công thức Bayes

| Mô hình | Công thức Bayes chuẩn | Quy tắc nhớ siêu nhanh |
|---|---|---|
| **Hệ $2$ biến cố $A, \bar{A}$** | $$P(A \mid B) = \frac{P(A)\cdot P(B \mid A)}{P(B)} = \frac{P(A)\cdot P(B \mid A)}{P(A)P(B \mid A) + P(\bar{A})P(B \mid \bar{A})}$$ | **Xác suất nhánh cần tìm** chia cho **Tổng xác suất tất cả các nhánh dẫn đến $B$**! |
| **Hệ đầy đủ $H_1, H_2, H_3$** | $$P(H_k \mid B) = \frac{P(H_k)\cdot P(B \mid H_k)}{P(H_1)P(B \mid H_1) + P(H_2)P(B \mid H_2) + P(H_3)P(B \mid H_3)}$$ | Tử số luôn là **một trong các số hạng** ở mẫu số! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm lẫn chiều $P(A \mid B)$ với $P(B \mid A)$:** Đề đã cho biết *$B$ đã xảy ra*, hỏi khả năng nguyên nhân *$A$* $\Rightarrow$ phải tìm **$P(A \mid B)$** (lấy nhánh $A \cap B$ chia cho toàn phần $P(B)$!).
2. **Không đổi dữ kiện phủ định ở một nhánh trong mẫu số:** Ví dụ cho *"tỷ lệ thi đỗ của nhóm chăm chỉ là $90\%$"*, nhưng lại cho *"tỷ lệ thi **trượt** của nhóm không chăm chỉ là $70\%$"* $\rightarrow$ phải đổi $P(\text{Đỗ} \mid \text{Không chăm}) = 1 - 0{,}7 = \mathbf{0{,}3}$!
3. **Tính nhầm $P(A \mid B) = \dfrac{P(B \mid A)}{P(B \mid A) + P(B \mid \bar{A})}$:** Sai! Quên nhân trọng số gốc $P(A)$ và $P(\bar{A})$ vào từng nhánh!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Truy ngược phân xưởng sản xuất phế phẩm — Bài 6.7b SGK)
Một xưởng có hai máy I và II cùng sản xuất một loại ốc vít. Máy I sản xuất $60\%$ sản lượng với tỷ lệ lỗi $1\%$; máy II sản xuất $40\%$ sản lượng với tỷ lệ lỗi $6\%$. Chọn ngẫu nhiên $1$ chiếc ốc vít của xưởng thì thấy nó **bị lỗi**. Tính xác suất để chiếc ốc vít bị lỗi đó là do **máy II** sản xuất.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Gọi $H_1, H_2$ lần lượt là biến cố ốc vít do máy I, máy II sản xuất ($P(H_1) = 0{,}6,\; P(H_2) = 0{,}4$).
- Gọi $L$ là biến cố ốc vít bị lỗi: $P(L \mid H_1) = 0{,}01$, $P(L \mid H_2) = 0{,}06$.
- Xác suất toàn phần của $L$:
  $$P(L) = 0{,}6 \cdot 0{,}01 + 0{,}4 \cdot 0{,}06 = 0{,}006 + 0{,}024 = 0{,}03$$
- Áp dụng công thức Bayes:
  $$P(H_2 \mid L) = \frac{P(H_2)\cdot P(L \mid H_2)}{P(L)} = \frac{0{,}024}{0{,}03} = 0{,}8$$
- **Đáp số:** `0,8`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy dữ kiện phủ định ở nhánh thứ hai)
Tại một trường đại học, có $70\%$ sinh viên ôn tập chăm chỉ ($A$) và $30\%$ sinh viên không ôn tập chăm chỉ ($\bar{A}$). Tỷ lệ thi đỗ ($D$) của nhóm ôn tập chăm chỉ là $90\%$, còn tỷ lệ **thi trượt** ($\bar{D}$) của nhóm không ôn tập chăm chỉ là $70\%$. Chọn ngẫu nhiên $1$ sinh viên và biết rằng bạn đó **đã thi đỗ**. Tính xác suất để bạn đó thuộc nhóm **ôn tập chăm chỉ** (tức $P(A \mid D)$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Từ đề bài: $P(A) = 0{,}7,\; P(\bar{A}) = 0{,}3$;\quad $P(D \mid A) = 0{,}9$.
- **Chú ý bẫy:** Đề cho tỷ lệ *thi trượt* của nhóm $\bar{A}$ là $P(\bar{D} \mid \bar{A}) = 0{,}7$, nên tỷ lệ **thi đỗ** của nhóm này là:
  $$P(D \mid \bar{A}) = 1 - 0{,}7 = 0{,}3$$
- Tính xác suất toàn phần để một sinh viên thi đỗ:
  $$P(D) = 0{,}7 \cdot 0{,}9 + 0{,}3 \cdot 0{,}3 = 0{,}63 + 0{,}09 = 0{,}72$$
- Áp dụng công thức Bayes:
  $$P(A \mid D) = \frac{0{,}7 \cdot 0{,}9}{0{,}72} = \frac{0{,}63}{0{,}72} = \frac{7}{8} = 0{,}875$$
- **Đáp số:** `0,875` *(Bẫy: quên lấy $1 - 0{,}7 = 0{,}3$ cho nhánh $\bar{A}$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Công thức Bayes cho hệ đầy đủ $3$ nhóm rủi ro)
Một công ty bảo hiểm phân chia tài xế thành $3$ nhóm rủi ro: Thấp ($40\%$ số tài xế, xác suất gây tai nạn trong năm là $0{,}02$), Trung bình ($40\%$ số tài xế, xác suất gây tai nạn là $0{,}03$) và Cao ($20\%$ số tài xế, xác suất gây tai nạn là $0{,}15$). Giả sử một tài xế vừa gây tai nạn trong năm. Tính xác suất để tài xế đó thuộc nhóm rủi ro **Cao**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $H_1, H_2, H_3$ lần lượt là biến cố tài xế thuộc nhóm Thấp, Trung bình, Cao ($0{,}4;\; 0{,}4;\; 0{,}2$).
- Gọi $T$ là biến cố tài xế gây tai nạn trong năm. Tính $P(T)$ theo công thức xác suất toàn phần:
  $$P(T) = 0{,}4\cdot 0{,}02 + 0{,}4\cdot 0{,}03 + 0{,}2\cdot 0{,}15 = 0{,}008 + 0{,}012 + 0{,}030 = 0{,}05$$
- Áp dụng công thức Bayes tìm xác suất thuộc nhóm Cao ($H_3$):
  $$P(H_3 \mid T) = \frac{0{,}2\cdot 0{,}15}{0{,}05} = \frac{0{,}03}{0{,}05} = 0{,}6$$
- **Đáp số:** `0,6`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Xác suất thực sự biết làm bài khi trả lời đúng câu trắc nghiệm)
Đối với một câu hỏi trắc nghiệm khó có $4$ lựa chọn (chỉ có $1$ đáp án đúng), tỷ lệ thí sinh **thực sự biết chắc chắn đáp án đúng** là $20\%$; những thí sinh còn lại ($80\%$) phải **khoanh bừa ngẫu nhiên** $1$ trong $4$ lựa chọn. Chọn ngẫu nhiên $1$ bài thi thì thấy thí sinh đó trả lời **đúng** câu hỏi này. Tính xác suất để thí sinh đó **thực sự biết cách làm** câu hỏi này (không phải khoanh bừa ăn may).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $A$ là biến cố thí sinh thực sự biết câu trả lời ($P(A) = 0{,}2 \Rightarrow P(\bar{A}) = 0{,}8$).
- Gọi $B$ là biến cố thí sinh trả lời đúng câu hỏi:
  + Nếu biết chắc chắn: $P(B \mid A) = 1$.
  + Nếu khoanh bừa $1$ trong $4$ đáp án: $P(B \mid \bar{A}) = \dfrac{1}{4} = 0{,}25$.
- Xác suất toàn phần trả lời đúng là:
  $$P(B) = 0{,}2 \cdot 1 + 0{,}8 \cdot 0{,}25 = 0{,}2 + 0{,}2 = 0{,}4$$
- Áp dụng công thức Bayes:
  $$P(A \mid B) = \frac{0{,}2 \cdot 1}{0{,}4} = \frac{0{,}2}{0{,}4} = 0{,}5$$
- *(Nhận xét thực tế: Với câu hỏi khó mà chỉ $20\%$ biết làm, một nửa số người trả lời đúng là do khoanh bừa trúng!).*
- **Đáp số:** `0,5`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 19 – Dạng 02: Công thức Bayes (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có đổi đúng 70% trượt thành 30% đỗ ở nhánh không chăm chỉ không, và ở Câu 4 có tính đúng xác suất khoanh bừa trúng 0,25 cho 80% thí sinh còn lại không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1, nếu máy I và máy II có cùng tỷ lệ lỗi bằng nhau là 2% thì xác suất để một chiếc ốc vít bị lỗi là do máy II sản xuất bằng bao nhiêu?
```

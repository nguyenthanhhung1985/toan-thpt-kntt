# 🔹 Bài 28 (Lớp 11) – Dạng 04: Quy tắc nhân xác suất biến cố độc lập & Bài toán thực tế

> **Mục tiêu:** Vận dụng quy tắc nhân $P(AB) = P(A)\cdot P(B)$ cùng tính chất biến cố đối vẫn giữ nguyên tính độc lập để giải các bài toán thực tế (xạ thủ bắn bia, hệ thống máy chủ dự phòng, tìm số lần thử ít nhất để xác suất vượt ngưỡng).

---

## 1. Bảng công thức chuẩn cho Hai biến cố độc lập $A, B$

| Mệnh đề cần tính xác suất | Công thức chuẩn | Mẹo tránh sai sót |
|---|---|---|
| Cả $A$ và $B$ cùng xảy ra | $P(AB) = P(A) \cdot P(B)$ | Dùng khi $A, B$ **độc lập**. |
| Cả $A$ và $B$ đều **không** xảy ra | $P(\bar{A}\bar{B}) = \big(1 - P(A)\big)\cdot \big(1 - P(B)\big)$ | Vì $A, B$ độc lập $\Rightarrow \bar{A}, \bar{B}$ **cũng độc lập**! |
| Có **ít nhất một** trong hai xảy ra | $P(A \cup B) = 1 - P(\bar{A}\bar{B})$ | **Tuyệt đối KHÔNG** cộng thẳng $P(A) + P(B)$! |
| Có **đúng một** biến cố xảy ra | $P(A\bar{B}) + P(\bar{A}B) = P(A)P(\bar{B}) + P(\bar{A})P(B)$ | Hai trường hợp $(A\text{ đạt}, B\text{ trượt})$ và $(A\text{ trượt}, B\text{ đạt})$ xung khắc nhau. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Cộng thẳng $P(A) + P(B)$ khi tính xác suất "có ít nhất một người trúng":** Ví dụ $0{,}7 + 0{,}8 = 1{,}5 > 1$ là vô lý! Phải lấy $1 - P(\bar{A})P(\bar{B})$ (hoặc công thức cộng $P(A) + P(B) - P(A)P(B)$).
2. **Tính thiếu $1$ trường hợp ở bài toán "chỉ có đúng $1$ máy hoạt động tốt":** Phải cộng cả hai nhánh: *(Máy 1 tốt $\cdot$ Máy 2 hỏng) $+$ (Máy 1 hỏng $\cdot$ Máy 2 tốt)*.
3. **Ở bài toán tìm số lần thử $n$ để xác suất $> 99\%$:** Quên đổi chiều bất phương trình khi lấy $\log_{0{,}4}$ (vì cơ số $0{,}4 < 1$), hoặc làm tròn xuống thay vì làm tròn lên số nguyên.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Hai xạ thủ cùng bắn trượt)
Hai xạ thủ $A$ và $B$ độc lập với nhau cùng bắn vào một mục tiêu (mỗi người bắn $1$ viên). Xác suất bắn trúng mục tiêu của $A$ và $B$ lần lượt là $0{,}7$ và $0{,}8$. Tính xác suất để **cả hai người đều bắn trượt** mục tiêu.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Xác suất bắn trượt của từng người:
  + $P(\bar{A}) = 1 - 0{,}7 = 0{,}3$.
  + $P(\bar{B}) = 1 - 0{,}8 = 0{,}2$.
- Vì $A$ và $B$ độc lập nên $\bar{A}$ và $\bar{B}$ cũng độc lập với nhau.
- Xác suất cả hai người cùng bắn trượt là:
  $$P(\bar{A}\bar{B}) = P(\bar{A}) \cdot P(\bar{B}) = 0{,}3 \cdot 0{,}2 = 0{,}06$$
- **Đáp số:** `0,06`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Ít nhất một người bắn trúng)
Với cùng số liệu của hai xạ thủ độc lập ở Câu 1 ($P(A) = 0{,}7$ và $P(B) = 0{,}8$), tính xác suất để mục tiêu **bị bắn trúng** (tức là có ít nhất một người bắn trúng).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Biến cố đối của *"Mục tiêu bị bắn trúng"* là *"Cả hai người đều bắn trượt"* ($\bar{A}\bar{B}$).
- Theo Câu 1: $P(\bar{A}\bar{B}) = 0{,}3 \cdot 0{,}2 = 0{,}06$.
- Suy ra xác suất mục tiêu bị bắn trúng là:
  $$P(A \cup B) = 1 - P(\bar{A}\bar{B}) = 1 - 0{,}06 = 0{,}94$$
  *(Hoặc dùng công thức cộng: $0{,}7 + 0{,}8 - 0{,}7\cdot 0{,}8 = 1{,}5 - 0{,}56 = 0{,}94$).*
- **Đáp số:** `0,94` *(Bẫy: nhân thẳng $0{,}7 \cdot 0{,}8 = 0{,}56$ — đó chỉ là xác suất CẢ HAI cùng trúng).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Hệ thống hai máy chủ dự phòng)
Một hệ thống máy tính dự phòng gồm hai máy chủ $M_1$ và $M_2$ hoạt động độc lập với nhau. Trong một ngày làm việc, xác suất bị lỗi của $M_1$ là $0{,}15$ và của $M_2$ là $0{,}2$. Tính xác suất để trong ngày đó hệ thống **chỉ có đúng $1$ máy hoạt động bình thường** (tức $1$ máy bình thường và $1$ máy bị lỗi).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $E_1, E_2$ lần lượt là biến cố máy $M_1, M_2$ hoạt động bình thường:
  + $P(E_1) = 1 - 0{,}15 = 0{,}85$; $P(\bar{E_1}) = 0{,}15$.
  + $P(E_2) = 1 - 0{,}2 = 0{,}8$; $P(\bar{E_2}) = 0{,}2$.
- Biến cố *"Chỉ có đúng $1$ máy hoạt động bình thường"* gồm $2$ trường hợp xung khắc:
  + $M_1$ bình thường và $M_2$ lỗi: $P(E_1\bar{E_2}) = 0{,}85 \cdot 0{,}2 = 0{,}17$.
  + $M_1$ lỗi và $M_2$ bình thường: $P(\bar{E_1}E_2) = 0{,}15 \cdot 0{,}8 = 0{,}12$.
- Tổng xác suất cần tìm: $0{,}17 + 0{,}12 = 0{,}29$.
- **Đáp số:** `0,29`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Kết hợp Lôgarit tìm số lần bắn ít nhất)
Một xạ thủ bắn nhiều lần độc lập vào bia, xác suất bắn trúng ở mỗi phát là $0{,}6$. Hỏi xạ thủ cần bắn ít nhất bao nhiêu phát để xác suất có **ít nhất $1$ phát trúng bia** lớn hơn $99\%$ (tức lớn hơn $0{,}99$)?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $n$ là số phát bắn ($n \in \mathbb{Z}^+$). Xác suất bắn trượt ở mỗi phát là $1 - 0{,}6 = 0{,}4$.
- Do các phát bắn độc lập nên xác suất cả $n$ phát đều trượt là $(0{,}4)^n$.
- Xác suất có ít nhất $1$ phát trúng bia là $1 - (0{,}4)^n$. Theo giả thiết:
  $$1 - (0{,}4)^n > 0{,}99 \Leftrightarrow (0{,}4)^n < 0{,}01$$
- Vì cơ số $0 < 0{,}4 < 1$ nên khi lấy $\log_{0{,}4}$ hai vế phải **đổi chiều** bất phương trình:
  $$n > \log_{0{,}4}(0{,}01) \approx 5{,}026$$
- Vậy xạ thủ cần bắn ít nhất $n = 6$ phát *(kiểm tra: với $n = 5$ chỉ đạt $1 - 0{,}4^5 = 0{,}98976 < 0{,}99$; với $n = 6$ đạt $1 - 0{,}4^6 \approx 0{,}9959 > 0{,}99$)*.
- **Đáp số:** `6`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 28 – Dạng 04: Xác suất biến cố độc lập & Thực tế (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có tính đủ cả 2 trường hợp xung khắc không, và ở Câu 4 có đổi đúng chiều bất phương trình khi lấy lôgarit cơ số 0,4 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, xác suất để hệ thống máy chủ duy trì được hoạt động (tức ít nhất 1 trong 2 máy chạy bình thường) bằng bao nhiêu?
```

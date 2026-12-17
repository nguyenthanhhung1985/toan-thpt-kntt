# 🔹 Bài 18 (Lớp 12) – Dạng 02: Công thức $P(A \mid B) = \dfrac{P(AB)}{P(B)}$, Biến cố đối & Sơ đồ Ven

> **Mục tiêu:** Sử dụng thành thạo công thức định nghĩa $P(A \mid B) = \dfrac{P(AB)}{P(B)}$, công thức biến cố đối có điều kiện **$P(\bar{A} \mid B) = 1 - P(A \mid B)$**, kết hợp công thức cộng để tính $P(A \mid \bar{B})$ và tìm $P(A \cup B)$ từ hai xác suất điều kiện.

---

## 1. Bảng công thức chuẩn Xác suất có điều kiện

| Công thức | Biểu thức chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Định nghĩa $P(A \mid B)$** ($P(B) > 0$) | $$P(A \mid B) = \frac{P(AB)}{P(B)}$$ | Biến cố nào là **điều kiện** (sau dấu `|`) thì xác suất của nó nằm ở **mẫu số**! |
| **Biến cố đối có điều kiện** | **$P(\bar{A} \mid B) = 1 - P(A \mid B)$** | Lấy $1$ trừ đi khi **cùng điều kiện $B$**; **KHÔNG** có công thức $P(A \mid \bar{B}) = 1 - P(A \mid B)$! |
| **Khi điều kiện là $\bar{B}$** | $$P(A \mid \bar{B}) = \frac{P(A\bar{B})}{P(\bar{B})} = \frac{P(A) - P(AB)}{1 - P(B)}$$ | Dùng sơ đồ Ven $n(A\bar{B}) = n(A) - n(AB)$ cực kỳ dễ hiểu! |
| **Tính chất độc lập** | $A, B$ độc lập $\Leftrightarrow P(A \mid B) = P(A)$ | Khi độc lập, biết $B$ xảy ra không làm thay đổi xác suất của $A$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm $P(A \mid \bar{B}) = 1 - P(A \mid B)$:** Sai hoàn toàn! Chỉ có thể lấy $1$ trừ đi khi phủ định biến cố đứng **TRƯỚC** dấu `|`, tức $P(\bar{A} \mid B) = 1 - P(A \mid B)$.
2. **Quên tìm $P(AB) = P(A) + P(B) - P(A \cup B)$** trước khi thế vào $P(A \mid B)$ khi đề chỉ cho $P(A \cup B)$.
3. **Đặt nhầm mẫu số $P(A)$ thay cho $P(B)$** khi tính $P(A \mid B)$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Áp dụng công thức & Biến cố đối $P(\bar{A} \mid B)$)
Cho hai biến cố $A$ và $B$ thỏa mãn $P(A) = 0{,}6$, $P(B) = 0{,}5$ và $P(AB) = 0{,}35$. Tính xác suất có điều kiện $P(\bar{A} \mid B)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính $P(A \mid B)$ bằng công thức định nghĩa:
  $$P(A \mid B) = \frac{P(AB)}{P(B)} = \frac{0{,}35}{0{,}5} = 0{,}7$$
- Sử dụng công thức biến cố đối cùng điều kiện $B$:
  $$P(\bar{A} \mid B) = 1 - P(A \mid B) = 1 - 0{,}7 = 0{,}3$$
- *(Cách khác: $P(\bar{A}B) = P(B) - P(AB) = 0{,}5 - 0{,}35 = 0{,}15 \Rightarrow P(\bar{A} \mid B) = \dfrac{0{,}15}{0{,}5} = 0{,}3$).*
- **Đáp số:** `0,3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Kết hợp Công thức cộng để tìm $P(A \mid B)$)
Trong một đợt khảo sát người dùng điện thoại: có $70\%$ người dùng lướt mạng xã hội ($A$), $50\%$ người dùng đọc tin tức ($B$), và $80\%$ người dùng thực hiện ít nhất một trong hai hoạt động trên ($A \cup B$). Chọn ngẫu nhiên $1$ người trong số đó. Biết người được chọn **có đọc tin tức** ($B$), tính xác suất để người đó **có lướt mạng xã hội** (tức $P(A \mid B)$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tìm xác suất giao $P(AB)$ bằng công thức cộng xác suất:
  $$P(AB) = P(A) + P(B) - P(A \cup B) = 0{,}7 + 0{,}5 - 0{,}8 = 0{,}4$$
- Áp dụng công thức xác suất có điều kiện:
  $$P(A \mid B) = \frac{P(AB)}{P(B)} = \frac{0{,}4}{0{,}5} = 0{,}8$$
- **Đáp số:** `0,8`

</details>

---

### 🟠 Câu 3 (Mức 3 — Gài bẫy điều kiện biến cố đối $\bar{B}$: Tính $P(A \mid \bar{B})$)
Một nhóm có $50$ sinh viên, trong đó có $30$ sinh viên biết bơi ($B$) và $24$ sinh viên biết lái xe ($A$). Biết có $15$ sinh viên biết cả bơi và lái xe. Chọn ngẫu nhiên $1$ sinh viên, biết rằng sinh viên đó **KHÔNG biết bơi** ($\bar{B}$). Tính xác suất để sinh viên đó **biết lái xe** (tức $P(A \mid \bar{B})$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Số sinh viên **không biết bơi** là $n(\bar{B}) = 50 - 30 = 20$.
- Số sinh viên **biết lái xe nhưng không biết bơi** là:
  $$n(A\bar{B}) = n(A) - n(AB) = 24 - 15 = 9$$
- Xác suất có điều kiện $P(A \mid \bar{B})$:
  $$P(A \mid \bar{B}) = \frac{n(A\bar{B})}{n(\bar{B})} = \frac{9}{20} = 0{,}45$$
- **Đáp số:** `0,45` *(Bẫy: tính $P(A \mid B) = \dfrac{15}{30} = 0{,}5$ rồi lấy $1 - 0{,}5 = 0{,}5$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Từ $P(A \mid B)$ và $P(B \mid A)$ tìm $P(A \cup B)$)
Cho hai biến cố $A$ và $B$ thỏa mãn $P(AB) = 0{,}15$, $P(A \mid B) = 0{,}5$ và $P(B \mid A) = 0{,}3$. Tính xác suất của biến cố hợp $P(A \cup B)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Từ hai công thức định nghĩa xác suất có điều kiện, rút ngược ra $P(B)$ và $P(A)$:
  + $P(A \mid B) = \dfrac{P(AB)}{P(B)} \Rightarrow P(B) = \dfrac{P(AB)}{P(A \mid B)} = \dfrac{0{,}15}{0{,}5} = 0{,}3$.
  + $P(B \mid A) = \dfrac{P(AB)}{P(A)} \Rightarrow P(A) = \dfrac{P(AB)}{P(B \mid A)} = \dfrac{0{,}15}{0{,}3} = 0{,}5$.
- Áp dụng công thức cộng xác suất:
  $$P(A \cup B) = P(A) + P(B) - P(AB) = 0{,}5 + 0{,}3 - 0{,}15 = 0{,}65$$
- **Đáp số:** `0,65`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 18 – Dạng 02: Công thức P(A|B) & Biến cố đối (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có tính đúng P(A | B̅) = n(AB̅)/n(B̅) thay vì lấy nhầm 1 - P(A | B) không, và ở Câu 4 có rút đúng P(A) và P(B) từ P(AB) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1, hai biến cố A và B có độc lập với nhau không và giải thích ngắn gọn vì sao?
```

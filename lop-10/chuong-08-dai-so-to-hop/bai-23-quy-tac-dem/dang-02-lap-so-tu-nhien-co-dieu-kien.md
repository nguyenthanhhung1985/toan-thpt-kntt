# 🔹 Bài 23 – Dạng 02: Lập số tự nhiên có điều kiện

> **Mục tiêu:** Thành thạo thứ tự ưu tiên chọn chữ số khắt khe nhất trước, biết chính xác khi nào **phải tách riêng chữ số `0`** ở hàng đơn vị, đếm số lớn hơn một mốc cho trước và lập số chia hết cho $3$.

---

## 1. Quy trình 3 bước chuẩn lập số tự nhiên $\overline{a_1 a_2 \dots a_k}$
- **Bước 1 (Đặt điều kiện cứng cho chữ số đầu tiên $a_1$):** Chữ số đứng đầu luôn phải **$a_1 \ne 0$**; đọc kỹ xem các chữ số có bắt buộc *"đôi một khác nhau"* hay *"có thể giống nhau"*.
- **Bước 2 (Ưu tiên chọn chữ số có điều kiện khắt khe nhất trước):**
  + **Số lẻ:** Chọn chữ số tận cùng trước ($a_k \in \{1; 3; 5; 7; 9\}$). Vì $a_k$ chắc chắn $\ne 0$ nên **KHÔNG cần tách trường hợp** cho số `0`!
  + **Số chẵn / Chia hết cho $5$ (khi tập nguồn CÓ chứa số `0` và chữ số đôi một khác nhau):** **BẮT BUỘC tách $2$ trường hợp**:
    - *Trường hợp 1:* Chữ số tận cùng **$= 0$** (lúc này $a_1$ không bị trùng với $0$).
    - *Trường hợp 2:* Chữ số tận cùng **$\ne 0$** (lúc này $a_1$ phải khác **cả `0` lẫn chữ số cuối**!).
  + **Số lớn hơn một mốc (ví dụ $> 3400$):** Chia trường hợp từ **hàng cao nhất sang hàng thấp hơn** ($a_1 > 3$, rồi $a_1 = 3$ kết hợp điều kiện cho $a_2$).
- **Bước 3 (Cộng tất cả trường hợp rời nhau):** Kiểm tra xem có trường hợp nào trùng lặp hay thiếu điều kiện khác nhau không rồi kết luận.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Không tách riêng trường hợp chữ số cuối bằng `0` khi lập số chẵn hoặc số chia hết cho $5$:** Nếu gộp chung số $0$ vào với $2, 4$ hoặc $5$, bạn không thể xác định được chữ số đầu tiên $a_1$ có bao nhiêu cách chọn!
2. **Quên bỏ chữ số `0` ở vị trí đầu tiên $a_1$, hoặc ngược lại quên trả chữ số `0` lại cho các vị trí ở giữa ($a_2, a_3$):** Các vị trí từ $a_2$ trở đi **được phép chọn số `0`**!
3. **Đếm thiếu hoặc trùng khi lập số chia hết cho $3$:** Quên phân chia tập chữ số thành $3$ nhóm dư theo modulo $3$ (chia $3$ dư $0$, dư $1$, dư $2$), và quên tách riêng bộ $3$ chữ số có chứa `0` với bộ không chứa `0` khi hoán vị!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Số lẻ)
Từ tập chữ số $A = \{0; 1; 2; 3; 4; 5; 6\}$, có thể lập được bao nhiêu số tự nhiên **lẻ** gồm $3$ chữ số đôi một khác nhau?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Gọi số cần lập là $\overline{abc}$ ($a \ne 0$, $a, b, c \in A$ đôi một khác nhau).
- Vì là số lẻ nên chữ số tận cùng $c \in \{1; 3; 5\}$ $\Rightarrow$ có $3$ cách chọn $c$ *(lưu ý $c$ luôn khác `0` nên không cần tách trường hợp)*.
- Chọn $a \in A \setminus \{0; c\}$: có $7 - 2 = 5$ cách chọn $a$.
- Chọn $b \in A \setminus \{a; c\}$ (được phép lấy số `0`): có $7 - 2 = 5$ cách chọn $b$.
- Theo quy tắc nhân, số các số lập được là: $3 \cdot 5 \cdot 5 = 75$.
- **Đáp số:** `75` *(Bẫy: quên không cho $b$ lấy lại số `0` sẽ tính nhầm thành $3 \cdot 5 \cdot 4 = 60$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy tách số `0` khi chia hết cho $5$)
Từ tập chữ số $A = \{0; 1; 2; 3; 4; 5\}$, có thể lập được bao nhiêu số tự nhiên gồm $4$ chữ số đôi một khác nhau và **chia hết cho $5$**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Gọi số cần lập là $\overline{abcd}$ ($a \ne 0$, $a, b, c, d \in A$ đôi một khác nhau). Để số chia hết cho $5$ thì $d \in \{0; 5\}$.
- Vì $A$ chứa `0`, ta **phải chia $2$ trường hợp** theo $d$:
  + **Trường hợp 1 ($d = 0$):**
    - Chọn $d = 0$: $1$ cách.
    - Chọn $a \in A \setminus \{0\}$: $5$ cách.
    - Chọn $b$ từ $4$ số còn lại, chọn $c$ từ $3$ số còn lại: có $4 \cdot 3$ cách.
    - Số lượng: $1 \cdot 5 \cdot 4 \cdot 3 = 60$ số.
  + **Trường hợp 2 ($d = 5$):**
    - Chọn $d = 5$: $1$ cách.
    - Chọn $a \in A \setminus \{0; 5\}$: chỉ còn **$4$ cách** (khác cả `0` và `5`).
    - Chọn $b$ từ $4$ số còn lại (lúc này được lấy `0`), chọn $c$ từ $3$ số còn lại: có $4 \cdot 3$ cách.
    - Số lượng: $1 \cdot 4 \cdot 4 \cdot 3 = 48$ số.
- Tổng cộng lập được $60 + 48 = 108$ số.
- **Đáp số:** `108` *(Bẫy: không tách trường hợp, tính gộp thành $2\cdot 5\cdot 4\cdot 3 = 120$ hoặc $2\cdot 4\cdot 4\cdot 3 = 96$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Lập mã số lớn hơn $3400$)
Từ tập các chữ số $\{1; 2; 3; 4; 5; 6\}$, có thể lập được bao nhiêu số tự nhiên gồm $4$ chữ số đôi một khác nhau sao cho số đó **lớn hơn $3\,400$**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi số cần lập là $\overline{abcd}$ ($a, b, c, d \in \{1; 2; 3; 4; 5; 6\}$ đôi một khác nhau). Để $\overline{abcd} > 3\,400$, ta chia $2$ trường hợp từ hàng nghìn trở xuống:
  + **Trường hợp 1 ($a \in \{4; 5; 6\}$):**
    - Chọn $a$: có $3$ cách.
    - Chọn lần lượt $b, c, d$ từ $5$ chữ số còn lại: có $5 \cdot 4 \cdot 3 = 60$ cách.
    - Số lượng: $3 \cdot 60 = 180$ số.
  + **Trường hợp 2 ($a = 3$):**
    - Để $\overline{3bcd} > 3\,400$ thì chữ số hàng trăm $b \ge 4$, mà $b \ne 3$ nên $b \in \{4; 5; 6\}$ (có $3$ cách; chú ý nếu $b = 4$ thì mọi cách chọn $c, d \in \{1; 2; 5; 6\}$ đều cho $\overline{34cd} \ge 3412 > 3400$).
    - Chọn $c, d$ từ $4$ chữ số còn lại: có $4 \cdot 3 = 12$ cách.
    - Số lượng: $1 \cdot 3 \cdot 12 = 36$ số.
- Tổng số lập được là $180 + 36 = 216$.
- **Đáp số:** `216`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Số có $3$ chữ số chia hết cho $3$)
Từ tập hợp $A = \{0; 1; 2; 3; 4; 5\}$, có thể lập được bao nhiêu số tự nhiên gồm $3$ chữ số đôi một khác nhau sao cho số đó **chia hết cho $3$**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Một số chia hết cho $3$ khi và chỉ khi tổng $3$ chữ số của nó chia hết cho $3$.
- Chia tập $A$ thành $3$ nhóm theo số dư khi chia cho $3$:
  + Nhóm chia hết cho $3$ (dư $0$): $A_0 = \{0; 3\}$.
  + Nhóm chia $3$ dư $1$: $A_1 = \{1; 4\}$.
  + Nhóm chia $3$ dư $2$: $A_2 = \{2; 5\}$.
- Để $3$ chữ số **khác nhau** có tổng chia hết cho $3$, ta không thể lấy cả $3$ số cùng một nhóm (vì mỗi nhóm chỉ có đúng $2$ phần tử), mà bắt buộc phải lấy **mỗi nhóm $1$ số** ($A_0, A_1, A_2$):
  + **Nhánh 1 (Chữ số lấy từ $A_0$ là `0`):**
    - Chọn $1$ số từ $A_1$ ($2$ cách) và $1$ số từ $A_2$ ($2$ cách) $\Rightarrow$ có $2 \cdot 2 = 4$ bộ ba chữ số chứa số `0`.
    - Với mỗi bộ có chứa `0`: hàng trăm $a$ có $2$ cách ($\ne 0$), hàng chục $b$ có $2$ cách, hàng đơn vị $c$ có $1$ cách $\Rightarrow$ lập được $2 \cdot 2 \cdot 1 = 4$ số.
    - Suy ra nhánh này tạo được $4 \cdot 4 = 16$ số.
  + **Nhánh 2 (Chữ số lấy từ $A_0$ là `3`, tức không có `0`):**
    - Chọn $1$ số từ $A_1$ ($2$ cách) và $1$ số từ $A_2$ ($2$ cách) $\Rightarrow$ có $4$ bộ ba chữ số không chứa `0`.
    - Với mỗi bộ không chứa `0`: có $3 \cdot 2 \cdot 1 = 6$ cách xếp thành số có $3$ chữ số.
    - Suy ra nhánh này tạo được $4 \cdot 6 = 24$ số.
- Tổng cộng lập được $16 + 24 = 40$ số.
- **Đáp số:** `40`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 23 – Dạng 02: Lập số tự nhiên có điều kiện (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhớ tách riêng trường hợp chữ số cuối bằng 0 khi lập số chẵn hoặc chia hết cho 5 không, có quên loại 0 khỏi chữ số đầu tiên nhưng giữ lại cho các chữ số giữa không, hay ở Câu 4 có tách đúng số bộ chứa số 0 và không chứa số 0 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán lập số tự nhiên chẵn gồm 4 chữ số khác nhau nhỏ hơn 4000 để tôi luyện tiếp.
```

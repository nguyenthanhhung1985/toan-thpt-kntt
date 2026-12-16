# 🔹 Bài 23 – Dạng 01: Quy tắc cộng, Quy tắc nhân & Sơ đồ mạng đường

> **Mục tiêu:** Phân biệt dứt khoát khi nào phải **cộng** (các phương án rời nhau, độc lập) và khi nào phải **nhân** (các công đoạn nối tiếp nhau), xử lý mượt bài toán đi lại nhiều tuyến, chọn đồ vật và đếm số ước nguyên dương.

---

## 1. Quy trình chọn đúng quy tắc đếm (3 bước chuẩn)
- **Bước 1 (Phân biệt "Phương án" hay "Công đoạn"):**
  + **Quy tắc cộng:** Một công việc được hoàn thành bởi **một trong các phương án** $A_1, A_2, \dots, A_k$ đôi một rời nhau (từ khóa: *"hoặc"*, *"trường hợp 1, trường hợp 2"*). Khi đó tổng số cách $= n_1 + n_2 + \dots + n_k$.
  + **Quy tắc nhân:** Một công việc phải thực hiện **liên tiếp qua các công đoạn** $B_1, B_2, \dots, B_m$ mới xong (từ khóa: *"và"*, *"lần lượt"*, *"rồi"*). Khi đó tổng số cách $= n_1 \cdot n_2 \cdot \dots \cdot n_m$.
- **Bước 2 (Phối hợp cả hai quy tắc trên sơ đồ hình cây / mạng lưới):**
  + Chia toàn bộ các tuyến đường đi thành các **tuyến rời nhau** (không đi vòng lặp quá 1 lần mỗi trạm).
  + Tính số cách trên từng tuyến bằng **quy tắc nhân**, rồi **cộng** kết quả của các tuyến lại.
- **Bước 3 (Ứng dụng đếm số ước nguyên dương của $N = p_1^{a_1}\cdot p_2^{a_2}\cdot p_3^{a_3}$):**
  + Mọi ước nguyên dương của $N$ có dạng $d = p_1^{x_1}\cdot p_2^{x_2}\cdot p_3^{x_3}$ với $0 \le x_i \le a_i$.
  + Đếm số cách chọn từng số mũ $x_1, x_2, x_3$ thỏa mãn điều kiện chia hết rồi **nhân** lại!

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm quy tắc cộng sang quy tắc nhân (và ngược lại):** Ví dụ chọn 2 quyển sách *khác môn* trong 3 môn Toán, Lí, Hóa phải chia thành 3 cặp *(Toán–Lí) hoặc (Toán–Hóa) hoặc (Lí–Hóa)* rồi cộng lại, không phải nhân cả 3 môn!
2. **Bỏ sót đường nối chéo trên sơ đồ mạng lưới:** Khi đi từ $A \to D$ có hai trạm trung gian $B, C$ nối với nhau, ngoài hai đường thẳng $A \to B \to D$ và $A \to C \to D$ còn có hai đường vòng $A \to B \to C \to D$ và $A \to C \to B \to D$.
3. **Quên số mũ $\ge 1$ khi đếm ước chia hết cho thừa số nguyên tố:** Để ước $2^x \cdot 3^y \cdot 5^z$ chia hết cho $6 = 2^1 \cdot 3^1$, thì $x \ge 1$ và $y \ge 1$ (bỏ $x = 0$ và $y = 0$), còn $z$ vẫn được phép nhận $z = 0$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Trên giá sách có $6$ quyển sách Toán khác nhau, $5$ quyển sách Vật lí khác nhau và $4$ quyển sách Hóa học khác nhau. Một học sinh muốn chọn **$2$ quyển sách thuộc hai môn khác nhau** để đọc cuối tuần. Hỏi học sinh đó có tất cả bao nhiêu cách chọn?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Để chọn được $2$ quyển sách khác môn, ta chia làm $3$ phương án rời nhau:
  + **Phương án 1 (1 Toán và 1 Vật lí):** Có $6 \cdot 5 = 30$ cách.
  + **Phương án 2 (1 Toán và 1 Hóa học):** Có $6 \cdot 4 = 24$ cách.
  + **Phương án 3 (1 Vật lí và 1 Hóa học):** Có $5 \cdot 4 = 20$ cách.
- Áp dụng quy tắc cộng, tổng số cách chọn là $30 + 24 + 20 = 74$.
- **Đáp số:** `74` *(Bẫy: nhân cả ba môn $6 \cdot 5 \cdot 4 = 120$ sẽ thành chọn $3$ quyển).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy lộ trình khứ hồi)
Từ thành phố $A$ đến thành phố $B$ có $4$ con đường khác nhau, từ $B$ đến $C$ có $3$ con đường khác nhau (không có đường đi thẳng giữa $A$ và $C$). Một người đi từ $A$ đến $C$ (qua $B$) rồi quay trở về $A$ (cũng qua $B$) sao cho trên cả hai chặng $C \to B$ và $B \to A$ lúc về, người đó đều **không đi lại con đường đã đi ở lượt đi**. Hỏi có tất cả bao nhiêu cách chọn lộ trình đi và về?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Quá trình đi và về gồm $4$ công đoạn liên tiếp:
  + Lượt đi $A \to B$: có $4$ cách chọn đường.
  + Lượt đi $B \to C$: có $3$ cách chọn đường.
  + Lượt về $C \to B$ (tránh đường đã đi ở chặng $B \to C$): còn $3 - 1 = 2$ cách.
  + Lượt về $B \to A$ (tránh đường đã đi ở chặng $A \to B$): còn $4 - 1 = 3$ cách.
- Áp dụng quy tắc nhân, tổng số lộ trình thỏa mãn là: $4 \cdot 3 \cdot 2 \cdot 3 = 72$.
- **Đáp số:** `72` *(Bẫy: lấy $12 \cdot 11 = 132$ là hiểu sai thành chỉ cần khác ít nhất 1 chặng).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Mạng lưới đường nối trạm trung gian)
Để đi từ trạm $A$ đến trạm $D$ có các con đường nối một chiều và hai chiều như sau:
- Từ $A$ đến $B$ có $3$ con đường; từ $B$ đến $D$ có $4$ con đường.
- Từ $A$ đến $C$ có $2$ con đường; từ $C$ đến $D$ có $5$ con đường.
- Giữa $B$ và $C$ có thêm $2$ con đường nối hai chiều qua lại.
Hỏi có tất cả bao nhiêu cách đi từ $A$ đến $D$ sao cho **mỗi trạm chỉ đi qua tối đa $1$ lần**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Liệt kê đầy đủ $4$ tuyến đường đi từ $A$ đến $D$ không lặp lại trạm nào:
  + Tuyến $A \to B \to D$: có $3 \cdot 4 = 12$ cách.
  + Tuyến $A \to C \to D$: có $2 \cdot 5 = 10$ cách.
  + Tuyến $A \to B \to C \to D$: có $3 \cdot 2 \cdot 5 = 30$ cách.
  + Tuyến $A \to C \to B \to D$: có $2 \cdot 2 \cdot 4 = 16$ cách.
- Theo quy tắc cộng, tổng số cách đi từ $A$ đến $D$ là: $12 + 10 + 30 + 16 = 68$.
- **Đáp số:** `68` *(Bẫy: bỏ sót hai tuyến đi qua đường nối giữa $B$ và $C$ chỉ tính $12 + 10 = 22$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Đếm số ước nguyên dương chia hết cho $6$)
Số nguyên dương $3\,600$ có bao nhiêu **ước nguyên dương chia hết cho $6$**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Phân tích $3\,600$ ra thừa số nguyên tố:
  $$3\,600 = 36 \cdot 100 = (2^2 \cdot 3^2) \cdot (2^2 \cdot 5^2) = 2^4 \cdot 3^2 \cdot 5^2$$
- Mọi ước nguyên dương $d$ của $3\,600$ đều có dạng $d = 2^x \cdot 3^y \cdot 5^z$ với $x \in \{0; 1; 2; 3; 4\}$, $y \in \{0; 1; 2\}$, $z \in \{0; 1; 2\}$.
- Để $d$ chia hết cho $6 = 2^1 \cdot 3^1$, ước $d$ phải chứa ít nhất một thừa số $2$ và một thừa số $3$, nghĩa là:
  + Chọn $x \in \{1; 2; 3; 4\}$: có $4$ cách.
  + Chọn $y \in \{1; 2\}$: có $2$ cách.
  + Chọn $z \in \{0; 1; 2\}$: có $3$ cách *(được phép chọn $z = 0$ vì không liên quan đến $6$)*.
- Áp dụng quy tắc nhân, số ước nguyên dương của $3\,600$ chia hết cho $6$ là: $4 \cdot 2 \cdot 3 = 24$.
- **Đáp số:** `24` *(Bẫy: chọn $z \in \{1; 2\}$ bỏ mất $z = 0$, hoặc cho $x, y$ lấy cả $0$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 23 – Dạng 01: Quy tắc cộng & Quy tắc nhân (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phân biệt đúng lúc nào chia trường hợp cộng và lúc nào nhân các công đoạn không, có đếm sót nhánh trung gian ở Câu 3 không, hay ở Câu 4 có phân tích đúng thừa số nguyên tố và chọn đúng miền số mũ không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán đếm ước nguyên dương lẻ hoặc chia hết cho 12 của một số mới để tôi luyện tiếp.
```

# 🔹 Bài 9 (Lớp 12) – Dạng 01: Khoảng biến thiên ($R$) & Bẫy nhóm có tần số bằng $0$

> **Mục tiêu:** Tính chính xác **khoảng biến thiên $R$** của mẫu số liệu ghép nhóm, đặc biệt biết **loại bỏ các nhóm ở hai đầu có tần số bằng $0$**, hiểu ý nghĩa của $R$ và sự nhạy cảm của $R$ trước các giá trị ngoại lệ.

---

## 1. Bảng công thức & Quy tắc chuẩn Khoảng biến thiên

Cho mẫu số liệu ghép nhóm gồm các nhóm $[a_1; a_2),\; [a_2; a_3),\; \dots,\; [a_k; a_{k+1})$ với $n_1 > 0$ và $n_k > 0$:

| Khái niệm | Công thức chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Khoảng biến thiên ($R$)** | **$R = a_{k+1} - a_1$** | Là hiệu giữa **đầu mút phải** của nhóm cuối cùng (có $n_k > 0$) và **đầu mút trái** của nhóm đầu tiên (có $n_1 > 0$). |
| **Đặc điểm của $R$** | $R_{\text{ghép nhóm}} \ge R_{\text{số liệu gốc}}$ | **Rất dễ bị sai lệch** nếu mẫu có $1$ giá trị cực lớn hoặc cực nhỏ (giá trị ngoại lệ). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Không để ý nhóm đầu hoặc nhóm cuối có tần số bằng $0$:** Nếu nhóm $[0; 10)$ và $[50; 60)$ đều có tần số $n = 0$, thì nhóm đầu tiên thực sự có số liệu là $[10; 20)$ và nhóm cuối thực sự là $[40; 50) \Rightarrow R = 50 - 10 = 40$ (chứ không phải $60 - 0 = 60$!).
2. **Lấy hiệu hai giá trị đại diện** của nhóm cuối và nhóm đầu: Sai! Phải lấy **hai đầu mút ngoài cùng** $a_{k+1} - a_1$, không lấy trung điểm!
3. **Nhầm lẫn mẫu có $R$ lớn hơn thì $50\%$ số liệu ở giữa cũng phân tán hơn:** $R$ chỉ nhìn vào $2$ đầu mút ngoài cùng, hoàn toàn bỏ qua sự tập trung ở giữa.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tính khoảng biến thiên $R$)
Thời gian chạy $100\text{ m}$ (tính bằng giây) của $30$ học sinh lớp 12A được thống kê trong bảng ghép nhóm sau:

| Nhóm thời gian (giây) | $[10; 15)$ | $[15; 20)$ | $[20; 25)$ | $[25; 30)$ | $[30; 35)$ |
|---|---|---|---|---|---|
| **Số học sinh** | $3$ | $8$ | $12$ | $5$ | $2$ |

Tính khoảng biến thiên $R$ của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Nhóm đầu tiên có tần số khác $0$ là $[10; 15)$ (đầu mút trái $a_1 = 10$).
- Nhóm cuối cùng có tần số khác $0$ là $[30; 35)$ (đầu mút phải $a_{k+1} = 35$).
- Khoảng biến thiên của mẫu số liệu ghép nhóm là:
  $$R = 35 - 10 = 25$$
- **Đáp số:** `25` *(Bẫy: lấy hiệu hai giá trị đại diện $32{,}5 - 12{,}5 = 20$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy nhóm ở hai đầu có tần số bằng $0$)
Khảo sát điểm thi thử (thang $60$) của một nhóm thí sinh thu được bảng ghép nhóm sau:

| Nhóm điểm | $[0; 10)$ | $[10; 20)$ | $[20; 30)$ | $[30; 40)$ | $[40; 50)$ | $[50; 60)$ |
|---|---|---|---|---|---|---|
| **Số thí sinh** | $0$ | $4$ | $10$ | $9$ | $5$ | $0$ |

Tính khoảng biến thiên $R$ của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Chú ý: Nhóm $[0; 10)$ và nhóm $[50; 60)$ đều có tần số bằng **$0$** (không có thí sinh nào!).
- Do đó:
  + Nhóm đầu tiên có tần số dương là $[10; 20) \Rightarrow$ đầu mút trái $a_1 = 10$.
  + Nhóm cuối cùng có tần số dương là $[40; 50) \Rightarrow$ đầu mút phải $a_{k+1} = 50$.
- Khoảng biến thiên của mẫu số liệu là:
  $$R = 50 - 10 = 40$$
- **Đáp số:** `40` *(Bẫy: lấy $60 - 0 = 60$ mà quên bỏ nhóm tần số $0$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — So sánh khoảng biến thiên của hai mẫu số liệu)
Bảng sau thống kê chiều cao ($\text{cm}$) của $30$ cây giống ở vườn ươm $A$ và $30$ cây giống ở vườn ươm $B$:
- **Vườn $A$:** $[150; 155): 2$;\quad $[155; 160): 6$;\quad $[160; 165): 10$;\quad $[165; 170): 7$;\quad $[170; 175): 5$.
- **Vườn $B$:** $[148; 156): 3$;\quad $[156; 164): 12$;\quad $[164; 172): 11$;\quad $[172; 180): 4$.
Gọi $R_A$ và $R_B$ lần lượt là khoảng biến thiên của mẫu số liệu vườn $A$ và vườn $B$. Tính hiệu $R_B - R_A$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Khoảng biến thiên của mẫu số liệu vườn $A$: $R_A = 175 - 150 = 25\text{ (cm)}$.
- Khoảng biến thiên của mẫu số liệu vườn $B$: $R_B = 180 - 148 = 32\text{ (cm)}$.
- Hiệu cần tìm là: $R_B - R_A = 32 - 25 = 7$. *(Nếu so sánh theo $R$, vườn $B$ có chiều cao phân tán rộng hơn vườn $A$).*
- **Đáp số:** `7`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm giá trị đại diện nhóm khi biết độ dài khoảng đều và $R$)
Một mẫu số liệu ghép nhóm được chia thành $5$ nhóm liên tiếp có độ dài mỗi nhóm bằng nhau là $h$ (tần số các nhóm đều dương), bắt đầu từ nhóm thứ nhất là $[12;\; 12 + h)$. Biết khoảng biến thiên của mẫu số liệu ghép nhóm này bằng $30$. Tính giá trị đại diện của nhóm thứ $3$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Với $5$ nhóm liên tiếp có độ dài bằng $h$ bắt đầu từ $12$, các nhóm lần lượt là:
  + Nhóm $1$: $[12;\; 12 + h)$
  + Nhóm $2$: $[12 + h;\; 12 + 2h)$
  + Nhóm $3$: $[12 + 2h;\; 12 + 3h)$
  + Nhóm $4$: $[12 + 3h;\; 12 + 4h)$
  + Nhóm $5$: $[12 + 4h;\; 12 + 5h)$
- Khoảng biến thiên bằng $30 \Rightarrow (12 + 5h) - 12 = 30 \Leftrightarrow 5h = 30 \Leftrightarrow h = 6$.
- Nhóm thứ $3$ là $[12 + 12;\; 12 + 18) = [24; 30)$.
- Giá trị đại diện của nhóm thứ $3$ là trung bình cộng hai đầu mút:
  $$c_3 = \frac{24 + 30}{2} = 27$$
- **Đáp số:** `27`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 9 – Dạng 01: Khoảng biến thiên R (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có lấy đúng 2 đầu mút ngoài cùng thay vì trung điểm nhóm không, và ở Câu 2 có loại bỏ 2 nhóm đầu-cuối có tần số bằng 0 trước khi tính R không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1, nếu xuất hiện thêm 1 học sinh chạy mất 55 giây (nằm ở nhóm [50; 55)) thì khoảng biến thiên R thay đổi tăng thêm bao nhiêu giây?
```

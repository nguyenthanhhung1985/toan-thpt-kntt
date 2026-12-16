# 🔹 Bài 5 (Lớp 12) – Dạng 01: Tốc độ thay đổi tức thời (Vật lý, Hóa học & Sinh học)

> **Mục tiêu:** Nắm vững ý nghĩa vật lý – thực tiễn của đạo hàm: đạo hàm $f'(t)$ chính là **tốc độ thay đổi tức thời** tại thời điểm $t$, vận dụng tính cường độ dòng điện, vận tốc lớn nhất, tốc độ làm nguội và tốc độ tăng trưởng cực đại của quần thể logistic.

---

## 1. Bảng ý nghĩa Đạo hàm tức thời trong Khoa học tự nhiên

| Đại lượng gốc $y = f(t)$ | Đạo hàm bậc nhất $f'(t)$ | Cực trị của chính tốc độ $f'(t)$ |
|---|---|---|
| **Quãng đường / Tọa độ $s(t)$** | **Vận tốc tức thời:** $v(t) = s'(t)$ | Vận tốc đạt GTLN/GTNN khi **gia tốc $a(t) = v'(t) = s''(t) = 0$**! |
| **Điện lượng $Q(t)$** *(Coulomb)* | **Cường độ dòng điện:** $I(t) = Q'(t)$ (Ampe) | Chú ý đơn vị thời gian $t$ (giây). |
| **Nhiệt độ / Nồng độ $T(t)$** | **Tốc độ thay đổi nhiệt độ** $T'(t)$ | Nếu $T'(t) < 0$ (đang nguội dần) thì *"tốc độ giảm nhiệt độ"* lấy giá trị dương **$|T'(t)|$**! |
| **Quần thể Logistic** $N(t) = \dfrac{M}{1 + k e^{-rt}}$ | Tốc độ tăng trưởng $N'(t)$ | Tốc độ tăng trưởng đạt cực đại đúng lúc quần thể đạt **một nửa sức chứa** ($N = \dfrac{M}{2}$)! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm $v(t) = 0$ với $v'(t) = 0$:** Khi đề hỏi *"vận tốc lớn nhất"*, phải giải phương trình **gia tốc $a(t) = v'(t) = 0$** (tức $s''(t) = 0$), chứ không phải giải $v(t) = 0$!
2. **Đạo hàm sai hàm mũ $e^{-0{,}1t}$:** Quên nhân thêm hệ số góc $-0{,}1$ từ đạo hàm của hàm hợp $(e^{u})' = u' \cdot e^u$.
3. **Ở bài toán tốc độ tăng trưởng cực đại $N'(t)$:** Tính ra thời điểm $t$ rồi điền luôn giá trị $t$, quên thay lại vào $N'(t)$ khi đề hỏi *"tốc độ tăng trưởng lớn nhất bằng bao nhiêu"*.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Cường độ dòng điện tức thời)
Điện lượng $Q$ (đơn vị Coulomb) truyền trong một dây dẫn tại thời điểm $t$ giây ($t \ge 0$) được cho bởi hàm số $Q(t) = 2t^3 - 3t^2 + 6t + 1$. Tính cường độ dòng điện tức thời $I$ chạy qua dây dẫn tại thời điểm $t = 2$ giây (đơn vị Ampe).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Cường độ dòng điện tức thời tại thời điểm $t$ là đạo hàm của điện lượng theo thời gian:
  $$I(t) = Q'(t) = 6t^2 - 6t + 6$$
- Thay $t = 2$ vào $I(t)$:
  $$I(2) = 6\cdot 2^2 - 6\cdot 2 + 6 = 24 - 12 + 6 = 18\text{ (A)}$$
- **Đáp số:** `18`

</details>

---

### 🟡 Câu 2 (Mức 2 — Vận tốc cực đại từ phương trình tọa độ $s(t)$)
Một vật chuyển động thẳng theo phương trình tọa độ $s(t) = -\dfrac{1}{3}t^3 + 3t^2 + 5t$ (trong đó $t \ge 0$ tính bằng giây, $s$ tính bằng mét). Tính **vận tốc lớn nhất** của vật đạt được trong khoảng thời gian từ $t = 0$ đến $t = 6$ giây (đơn vị $\text{m/s}$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tìm hàm vận tốc $v(t) = s'(t)$:
  $$v(t) = -t^2 + 6t + 5,\quad t \in [0; 6]$$
- Tìm cực đại của $v(t)$ bằng cách tính gia tốc $a(t) = v'(t)$:
  $$a(t) = v'(t) = -2t + 6 = 0 \Leftrightarrow t = 3 \in [0; 6]$$
- So sánh $v(0) = 5,\; v(3) = -3^2 + 6\cdot 3 + 5 = 14,\; v(6) = -36 + 36 + 5 = 5$.
- Vậy vận tốc lớn nhất của vật là $14\text{ m/s}$ (đạt tại $t = 3$ giây).
- **Đáp số:** `14` *(Bẫy: dừng lại ở đáp án thời điểm `3`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Tốc độ làm nguội hàm mũ)
Nhiệt độ $T$ ($^\circ\text{C}$) của một cốc cà phê nóng đặt trong phòng lạnh theo thời gian $t$ phút ($t \ge 0$) được mô hình hóa bởi công thức $T(t) = 25 + 60 e^{-0{,}1 t}$. Hỏi tại thời điểm ban đầu $t = 0$ (lúc mới pha xong), tốc độ giảm nhiệt độ tức thời của cốc cà phê bằng bao nhiêu $^\circ\text{C}/\text{phút}$ (lấy giá trị dương $|T'(0)|$)?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính đạo hàm $T'(t)$ (dùng công thức $(e^{kt})' = k e^{kt}$):
  $$T'(t) = 60 \cdot (-0{,}1) e^{-0{,}1 t} = -6 e^{-0{,}1 t}$$
- Tại thời điểm $t = 0$: $T'(0) = -6 \cdot e^0 = -6$ (dấu âm biểu thị nhiệt độ đang giảm).
- Tốc độ giảm nhiệt độ tức thời tại $t = 0$ là $|T'(0)| = 6\; (^\circ\text{C}/\text{phút})$.
- **Đáp số:** `6`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tốc độ tăng trưởng lớn nhất của quần thể Logistic)
Số lượng cá thể $N(t)$ của một quần thể vi sinh vật theo thời gian $t$ giờ ($t \ge 0$) được mô hình hóa bởi hàm logistic $N(t) = \dfrac{1000}{1 + 9 e^{-0{,}4 t}}$. Tính **tốc độ tăng trưởng lớn nhất** của quần thể vi sinh vật đó (đơn vị cá thể/giờ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt $u = e^{-0{,}4t} > 0$. Tính đạo hàm tốc độ tăng trưởng $N'(t)$:
  $$N'(t) = \frac{-1000 \cdot \left(9 \cdot (-0{,}4)e^{-0{,}4t}\right)}{\left(1 + 9e^{-0{,}4t}\right)^2} = \frac{3600 u}{(1 + 9u)^2}$$
- Áp dụng bất đẳng thức Cô-si ở mẫu số: $1 + 9u \ge 2\sqrt{1 \cdot 9u} = 6\sqrt{u} \Rightarrow (1 + 9u)^2 \ge 36u$.
- Do đó:
  $$N'(t) = \frac{3600 u}{(1 + 9u)^2} \le \frac{3600 u}{36u} = 100$$
- Dấu bằng xảy ra khi $9u = 1 \Leftrightarrow 9e^{-0{,}4t} = 1$ (khi đó $N(t) = \dfrac{1000}{1 + 1} = 500$ cá thể, tồn tại $t = \dfrac{\ln 9}{0{,}4} > 0$).
- Vậy tốc độ tăng trưởng lớn nhất đạt được là $100$ cá thể/giờ.
- **Đáp số:** `100`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 5 – Dạng 01: Tốc độ thay đổi tức thời (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có giải đúng phương trình v'(t) = 0 thay vì v(t) = 0 không, và ở Câu 4 có tính đúng đạo hàm N'(t) và tìm được dấu bằng cực đại không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, tại thời điểm tốc độ tăng trưởng đạt cực đại thì số lượng cá thể N(t) trong quần thể đúng bằng bao nhiêu phần trăm sức chứa tối đa?
```

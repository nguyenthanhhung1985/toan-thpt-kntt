# 🔹 Bài 01 – Dạng 01: Nhận diện mệnh đề, mệnh đề chứa biến & Xét tính đúng/sai

> **Mục tiêu:** Phân biệt chính xác đâu là mệnh đề toán học, đâu là mệnh đề chứa biến và xét đúng giá trị đúng/sai (đặc biệt với tập số $\mathbb{N}$, số nguyên tố, phương trình).

---

## 1. Quy trình nhận diện & xét đúng/sai (3 bước chuẩn)
- **Bước 1 (Kiểm tra tính khẳng định rõ ràng):**
  + Câu hỏi (`?`), câu cảm thán (`!`), câu cầu khiến hoặc câu nhận xét cảm tính (*"Hôm nay trời đẹp quá!"*) $\rightarrow$ **không** phải mệnh đề.
- **Bước 2 (Phân biệt Mệnh đề với Mệnh đề chứa biến):**
  + Câu khẳng định đã xác định ngay được **chỉ đúng hoặc chỉ sai** $\rightarrow$ **Mệnh đề** (lưu ý: mệnh đề **sai** vẫn là mệnh đề!).
  + Câu khẳng định còn phụ thuộc vào biến $x, y, n\dots$ (chưa biết đúng hay sai cho đến khi thay số cụ thể) $\rightarrow$ **Mệnh đề chứa biến**.
- **Bước 3 (Xét tính đúng/sai):** Thay giá trị cụ thể vào mệnh đề chứa biến hoặc kiểm chứng bằng định nghĩa toán học (tính chia hết, số nguyên tố, nghiệm phương trình).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm mệnh đề chứa biến là mệnh đề:** Câu "$x + 2 > 5$" chưa xác định đúng/sai nên chỉ là **mệnh đề chứa biến**, chưa phải mệnh đề.
2. **Loại nhầm mệnh đề sai:** Câu "$15$ là số nguyên tố" rõ ràng sai $\rightarrow$ nó **vẫn là một mệnh đề** (mệnh đề sai).
3. **Nhớ sai các số đặc biệt ở tập $\mathbb{N}$:** Số `0` thuộc $\mathbb{N}$ (`0` không thuộc $\mathbb{N}^*$); số `0` và `1` **không** phải số nguyên tố; số `2` là số nguyên tố chẵn duy nhất.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Trong các phát biểu sau, có bao nhiêu phát biểu là **mệnh đề**?
(1) "$15$ là số nguyên tố."
(2) "Hôm nay bạn có đi học không?"
(3) "$x^2 + 1 = 0$."
(4) "Tổng ba góc trong một tam giác bằng $180^\circ$."
(5) "Việt Nam nằm ở khu vực Đông Nam Á."

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) Là câu khẳng định có tính đúng/sai rõ ràng (sai) $\rightarrow$ **là mệnh đề**.
- (2) Là câu hỏi $\rightarrow$ không phải mệnh đề.
- (3) Có chứa ẩn $x$, chưa xác định đúng hay sai $\rightarrow$ là mệnh đề chứa biến (không phải mệnh đề).
- (4) Là khẳng định đúng $\rightarrow$ **là mệnh đề**.
- (5) Là khẳng định đúng $\rightarrow$ **là mệnh đề**.
- Vậy có $3$ phát biểu là mệnh đề: (1), (4), (5).
- **Đáp số:** `3` *(Bẫy: loại nhầm câu (1) vì thấy sai, hoặc đếm nhầm câu (3) là mệnh đề).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy)
Cho mệnh đề chứa biến $P(n)$: "$n^2 + 1$ là số nguyên tố" với $n \in \mathbb{N}$ và $n \le 5$. Có bao nhiêu giá trị của $n$ để $P(n)$ trở thành một **mệnh đề đúng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Với $n \in \mathbb{N}$ và $n \le 5$, ta kiểm tra từng giá trị $n \in \{0; 1; 2; 3; 4; 5\}$:
  + $n = 0 \Rightarrow 0^2 + 1 = 1$ (số $1$ **không** phải số nguyên tố $\rightarrow$ sai).
  + $n = 1 \Rightarrow 1^2 + 1 = 2$ (số nguyên tố $\rightarrow$ **đúng**).
  + $n = 2 \Rightarrow 2^2 + 1 = 5$ (số nguyên tố $\rightarrow$ **đúng**).
  + $n = 3 \Rightarrow 3^2 + 1 = 10$ (hợp số $\rightarrow$ sai).
  + $n = 4 \Rightarrow 4^2 + 1 = 17$ (số nguyên tố $\rightarrow$ **đúng**).
  + $n = 5 \Rightarrow 5^2 + 1 = 26$ (hợp số $\rightarrow$ sai).
- Các giá trị thỏa mãn là $n \in \{1; 2; 4\}$.
- **Đáp số:** `3` *(Bẫy: tưởng nhầm số `1` là số nguyên tố khi thay $n = 0$, đếm nhầm thành `4`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Vận dụng)
Trong một hệ thống chấm bài tự động, màn hình hiển thị 4 câu khẳng định sau:
(a) "Số $2025$ chia hết cho $9$."
(b) "Phương trình $x^2 - 4x + 5 = 0$ có nghiệm thực."
(c) "Số $2$ là số nguyên tố chẵn duy nhất."
(d) "Với mọi số thực $x$, ta luôn có $x^2 > 0$."
Hỏi có bao nhiêu khẳng định **đúng** trong 4 câu trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- (a) Tổng các chữ số là $2 + 0 + 2 + 5 = 9 \vdots 9 \Rightarrow$ **Đúng**.
- (b) Phương trình $x^2 - 4x + 5 = 0$ có $\Delta' = (-2)^2 - 1\cdot 5 = -1 < 0$ (vô nghiệm thực) $\Rightarrow$ **Sai**.
- (c) Mọi số chẵn lớn hơn $2$ đều chia hết cho $2$ nên là hợp số $\Rightarrow$ **Đúng**.
- (d) Với $x = 0$, ta có $0^2 = 0$ không lớn hơn $0$ ($x^2 \ge 0$ mới đúng) $\Rightarrow$ **Sai**.
- Có $2$ khẳng định đúng là (a) và (c).
- **Đáp số:** `2` *(Bẫy: ở câu (d) dễ chủ quan thấy $x^2$ luôn dương mà quên kiểm tra $x = 0$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao)
Cho mệnh đề chứa biến $Q(x)$: "$x^2 - (2m - 1)x + m^2 - m \le 0$". Tìm giá trị nguyên của tham số $m$ sao cho $Q(2)$ là một **mệnh đề sai**, đồng thời $Q(3)$ là một **mệnh đề đúng**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Thay $x = 3$ vào $Q(x)$ và yêu cầu $Q(3)$ **đúng**:
  $$3^2 - (2m - 1)\cdot 3 + m^2 - m \le 0 \Leftrightarrow m^2 - 7m + 12 \le 0 \Leftrightarrow (m - 3)(m - 4) \le 0 \Leftrightarrow 3 \le m \le 4$$
- Thay $x = 2$ vào $Q(x)$ và yêu cầu $Q(2)$ **sai** (tức là đảo ngược dấu $\le 0$ thành $> 0$):
  $$2^2 - (2m - 1)\cdot 2 + m^2 - m > 0 \Leftrightarrow m^2 - 5m + 6 > 0 \Leftrightarrow (m - 2)(m - 3) > 0 \Leftrightarrow m < 2 \text{ hoặc } m > 3$$
- Vì $m \in \mathbb{Z}$, kết hợp hai điều kiện $3 \le m \le 4$ và ($m < 2$ hoặc $m > 3$), ta nhận duy nhất $m = 4$.
- *(Thử lại với $m = 4$: $Q(x): x^2 - 7x + 12 \le 0 \Rightarrow Q(2): 2 \le 0$ sai, $Q(3): 0 \le 0$ đúng).*
- **Đáp số:** `4` *(Bẫy: không đảo dấu thành $> 0$ khi xét mệnh đề $Q(2)$ sai).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 01 – Dạng 01: Nhận diện mệnh đề, mệnh đề chứa biến & Xét đúng/sai (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đáp án hoặc bài nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay xem tôi có nhầm mệnh đề chứa biến thành mệnh đề không, có loại nhầm mệnh đề sai không, hoặc có quên các số đặc biệt (0, 1, 2) và trường hợp x = 0 không. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng cả 4 câu, hãy ra thêm 1 câu tương ứng mức độ tôi muốn luyện thêm.
```

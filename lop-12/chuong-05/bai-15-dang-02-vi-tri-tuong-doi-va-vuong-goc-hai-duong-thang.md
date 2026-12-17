# 🔹 Bài 15 (Lớp 12) – Dạng 02: Vị trí tương đối & Điều kiện vuông góc hai đường thẳng

> **Mục tiêu:** Thành thạo quy trình $2$ bước xét $4$ vị trí tương đối giữa hai đường thẳng trong $Oxyz$ (**trùng nhau, song song, cắt nhau, chéo nhau**), giải phương trình tìm tham số để hai đường thẳng cắt nhau, đồng phẳng hoặc **vuông góc** ($\vec{u}_1 \cdot \vec{u}_2 = 0$).

---

## 1. Bảng quy trình chuẩn Xét vị trí tương đối $d_1(M_1, \vec{u}_1)$ và $d_2(M_2, \vec{u}_2)$

| Bước kiểm tra | Trường hợp | Cách phân biệt chính xác |
|---|---|---|
| **1. So sánh $2$ VTCP $\vec{u}_1, \vec{u}_2$** | **Cùng phương** ($\vec{u}_1 = k\vec{u}_2$) | • Lấy $M_1 \in d_1$ thay vào $d_2$: nếu **$M_1 \in d_2$ $\Rightarrow$ Trùng nhau**.<br>• Nếu **$M_1 \notin d_2$ $\Rightarrow$ Song song**. |
| | **Không cùng phương** | Lập hệ $d_1 = d_2$ (dùng $2$ tham số khác tên $t$ và $s$!) hoặc tính $\left[\vec{u}_1, \vec{u}_2\right]\cdot \overrightarrow{M_1M_2}$:<br>• Hệ có nghiệm duy nhất (tức $= 0$) $\Rightarrow$ **Cắt nhau**.<br>• Hệ vô nghiệm (tức $\ne 0$) $\Rightarrow$ **Chéo nhau**. |
| **2. Vuông góc** | $d_1 \perp d_2$ | **$\vec{u}_1 \cdot \vec{u}_2 = 0$** *(hai đường chéo nhau vẫn có thể vuông góc với nhau!)*. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Dùng chung $1$ chữ tham số $t$ cho cả $d_1$ và $d_2$ khi tìm giao điểm:** Sai nghiêm trọng! Vì tại giao điểm, hai tham số của $d_1$ và $d_2$ thường khác nhau — phải đặt là **$t$ (cho $d_1$)** và **$s$ (cho $d_2$)**!
2. **Thấy $M_1 \ne M_2$ và $\vec{u}_1 \parallel \vec{u}_2$ rồi vội kết luận Song song:** Phải thay tọa độ $M_1$ vào phương trình $d_2$ để kiểm tra xem $M_1$ có nằm trên $d_2$ (tức **Trùng nhau**) hay không!
3. **Thấy hai đường thẳng cắt nhau là chỉ giải hệ $2$ phương trình $x, y$ mà quên thử lại vào phương trình $z$:** Nếu không thỏa phương trình $z$ thì chúng **chéo nhau** chứ không cắt nhau!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Gài bẫy Song song vs Trùng nhau)
Trong không gian $Oxyz$, cho hai đường thẳng $d_1: \dfrac{x - 1}{2} = \dfrac{y + 2}{-1} = \dfrac{z - 3}{4}$ và $d_2: \begin{cases} x = 3 - 4t \\ y = -3 + 2t \\ z = 7 - 8t \end{cases}$. Xét $4$ khẳng định sau:
(1) Hai đường thẳng $d_1$ và $d_2$ có hai vectơ chỉ phương cùng phương nhau.
(2) Điểm $M(1; -2; 3)$ thuộc cả $d_1$ và $d_2$.
(3) Hai đường thẳng $d_1$ và $d_2$ song song với nhau.
(4) Hai đường thẳng $d_1$ và $d_2$ trùng nhau.
Hỏi có bao nhiêu khẳng định **đúng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) Đường thẳng $d_1$ có $\vec{u}_1 = (2; -1; 4)$; đường thẳng $d_2$ có $\vec{u}_2 = (-4; 2; -8) = -2\vec{u}_1 \Rightarrow$ cùng phương (**Đúng**).
- (2) Lấy $M(1; -2; 3) \in d_1$, thay vào $d_2$:
  $$\begin{cases} 1 = 3 - 4t \Rightarrow t = 0{,}5 \\ -2 = -3 + 2(0{,}5) = -2\text{ (đúng)} \\ 3 = 7 - 8(0{,}5) = 3\text{ (đúng)} \end{cases}$$
  Vậy $M \in d_2$ (**Đúng**).
- (3) và (4): Vì có cùng phương VTCP và có chung điểm $M$, nên $d_1$ và $d_2$ **trùng nhau** $\Rightarrow$ (3) **Sai**, (4) **Đúng**.
- Có $3$ khẳng định đúng là (1), (2), (4).
- **Đáp số:** `3` *(Bẫy: thấy $(1; -2; 3) \ne (3; -3; 7)$ rồi vội chọn song song).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Tìm tham số $m$ để hai đường thẳng cắt nhau)
Trong không gian $Oxyz$, cho hai đường thẳng $d_1: \begin{cases} x = 1 + 2t \\ y = 2 + t \\ z = 2 - t \end{cases}$ và $d_2: \begin{cases} x = 3 + s \\ y = m - s \\ z = 1 + 2s \end{cases}$. Tìm giá trị của tham số $m$ để $d_1$ và $d_2$ **cắt nhau**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Kiểm tra VTCP: $\vec{u}_1 = (2; 1; -1)$ và $\vec{u}_2 = (1; -1; 2)$ không cùng phương.
- Xét hệ giao điểm của $d_1$ và $d_2$ (lấy cặp phương trình $x$ và $z$ giải trước):
  $$\begin{cases} 1 + 2t = 3 + s \\ 2 - t = 1 + 2s \end{cases} \Leftrightarrow \begin{cases} 2t - s = 2 \\ t + 2s = 1 \end{cases} \Leftrightarrow \begin{cases} t = 1 \\ s = 0 \end{cases}$$
- Thay $t = 1,\; s = 0$ vào phương trình tung độ $y$ để đảm bảo $3$ phương trình cùng có nghiệm:
  $$2 + t = m - s \Leftrightarrow 2 + 1 = m - 0 \Leftrightarrow m = 3$$
- **Đáp số:** `3`

</details>

---

### 🟠 Câu 3 (Mức 3 — Điều kiện hai đường thẳng vuông góc)
Trong không gian $Oxyz$, cho hai đường thẳng $d_1: \dfrac{x - 2}{m} = \dfrac{y + 1}{2} = \dfrac{z - 3}{-1}$ ($m \ne 0$) và $d_2: \begin{cases} x = 1 + 3t \\ y = -2 + mt \\ z = 5 + 10t \end{cases}$. Tìm giá trị của tham số $m$ để $d_1$ và $d_2$ **vuông góc** với nhau.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- VTCP của hai đường thẳng là $\vec{u}_1 = (m; 2; -1)$ và $\vec{u}_2 = (3; m; 10)$.
- Hai đường thẳng $d_1$ và $d_2$ vuông góc nhau khi và chỉ khi $\vec{u}_1 \cdot \vec{u}_2 = 0$:
  $$m\cdot 3 + 2\cdot m + (-1)\cdot 10 = 0 \Leftrightarrow 5m - 10 = 0 \Leftrightarrow m = 2$$
- **Đáp số:** `2`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Điều kiện đồng phẳng (cắt nhau) bằng tích hỗn tạp $\left[\vec{u}_1, \vec{u}_2\right]\cdot \overrightarrow{M_1M_2} = 0$)
Trong không gian $Oxyz$, cho hai đường thẳng $d_1: \dfrac{x - 1}{1} = \dfrac{y - 2}{-2} = \dfrac{z + 1}{2}$ và $d_2: \dfrac{x - 3}{2} = \dfrac{y + 1}{1} = \dfrac{z - 2}{m}$ ($m \ne 0$). Tìm giá trị của tham số $m$ để hai đường thẳng $d_1$ và $d_2$ **đồng phẳng** (tức cắt nhau tại một điểm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Xác định điểm và VTCP:
  + $d_1$ đi qua $M_1(1; 2; -1)$, VTCP $\vec{u}_1 = (1; -2; 2)$.
  + $d_2$ đi qua $M_2(3; -1; 2)$, VTCP $\vec{u}_2 = (2; 1; m)$.
  + Nhận xét $\dfrac{1}{2} \ne \dfrac{-2}{1}$ nên $\vec{u}_1, \vec{u}_2$ không thể cùng phương (không thể song song hoặc trùng).
- Do đó $d_1$ và $d_2$ đồng phẳng (cắt nhau) khi và chỉ khi $\left[\vec{u}_1, \vec{u}_2\right] \cdot \overrightarrow{M_1M_2} = 0$:
  + Tính $\overrightarrow{M_1M_2} = (2; -3; 3)$.
  + Tính $\left[\vec{u}_1, \vec{u}_2\right] = (-2m - 2;\; 4 - m;\; 1 - (-4)) = (-2m - 2;\; 4 - m;\; 5)$.
  + Cho tích vô hướng với $\overrightarrow{M_1M_2}$ bằng $0$:
    $$2(-2m - 2) + (-3)(4 - m) + 3\cdot 5 = 0 \Leftrightarrow -4m - 4 - 12 + 3m + 15 = 0 \Leftrightarrow -m - 1 = 0 \Leftrightarrow m = -1$$
- **Đáp số:** `-1`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 15 – Dạng 02: Vị trí tương đối & Vuông góc (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có thay điểm M(1; -2; 3) vào d₂ để phân biệt Song song với Trùng nhau không, ở Câu 2 có đặt hai tham số khác nhau (t và s) không, và ở Câu 4 có tính đúng tích hỗn tạp [u₁, u₂]·M₁M₂ = 0 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu chọn m = 2 (khác -1) thì hai đường thẳng d₁ và d₂ ở vị trí tương đối nào?
```

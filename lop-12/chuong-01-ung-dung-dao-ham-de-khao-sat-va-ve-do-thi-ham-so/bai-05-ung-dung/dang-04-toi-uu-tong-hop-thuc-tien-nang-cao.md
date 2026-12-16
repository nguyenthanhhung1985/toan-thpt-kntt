# 🔹 Bài 5 (Lớp 12) – Dạng 04: Tổng hợp Tối ưu thực tiễn nâng cao (`Bài 1.30 – 1.31` SGK)

> **Mục tiêu:** Giải quyết nhóm bài toán tối ưu thực tiễn tổng hợp đòi hỏi kết hợp kiến thức hình học không gian, lượng giác và vi phân: bài toán **kéo dây điện qua sông** (`Bài 1.31` SGK), **tối đa hóa thể tích hình nón**, **tối đa hóa độ rọi ánh sáng** và bài toán **khiêng thanh thép qua góc hành lang vuông góc**.

---

## 1. Bảng kỹ năng giải Bài toán Tối ưu nâng cao

| Dạng bài | Mô hình toán học chuẩn | Mẹo rút gọn tính toán |
|---|---|---|
| **Kéo cáp trên cạn & dưới sông** (`Bài 1.31`) | $C(x) = c_1(L - x) + c_2\sqrt{x^2 + d^2}$ | Đạo hàm triệt tiêu hằng số $L$: $C'(x) = -c_1 + \dfrac{c_2 x}{\sqrt{x^2 + d^2}} = 0 \Leftrightarrow \dfrac{x}{\sqrt{x^2 + d^2}} = \dfrac{c_1}{c_2}$! |
| **Hình nón đường sinh $l$ cố định** | $V(h) = \dfrac{1}{3}\pi (l^2 - h^2)h$ | Đặt hàm $g(h) = l^2 h - h^3 \Rightarrow g'(h) = 0 \Leftrightarrow h = \dfrac{l}{\sqrt{3}}$! |
| **Góc quay $\theta$ ở hành lang vuông góc** | $L(\theta) = \dfrac{a}{\sin\theta} + \dfrac{b}{\cos\theta}$ | $L'(\theta) = 0 \Leftrightarrow \tan^3\theta = \dfrac{a}{b} \Leftrightarrow \tan\theta = \sqrt[3]{\dfrac{a}{b}}$! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Ở bài toán kéo cáp (`Bài 1.31`), quên bình phương hai vế cẩn thận khi giải $\dfrac{x}{\sqrt{x^2 + 16}} = \dfrac{3}{5}$** (hoặc nhầm chi phí trên cạn $30$ triệu với dưới sông $50$ triệu!).
2. **Khi đạo hàm hàm chứa căn bậc $\frac{3}{2}$ như $(h^2 + 8)^{\frac{3}{2}}$:** Quên quy tắc $(u^{\frac{3}{2}})' = \dfrac{3}{2} u^{\frac{1}{2}} \cdot u'$ (hay thiếu nhân $2h$).
3. **Ở bài toán hành lang vuông góc:** Khi đã tìm được $\tan\theta = 2$, thay ngược vào $\dfrac{8}{\sin\theta} + \dfrac{1}{\cos\theta}$ bị tính nhầm $\sin\theta$ và $\cos\theta$ (nên vẽ tam giác vuông có cạnh đối $= 2$, cạnh kề $= 1$, cạnh huyền $= \sqrt{5}$ để đọc ngay $\sin\theta = \frac{2}{\sqrt{5}},\; \cos\theta = \frac{1}{\sqrt{5}}$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Kéo dây điện qua sông chi phí nhỏ nhất — Bài 1.31 SGK)
Từ một trạm biến áp $A$ nằm trên bờ sông thẳng, người ta muốn kéo một đường dây điện đến một nhà máy $C$ nằm trên một cù lao cách bờ sông $4\text{ km}$ (hình chiếu vuông góc của $C$ lên bờ sông là điểm $B$, với $AB = 9\text{ km}$). Đường dây đi dọc theo bờ sông từ $A$ đến điểm $M$ nằm giữa $A$ và $B$ với chi phí $30$ triệu đồng/$\text{km}$, sau đó kéo ngầm dưới lòng sông từ $M$ đến $C$ với chi phí $50$ triệu đồng/$\text{km}$. Hỏi điểm $M$ phải cách $B$ bao nhiêu $\text{km}$ để **tổng chi phí lắp đặt đường dây là nhỏ nhất**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Đặt $BM = x$ ($\text{km}$, $0 \le x \le 9$). Khi đó $AM = 9 - x$ và $MC = \sqrt{x^2 + 4^2} = \sqrt{x^2 + 16}$.
- Tổng chi phí lắp đặt (triệu đồng) là:
  $$C(x) = 30(9 - x) + 50\sqrt{x^2 + 16},\quad x \in [0; 9]$$
- Đạo hàm:
  $$C'(x) = -30 + \frac{50x}{\sqrt{x^2 + 16}} = 0 \Leftrightarrow 5x = 3\sqrt{x^2 + 16} \Leftrightarrow 25x^2 = 9x^2 + 144 \Leftrightarrow 16x^2 = 144 \Leftrightarrow x = 3$$
- Kiểm tra BBT trên $[0; 9]$ thấy $C'(x)$ đổi dấu từ $-$ sang $+$ qua $x = 3$, nên chi phí nhỏ nhất ($430$ triệu đồng) khi $BM = 3\text{ km}$.
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Thể tích chiếc phễu hình nón lớn nhất)
Một chiếc phễu hình nón có độ dài đường sinh cố định là $l = 6\sqrt{3}\text{ cm}$. Gọi $h$ ($\text{cm}$, $0 < h < 6\sqrt{3}$) là chiều cao của hình nón. Biết thể tích khối nón tính theo $h$ là $V = \dfrac{1}{3}\pi (l^2 - h^2)h$. Cần chọn chiều cao $h$ bằng bao nhiêu $\text{cm}$ để chiếc phễu có **thể tích lớn nhất**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Thay $l^2 = (6\sqrt{3})^2 = 108$ vào công thức thể tích:
  $$V(h) = \frac{1}{3}\pi (108h - h^3),\quad h \in (0; 6\sqrt{3})$$
- Đạo hàm theo $h$:
  $$V'(h) = \frac{1}{3}\pi (108 - 3h^2) = 0 \Leftrightarrow h^2 = 36 \Leftrightarrow h = 6\text{ (cm)}$$
- Qua $h = 6$, $V'(h)$ đổi dấu từ $+$ sang $-$ nên thể tích đạt cực đại tại $h = 6\text{ cm}$.
- **Đáp số:** `6`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế Vật lý / Độ cao treo đèn cho độ rọi mép bàn lớn nhất)
Một ngọn đèn được treo thẳng đứng phía trên tâm $O$ của một chiếc bàn tròn bán kính $R = 2\sqrt{2}\text{ m}$ ở độ cao $h$ ($\text{m}$, $h > 0$). Theo vật lý, độ rọi ánh sáng tại mép bàn tỉ lệ thuận với đại lượng $f(h) = \dfrac{h}{(h^2 + 8)^{\frac{3}{2}}}$. Hỏi phải treo đèn ở độ cao $h$ bằng bao nhiêu mét để **mép bàn nhận được độ sáng lớn nhất**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính đạo hàm của $f(h)$ theo quy tắc thương $\left(\dfrac{u}{v}\right)'$:
  + Tử số mới: $1 \cdot (h^2 + 8)^{\frac{3}{2}} - h \cdot \dfrac{3}{2}(h^2 + 8)^{\frac{1}{2}} \cdot (2h) = (h^2 + 8)^{\frac{1}{2}}\big[(h^2 + 8) - 3h^2\big] = (h^2 + 8)^{\frac{1}{2}}(8 - 2h^2)$.
  + Rút gọn mẫu số $(h^2 + 8)^3$:
    $$f'(h) = \frac{8 - 2h^2}{(h^2 + 8)^{\frac{5}{2}}}$$
- Cho $f'(h) = 0 \Leftrightarrow 8 - 2h^2 = 0 \Leftrightarrow h^2 = 4 \Leftrightarrow h = 2\text{ (m)}$ (vì $h > 0$).
- Qua $h = 2$, $f'(h)$ đổi dấu từ $+$ sang $-$ nên độ sáng đạt lớn nhất khi treo đèn ở độ cao $h = 2\text{ m}$.
- **Đáp số:** `2`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Thanh thép qua góc hành lang vuông góc)
Một hành lang gồm hai đoạn vuông góc với nhau có bề rộng lần lượt là $8\text{ m}$ và $1\text{ m}$. Người ta cần khiêng một thanh thép thẳng nằm ngang đi vòng qua góc vuông của hành lang đó. Chiều dài lớn nhất thanh thép có thể lọt qua chính là giá trị nhỏ nhất của hàm số $L(\theta) = \dfrac{8}{\sin\theta} + \dfrac{1}{\cos\theta}$ với $\theta \in \left(0; \dfrac{\pi}{2}\right)$. Biết chiều dài tối đa đó viết được dưới dạng $k\sqrt{5}$ (mét). Tìm giá trị $k$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tính đạo hàm $L(\theta)$ trên $\left(0; \dfrac{\pi}{2}\right)$:
  $$L'(\theta) = -\frac{8\cos\theta}{\sin^2\theta} + \frac{\sin\theta}{\cos^2\theta}$$
- Cho $L'(\theta) = 0$:
  $$\frac{\sin\theta}{\cos^2\theta} = \frac{8\cos\theta}{\sin^2\theta} \Leftrightarrow \frac{\sin^3\theta}{\cos^3\theta} = 8 \Leftrightarrow \tan^3\theta = 8 \Leftrightarrow \tan\theta = 2$$
- Vì $\theta \in \left(0; \dfrac{\pi}{2}\right)$ nên $\sin\theta > 0,\; \cos\theta > 0$. Từ $\tan\theta = 2$, dựng tam giác vuông có cạnh đối $= 2$, kề $= 1$, huyền $= \sqrt{5}$:
  $$\sin\theta = \frac{2}{\sqrt{5}},\qquad \cos\theta = \frac{1}{\sqrt{5}}$$
- Qua giá trị $\theta_0$ thỏa $\tan\theta_0 = 2$, $L'(\theta)$ đổi dấu từ $-$ sang $+$, nên chiều dài tối đa là:
  $$L_{\min} = \frac{8}{\dfrac{2}{\sqrt{5}}} + \frac{1}{\dfrac{1}{\sqrt{5}}} = 4\sqrt{5} + \sqrt{5} = 5\sqrt{5}\text{ (m)}$$
- Vậy $k = 5$.
- **Đáp số:** `5`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 5 – Dạng 04: Tối ưu thực tiễn nâng cao (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có tính đúng đạo hàm của (h² + 8)^(3/2) không, và ở Câu 4 có biến đổi đúng L'(θ) = 0 về tan³θ = 8 rồi tìm ra sin θ, cos θ chuẩn không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1, nếu chi phí kéo dây trên cạn tăng lên bằng đúng chi phí kéo dây dưới sông (cùng bằng 50 triệu/km) thì vị trí điểm M tối ưu nằm ở đâu?
```

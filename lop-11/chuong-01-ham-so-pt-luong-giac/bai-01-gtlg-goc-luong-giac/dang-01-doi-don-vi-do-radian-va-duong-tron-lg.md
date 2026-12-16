# 🔹 Bài 01 (Lớp 11) – Dạng 01: Đổi đơn vị Độ ↔ Radian, Độ dài cung & Đường tròn lượng giác

> **Mục tiêu:** Chuyển đổi thành thạo giữa Độ và Radian, tính đúng độ dài cung tròn $l = R\alpha$, phân biệt chính xác chiều quay dương/âm và xác định vị trí các điểm biểu diễn trên đường tròn lượng giác.

---

## 1. Bộ công thức & Quy trình xử lý chuẩn
- **Đổi đơn vị ($180^\circ = \pi\text{ rad}$):**
  + Độ $\longrightarrow$ Radian: $\alpha^\circ = \dfrac{\alpha \cdot \pi}{180}\text{ (rad)}$.
  + Radian $\longrightarrow$ Độ: $x\text{ rad} = \left(\dfrac{180x}{\pi}\right)^\circ$.
- **Độ dài cung tròn:** Trên đường tròn bán kính $R$, cung tròn có số đo $\alpha\text{ rad}$ ($\alpha \ge 0$) có độ dài:
  $$l = R\alpha \qquad (\text{lưu ý: }\alpha\text{ BẮT BUỘC ở đơn vị radian!})$$
- **Chiều quay & Điểm biểu diễn trên đường tròn lượng giác (gốc $A(1; 0)$, $R = 1$):**
  + **Chiều dương ($+$):** Ngược chiều kim đồng hồ.
  + **Chiều âm ($-$):** Cùng chiều kim đồng hồ *(ví dụ kim đồng hồ chạy là góc âm!)*.
  + **Đưa góc lớn/âm về $[0; 2\pi)$ (hoặc $[0^\circ; 360^\circ)$):** Cộng hoặc trừ bội nguyên của $2\pi$ (hay $360^\circ$) để biết điểm biểu diễn thuộc góc phần tư nào:
    - Phần tư I: $\left(0; \dfrac{\pi}{2}\right)$; $\quad$ Phần tư II: $\left(\dfrac{\pi}{2}; \pi\right)$; $\quad$ Phần tư III: $\left(\pi; \dfrac{3\pi}{2}\right)$; $\quad$ Phần tư IV: $\left(\dfrac{3\pi}{2}; 2\pi\right)$.
  + **Họ góc $\alpha_0 + \dfrac{k2\pi}{m}$ ($k \in \mathbb{Z}$, $m \in \mathbb{N}^*$):** Có đúng **$m$ điểm biểu diễn** cách đều nhau trên đường tròn lượng giác (tạo thành đa giác đều $m$ cạnh nội tiếp đường tròn $R = 1$).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên đổi độ sang radian khi dùng công thức $l = R\alpha$:** Lấy thẳng $30\text{ cm} \times 120^\circ = 3\,600$ là sai hoàn toàn! Phải đổi $120^\circ = \dfrac{2\pi}{3}\text{ rad}$ trước.
2. **Quên dấu âm khi góc quay cùng chiều kim đồng hồ (hoặc tưởng góc âm luôn nằm ở nửa dưới đường tròn):** Góc $-\dfrac{5\pi}{4}$ quay theo chiều âm vượt quá $-\pi$ nên điểm biểu diễn nằm ở **nửa trên** (góc phần tư thứ II)!
3. **Đếm cộng dồn các điểm trùng nhau khi hợp hai họ góc lượng giác:** Trước khi đếm tổng số điểm biểu diễn của hai họ $\alpha_1$ và $\alpha_2$, phải quy về $[0; 2\pi)$ để kiểm tra xem họ này có nằm lọt vào (hoặc giao với) họ kia không!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Độ dài cung tròn)
Một bánh xe đạp có bán kính $R = 30\text{ cm}$. Khi bánh xe quay được một góc $120^\circ$, một điểm nằm trên vành bánh xe đi được một cung tròn có độ dài bằng $k\pi\text{ (cm)}$. Tìm giá trị của $k$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Đổi góc quay từ độ sang radian:
  $$120^\circ = \frac{120 \cdot \pi}{180} = \frac{2\pi}{3}\text{ (rad)}$$
- Áp dụng công thức độ dài cung tròn $l = R\alpha$:
  $$l = 30 \cdot \frac{2\pi}{3} = 20\pi\text{ (cm)}$$
- Đối chiếu với $k\pi$, suy ra $k = 20$.
- **Đáp số:** `20` *(Bẫy: quên đổi sang radian mà nhân $30 \cdot 120$ sẽ sai ngay).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy góc âm & góc lớn trên 4 góc phần tư)
Trên đường tròn lượng giác gốc $A(1; 0)$, xét $4$ góc lượng giác sau:
(1) $\alpha_1 = -\dfrac{5\pi}{4}$ $\qquad$ (2) $\alpha_2 = 600^\circ$ $\qquad$ (3) $\alpha_3 = \dfrac{17\pi}{3}$ $\qquad$ (4) $\alpha_4 = -210^\circ$
Hỏi có bao nhiêu góc trong $4$ góc trên có điểm biểu diễn nằm ở **góc phần tư thứ II**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đưa từng góc về khoảng chuẩn $[0; 2\pi)$ hoặc $[0^\circ; 360^\circ)$ bằng cách cộng/trừ bội nguyên của $2\pi$ (hay $360^\circ$):
  + (1) $-\dfrac{5\pi}{4} + 2\pi = \dfrac{3\pi}{4} \in \left(\dfrac{\pi}{2}; \pi\right)$ $\longrightarrow$ Thuộc **góc phần tư II**.
  + (2) $600^\circ - 360^\circ = 240^\circ \in (180^\circ; 270^\circ)$ $\longrightarrow$ Thuộc góc phần tư III (Loại).
  + (3) $\dfrac{17\pi}{3} - 4\pi = \dfrac{5\pi}{3} \in \left(\dfrac{3\pi}{2}; 2\pi\right)$ $\longrightarrow$ Thuộc góc phần tư IV (Loại).
  + (4) $-210^\circ + 360^\circ = 150^\circ \in (90^\circ; 180^\circ)$ $\longrightarrow$ Thuộc **góc phần tư II**.
- Vậy có $2$ góc thỏa mãn là (1) và (4).
- **Đáp số:** `2` *(Bẫy: nghĩ góc âm phải nằm ở phần tư III hoặc IV nên loại nhầm (1) và (4)).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Góc lượng giác của kim đồng hồ)
Kim phút của một chiếc đồng hồ quay đều theo chiều kim đồng hồ. Trong khoảng thời gian từ $14\text{ giờ } 10\text{ phút}$ đến $14\text{ giờ } 35\text{ phút}$, góc lượng giác mà kim phút quét được có số đo bằng bao nhiêu độ? *(Chú ý lấy đúng dấu âm/dương theo quy ước lượng giác).*

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Khoảng thời gian kim phút đã quay là: $35 - 10 = 25\text{ (phút)}$.
- Trong $60$ phút ($1$ giờ), kim phút quay đủ $1$ vòng ($360^\circ$), nên mỗi phút kim phút quay được góc có độ lớn $\dfrac{360^\circ}{60} = 6^\circ$.
- Độ lớn góc quét trong $25$ phút là $25 \cdot 6^\circ = 150^\circ$.
- Vì kim đồng hồ chạy **cùng chiều kim đồng hồ** — tức là **chiều âm** của góc lượng giác — nên số đo góc lượng giác phải mang dấu âm: $-150^\circ$.
- **Đáp số:** `-150` *(Bẫy: quên dấu âm do quay cùng chiều kim đồng hồ sẽ trả lời nhầm thành `150`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Hợp hai họ góc & Diện tích đa giác nội tiếp)
Trên đường tròn lượng giác gốc $A(1; 0)$, xét tập hợp tất cả các điểm biểu diễn cho hai họ góc lượng giác:
$$\alpha_1 = \frac{\pi}{6} + \frac{k\pi}{2} \quad \text{và} \quad \alpha_2 = -\frac{\pi}{3} + k\pi \qquad (k \in \mathbb{Z})$$
Gọi $n$ là số điểm biểu diễn **phân biệt** trên đường tròn lượng giác và $S$ là diện tích đa giác lồi có các đỉnh là $n$ điểm đó. Tính tổng $n + S$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Xét họ $\alpha_1 = \dfrac{\pi}{6} + \dfrac{k\pi}{2} = \dfrac{\pi}{6} + \dfrac{k2\pi}{4}$: trên $[0; 2\pi)$ có đúng $4$ điểm biểu diễn ứng với $k = 0, 1, 2, 3$:
  $$\frac{\pi}{6},\quad \frac{2\pi}{3},\quad \frac{7\pi}{6},\quad \frac{5\pi}{3}$$
- Xét họ $\alpha_2 = -\dfrac{\pi}{3} + k\pi$: trên $[0; 2\pi)$ có $2$ điểm biểu diễn ứng với $k = 1, 2$:
  $$\frac{2\pi}{3} \quad \text{và} \quad \frac{5\pi}{3}$$
- Nhận thấy cả $2$ điểm của $\alpha_2$ **đều trùng hoàn toàn** với $2$ điểm trong họ $\alpha_1$! Do đó tổng số điểm biểu diễn phân biệt chỉ là **$n = 4$** (không phải $6$!).
- Bốn điểm này cách đều nhau góc $\dfrac{\pi}{2}$ trên đường tròn lượng giác bán kính $R = 1$, nên tạo thành một **hình vuông** nội tiếp đường tròn bán kính $R = 1$ (có hai đường chéo vuông góc độ dài $d = 2R = 2$).
- Diện tích hình vuông là $S = \dfrac{1}{2} d^2 = \dfrac{1}{2} \cdot 2^2 = 2$.
- Vậy $n + S = 4 + 2 = 6$.
- **Đáp số:** `6` *(Bẫy: không kiểm tra điểm trùng nhau nên đếm nhầm $n = 4 + 2 = 6$ điểm).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 01 – Dạng 01: Đổi đơn vị Độ ↔ Radian & Đường tròn lượng giác (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có đổi độ sang radian trước khi dùng l = Rα không, có đưa góc âm về [0; 2π) đúng trước khi xác định góc phần tư không, có nhớ quy ước chiều âm kim đồng hồ không, hay ở Câu 4 có kiểm tra sự trùng nhau giữa các họ nghiệm không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm số điểm biểu diễn của họ góc kπ/3 và diện tích lục giác tạo thành để tôi luyện tiếp.
```

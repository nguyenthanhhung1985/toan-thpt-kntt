# 🔹 Bài 7 (Lớp 12) – Dạng 04: Ứng dụng thực tế Hệ tọa độ $Oxyz$ (`Bài 2.15, 2.16` SGK)

> **Mục tiêu:** Mô hình hóa các bài toán không gian 3D thực tế trong SGK Kết nối tri thức (góc phòng treo đèn, trạm kiểm soát không lưu theo hướng Đông–Tây–Nam–Bắc, quỹ đạo Flycam / máy bay chuyển động đều với vectơ vận tốc $\vec{v}$).

---

## 1. Bảng quy ước Thực tế vào Hệ trục $Oxyz$

| Tình huống thực tế | Quy ước chuẩn | Chú ý dấu tọa độ |
|---|---|---|
| **Căn phòng / Nhà hộp chữ nhật** (`Bài 2.15`) | Gốc $O$ tại một góc sàn nhà, $Ox$ theo chiều dài, $Oy$ theo chiều rộng, $Oz$ hướng lên trần. | Đèn treo thõng xuống $h$ mét từ trần cao $H$ thì cao độ $z = \mathbf{H - h}$. |
| **Radar / Không lưu địa lý** (`Bài 2.16`) | Gốc $O$ tại trạm radar; $Ox \rightarrow$ **Đông**, $Oy \rightarrow$ **Bắc**, $Oz \rightarrow$ **lên trời**. | • Hướng **Tây**: $x < 0$.<br>• Hướng **Nam**: $y < 0$. |
| **Chuyển động thẳng đều** theo vectơ vận tốc $\vec{v}$ | Sau thời gian $t$, vectơ dịch chuyển là $\overrightarrow{AM} = t \cdot \vec{v}$. | Tọa độ mới: **$M = A + t\cdot \vec{v}$** (nhớ đổi đồng bộ đơn vị thời gian!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu âm với hướng Tây và hướng Nam** trong các bài toán bản đồ / không lưu (`Bài 2.16` SGK).
2. **Đơn vị thời gian không khớp với đơn vị vận tốc:** Vận tốc cho theo $\text{km/giờ}$ nhưng thời gian hỏi sau $15\text{ phút}$ $\rightarrow$ phải đổi thành $0{,}25\text{ giờ}$ trước khi nhân $t \cdot \vec{v}$!
3. **Tính sai cao độ đèn treo trên trần:** Đèn cách trần $0{,}8\text{ m}$ trong phòng cao $4\text{ m}$ thì cao độ so với sàn là $4 - 0{,}8 = 3{,}2\text{ m}$ (không phải $0{,}8\text{ m}$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Treo đèn trong căn phòng — Bài 2.15 SGK)
Một căn phòng hình hộp chữ nhật có chiều dài $8\text{ m}$, chiều rộng $6\text{ m}$ và chiều cao $4\text{ m}$. Chọn hệ trục tọa độ $Oxyz$ với gốc $O$ tại một góc nền phòng, trục $Ox$ dọc theo chiều dài ($8\text{ m}$), trục $Oy$ dọc theo chiều rộng ($6\text{ m}$) và trục $Oz$ thẳng đứng hướng lên trần ($4\text{ m}$). Một chiếc đèn chùm được treo chính giữa trần nhà bằng một dây treo dài $0{,}8\text{ m}$. Gọi tọa độ bóng đèn là $(x; y; z)$. Tính tổng $x + y + z$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Chính giữa trần nhà nằm ở một nửa chiều dài ($x = \dfrac{8}{2} = 4$), một nửa chiều rộng ($y = \dfrac{6}{2} = 3$) và ở độ cao trần ($z_{\text{trần}} = 4$).
- Vì đèn treo thõng xuống $0{,}8\text{ m}$ so với trần nên cao độ của bóng đèn là:
  $$z = 4 - 0{,}8 = 3{,}2\text{ (m)}$$
- Tọa độ bóng đèn là $(4; 3; 3{,}2)$, suy ra $x + y + z = 4 + 3 + 3{,}2 = 10{,}2$.
- **Đáp số:** `10,2` *(Bẫy: lấy nhầm $z = 0{,}8$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Trạm không lưu theo hướng Đông – Bắc – Độ cao — Bài 2.16 SGK)
Một trạm kiểm soát không lưu đặt tại gốc tọa độ $O(0; 0; 0)$ trong không gian $Oxyz$ (đơn vị trên mỗi trục là $1\text{ km}$), với tia $Ox$ hướng về phía **Đông**, tia $Oy$ hướng về phía **Bắc** và tia $Oz$ hướng thẳng đứng lên trời. Tại một thời điểm, chiếc máy bay đang ở vị trí cách trạm $12\text{ km}$ về phía **Tây**, $5\text{ km}$ về phía **Nam** và ở độ cao $8\text{ km}$. Gọi tọa độ máy bay lúc này là $(a; b; c)$. Tính giá trị biểu thức $a + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì tia $Ox$ hướng về phía Đông nên phía **Tây** nằm trên tia đối của $Ox$ $\Rightarrow a = -12$.
- Vì tia $Oy$ hướng về phía Bắc nên phía **Nam** nằm trên tia đối của $Oy$ $\Rightarrow b = -5$.
- Độ cao $8\text{ km}$ theo tia $Oz$ $\Rightarrow c = 8$.
- Tọa độ máy bay là $(-12; -5; 8)$, nên $a + b + c = -12 + (-5) + 8 = -9$.
- **Đáp số:** `-9` *(Bẫy: quên dấu âm ở hướng Tây và Nam ra $12 + 5 + 8 = 25$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Độ dài quãng đường bay thẳng của Flycam)
Trong không gian $Oxyz$ (đơn vị trên mỗi trục là $1\text{ m}$), một chiếc Flycam cất cánh từ vị trí $A(10; 20; 5)$ và bay thẳng đều đến vị trí $B(16; 28; 29)$. Tính độ dài quãng đường bay thẳng $AB$ của chiếc Flycam (đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Xác định vectơ dịch chuyển $\overrightarrow{AB}$:
  $$\overrightarrow{AB} = (16 - 10;\; 28 - 20;\; 29 - 5) = (6; 8; 24)$$
- Độ dài quãng đường bay thẳng từ $A$ đến $B$ là độ dài của vectơ $\overrightarrow{AB}$ (đường chéo hình hộp chữ nhật $6 \times 8 \times 24$):
  $$AB = \left|\overrightarrow{AB}\right| = \sqrt{6^2 + 8^2 + 24^2} = \sqrt{36 + 64 + 576} = \sqrt{676} = 26\text{ (m)}$$
- **Đáp số:** `26`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Vị trí máy bay chuyển động thẳng đều theo vectơ vận tốc)
Với hệ trục tọa độ kiểm soát không lưu ở Câu 2 (đơn vị $\text{km}$): lúc $t = 0$, một chiếc máy bay ở vị trí $A(20; -10; 4)$ và bay thẳng đều với vectơ vận tốc $\vec{v} = (120; 80; 2)$ ($\text{km/giờ}$). Hỏi sau đúng $15$ phút kể từ lúc $t = 0$, máy bay đang ở tọa độ $M(x; y; z)$. Tính tổng $x + y + z$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đổi đơn vị thời gian cho khớp với $\text{km/giờ}$: $t = 15\text{ phút} = \dfrac{15}{60} = 0{,}25\text{ (giờ)}$.
- Vectơ dịch chuyển của máy bay sau $0{,}25$ giờ là:
  $$\overrightarrow{AM} = t \cdot \vec{v} = 0{,}25 \cdot (120; 80; 2) = (30; 20; 0{,}5)$$
- Tọa độ của máy bay $M(x; y; z)$ lúc này là:
  $$\begin{cases} x = 20 + 30 = 50 \\ y = -10 + 20 = 10 \\ z = 4 + 0{,}5 = 4{,}5 \end{cases} \Rightarrow M(50; 10; 4{,}5)$$
- Tổng các tọa độ: $x + y + z = 50 + 10 + 4{,}5 = 64{,}5$.
- **Đáp số:** `64,5`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 7 – Dạng 04: Ứng dụng thực tế Oxyz (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có đặt đúng dấu âm cho hướng Tây và hướng Nam không, và ở Câu 4 có đổi đúng 15 phút thành 0,25 giờ trước khi nhân với vectơ vận tốc không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: ở Câu 2, khoảng cách đường chim bay từ trạm kiểm soát không lưu O đến chiếc máy bay lúc đó bằng bao nhiêu km (làm tròn đến hàng phần mười)?
```

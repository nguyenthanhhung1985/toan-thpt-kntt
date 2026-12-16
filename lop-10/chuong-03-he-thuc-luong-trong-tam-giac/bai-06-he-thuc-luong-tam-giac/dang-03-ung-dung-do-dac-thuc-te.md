# 🔹 Bài 06 – Dạng 03: Ứng dụng Hệ thức lượng vào đo đạc thực tế

> **Mục tiêu:** Đọc hiểu mô tả thực địa (góc nâng, góc chuyển hướng tàu, hai điểm ngắm thẳng hàng hoặc vuông góc chân tháp), vẽ đúng mô hình tam giác và áp dụng linh hoạt Định lí Sin – Cosin để đo gián tiếp khoảng cách, chiều cao.

---

## 1. Quy trình 4 bước giải bài toán đo đạc thực tế
- **Bước 1 (Vẽ hình phác thảo & đặt tên điểm):** Chuyển các đối tượng thực tế (bờ sông, tháp, con tàu, hai trạm quan sát) thành các điểm $A, B, C, H, S\dots$
- **Bước 2 (Chuyển góc thực tế thành góc trong của tam giác):**
  + **Góc chuyển hướng đi lệch $\alpha$ so với hướng cũ:** Góc trong tam giác là góc kề bù **$180^\circ - \alpha$** (không phải $\alpha$!).
  + **Góc nâng từ hai điểm thẳng hàng với chân tháp:** Dùng tính chất góc ngoài tam giác $\widehat{DBC} = \widehat{DAC} + \widehat{ADB}$ để tìm góc nhọn trên đỉnh $\widehat{ADB}$.
  + **Phương hướng Đông – Tây – Nam – Bắc:** Đông vuông góc Bắc/Nam ($\widehat{AHB} = 90^\circ$); Đông-Bắc hợp với hướng Đông hoặc Bắc góc $45^\circ$.
- **Bước 3 (Chọn công thức giải):** Dùng Định lí Sin để tìm cạnh chéo trung gian trước, sau đó dùng tỉ số lượng giác trong tam giác vuông hoặc Định lí Cosin để ra kết quả.
- **Bước 4 (Kiểm tra đơn vị & làm tròn):** Kiểm tra xem đề hỏi khoảng cách đơn vị mét/km và có yêu cầu làm tròn hay không.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm "góc chuyển hướng" thành góc trong của tam giác:** Tàu đi hướng Đông rồi rẽ lệch lên $60^\circ$ so với hướng đi ban đầu thì góc giữa hai đoạn đường đi phải là $180^\circ - 60^\circ = 120^\circ$!
2. **Đo chiều cao tháp mà quên cộng chiều cao giác kế (mắt người ngắm):** *(Lưu ý đọc kỹ đề xem góc nâng đo từ mặt đất hay từ máy đo cao $1{,}5\text{ m}$ đặt trên chân đế!).*
3. **Nhầm vị trí hai điểm ngắm khi giải tam giác tù:** Khi điểm $B$ nằm gần chân tháp hơn điểm $A$, góc nâng tại $B$ luôn **lớn hơn** góc nâng tại $A$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đo khoảng cách qua hồ nước)
Để đo khoảng cách giữa hai điểm $A$ và $B$ nằm ở hai bên bờ một hồ nước, người ta chọn một vị trí $C$ trên bờ sao cho đo được $AC = 50\text{ m}$, $BC = 80\text{ m}$ và góc $\widehat{ACB} = 60^\circ$. Hỏi khoảng cách $AB$ bằng bao nhiêu mét?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng Định lí Cosin cho tam giác $ABC$:
  $$AB^2 = AC^2 + BC^2 - 2\cdot AC\cdot BC\cdot \cos 60^\circ$$
  $$AB^2 = 50^2 + 80^2 - 2\cdot 50\cdot 80\cdot \frac{1}{2} = 2500 + 6400 - 4000 = 4900$$
- Suy ra $AB = \sqrt{4900} = 70\text{ m}$.
- **Đáp số:** `70`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy góc chuyển hướng $180^\circ - \alpha$)
Một tàu thủy xuất phát từ cảng $A$ đi thẳng về hướng Đông được $70\text{ km}$ thì tới vị trí $B$. Tại $B$, tàu rẽ sang trái, đi theo hướng lệch lên một góc $60^\circ$ **so với hướng đi ban đầu** thêm $80\text{ km}$ nữa thì tới đảo $C$. Tính khoảng cách theo đường chim bay từ cảng $A$ tới đảo $C$ (đơn vị: km).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì hướng rẽ tại $B$ tạo với **tia kéo dài** của đoạn $AB$ một góc $60^\circ$, nên góc trong của tam giác $ABC$ tại đỉnh $B$ là góc kề bù:
  $$\widehat{ABC} = 180^\circ - 60^\circ = 120^\circ$$
- Áp dụng Định lí Cosin cho tam giác $ABC$ có $AB = 70\text{ km}$, $BC = 80\text{ km}$, $\widehat{ABC} = 120^\circ$:
  $$AC^2 = 70^2 + 80^2 - 2\cdot 70\cdot 80\cdot \cos 120^\circ = 4900 + 6400 - 11200\cdot \left(-\frac{1}{2}\right) = 16900$$
- Suy ra $AC = \sqrt{16900} = 130\text{ km}$.
- **Đáp số:** `130` *(Bẫy: lấy nhầm góc trong $\widehat{ABC} = 60^\circ$ sẽ tính ra $\sqrt{5700} \approx 75{,}5$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Đo chiều cao tháp không tới được chân)
Để đo chiều cao $CD$ của một ngọn tháp nằm trên gò đất (không đo trực tiếp được đến chân tháp $C$), một nhóm học sinh chọn hai điểm $A$ và $B$ trên cùng mặt phẳng ngang thẳng hàng với $C$ ($B$ nằm giữa $A$ và $C$), cách nhau $AB = 20\sqrt{3}\text{ m}$. Đo từ mặt đất tại $A$ được góc nâng tới đỉnh $D$ là $\widehat{DAC} = 30^\circ$, tại $B$ được góc nâng là $\widehat{DBC} = 60^\circ$. Tính chiều cao $CD$ của ngọn tháp (đơn vị: mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Xét tam giác $ABD$, góc $\widehat{DBC} = 60^\circ$ là góc ngoài tại đỉnh $B$ nên:
  $$\widehat{DBC} = \widehat{DAB} + \widehat{ADB} \Rightarrow \widehat{ADB} = 60^\circ - 30^\circ = 30^\circ$$
- Suy ra $\widehat{ADB} = \widehat{DAB} = 30^\circ$, nên tam giác $ABD$ cân tại $B$, do đó:
  $$BD = AB = 20\sqrt{3}\text{ m}$$
- Xét tam giác $BCD$ vuông tại $C$:
  $$CD = BD \cdot \sin 60^\circ = 20\sqrt{3} \cdot \frac{\sqrt{3}}{2} = 30\text{ (m)}$$
- **Đáp số:** `30` *(Bẫy: nhầm $BC = AB$ rồi tính $CD = 20\sqrt{3}\tan 60^\circ = 60$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Bài toán không gian qua hai trạm quan sát)
Một cột ăng-ten $SH$ dựng thẳng đứng trên mặt đất bằng phẳng ($H$ là chân cột). Đặt hai trạm quan sát trên mặt đất tại $A$ và $B$ sao cho trạm $A$ nằm đúng hướng **Đông** của chân cột $H$, trạm $B$ nằm đúng hướng **Nam** của chân cột $H$, và khoảng cách giữa hai trạm là $AB = 56\text{ m}$. Từ $A$ và $B$ ngắm lên đỉnh $S$ thu được các góc nâng lần lượt là $\widehat{SAH} = 45^\circ$ và $\widehat{SBH} = 30^\circ$. Tính chiều cao $h = SH$ của cột ăng-ten (đơn vị: mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $h = SH > 0$ là chiều cao cột ăng-ten:
  + Trong tam giác vuông $SHA$ ($\widehat{H} = 90^\circ$): $\widehat{SAH} = 45^\circ \Rightarrow HA = SH \cdot \cot 45^\circ = h$.
  + Trong tam giác vuông $SHB$ ($\widehat{H} = 90^\circ$): $\widehat{SBH} = 30^\circ \Rightarrow HB = SH \cdot \cot 30^\circ = h\sqrt{3}$.
- Vì $A$ ở hướng Đông và $B$ ở hướng Nam của $H$ nên $HA \perp HB$, tức là $\widehat{AHB} = 90^\circ$.
- Áp dụng định lí Pythagore (hoặc Định lí Cosin với $\cos 90^\circ = 0$) cho tam giác $HAB$ trên mặt đất:
  $$AB^2 = HA^2 + HB^2 = h^2 + (h\sqrt{3})^2 = 4h^2 \Rightarrow AB = 2h$$
- Thay $AB = 56\text{ m}$, ta được $2h = 56 \Leftrightarrow h = 28\text{ m}$.
- **Đáp số:** `28` *(Bẫy: quên rằng $HB = h\sqrt{3}$ mà tính nhầm $HB = \dfrac{h}{\sqrt{3}}$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 06 – Dạng 03: Ứng dụng Hệ thức lượng vào đo đạc thực tế (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi bản tóm tắt mô hình và lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay xem tôi có xác định đúng góc trong tam giác khi tàu chuyển hướng (180° - α) không, có dùng đúng góc ngoài ở bài toán hai điểm ngắm thẳng hàng không, hay có bị nhầm giữa tan và cot khi tính HA, HB theo chiều cao h không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán đo khoảng cách trên bờ sông dùng Định lí Sin để tôi luyện thêm.
```

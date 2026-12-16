# 🔹 Bài 12 – Dạng 01: Sai số tuyệt đối, Tương đối & Quy tròn số gần đúng

> **Mục tiêu:** Phân biệt chính xác số đúng ($\overline{a}$) với số gần đúng ($a$), tính đúng sai số tuyệt đối/tương đối và áp dụng không bao giờ nhầm quy tắc quy tròn theo độ chính xác $d$.

---

## 1. Công thức & Quy tắc quy tròn chuẩn SGK Toán 10 KNTT
- **Sai số tuyệt đối** của số gần đúng $a$ so với số đúng $\overline{a}$:
  $$\Delta_a = |\overline{a} - a|$$
- **Độ chính xác $d$:** Khi viết $\overline{a} = a \pm d$, có nghĩa là $\Delta_a \le d$ (tức $a - d \le \overline{a} \le a + d$).
- **Sai số tương đối:**
  $$\delta_a = \frac{\Delta_a}{|a|} \le \frac{d}{|a|}$$
  *(Chú ý: mẫu số là **$|a|$** — giá trị tuyệt đối của số gần đúng; $\delta_a$ càng nhỏ thì phép đo càng chính xác).*
- **Quy tắc quy tròn số gần đúng $a$ với độ chính xác $d$ cho trước (3 bước chuẩn):**
  1. Tìm **chữ số khác $0$ đầu tiên bên trái** của số $d$, xem nó nằm ở **hàng nào** (gọi là hàng $h$).
  2. Dịch sang **bên trái $1$ hàng** so với hàng $h$ (tức là hàng liền trước lớn hơn hàng $h$).
  3. Làm tròn số $a$ đến đúng hàng vừa tìm được ở Bước 2:
     - Chữ số bỏ đi đầu tiên `< 5`: giữ nguyên.
     - Chữ số bỏ đi đầu tiên `>= 5`: cộng $1$ vào hàng làm tròn (và thay các chữ số phần nguyên bỏ đi bằng số `0`).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Làm tròn đúng ngay tại hàng của chữ số khác $0$ của $d$:** Thấy $d = 0{,}02$ (hàng phần trăm) liền làm tròn $a$ đến hàng phần trăm! **Sai!** Phải dịch sang trái 1 hàng $\rightarrow$ làm tròn đến **hàng phần chục**! Tương tự, $d = 3\,000$ (hàng nghìn) thì phải làm tròn đến **hàng chục nghìn**.
2. **Chia nhầm cho số đúng $\overline{a}$ khi tính sai số tương đối:** Công thức chuẩn là $\delta_a = \dfrac{\Delta_a}{|a|}$ (chia cho số gần đúng $a$).
3. **Quên nhân hệ số ở bài toán sai số của chu vi, diện tích:** Nếu sai số một cạnh là $\pm 0{,}2\text{ cm}$ thì sai số của $2$ lần cạnh đó phải nhân đôi lên thành $\pm 0{,}4\text{ cm}$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Một học sinh đo chiều cao thực tế của một bình nước là $\overline{h} = 2{,}45\text{ dm}$ nhưng ghi kết quả gần đúng là $h = 2{,}5\text{ dm}$. Tính **sai số tương đối** $\delta_h$ của phép đo trên (tính theo đơn vị phần trăm `%`).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính sai số tuyệt đối:
  $$\Delta_h = |\overline{h} - h| = |2{,}45 - 2{,}5| = 0{,}05\text{ (dm)}$$
- Tính sai số tương đối:
  $$\delta_h = \frac{\Delta_h}{|h|} = \frac{0{,}05}{2{,}5} = 0{,}02 = 2\%$$
- **Đáp số:** `2` *(Bẫy: chia cho $\overline{h} = 2{,}45$ thay vì $h = 2{,}5$ sẽ ra số thập phân lẻ).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy hàng quy tròn thập phân)
Cho số gần đúng $a = 23{,}4758$ với độ chính xác $d = 0{,}02$. Hãy viết số quy tròn của số gần đúng $a$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Chữ số khác $0$ đầu tiên bên trái của $d = 0{,}02$ là chữ số $2$, nằm ở **hàng phần trăm**.
- Dịch sang trái $1$ hàng, ta cần quy tròn số $a$ đến **hàng phần chục**.
- Ở số $a = 23{,}4758$: chữ số hàng phần chục là $4$, chữ số đứng ngay sau nó là $7 \ge 5$ nên ta làm tròn lên thành $23{,}5$.
- **Đáp số:** `23,5` *(Bẫy: thấy $d = 0{,}02$ có 2 chữ số thập phân nên làm tròn thành `23,48`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Quy tròn số nguyên lớn)
Theo số liệu thống kê, dân số của một thành phố được ghi nhận là $\overline{N} = 1\,483\,620 \pm 3\,000$ (người). Hãy viết số quy tròn của số gần đúng $a = 1\,483\,620$ với độ chính xác $d = 3\,000$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Chữ số khác $0$ đầu tiên bên trái của $d = 3\,000$ là chữ số $3$, nằm ở **hàng nghìn**.
- Dịch sang trái $1$ hàng, ta phải quy tròn số $a = 1\,483\,620$ đến **hàng chục nghìn**.
- Chữ số ở hàng chục nghìn là $8$, chữ số ngay sau (hàng nghìn) là $3 < 5$ nên giữ nguyên $8$ và thay các chữ số hàng nghìn, trăm, chục, đơn vị bằng chữ số `0`.
- Số quy tròn nhận được là $1\,480\,000$.
- **Đáp số:** `1480000` *(Bẫy: làm tròn đến hàng nghìn thành `1484000`, hoặc bỏ quên 4 chữ số `0` phía sau).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Sai số gián tiếp của chu vi)
Thực hiện hai phép đo độc lập cho chiều dài và chiều rộng của một tấm kim loại hình chữ nhật thu được kết quả:
$$x = 12{,}4\text{ cm} \pm 0{,}2\text{ cm} \quad \text{và} \quad y = 8{,}2\text{ cm} \pm 0{,}1\text{ cm}$$
Gọi $\overline{P}$ là chu vi thực tế của tấm kim loại đó. Nếu lấy giá trị gần đúng của chu vi là $P = 2(12{,}4 + 8{,}2) = 41{,}2\text{ cm}$ thì **sai số tuyệt đối** $\Delta_P = |\overline{P} - P|$ tối đa có thể bằng bao nhiêu cm?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Từ kết quả phép đo, giá trị thực tế $\overline{x}$ và $\overline{y}$ nằm trong các đoạn:
  $$12{,}4 - 0{,}2 \le \overline{x} \le 12{,}4 + 0{,}2 \Leftrightarrow 12{,}2 \le \overline{x} \le 12{,}6$$
  $$8{,}2 - 0{,}1 \le \overline{y} \le 8{,}2 + 0{,}1 \Leftrightarrow 8{,}1 \le \overline{y} \le 8{,}3$$
- Cộng hai bất đẳng thức rồi nhân với $2$, chu vi thực tế $\overline{P} = 2(\overline{x} + \overline{y})$ bị chặn bởi:
  $$2(12{,}2 + 8{,}1) \le \overline{P} \le 2(12{,}6 + 8{,}3) \Leftrightarrow 40{,}6 \le \overline{P} \le 41{,}8$$
- Đối chiếu với giá trị gần đúng $P = 41{,}2\text{ cm}$, ta có:
  $$-0{,}6 \le \overline{P} - 41{,}2 \le 0{,}6 \Leftrightarrow \Delta_P = |\overline{P} - 41{,}2| \le 0{,}6\text{ (cm)}$$
- Vậy sai số tuyệt đối $\Delta_P$ tối đa bằng $0{,}6\text{ cm}$.
- **Đáp số:** `0,6` *(Bẫy: cộng thẳng hai độ chính xác $0{,}2 + 0{,}1 = 0{,}3$ mà quên nhân $2$ của công thức chu vi).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 12 – Dạng 01: Số gần đúng & Sai số (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có dịch sang trái 1 hàng so với chữ số khác 0 đầu tiên của độ chính xác d khi quy tròn không, có chia đúng cho |a| khi tính sai số tương đối không, hay ở Câu 4 có tính đúng khoảng chặn của chu vi/diện tích không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán quy tròn mới (một số thập phân và một số nguyên lớn) để tôi luyện phản xạ.
```

# 🔹 Bài 22 (Lớp 11) – Dạng 04: Bài toán thực tế & Hình không gian tổng hợp nâng cao

> **Mục tiêu:** Mô hình hóa các tình huống thực tế quen thuộc trong SGK Kết nối tri thức (cánh cửa mở, kết cấu nhà gỗ truyền thống, kim tự tháp) sang đường thẳng trong không gian, đồng thời xử lý trọn vẹn bài toán hai trường hợp góc của đường trung bình tứ diện.

---

## 1. Bảng chuyển hóa mô hình thực tế thường gặp

| Tình huống thực tế (SGK KNTT) | Mô hình hình học tương ứng | Lưu ý tính góc |
|---|---|---|
| **Cánh cửa hình chữ nhật mở** | Hai hình chữ nhật $ABCD$ và $ABC'D'$ chung cạnh bản lề thẳng đứng $AB$ | Mép ngang $BC \perp AB$ nên $BC$ luôn vuông góc với mọi mép đứng $C'D'$ (dù mở góc nào!). |
| **Nhà gỗ truyền thống** | Cột đứng vuông góc mặt nền; **quá giang** nằm ngang; **hoành** nằm ngang $\perp$ quá giang; **rui** nghiêng theo mái | Hoành vừa $\perp$ quá giang vừa $\perp$ cột đứng $\Rightarrow$ Hoành $\perp$ rui (chéo nhau). |
| **Kim tự tháp / Mái chóp đều** | Hình chóp tứ giác đều $S.ABCD$ (đáy hình vuông, $4$ cạnh bên bằng nhau) | Các mặt bên là các tam giác cân tại $S$ (nếu cạnh bên = cạnh đáy thì là tam giác đều!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Đọc thiếu dữ kiện hình học ẩn trong mô tả thực tế:** Ví dụ "cột dựng thẳng đứng vuông góc với mặt nền" nghĩa là góc với mọi đường nằm ngang đều bằng $90^\circ$.
2. **Nhầm vị trí hai thanh giằng chéo nhau và cắt nhau trong kiến trúc:** Cần xác định rõ hai thanh nào cùng nằm trong mặt phẳng vì kèo (vuông góc mặt nền), thanh nào chạy dọc mái nhà.
3. **Bỏ sót trường hợp thứ hai khi biết trước $(AB, CD) = 60^\circ$:** Nếu dựng $MP \parallel CD$ và $NP \parallel AB$, thì góc tam giác $\widehat{MPN}$ có thể bằng **$60^\circ$ HOẶC $120^\circ$** — dẫn đến có hai giá trị độ dài đoạn nối trung điểm $MN$ khác nhau!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Cánh cửa xoay quanh bản lề)
Một cánh cửa hình chữ nhật $ABCD$ được gắn bản lề thẳng đứng dọc theo cạnh $AB$. Từ vị trí đóng ban đầu $ABC'D'$, người ta mở cánh cửa xoay quanh trục $AB$ một góc $40^\circ$. Gọi $\alpha$ là góc giữa hai mép dưới $AD$ và $AD'$, gọi $\beta$ là góc giữa mép trên $BC$ của cánh cửa và cạnh đứng $C'D'$ của khung cửa. Tính tổng $\alpha + \beta$ (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Khi mở cửa một góc $40^\circ$ quanh bản lề $AB$, hai mép dưới $AD$ và $AD'$ cùng vuông góc với trục đứng $AB$ nên $\alpha = (AD, AD') = \widehat{DAD'} = 40^\circ$.
- Vì khung cửa $ABC'D'$ và cánh cửa $ABCD$ đều là hình chữ nhật nên $C'D' \parallel AB$ và $BC \perp AB$.
- Do đó $(BC, C'D') = (BC, AB) = 90^\circ \Rightarrow \beta = 90^\circ$ (không phụ thuộc vào góc mở cửa!).
- Vậy $\alpha + \beta = 40^\circ + 90^\circ = 130^\circ$.
- **Đáp số:** `130`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Cấu kiện nhà gỗ truyền thống)
Trong một khung vì kèo nhà gỗ truyền thống (nằm trong một mặt phẳng thẳng đứng vuông góc với mặt nền), thanh **cột** dựng thẳng đứng vuông góc với mặt nền, thanh **quá giang** đặt nằm ngang nối hai đầu cột, còn thanh **rui** đặt nghiêng theo mái dốc tạo với phương ngang của quá giang một góc $32^\circ$. Tính số đo góc (đơn vị độ) giữa thanh **rui** và thanh **cột đứng**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì thanh cột dựng thẳng đứng vuông góc với mặt nền và quá giang nằm ngang nên góc giữa cột và quá giang bằng $90^\circ$.
- Ba thanh cột, quá giang và rui cùng nằm trong mặt phẳng thẳng đứng của vì kèo, tạo thành một tam giác vuông có một góc nhọn bằng $32^\circ$ (góc giữa rui và quá giang).
- Do đó góc giữa thanh rui và cột đứng bằng:
  $$90^\circ - 32^\circ = 58^\circ$$
- **Đáp số:** `58`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Mái che hình chóp tứ giác đều)
Một mái che hình chóp tứ giác đều $S.ABCD$ có các cạnh đáy và các cạnh bên đều dài $6\text{ m}$. Gọi $M$ là trung điểm của cạnh bên $SC$. Tính số đo góc (đơn vị độ) giữa thanh giằng $BM$ và cạnh đáy $AD$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì đáy $ABCD$ là hình vuông nên $AD \parallel BC$.
- Suy ra góc cần tìm là: $(BM, AD) = (BM, BC) = \widehat{MBC}$ (vì $BM$ nằm trong $\triangle SBC$).
- Theo giả thiết, $\triangle SBC$ có $SB = SC = BC = 6\text{ m}$ nên là **tam giác đều**, và $BM$ là đường trung tuyến ứng với cạnh $SC$ nên đồng thời là đường phân giác của góc $\widehat{SBC} = 60^\circ$.
- Do đó $\widehat{MBC} = \dfrac{60^\circ}{2} = 30^\circ$.
- **Đáp số:** `30`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Hai trường hợp độ dài đường nối trung điểm)
Cho tứ diện $ABCD$ có $AB = 6$, $CD = 8$, biết góc giữa hai đường thẳng $AB$ và $CD$ bằng $60^\circ$. Gọi $M, N$ lần lượt là trung điểm của $AD$ và $BC$. Tùy thuộc vào hình dạng cụ thể của tứ diện trong không gian, độ dài $MN$ có thể nhận đúng một trong hai giá trị $d_1 < d_2$. Tính tổng $d_1^2 + d_2^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $P$ là trung điểm của $AC$. Theo tính chất đường trung bình:
  + $MP \parallel CD$ và $MP = \dfrac{CD}{2} = 4$.
  + $NP \parallel AB$ và $NP = \dfrac{AB}{2} = 3$.
- Vì $(AB, CD) = 60^\circ$ nên $(MP, NP) = 60^\circ$. Do đó, góc $\widehat{MPN}$ trong $\triangle MNP$ có thể xảy ra **$2$ trường hợp**:
  + **Trường hợp 1:** $\widehat{MPN} = 60^\circ$. Áp dụng định lí côsin:
    $$d_1^2 = MP^2 + NP^2 - 2\cdot MP\cdot NP\cdot\cos 60^\circ = 4^2 + 3^2 - 2\cdot 4\cdot 3\cdot \frac{1}{2} = 16 + 9 - 12 = 13$$
  + **Trường hợp 2:** $\widehat{MPN} = 120^\circ$. Áp dụng định lí côsin:
    $$d_2^2 = MP^2 + NP^2 - 2\cdot MP\cdot NP\cdot\cos 120^\circ = 4^2 + 3^2 - 2\cdot 4\cdot 3\cdot\left(-\frac{1}{2}\right) = 16 + 9 + 12 = 37$$
- Vậy $d_1^2 + d_2^2 = 13 + 37 = 50$.
- **Đáp số:** `50` *(Bẫy: chỉ xét một trường hợp góc nhọn $60^\circ$ mà bỏ quên góc tù $120^\circ$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 22 – Dạng 04: Thực tế & Hình không gian tổng hợp (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1, 2 tôi có xác định đúng đường song song/vuông góc từ mô tả thực tế không; ở Câu 4 tôi có xét đủ cả 2 trường hợp góc MPN = 60° và MPN = 120° không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm 1 bài toán: trong kết cấu nhà gỗ ở Câu 2, thanh hoành nằm ngang vuông góc với quá giang thì có vuông góc với thanh rui không và giải thích vì sao.
```

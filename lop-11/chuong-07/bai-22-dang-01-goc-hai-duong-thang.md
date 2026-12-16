# 🔹 Bài 22 (Lớp 11) – Dạng 01: Tính góc giữa hai đường thẳng bằng tịnh tiến song song

> **Mục tiêu:** Thành thạo phương pháp đưa hai đường thẳng chéo nhau về cùng đi qua một điểm bằng cách kẻ song song, luôn nhớ phạm vi góc giữa hai đường thẳng là $[0^\circ; 90^\circ]$ và biết dựng đường trung bình để tìm góc.

---

## 1. Quy trình chuẩn xác định góc $(a, b)$ bằng tịnh tiến song song

| Bước | Thao tác chuẩn | Giải thích / Ký hiệu |
|---|---|---|
| **Bước 1** | Chọn điểm $O$ thuận lợi (thường lấy ngay một đỉnh trên $a$) | Giữ nguyên đường thẳng $a$ đi qua $O$. |
| **Bước 2** | Tìm hoặc dựng đường $b'$ đi qua $O$ sao cho $b' \parallel b$ | Hay dùng cạnh đối hình bình hành/hình hộp hoặc **đường trung bình** của tam giác. |
| **Bước 3** | Tính góc nhọn (hoặc vuông) tạo bởi $a$ và $b'$ | Nếu tam giác cho góc tại $O$ là $\alpha$: <br>• $\alpha \le 90^\circ \Rightarrow (a, b) = \alpha$ <br>• **$\alpha > 90^\circ$ (góc tù) $\Rightarrow (a, b) = 180^\circ - \alpha$** |

**Giới hạn bắt buộc:** Với mọi hai đường thẳng $a, b$ trong không gian:
$$0^\circ \le (a, b) \le 90^\circ$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Kết luận góc giữa hai đường thẳng là góc tù (ví dụ $120^\circ, 135^\circ$):** Quên lấy góc bù $180^\circ - \alpha$ khi tam giác dựng ra có góc tù tại đỉnh giao điểm.
2. **Dịch chuyển nhầm sang đường không song song:** Nhìn hình vẽ 3D trên mặt phẳng bị ảo giác tưởng hai cạnh chéo nhau là song song (ví dụ trong hình chóp, các cạnh bên không bao giờ song song với nhau).
3. **Quên dùng trung điểm thứ ba khi hai đường thẳng chéo nhau không có cạnh song song sẵn:** Với tứ diện, khi cho trung điểm $M$ của $BC$ và $N$ của $AD$, hãy lấy thêm trung điểm $P$ của $AC$ (hoặc $BD$) để tạo đường trung bình $MP \parallel AB$ và $NP \parallel CD$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Hình lập phương)
Cho hình lập phương $ABCD.A'B'C'D'$. Tính số đo góc (đơn vị độ) giữa hai đường thẳng $AC$ và $B'C'$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Trong hình lập phương $ABCD.A'B'C'D'$, mặt bên $BCC'B'$ là hình vuông nên $B'C' \parallel BC$.
- Do đó: $(AC, B'C') = (AC, BC) = \widehat{ACB}$.
- Vì đáy $ABCD$ là hình vuông nên đường chéo $AC$ là tia phân giác của góc $\widehat{BCD} = 90^\circ$, suy ra $\widehat{ACB} = 45^\circ$.
- **Đáp số:** `45`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy góc tù $120^\circ$ trong hình hộp đáy hình thoi)
Cho hình hộp $ABCD.A'B'C'D'$ có đáy $ABCD$ là hình thoi với $\widehat{ABC} = 120^\circ$. Tính số đo góc (đơn vị độ) giữa hai đường thẳng $A'B'$ và $BC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $ABB'A'$ là hình bình hành nên $A'B' \parallel AB$.
- Suy ra $(A'B', BC) = (AB, BC)$.
- Trong hình thoi $ABCD$, tại đỉnh $B$ có $\widehat{ABC} = 120^\circ$ (đây là góc tù!).
- Vì góc giữa hai đường thẳng không vượt quá $90^\circ$ nên:
  $$(AB, BC) = 180^\circ - 120^\circ = 60^\circ$$
- **Đáp số:** `60` *(Bẫy: vội điền thẳng `120`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Dây căng chéo căn phòng hình hộp chữ nhật)
Một căn phòng hình hộp chữ nhật $ABCD.A'B'C'D'$ có chiều rộng $AB = 3\text{ m}$, chiều dài $AD = 4\text{ m}$ và chiều cao $AA' = 12\text{ m}$. Người ta căng một sợi dây thẳng từ góc sàn $A$ lên góc trần đối diện $C'$. Gọi $\varphi$ là góc giữa sợi dây $AC'$ và cột đứng $DD'$. Tính giá trị biểu thức $13\cos\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì các cạnh bên của hình hộp chữ nhật song song nhau nên $DD' \parallel CC'$, suy ra $\varphi = (AC', DD') = (AC', CC')$.
- Xét tam giác $ACC'$ vuông tại $C$ (do $CC'$ vuông góc với mặt sàn $ABCD$):
  + Đường chéo đáy: $AC = \sqrt{AB^2 + BC^2} = \sqrt{3^2 + 4^2} = 5\text{ (m)}$.
  + Chiều dài dây: $AC' = \sqrt{AC^2 + CC'^2} = \sqrt{5^2 + 12^2} = 13\text{ (m)}$.
- Khi đó $\varphi = \widehat{AC'C}$ (góc nhọn), nên:
  $$\cos\varphi = \frac{CC'}{AC'} = \frac{12}{13} \Rightarrow 13\cos\varphi = 12$$
- **Đáp số:** `12`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Dựng trung điểm tính góc cặp cạnh đối tứ diện)
Cho tứ diện $ABCD$ có $AB = CD = a$. Gọi $M, N$ lần lượt là trung điểm của các cạnh $BC$ và $AD$. Biết độ dài đoạn thẳng $MN = \dfrac{a\sqrt{3}}{2}$. Tính số đo góc (đơn vị độ) giữa hai đường thẳng $AB$ và $CD$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $P$ là trung điểm của cạnh $AC$.
- Áp dụng tính chất đường trung bình:
  + Trong $\triangle ABC$: $MP \parallel AB$ và $MP = \dfrac{AB}{2} = \dfrac{a}{2}$.
  + Trong $\triangle ACD$: $NP \parallel CD$ và $NP = \dfrac{CD}{2} = \dfrac{a}{2}$.
- Suy ra $(AB, CD) = (MP, NP)$.
- Xét $\triangle MNP$, áp dụng định lí côsin tại đỉnh $P$:
  $$\cos\widehat{MPN} = \frac{MP^2 + NP^2 - MN^2}{2\cdot MP\cdot NP} = \frac{\dfrac{a^2}{4} + \dfrac{a^2}{4} - \dfrac{3a^2}{4}}{2\cdot \dfrac{a}{2}\cdot \dfrac{a}{2}} = \frac{-\dfrac{a^2}{4}}{\dfrac{a^2}{2}} = -\frac{1}{2}$$
- Suy ra $\widehat{MPN} = 120^\circ$. Vì góc giữa hai đường thẳng luôn $\le 90^\circ$ nên:
  $$(AB, CD) = (MP, NP) = 180^\circ - 120^\circ = 60^\circ$$
- **Đáp số:** `60` *(Bẫy: dừng lại ở $\widehat{MPN} = 120^\circ$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 22 – Dạng 01: Góc giữa hai đường thẳng (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: đường thẳng tôi kẻ song song có thực sự nằm cùng mặt phẳng và song song đúng không, và ở Câu 2, Câu 4 tôi có nhớ chuyển góc tù 120° thành góc nhọn 60° không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy cho thêm 1 bài tính góc giữa hai đường thẳng A'B và B'C trong hình lập phương ABCD.A'B'C'D' để tôi tự luyện tiếp.
```

# 🔹 Bài 27 (Lớp 11) – Dạng 02: Thể tích khối lăng trụ & Khối hộp

> **Mục tiêu:** Thành thạo tính thể tích khối lăng trụ đứng (`Bài 7.29`), khối lăng trụ xiên (`Bài 7.31`), khối hộp chữ nhật khi biết diện tích các mặt và kỹ thuật tách khối chóp từ khối lăng trụ.

---

## 1. Bảng công thức chuẩn Khối lăng trụ & Khối hộp

$$V_{\text{lăng trụ}} = S_{\text{đáy}} \cdot h \qquad \Big(\text{Chú ý: KHÔNG có } \frac{1}{3}\text{!}\Big)$$

| Loại khối | Công thức & Cách tìm chiều cao $h$ | Lưu ý đặc biệt |
|---|---|---|
| **Lăng trụ đứng / Lăng trụ đều** | $h = AA'$ (độ dài cạnh bên). | Tính $S_{\text{đáy}}$ bằng $\dfrac{1}{2}ab\sin C$ khi biết $2$ cạnh và góc xen giữa. |
| **Lăng trụ xiên** | Hạ $A'H \perp (ABC) \Rightarrow h = A'H$. | Nếu biết góc $(AA', (ABC)) = \alpha$ thì $h = AA' \cdot \sin\alpha$. |
| **Khối hộp chữ nhật** *(kích thước $a, b, c$)* | $V = a \cdot b \cdot c$ | Nếu biết $3$ diện tích mặt $S_1 = ab,\; S_2 = ac,\; S_3 = bc$ thì **$V = \sqrt{S_1 \cdot S_2 \cdot S_3}$**. |
| **Tách khối chóp từ lăng trụ $ABC.A'B'C'$** | • Chóp $1$ đỉnh + $1$ đáy (như $A'.ABC$): $V = \dfrac{1}{3} V_{\text{lăng trụ}}$.<br>• Chóp $1$ đỉnh + mặt bên (như $C'.ABB'A'$): $V = \dfrac{2}{3} V_{\text{lăng trụ}}$. | Dùng rất nhanh cho bài toán cắt chia lăng trụ! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhân nhầm $\dfrac{1}{3}$ vào thể tích khối lăng trụ / khối hộp** (hoặc ngược lại quên tách $\frac{1}{3}$ khi đề hỏi thể tích chóp $A'.ABC$ nằm trong lăng trụ!).
2. **Với lăng trụ xiên:** Lấy luôn độ dài cạnh bên $AA'$ làm chiều cao $h$ thay vì tính đoạn vuông góc $A'H$.
3. **Ở Câu 4 (tách khối chóp đỉnh $C'$ đáy hình thang trong mặt bên $ABB'A'$):** Nhầm $V_{C'.ABB'A'} = \dfrac{1}{2} V_{\text{lăng trụ}}$ (đúng phải là $1 - \dfrac{1}{3} = \mathbf{\dfrac{2}{3}} V_{\text{lăng trụ}}$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Lăng trụ đứng có góc tù — Bài 7.29 SGK biến thể)
Cho khối lăng trụ đứng $ABC.A'B'C'$ có cạnh bên $AA' = 5\text{ cm}$, $AB = 6\text{ cm}$, $BC = 4\text{ cm}$ và $\widehat{ABC} = 150^\circ$. Tính thể tích khối lăng trụ đó (đơn vị $\text{cm}^3$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính diện tích đáy $\triangle ABC$:
  $$S_{\triangle ABC} = \frac{1}{2} \cdot AB \cdot BC \cdot \sin\widehat{ABC} = \frac{1}{2} \cdot 6 \cdot 4 \cdot \sin 150^\circ = 12 \cdot \frac{1}{2} = 6\text{ (cm}^2)$$
- Vì là lăng trụ đứng nên chiều cao $h = AA' = 5\text{ cm}$.
- Thể tích khối lăng trụ:
  $$V = S_{\triangle ABC} \cdot AA' = 6 \cdot 5 = 30\text{ (cm}^3)$$
- **Đáp số:** `30` *(Bẫy: nhân thêm $\dfrac{1}{3}$ ra `10`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Khối lăng trụ xiên — Bài 7.31 biến thể)
Cho khối lăng trụ $ABC.A'B'C'$ có đáy $ABC$ là tam giác vuông tại $A$ với $AB = 6,\; AC = 8$. Hình chiếu vuông góc của đỉnh $A'$ lên mặt phẳng $(ABC)$ trùng với trung điểm $H$ của cạnh huyền $BC$. Biết cạnh bên $AA' = 13$. Tính thể tích khối lăng trụ $ABC.A'B'C'$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tính diện tích đáy $\triangle ABC$ vuông tại $A$: $S_{\triangle ABC} = \dfrac{1}{2} \cdot 6 \cdot 8 = 24$.
- Tính chiều cao $A'H$:
  + Trong $\triangle ABC$ vuông tại $A$: cạnh huyền $BC = \sqrt{6^2 + 8^2} = 10$.
  + Vì $AH$ là đường trung tuyến ứng với cạnh huyền $BC$ nên $AH = \dfrac{BC}{2} = 5$.
  + Do $A'H \perp (ABC)$ nên $\triangle A'HA$ vuông tại $H$, suy ra:
    $$A'H = \sqrt{AA'^2 - AH^2} = \sqrt{13^2 - 5^2} = 12$$
- Thể tích khối lăng trụ:
  $$V = S_{\triangle ABC} \cdot A'H = 24 \cdot 12 = 288$$
- **Đáp số:** `288`

</details>

---

### 🟠 Câu 3 (Mức 3 — Khối hộp chữ nhật biết diện tích $3$ mặt xuất phát từ một đỉnh)
Cho khối hộp chữ nhật $ABCD.A'B'C'D'$ có diện tích ba mặt xuất phát từ đỉnh $A$ lần lượt là $S_{ABCD} = 12$, $S_{ABB'A'} = 15$ và $S_{ADD'A'} = 20$. Tính thể tích khối hộp chữ nhật đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Đặt ba kích thước của khối hộp chữ nhật là $AB = a,\; AD = b,\; AA' = c$ ($a, b, c > 0$).
- Theo đề bài ta có hệ:
  $$\begin{cases} ab = 12 \\ ac = 15 \\ bc = 20 \end{cases}$$
- Nhân vế theo vế cả $3$ phương trình:
  $$(ab)\cdot (ac)\cdot (bc) = 12 \cdot 15 \cdot 20 \Leftrightarrow (abc)^2 = 3600$$
- Vì thể tích khối hộp chữ nhật là $V = abc > 0$ nên:
  $$V = \sqrt{3600} = 60$$
- **Đáp số:** `60`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Chia khối đa diện từ lăng trụ)
Cho khối lăng trụ $ABC.A'B'C'$ có thể tích $V = 72$. Gọi $M$ và $N$ lần lượt là trung điểm của các cạnh bên $AA'$ và $BB'$. Tính thể tích khối chóp $C'.ABNM$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Xét khối chóp $C'.ABC$: có chung đáy $\triangle ABC$ và chung chiều cao với lăng trụ $ABC.A'B'C'$, nên $V_{C'.ABC} = \dfrac{1}{3}V$.
- Phần còn lại của lăng trụ chính là khối chóp $C'.ABB'A'$, nên:
  $$V_{C'.ABB'A'} = V - V_{C'.ABC} = \frac{2}{3}V = \frac{2}{3} \cdot 72 = 48$$
- Hai khối chóp $C'.ABNM$ và $C'.ABB'A'$ có **cùng đỉnh $C'$** và hai đáy $ABNM,\; ABB'A'$ cùng nằm trên mặt phẳng $(ABB'A')$ nên có **cùng chiều cao** $h = d(C', (ABB'A'))$.
- Trong hình bình hành $ABB'A'$, $M, N$ là trung điểm của $AA', BB'$ nên $S_{ABNM} = \dfrac{1}{2} S_{ABB'A'}$.
- Do đó:
  $$V_{C'.ABNM} = \frac{1}{2} V_{C'.ABB'A'} = \frac{1}{2} \cdot 48 = 24$$
- **Đáp số:** `24` *(Bẫy: nhầm $V_{C'.ABB'A'} = \dfrac{1}{2}V$ thay vì $\dfrac{2}{3}V$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 27 – Dạng 02: Thể tích lăng trụ & Khối hộp (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có lỡ nhân 1/3 vào thể tích lăng trụ ở Câu 1, 2 không, và ở Câu 4 có chứng minh đúng tỉ lệ 2/3 của khối C'.ABB'A' không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, độ dài ba cạnh a, b, c cụ thể của khối hộp chữ nhật đó là bao nhiêu?
```

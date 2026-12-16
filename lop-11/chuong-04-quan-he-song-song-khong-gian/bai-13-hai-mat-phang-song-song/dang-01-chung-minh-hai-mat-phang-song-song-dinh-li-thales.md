# 🔹 Bài 13 (Lớp 11) – Dạng 01: Hai mặt phẳng song song, Định lí Thales & Hình hộp

> **Mục tiêu:** Nhận diện chuẩn dấu hiệu hai mặt phẳng song song (luôn cần hai đường thẳng **cắt nhau**), phân biệt tỉ số đồng dạng $k$ với tỉ số diện tích $k^2$ khi cắt hình chóp song song đáy, áp dụng thành thạo Định lí Thales trong không gian và dựng thiết diện trên hình hộp/lăng trụ.

---

## 1. Kiến thức trọng tâm & Quy trình giải chuẩn
- **Định lí 1 (Dấu hiệu chứng minh $(P) \parallel (Q)$):**
  $$\begin{cases} a, b \subset (P) \\ a \cap b = \{I\} \quad (\text{phải CẮT NHAU!}) \\ a \parallel (Q),\; b \parallel (Q) \end{cases} \Longrightarrow (P) \parallel (Q)$$
- **Định lí 2 (Dùng để dựng giao tuyến song song trên hình hộp, lăng trụ):**
  $$\begin{cases} (P) \parallel (Q) \\ (R) \cap (P) = a \\ (R) \cap (Q) = b \end{cases} \Longrightarrow a \parallel b$$
  *(Ứng dụng vàng: Trên hình hộp $ABCD.A'B'C'D'$, các cặp mặt đối diện đều song song nên mọi mặt phẳng $(\alpha)$ cắt hai mặt đối diện theo hai đoạn giao tuyến **luôn song song nhau**!).*
- **Định lí Thales trong không gian:** Ba mặt phẳng đôi một song song $(P) \parallel (Q) \parallel (R)$ chắn trên hai cát tuyến bất kỳ những đoạn thẳng tương ứng tỉ lệ:
  $$\frac{AB}{A'B'} = \frac{BC}{B'C'} = \frac{AC}{A'C'}$$
- **Thiết diện song song đáy hình chóp:** Khi cắt hình chóp bởi mặt phẳng song song với đáy theo tỉ số cạnh bên $\dfrac{SM}{SA} = k$, ta được thiết diện đồng dạng với đáy theo tỉ số $k$, nên tỉ số diện tích là **$k^2$**:
  $$S_{\text{thiết diện}} = k^2 \cdot S_{\text{đáy}}$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên điều kiện "cắt nhau" của hai đường thẳng trong $(P)$:** Nếu $(P)$ chỉ chứa hai đường thẳng *song song với nhau* cùng song song $(Q)$ thì $(P)$ và $(Q)$ vẫn có thể cắt nhau!
2. **Nhầm tỉ số diện tích $k^2$ thành $k$ khi cắt hình chóp song song với đáy:** Ví dụ $\dfrac{SM}{SA} = \dfrac{1}{3}$ thì diện tích thiết diện chỉ bằng **$\dfrac{1}{9}$** diện tích đáy (rất nhiều bạn nhân nhầm với $\dfrac{1}{3}$!).
3. **Lập nhầm đoạn trong Định lí Thales hoặc dựng thiếu mặt đối diện của hình hộp:** Trong Định lí Thales, tổng $AC = AB + BC$ phải tương ứng với tổng $A'C' = A'B' + B'C'$; còn khi dựng thiết diện hình hộp, nhớ tận dụng tính chất giao tuyến trên các cặp mặt đối diện song song nhau.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tính chất hình lăng trụ & dấu hiệu $(P) \parallel (Q)$)
Cho hình lăng trụ tam giác $ABC.A'B'C'$. Xét $4$ khẳng định sau:
(1) Hai mặt phẳng $(ABC)$ và $(A'B'C')$ song song với nhau.
(2) Các mặt bên $ABB'A'$, $BCC'B'$, $CAA'C'$ đều là các hình bình hành.
(3) Nếu mặt phẳng $(P)$ chứa hai đường thẳng phân biệt cùng song song với mặt phẳng $(Q)$ thì $(P) \parallel (Q)$.
(4) Nếu $(P) \parallel (Q)$ và mặt phẳng $(R)$ cắt $(P)$ theo giao tuyến $a$, cắt $(Q)$ theo giao tuyến $b$ thì $a \parallel b$.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) Hai đáy của hình lăng trụ là hai tam giác bằng nhau nằm trên hai mặt phẳng song song $\rightarrow$ **Đúng**.
- (2) Các cạnh bên của hình lăng trụ song song và bằng nhau, nên các mặt bên đều là hình bình hành $\rightarrow$ **Đúng**.
- (3) Thiếu điều kiện hai đường thẳng trong $(P)$ phải **cắt nhau** (nếu chúng song song nhau thì $(P)$ vẫn có thể cắt $(Q)$) $\rightarrow$ **Sai**.
- (4) Theo tính chất hai mặt phẳng song song bị mặt phẳng thứ ba cắt, hai giao tuyến thu được song song với nhau $\rightarrow$ **Đúng**.
- Có $3$ khẳng định đúng là (1), (2), (4).
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy tỉ số diện tích $k^2$)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình thang với diện tích bằng $45\text{ cm}^2$. Trên cạnh $SA$ lấy điểm $M$ sao cho $SM = \dfrac{1}{3}SA$. Mặt phẳng $(\alpha)$ đi qua $M$ và **song song với mặt đáy $(ABCD)$**, cắt các cạnh bên $SB, SC, SD$ lần lượt tại $N, P, Q$. Tính diện tích của thiết diện $MNPQ$ (đơn vị: $\text{cm}^2$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $(\alpha) \parallel (ABCD)$, các mặt bên của hình chóp cắt $(\alpha)$ và $(ABCD)$ theo các cặp giao tuyến song song từng đôi một: $MN \parallel AB$, $NP \parallel BC$, $PQ \parallel CD$, $QM \parallel DA$ (và $MP \parallel AC$).
- Theo định lí Thales:
  $$\frac{MN}{AB} = \frac{NP}{BC} = \frac{PQ}{CD} = \frac{QM}{DA} = \frac{MP}{AC} = \frac{SM}{SA} = \frac{1}{3}$$
- Hai tam giác $\triangle MNP$ đồng dạng $\triangle ABC$ và $\triangle MPQ$ đồng dạng $\triangle ACD$ đều theo tỉ số đồng dạng $k = \dfrac{1}{3}$, nên tứ giác $MNPQ$ đồng dạng với đáy $ABCD$ theo tỉ số $k = \dfrac{1}{3}$.
- Do đó tỉ số diện tích bằng bình phương tỉ số đồng dạng:
  $$\frac{S_{MNPQ}}{S_{ABCD}} = k^2 = \left(\frac{1}{3}\right)^2 = \frac{1}{9} \Rightarrow S_{MNPQ} = \frac{1}{9}\cdot 45 = 5\text{ (cm}^2\text{)}$$
- **Đáp số:** `5` *(Bẫy: quên bình phương tỉ số đồng dạng mà lấy $\dfrac{1}{3}\cdot 45$ sẽ ra sai thành `15`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Định lí Thales trên $3$ mặt sàn song song)
Ba mặt sàn nằm ngang của một tòa nhà thiết kế nghiêng được xem như ba mặt phẳng song song $(P) \parallel (Q) \parallel (R)$. Hai thanh thép thẳng $d_1$ và $d_2$ xuyên qua cả ba mặt sàn đó:
- Thanh $d_1$ cắt $(P), (Q), (R)$ lần lượt tại $A, B, C$ với $AB = 3{,}6\text{ m}$ và $BC = 5{,}4\text{ m}$.
- Thanh $d_2$ cắt $(P), (Q), (R)$ lần lượt tại $A', B', C'$ có tổng chiều dài đoạn nằm giữa $(P)$ và $(R)$ là $A'C' = 15\text{ m}$.
Tính độ dài đoạn $B'C'$ (đơn vị: mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tổng độ dài đoạn $AC$ nằm giữa $(P)$ và $(R)$ trên thanh $d_1$ là:
  $$AC = AB + BC = 3{,}6 + 5{,}4 = 9\text{ (m)}$$
- Áp dụng Định lí Thales trong không gian cho ba mặt phẳng song song $(P) \parallel (Q) \parallel (R)$ chắn trên hai cát tuyến $d_1, d_2$:
  $$\frac{BC}{B'C'} = \frac{AC}{A'C'} \Leftrightarrow \frac{5{,}4}{B'C'} = \frac{9}{15}$$
- Suy ra độ dài đoạn $B'C'$ là:
  $$B'C' = \frac{5{,}4 \cdot 15}{9} = 0{,}6 \cdot 15 = 9\text{ (m)}$$
  *(Kiểm tra thêm: $A'B' = 15 - 9 = 6\text{ m}$, thỏa $\dfrac{3{,}6}{6} = \dfrac{5{,}4}{9} = 0{,}6$).*
- **Đáp số:** `9` *(Bẫy: tính ra $A'B' = 6\text{ m}$ rồi điền nhầm thay vì $B'C'$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Thiết diện ngũ giác trên hình hộp)
Cho hình hộp $ABCD.A'B'C'D'$ có cạnh bên $AA' = 12\text{ cm}$. Gọi $M, N, P$ lần lượt là trung điểm của các cạnh $AB, BC$ và $DD'$. Mặt phẳng $(MNP)$ cắt hình hộp theo thiết diện là một đa giác có $k$ cạnh, đồng thời cắt cạnh bên $AA'$ tại điểm $Q$. Tính tổng $k + AQ$ (với $AQ$ tính theo đơn vị cm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Bước 1 (Tìm giao điểm $Q$ trên cạnh $AA'$):**
  + Trên mặt đáy $(ABCD)$, kẻ đường thẳng $MN$ kéo dài cắt đường thẳng $AD$ tại điểm $E$ (về phía $A$) và cắt đường thẳng $CD$ tại điểm $F$ (về phía $C$).
  + Xét $\triangle EAM$ và $\triangle NBM$: vì $AM = BM$, $\widehat{EAM} = \widehat{NBM}$ (so le trong do $AD \parallel BC$), $\widehat{EMA} = \widehat{NMB}$ (đối đỉnh), nên $\triangle EAM = \triangle NBM$, suy ra $AE = BN = \dfrac{1}{2}BC = \dfrac{1}{2}AD$.
  + Do $E$ nằm ngoài đoạn $AD$ về phía $A$, ta có $ED = EA + AD = \dfrac{3}{2}AD \Rightarrow \dfrac{EA}{ED} = \dfrac{1}{3}$.
  + Trong mặt phẳng $(ADD'A')$: nối $EP$ cắt cạnh $AA'$ tại điểm $Q$ (vì $E \in AD,\; P \in DD'$).
  + Vì $AA' \parallel DD'$, áp dụng định lí Thales trong $\triangle EPD$ ($AQ \parallel PD$):
    $$\frac{AQ}{PD} = \frac{EA}{ED} = \frac{1}{3} \Rightarrow AQ = \frac{1}{3}PD = \frac{1}{3}\cdot \left(\frac{1}{2}DD'\right) = \frac{1}{6}AA' = \frac{1}{6}\cdot 12 = 2\text{ (cm)}$$
- **Bước 2 (Khép kín thiết diện nhờ các cặp mặt đối song song):**
  + Vì $(BCC'B') \parallel (ADD'A')$ nên giao tuyến của $(MNP)$ với $(BCC'B')$ đi qua $N$ song song với $PQ$ (hay nối $PF$ trong $(CDD'C')$ cắt $CC'$ tại $R$ với $CR = \dfrac{1}{6}CC' = 2\text{ cm}$).
  + Thiết diện gồm $5$ đoạn giao tuyến khép kín là $M - N - R - P - Q$: $MN$ trên $(ABCD)$, $NR$ trên $(BCC'B')$, $RP$ trên $(CDD'C')$, $PQ$ trên $(ADD'A')$, và $QM$ trên $(ABB'A')$.
  + Vậy thiết diện là **ngũ giác $MNRPQ$**, tức số cạnh $k = 5$.
- Tổng cần tìm là $k + AQ = 5 + 2 = 7$.
- **Đáp số:** `7`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 13 – Dạng 01: Hai mặt phẳng song song & Hình hộp (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhớ điều kiện hai đường thẳng cắt nhau khi chứng minh (P) || (Q) không, ở Câu 2 có lấy bình phương tỉ số đồng dạng k^2 cho diện tích không, hay ở Câu 4 có tính đúng tỉ số EA/ED = 1/3 trước khi dùng Thales tìm AQ không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm thiết diện của hình hộp cắt bởi mặt phẳng đi qua tâm hình hộp và song song với (BDA') để tôi luyện tiếp.
```

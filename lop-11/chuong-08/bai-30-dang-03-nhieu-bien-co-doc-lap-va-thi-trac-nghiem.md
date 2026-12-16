# 🔹 Bài 30 (Lớp 11) – Dạng 03: Mở rộng nhiều biến cố độc lập & Bài toán Trắc nghiệm – Đấu loại

> **Mục tiêu:** Mở rộng quy tắc nhân cho $3$ biến cố độc lập trở lên, tính nhanh xác suất khoanh ngẫu nhiên đề thi trắc nghiệm và làm chủ bài toán **thi đấu thể thức thắng trước $2$ ván (BO3)** có điểm dừng sớm.

---

## 1. Bảng quy tắc cho $n$ biến cố độc lập & Thể thức đấu loại

| Dạng bài | Công thức / Cách phân tích chuẩn | Lưu ý tránh sai sót |
|---|---|---|
| **$n$ biến cố cùng xảy ra** | $P(A_1A_2\dots A_n) = P(A_1)P(A_2)\dots P(A_n)$ | Với $n$ phép thử giống hệt nhau xác suất $p$: $P = p^n$. |
| **Khoanh bừa $n$ câu trắc nghiệm $4$ đáp án** | $P(\text{đúng 1 câu}) = 0{,}25$;\quad $P(\text{sai 1 câu}) = 0{,}75$ | Ít nhất $1$ câu đúng $= 1 - (0{,}75)^n$. |
| **Đúng $2$ trong $3$ đối tượng khác xác suất** | Cộng $3$ trường hợp xung khắc:<br>$p_1p_2(1-p_3) + p_1(1-p_2)p_3 + (1-p_1)p_2p_3$ | Phải đổi thứ tự người trượt qua đủ $3$ vị trí! |
| **Thi đấu BO3** *(ai thắng trước $2$ ván là thắng)* | **Dừng ngay khi đủ $2$ ván thắng:**<br>• Thắng $2-0$: $p^2$<br>• Thắng $2-1$: **$2p(1-p)\cdot p$** *(ván $3$ BẮT BUỘC thắng!)* | **KHÔNG** dùng $C_3^2 p^2(1-p)$, vì trận $2-0$ không đánh ván $3$! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Dùng nhầm $C_3^2 p^2(1-p)$ cho trận đấu loại BO3:** Trong BO3 (thắng $2$ trong $3$ ván), hai ván đầu thắng-thua có $2$ cách xếp (T-B hoặc B-T), nhưng **ván thứ $3$ bắt buộc người thắng chung cuộc phải thắng** (không thể hoán đổi ván $3$ sang cho ván $1, 2$ như $C_3^2$!).
2. **Nhầm xác suất đúng $1$ câu trắc nghiệm $4$ phương án:** Luôn là $\dfrac{1}{4} = 0{,}25$, xác suất sai là $0{,}75$.
3. **Tính thiếu trường hợp khi $3$ người có xác suất khác nhau** cùng bắn bia / thi đỗ.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / $3$ biến cố độc lập cùng thành công)
Ba cầu thủ bóng rổ độc lập với nhau cùng thực hiện mỗi người $1$ cú ném phạt. Xác suất ném trúng rổ của từng người lần lượt là $0{,}6$, $0{,}7$ và $0{,}8$. Tính xác suất để **cả ba cầu thủ đều ném trúng rổ**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì ba cầu thủ thực hiện các cú ném độc lập với nhau nên xác suất để cả ba cùng ném trúng rổ là tích ba xác suất thành phần:
  $$P = 0{,}6 \cdot 0{,}7 \cdot 0{,}8 = 0{,}336$$
- **Đáp số:** `0,336`

</details>

---

### 🟡 Câu 2 (Mức 2 — Khoanh ngẫu nhiên bài thi trắc nghiệm)
Một học sinh khoanh ngẫu nhiên đáp án cho $3$ câu hỏi trắc nghiệm độc lập, mỗi câu có $4$ lựa chọn $A, B, C, D$ (chỉ có $1$ đáp án đúng). Tính xác suất để học sinh đó trả lời **đúng ít nhất $1$ câu** *(làm tròn kết quả đến hàng phần trăm)*.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Ở mỗi câu, xác suất trả lời đúng là $\dfrac{1}{4} = 0{,}25$, suy ra xác suất trả lời **sai** là $1 - 0{,}25 = 0{,}75$.
- Xác suất khoanh **sai cả $3$ câu** là:
  $$P(\text{sai cả 3}) = 0{,}75 \cdot 0{,}75 \cdot 0{,}75 = (0{,}75)^3 = 0{,}421875$$
- Suy ra xác suất trả lời **đúng ít nhất $1$ câu** là:
  $$P = 1 - 0{,}421875 = 0{,}578125 \approx 0{,}58$$
- **Đáp số:** `0,58`

</details>

---

### 🟠 Câu 3 (Mức 3 — Đúng $2$ trong $3$ người độc lập khác xác suất)
Ba xạ thủ $A, B, C$ độc lập nhau mỗi người bắn $1$ viên đạn vào bia với xác suất trúng bia tương ứng là $0{,}6$, $0{,}7$ và $0{,}8$. Tính xác suất để có **đúng $2$ viên đạn trúng bia**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Biến cố *"Có đúng $2$ viên đạn trúng bia"* gồm $3$ trường hợp xung khắc từng đôi (tương ứng $1$ người bắn trượt):
  + $A, B$ trúng và $C$ trượt: $0{,}6 \cdot 0{,}7 \cdot (1 - 0{,}8) = 0{,}6 \cdot 0{,}7 \cdot 0{,}2 = 0{,}084$.
  + $A, C$ trúng và $B$ trượt: $0{,}6 \cdot (1 - 0{,}7) \cdot 0{,}8 = 0{,}6 \cdot 0{,}3 \cdot 0{,}8 = 0{,}144$.
  + $B, C$ trúng và $A$ trượt: $(1 - 0{,}6) \cdot 0{,}7 \cdot 0{,}8 = 0{,}4 \cdot 0{,}7 \cdot 0{,}8 = 0{,}224$.
- Tổng xác suất cần tìm:
  $$P = 0{,}084 + 0{,}144 + 0{,}224 = 0{,}452$$
- **Đáp số:** `0,452`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Thể thức đấu loại thắng trước $2$ ván BO3)
Hai kỳ thủ An và Bình thi đấu một trận cờ theo thể thức "ai thắng trước $2$ ván là thắng chung cuộc" (tối đa $3$ ván, không có kết quả hòa). Biết các ván đấu độc lập nhau và trong mỗi ván xác suất An thắng là $0{,}6$ (Bình thắng là $0{,}4$). Tính xác suất để **An giành chiến thắng chung cuộc**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Trận đấu **dừng ngay** khi có người chạm mốc $2$ trận thắng, nên An thắng chung cuộc trong $2$ trường hợp xung khắc:
  + **Trường hợp 1 (Thắng $2-0$):** An thắng liên tiếp cả ván $1$ và ván $2$ (không đánh ván $3$):
    $$P_1 = 0{,}6 \cdot 0{,}6 = 0{,}36$$
  + **Trường hợp 2 (Thắng $2-1$):** Trong $2$ ván đầu mỗi bạn thắng $1$ ván (An-Bình hoặc Bình-An), VÀ sang ván thứ $3$ An thắng:
    $$P_2 = \big(0{,}6 \cdot 0{,}4 + 0{,}4 \cdot 0{,}6\big) \cdot 0{,}6 = 0{,}48 \cdot 0{,}6 = 0{,}288$$
- Xác suất An thắng chung cuộc là:
  $$P = P_1 + P_2 = 0{,}36 + 0{,}288 = 0{,}648$$
- **Đáp số:** `0,648` *(Bẫy: quên cộng trường hợp thắng $2-0$ hoặc tính sai $P_2 = 3 \cdot 0{,}6^2 \cdot 0{,}4 = 0{,}432$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 30 – Dạng 03: Nhiều biến cố độc lập & Đấu loại (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có xét đủ 3 trường hợp đổi vai trò người bắn trượt không, và ở Câu 4 có tách đúng 2 trường hợp (thắng 2-0 dừng ngay và thắng 2-1 ở ván 3) thay vì dùng nhầm C_3^2 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu đấu theo thể thức thắng trước 2 ván như trên thì xác suất để trận đấu phải kéo dài sang ván thứ 3 bằng bao nhiêu?
```

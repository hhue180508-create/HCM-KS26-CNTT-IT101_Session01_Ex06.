Phần 1: Rà soát phát hiện lỗi

Prompt

Prompt	Thiếu / yếu	Hậu quả
P1	Thiếu Context, Role, Format, Tone. Action quá chung.	Không rõ lỗi gì, màn hình nào, dài bao nhiêu, giọng gì, nên AI tự đoán.
P2	Format yếu ("Ngắn gọn" không có số ký tự). Context thiếu tiền món và phí ship. Tone chung chung.	AI viết nút dài 43 ký tự.
P3	Thiếu Role. Context thiếu tiền món hiện tại (64.000đ).	AI tự lấy số sai.

Bản nháp

Bản nháp	Lỗi
D1	Ghi 26.000đ, đúng là 36.000đ (100.000 − 64.000). Dài 64 ký tự, vượt 4.
D2	Dài 43 ký tự, vượt 23 so với giới hạn 20.
D3	Đổ lỗi người dùng ("vì bạn đặt quá muộn"). Mã lỗi vô nghĩa ("Lỗi 503"). Thiếu lối ra, không gợi ý bước tiếp theo. Dài 56 ký tự nên không vượt 60.
Phần 2: Nội dung chuẩn hóa

P1 viết lại

Context: App đặt đồ ăn, màn hình Giỏ hàng. Người dùng đã chọn món
nhưng quán vừa đóng cửa, không thể đặt tiếp.
Role: Bạn là UX Writer có kinh nghiệm viết microcopy cho app đặt đồ ăn.
Action: Viết 3 phương án thông báo quán đóng cửa, có gợi ý hành động
tiếp theo (xem quán tương tự).
Format: Mỗi phương án 1 câu, tối đa 60 ký tự (tính cả dấu cách và dấu
câu), không chứa mã lỗi kỹ thuật. Ghi kèm số ký tự thực đếm.
Tone: Thân thiện, đồng cảm, không đổ lỗi cho người dùng.

Ba nội dung viết lại

	Nội dung	Ký tự
D1	Mua thêm 36.000đ món để giảm 15.000đ phí giao hàng	50 / 60
D2	Đặt món - 80.000đ	17 / 20
D3	Quán vừa đóng cửa. Xem quán tương tự gần bạn nhé?	51 / 60

Lý do chọn cách viết

D1: bỏ "Giỏ 64.000đ:" để đủ chỗ và tránh nhầm tiền món với tổng đơn.
D2: chỉ giữ hành động và số tiền cần thiết.
D3: nêu sự việc trung tính, không đổ lỗi, không mã lỗi, có câu hỏi dẫn sang bước tiếp theo.
# S04-B08 [Giỏi] Trang nhận vé mời của Câu lạc bộ kịch Hậu Trường

- Mức độ: Giỏi (GOOD) · Thời gian dự kiến: 45 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi; được mở lại bài đọc Session 01, Session 03)
- Kiến thức: Session 01 và Session 03 (cùng `minlength`), tổng hợp trong một trang nhỏ

Tệp phát: `S04_B08.zip`, giải nén rồi mở thư mục `S04_B08/bai_08` (link tải gắn trên LMS)

## 1. Bối cảnh

Câu lạc bộ kịch Hậu Trường phát vé mời miễn phí cho đêm diễn cuối năm. Năm ngoái các bạn xin vé bằng bình luận dưới bài đăng: có người xin năm vé, có người không nói suất nào, ban tổ chức đếm tay cả buổi tối. Năm nay câu lạc bộ muốn một trang nhận vé: mỗi bạn điền họ tên, thư điện tử, chọn một trong hai suất, tối đa hai vé. Họ tên, thư điện tử của người xin vé không được hiện trên thanh địa chỉ.

Câu lạc bộ và dữ liệu trong bài đều là hư cấu. Bài không có hướng dẫn từng bước: bạn tự quyết định thứ tự làm và thẻ dùng cho từng phần.

## 2. Bạn nhận được

- `starter/index.html`: bộ khung tối thiểu (phần đầu trang chưa hoàn thiện, phần thân còn trống).
- `starter/noi_dung.txt`: toàn bộ chữ của trang, chép vào không đổi câu chữ.
- `kiem_tra.py`; ảnh mẫu `mau/mau_390.png`, `mau/mau_1280.png`. Thư mục `cong_cu` nằm cạnh thư mục `bai_08`, giữ nguyên.
- Bảng các ô của biểu mẫu (gửi tới địa chỉ nhận `/nhan-ve`):

  | Nhãn | `id` | `name` | Quy định |
  |---|---|---|---|
  | Họ tên | `ho-ten` | `ho_ten` | Bắt buộc; ít nhất 2 ký tự |
  | Email | `email` | `email` | Bắt buộc; trình duyệt tự kiểm dạng thư điện tử; chữ gợi ý `ten@example.com` |
  | Suất 19 giờ, Suất 21 giờ | `suat-19`, `suat-21` | `suat` | Chọn đúng một suất, bắt buộc; giá trị gửi đi `suat_19`, `suat_21` |
  | Số vé | `so-ve` | `so_ve` | Bắt buộc; số từ 1 đến 2; giá trị ban đầu 1 |

  Câu "Suất diễn:" đứng đầu đoạn văn chứa hai lựa chọn suất. Cuối biểu mẫu là nút "Nhận vé" gửi biểu mẫu.

## 3. Việc cần làm

Dựng `starter/index.html` thành trang có tên trên tab "Nhận vé mời Hậu Trường" và các phần sau, theo đúng thứ tự:

1. Phần đầu trang hiển thị: tên câu lạc bộ, rồi thanh điều hướng có hai liên kết "Vở diễn" (tới mục Vở diễn, `id="vo-dien"`) và "Nhận vé" (tới mục Nhận vé mời, `id="nhan-ve"`).
2. Nội dung chính: tiêu đề của trang (tên đêm diễn), rồi mục "Vở diễn": một câu giới thiệu, rồi ngày diễn và nơi diễn là hai dòng ngang hàng, không có thứ tự.
3. Trong nội dung chính, mục "Nhận vé mời": một câu dẫn, rồi biểu mẫu theo bảng ở trên.
4. Chân trang: một câu.
5. Không dùng `div` ở bất cứ đâu. Trang này không có nội dung phụ.

Quy định kỹ thuật: chỉ dùng kiến thức Session 01, Session 03 và `minlength`. Không CSS (kể cả thuộc tính `style`), không JavaScript, không ARIA, không thẻ và thuộc tính chưa học (`fieldset`, `legend`, `checked`, `selected`, `title`...). Thụt lề 2 khoảng trắng; một `h1`; `id` nối bằng gạch ngang, `name` nối bằng gạch dưới; nhãn đứng riêng, gắn với ô bằng `for` trùng `id`; mỗi cặp nhãn và ô nằm trong một đoạn văn.

## 4. Kết quả mong đợi

Trang hoàn thành phải trông như ảnh dưới đây (thanh trên cùng của ảnh là tên tab). Ảnh để đối chiếu; yêu cầu chấm vẫn theo đề.

![Giao diện mẫu ở 390 px](mau/mau_390.png)

![Giao diện mẫu ở 1280 px](mau/mau_1280.png)

Mở tệp trực tiếp bằng trình duyệt và gửi thử:

| Trường hợp | Dữ liệu đầu vào | Kết quả kỳ vọng |
| :--- | :--- | :--- |
| **Đủ và đúng** | Quách Thu Hà, `thuha@example.com`, Suất 21 giờ, 2 vé | Trình duyệt cho gửi; địa chỉ chuyển tới `file:///<ổ đĩa>:/nhan-ve`, không có dữ liệu trên địa chỉ |
| **Họ tên quá ngắn** | Họ tên gõ `H`, các ô khác đúng | Bị chặn, con trỏ ở ô Họ tên |
| **Chưa chọn suất** | Đủ các ô khác, không bấm suất nào | Bị chặn, con trỏ ở nút Suất 19 giờ |
| **Xin quá số vé** | Số vé 3 | Bị chặn, con trỏ ở ô Số vé |
| **Vùng của trang** | Mở ngăn Accessibility | 4 vùng: banner, navigation, main, contentinfo |

## 5. Tự kiểm trước khi nộp

Cách chạy script:

1. VS Code: File, Open Folder, mở thư mục `bai_08`.
2. Menu Terminal, New Terminal.
3. Gõ `python kiem_tra.py` rồi Enter. Windows báo không có lệnh `python` thì thử `py kiem_tra.py`; macOS thử `python3 kiem_tra.py`.

Checklist:

- [ ] `python kiem_tra.py` báo mọi mục đạt.
- [ ] Trình kiểm W3C (`https://validator.w3.org/nu/`, chọn "file upload"): 0 lỗi, 0 cảnh báo.
- [ ] Gửi thử đủ năm trường hợp ở bảng trên, kết quả đúng như cột "Kết quả kỳ vọng".
- [ ] Bấm chữ của từng nhãn, con trỏ vào đúng ô. Ở 390 px: đọc được, không phải cuộn ngang.
- [ ] Mã thụt lề 2 khoảng trắng, không còn chú thích của tệp khởi đầu.

Giảng viên chấm thêm bằng một bộ kiểm riêng: từng phần nằm đúng mục, đúng thứ tự, chữ gợi ý và giá trị ban đầu của các ô.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S04_B08` (ví dụ `CNTT1_IT104_S04_B08`). Gốc kho là nội dung thư mục `starter` sau khi làm: `index.html`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.

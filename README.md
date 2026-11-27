# Đăng bài nhóm Facebook

Web chạy trên máy Ubuntu có giao diện đồ họa. Soạn một bài dạng văn bản, có thể kèm link và một ảnh JPG hoặc PNG (tối đa 10 MB), chọn các nhóm và bấm **Đăng bài**. Chromium dùng phiên Facebook đã đăng nhập để xử lý tối đa 20 nhóm cùng lúc. Tab của mỗi nhóm tự đóng khi xử lý xong, kể cả khi đăng lỗi hoặc cần kiểm tra kết quả.

## Cài và chạy lần đầu

Giải nén, mở Terminal trong thư mục `facebook-group-publisher` và chạy:

```bash
sudo apt install python3-venv
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m playwright install --with-deps chromium
.venv/bin/python app.py
```

Lần sau chỉ cần chạy `.venv/bin/python app.py`. Mở [http://127.0.0.1:8765](http://127.0.0.1:8765). Nếu cổng đã bận, dùng `PORT=8766 .venv/bin/python app.py` và mở cổng mới.

## Đăng bài

1. Bấm **Mở Facebook** và tự đăng nhập trong cửa sổ Chromium vừa mở. Hoàn tất xác minh trong cửa sổ đó nếu Facebook yêu cầu.
2. Bấm **Đồng bộ nhóm**. Nếu một nhóm không xuất hiện, lấy link trang chính của nhóm và nhập bằng **Thêm nhóm bằng link**.
3. Viết bài, dùng **Ảnh đính kèm** nếu muốn thêm ảnh, tích các nhóm cần đăng, kiểm tra chữ và ảnh trong khung **Xem trước bài đăng** rồi bấm **Đăng bài**. Giữ ứng dụng chạy đến hết đợt.
4. Xem **Lịch sử đăng**. Có thể bấm tên nhóm để mở bài nếu ứng dụng tìm được link bài, hoặc mở nhóm để đối chiếu. **Chờ duyệt** nghĩa là Facebook đã báo đang chờ quản trị viên. **Cần kiểm tra** nghĩa là ứng dụng đã bắt đầu thao tác gửi nhưng chưa xác nhận được kết quả. Ứng dụng chặn gửi lại cùng nội dung và cùng ảnh đính kèm vào nhóm có trạng thái Đã đăng, Chờ duyệt hoặc Cần kiểm tra.

## Dữ liệu và phạm vi hỗ trợ

- Phiên đăng nhập Chromium được lưu trong hồ sơ riêng trên máy. Nhóm và lịch sử nằm trong `~/.local/share/facebook-group-publisher`. Có thể dùng `GROUP_PUBLISHER_DATA` để đặt thư mục khác. Bản nháp được lưu trong trình duyệt dùng để mở web.
- Cách đăng này phụ thuộc vào giao diện Facebook tiếng Việt hoặc tiếng Anh. Meta đã ngừng API Groups dành cho công cụ đăng bài bên ngoài. Khi Facebook thay đổi giao diện hoặc hạn chế tài khoản, ứng dụng có thể yêu cầu kiểm tra thủ công.
- Đồng bộ chỉ lấy các nhóm xuất hiện trên trang danh sách nhóm. Hãy chạy thử với một nhóm bạn được phép đăng để xác nhận giao diện tài khoản và quy định về link sản phẩm.
# facebook-group-publisher

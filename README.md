# nuoi_streamlit

Tự động đánh thức và giữ thức 4 app Streamlit Community Cloud bằng GitHub Actions.

| App | Repo |
|---|---|
| https://bantinchibo.streamlit.app/ | bantinchibo |
| https://tracuuluong-tgdvtq.streamlit.app/ | chatbot-nang-luong |
| https://thongketruycap.streamlit.app/ | thongketruycap |
| https://tomtattinbai.streamlit.app/ | tomtat-tinbai |

## Cấu trúc

```
wake_streamlit.py                          # script đánh thức (Selenium + Chrome headless)
.github/workflows/keep-streamlit-alive.yml # lịch chạy 3 tiếng/lần
.heartbeat                                 # do bot tự tạo, đừng xóa
```

## Cách hoạt động

- 3 tiếng một lần, GitHub mở cả 4 app cùng lúc bằng trình duyệt ảo.
- App đang ngủ thì bấm nút "Yes, get this app back up!", chờ app lên.
- Chờ app chạy xong lần đầu (nạp model, đọc tài liệu) rồi ở thêm 20 giây.
- App nào lỗi hoặc vẫn ngủ: workflow báo đỏ, GitHub gửi email, ảnh chụp nằm ở mục Artifacts.
- Cứ 45 ngày bot tự commit file `.heartbeat` để GitHub không tắt lịch chạy.

## Thêm / bớt app

Sửa danh sách `STREAMLIT_APPS` ở đầu file `wake_streamlit.py`.

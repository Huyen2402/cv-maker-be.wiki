# Authentication & Authorization
### FE:
* localstorage save accessToken, refreshToken
* Tạo base api service, các api service khác sẽ sử dụng lại để mỗi lần call api BE sẽ check access còn hạn, nếu hết hạn gọi api refreshToken
* API refresh-token trả về status code 200 thì lưu accessToken và refreshToken mới vào localstorage, nếu trả về status code 403 thì href đến /login
***

### BE:
* Viết tiếp middleware authen
* API refresh-token nhận vào refreshToken từ body
1. Kiểm tra tồn tại trong table user_login, nếu không tồn tại hoặc đã sử dụng thì trả về status code 403, lưu record vào table user_login
1. API trả về accessToken và refreshToken mới
***

### DB:
- Table user_login: bỏ cột accessToken, chỉ sử dụng cột refreshToken.
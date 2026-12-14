## Classified document

Ta được cho một file chứa memory dump, nên ta dùng volatility để phân tích.

Đầu tiên, dùng plugin windows.info để lấy thông tin của máy:

`$ vol.py -f memory.dmp windows.info`

![](./assets/20261213135643.png)

Ta biết đây là máy Windows.

Theo đề bài, người này đã nén các tệp thành một file. Vì vậy, ta có thể dùng plugin windows.filescan rồi tìm các file nén, như file đuôi '.rar'.

![](./assets/20261213145147.png)

Ta tìm thấy một file đáng ngờ là `DontOpenItPls.rar` và có thể trích xuất nó bằng plugin windows.dumpfiles.

![](./assets/20261213150128.png)

File đó có mật khẩu nên ta cần tìm mật khẩu.

Kiểm tra phần comment của file, ta thấy một gợi ý:

```
Archive comment:
You need "DB Browser for SQLite" to solve this challenge.
```

Đề bài cũng cho biết là người đó đã chia sẻ mật khẩu qua một trang web. Vì vậy, ta dùng sqlitebrowser để xem lịch sử trình duyệt và tìm mật khẩu.

Khi dùng windows.pslist để xem các tiến trình, ta thấy có nhiều tiến trình msedge.exe, nên có thể người này dùng Edge Browser.

Tìm kiếm trên google, ta biết SQLite database của Edge nằm ở:

`C:\Users\{user}\AppData\Local\Microsoft\Edge\User Data\Default\History`

Ta trích xuất các file trong thư mục đó rồi mở file bằng sqlitebrowser.

![](./assets/20261213151722.png)
![](./assets/20261213152304.png)

Ta tìm được mật khẩu. Dùng mật khẩu đó để giải nén file, ta có được flag.

Flag: **W1{1_l0v3_M3m0ry_f0r3ns1c!!}**

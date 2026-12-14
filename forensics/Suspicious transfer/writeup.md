## Suspicious transfer

Đề bài cho một file pcap

Kiểm tra bằng wireshark ta thấy protocol HTTP GET một file tên Secret.png.

Trích xuất file đó ra và mở file thì ta thấy file bị lỗi không mở được


![](./assets/20261214004118.png)


Ta mở file bằng hex editor thì thấy các bytes 'IHDR' bị viết thành 'ihdr'
ta sửa lại thành 'IHDR' và mở lại file


![](./assets/Secret.png)


Flag: **C0ngr4tulat10n!!_Y0U_FouNd_our_FL4g}**

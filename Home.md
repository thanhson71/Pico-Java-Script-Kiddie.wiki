**Java Script Kiddle 1 (2019)**

Trang web bao gồm hai thành phần là ô nhập và nút Submit. 
Bản chất của dữ liệu nhập vào là **key** (khóa) dùng để giải mã một hình ảnh hợp lệ.
Nếu nhập sai **key** thì sẽ trả về ảnh lỗi, còn không sẽ trả về một hình ảnh.

Để giải quyết, chúng ta cần phải hiểu source code trước và tìm cách brute-force khóa
dựa trên dữ kiện.

**Line 5-8 :** truy vấn đến end-point (đường dẫn ) "**/bytes**", và được trả về một chuỗi các số 
phân biệt với nhau bằng dấu cách ( white space ). Đó là những byte thể hiện cho file ảnh mà 
ta cần phải giải mã. Các byte đó được chuyển sang dạng số và lưu vào mảng **bytes**. 

**Line 10-29 :** hàm  **assemble_png(u_in)** lấy tham số là khóa key và dùng nó để giải mã ảnh và 
hiển thị nó ra trang web.

**Line 18-23:** Vòng lặp ngoài lặp qua tất cả các kí tự trong khóa ( 16 kí tự số ) và gán cho
biến shifter trong mỗi vòng lặp giá trị số của mỗi kí tự. ( Chú ý đổi kí tự dạng xâu 
sang dạng số như trong code : **key.charCodeAt(i) — 48**) .

**Line 20-22 :** Vòng lặp bên trong phân dãy byte ảnh thành các block 16 byte ( có tổng cộng 45
block : 720/16=45 )

**Line 21**: Kết quả các byte được giải mã lưu trong mảng result.


Nếu thực hiện vét cạn thì không gian khóa sẽ là **10^16** , xem chừng không khả thi. 

Xem hình minh họa cách thuật toán thực hiện với khóa bất kì :

_https://miro.medium.com/max/4038/1*YlS3IeSWv_1CYTZXCgECuw.gif_

Quan sát thẻ ảnh <img> , ta thấy dấu hiệu "_data:image/png_" nằm ở thuộc tính source , nghĩa
là ảnh này được định dạng png và được encode base64.

_Theo tài liệu RFC 2083, tài liệu mô tả rằng 16 byte đầu tiên (**header**) của file ảnh PNG là mặc định_
_và có giá trị lần lượt là :_ 

**Position [0]: 0x89**

**Position [1]: 0x50**

**Position [2]: 0x4e**

**Position [3]: 0x47**

**Position [4]: 0x0d**

**Position [5]: 0x0a**

**Position [6]: 0x1a**

**Position [7]: 0x0a**

**Position [8]: 0x00**

**Position [9]: 0x00**

**Position [10]: 0x00**

**Position [11]: 0x0d**

**Position [12]: 0x49**

**Position [13]: 0x48**

**Position [14]: 0x44**

**Position [15]: 0x52**


điều đó có nghĩa là chúng ta đã biết trước kết quả giải mã chính xác cho 16 byte đầu tiên,
tức là đã biết bản rõ của 16 byte đầu tiên. Việc cần làm là tìm ra khóa từ 16 byte đã biết
đó. 


Bản chất của việc mã hóa ảnh  hay giải mã ảnh trong đoạn code trên là tái sắp xếp lại các
byte trong một cột bằng cách dịch chuyển số hàng bằng tham số **shifter** (mà giá trị của
nó chính là lần lượt mỗi kí tự trong khóa theo từng vòng lặp ngoài). 16 giá trị **shifter**
 tương đương với **key** cần tìm.  

Do khóa được dùng chỉ có dạng số ( 0-9) , nên giá trị của **shifter** < 10 .
Cách tìm khóa ở đây là: 
- Tìm tại mỗi cột trong 10 dòng đầu tiên xem có giá trị nào bằng giá trị byte tương ứng
trong 16 byte đầu tiên mặc định kể trên. Xác định vị trị dòng đó là dòng số mấy, đó là giá trị
kí tự tương ứng trong khóa.

- Vấn đề xảy ra ở đây là sẽ có nhiều byte giống nhau và giống byte tương ứng trong **header**.
Cách duy nhất là **brute-force** các khóa có thể. 

Key tìm được :  **4995203059475112**

Decode ảnh QR Code được flag : **picoCTF{cfbdafe5a65de4f32cce2e81e8c14a39}**

Bài viết là bản dịch của  : _https://medium.com/@radekk/picoctf-2019-writeup-for-js-kiddie-7af4f0a20838_
_**## Thanks author !**_



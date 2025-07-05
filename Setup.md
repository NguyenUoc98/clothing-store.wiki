## Khởi tạo ban đầu

Bước 1. Tạo database mới (Không sử dụng database cũ)

Bước 2. Copy `.env.example` -> `.env`, thay đổi các thông tin cần thiết

Bước 3. Chạy lệnh `composer install` 

Bước 4. Chạy lệnh `npm install`, `npm run build` (node verison 20)

Bước 5. Chạy lệnh `php artisan key:generate`

Bước 6. Chạy lệnh `php artisan migrate`, sau đó chạy lệnh `php artisan db:seed` để insert data mẫu

## Về chức năng thanh toán
Mở 2 cửa sổ terminal chạy lần lượt các lệnh sau, lưu ý giữ cho 2 terminal này luôn chạy trong quá trình demo:
* Terminal 1: `php artisan reverb:start` (Khởi động socket)
* Terminal 2: `php artisan queue:work --queue=notification` (Khởi động queue)

## Lưu ý khi demo thanh toán online

Màn hình thông tin thanh toán -> chọn **Thanh toán online**
![image](https://github.com/user-attachments/assets/7ccf1d53-4ed6-4c2c-9d7f-eb968ca6342a)

Màn hình thông tin chuyển khoản (Với mỗi lần thanh toán sẽ là 1 tài khoản khác nhau)
![image](https://github.com/user-attachments/assets/7915705b-b4e3-4674-b9c7-5fe33324ca18)

Đến lúc này, sau khi người dùng quét mà và chuyển khoản đúng số tiền thì nhà cung cấp dịch vụ sẽ gửi data đến webhook mình cung cấp:
`http://clothing-store.test/api/checkout/result-transfer`. Nhưng vì project của bọn em chạy local nên không thông luồng được. Chúng ta sẽ fake bằng cách gửi request bằng postman.

Cấu trúc data mà đối tách gửi sẽ như sau, thay đổi các thông tin cho giống với giao dịch hiện tại:
```
{
   "RequestId":"BK09c0ba13811574a",
   "RequestTime":"2025-03-17 16:58:08", // Thời gian gửi request vào webhook
   "PartnerCode":"BAOKIM",
   "AccNo":"963336006535790", // Số tài khoản tương ứng với đơn hàng
   "ClientIdNo":null,
   "TransId":"BK67D7F17AB3958BI", // Mã giao dịch (phải khác nhau mỗi lần chuyển khoản)
   "TransAmount":450000, // Số tiền của đơn hàng
   "TransTime":"2025-03-17 16:55:07", // thời gian giao dịch thành công
   "BefTransDebt":0,
   "AffTransDebt":0,
   "AccountType":2,
   "OrderId":"trans1663927225",
   "Memo":"GAPP1742230585435",
   "Signature":"Nt3RRE8jm9dbc7Pq+wsWnSLwyhW7BPmjRIpT53dnMeLX\/aDEHFc03MnRgrW+sUJbv\/GCAcQj\/MmiDJozJAoa+xtlIYDYRBY93po3b7cDJul5+b9q9OVdZYRLHQ4e8GIJaz67J6jw15sz8QxbQISYuo5ZYOOYjbjgZ9YtRA0bs38="
}
```

Response Status = 200 và Response Message = Success là OK!
<img width="1006" alt="image" src="https://github.com/user-attachments/assets/e570d2ff-e9a9-4ae7-b390-2d9c7a33f1b3" />

Khi đó sẽ có thông báo trên màn hình của user báo thanh toán thành công
![image](https://github.com/user-attachments/assets/5ed3dcc6-6fd8-4b4b-8749-4e0aab0429df)

Tắt thông báo đi load lại trang thì sẽ có màn hình thông báo đơn hàng đã thành công
![image](https://github.com/user-attachments/assets/3415e9d2-1868-4648-afca-137b7e1a6223)

Trang quản lý đơn hàng:
![image](https://github.com/user-attachments/assets/d4fc22de-58ee-409f-b654-445e390ae014)

Trang chi tiết đơn hàng:
![image](https://github.com/user-attachments/assets/620fa4c7-daba-441a-9e21-4b5168046064)

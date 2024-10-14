# Mobile-first và Desktop-first
## Định nghĩa:
1. Mobile-first
Mobile-irst là một phương pháp thiết kế web bắt đầu từ các thiết bị di động và sau đó mở rộng đến các thiết bị có màn hình lớn hơn. Phương pháp này ưu tiên trải nghiệm người dùng trên di động trước tiên.

2. Desktop-first
Desktop-first là phương pháp ngược lại, bắt đầu thiết kế cho các thiết bị desktop trước, sau đó giảm dần kích thước cho các thiết bị di động. Phương pháp này thường áp dụng cho các dự án có đối tượng người dùng chủ yếu sử dụng máy tính để bàn.

## Đặc điểm kỹ thuật:
1. Mobile-first
- Mobile-First bắt đầu với các kiểu dáng dành cho thiết bị di động, sau đó mở rộng ra các kích thước lớn hơn. Điều này có nghĩa là bạn sẽ áp dụng các quy tắc CSS cho màn hình nhỏ trước tiên, rồi sử dụng media queries để điều chỉnh cho các thiết bị lớn hơn.
- Sử Dụng Media Queries từ nhỏ đến lớn (từ di động lên desktop), ví dụ:
@media (min-width: 768px) /* Quy tắc cho tablet và desktop */ 
@media (min-width: 1024px) /* Quy tắc cho desktop lớn */ 
- Tối ưu hóa tải trang:
Nội dung nhẹ hơn và hình ảnh được tối ưu hóa cho tốc độ tải nhanh trên mạng di động. Việc giảm kích thước tệp và sử dụng các định dạng hình ảnh nén là rất quan trọng.
- Trải nghiệm người dùng:
Tập trung vào việc tối giản giao diện và điều hướng. Các yếu tố như nút bấm lớn hơn và khoảng cách hợp lý giữa các phần tử giúp người dùng dễ dàng tương tác trên màn hình nhỏ.

2. Desktop-first
- Desktop-First bắt đầu với thiết kế dành cho màn hình lớn. Các kiểu dáng được phát triển trước cho desktop, và sau đó giảm dần cho các thiết bị nhỏ hơn bằng cách sử dụng media queries.
- Sử Dụng Media Queries từ lớn đến nhỏ (từ desktop xuống di động)
@media (max-width: 767px) /*Quy tắc cho di động /*
@media (max-width: 1024px) /* Quy tắc cho tablet */ 
- Nội dung phong phú:
Thiết kế có thể bao gồm nhiều hình ảnh, video và nội dung phong phú hơn vì có không gian màn hình lớn hơn. Điều này có thể dẫn đến việc tải nhiều tài nguyên hơn, ảnh hưởng đến tốc độ tải trang trên thiết bị di động.
- Trải nghiệm người dùng:
Giao diện có thể phức tạp hơn với nhiều tùy chọn và thông tin, điều này có thể làm cho người dùng trên thiết bị di động gặp khó khăn khi tương tác nếu không được tối ưu hóa.
- Chuyển đổi sang di động:
Khi chuyển đổi sang thiết bị nhỏ hơn, các yếu tố có thể cần phải được ẩn đi hoặc thay đổi để phù hợp với không gian hạn chế. Điều này có thể dẫn đến việc phải điều chỉnh nhiều hơn trong quá trình phát triển.

## Ví dụ code:
1. Mobile-first

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mobile-First Example</title>
    <style>
        body {
            font-size: 14px;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            font-family: Arial, sans-serif;
        }

        @media (min-width: 768px) {
            body {
                font-size: 16px;
                background-color: #ffffff;
            }
        }
    </style>
</head>
<body>
    <h1>Starting with Mobile-First</h1>
    <p>A web design methodology that starts with the mobile version before expanding to larger screen sizes</p>
</body>
</html>

2. Desktop-first


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Desktop-First</title>
    <style>
        body {
            font-size: 16px;
            background-color: #ffffff;
            margin: 0;
            padding: 20px;
            font-family: Arial, sans-serif;
        }

        @media (max-width: 767px) {
            body {
                font-size: 14px;
                background-color: #f0f0f0;
            }
        }
    </style>
</head>
<body>
    <h1>Starting with Desktop-First</h1>
    <p>A web design methodology that prioritizes the desktop version before adapting it for smaller screens</p>
</body>
</html>


















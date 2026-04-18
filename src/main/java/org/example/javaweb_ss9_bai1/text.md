# Phần 1 - Phân tích logic

Đoạn code gây ra hiện tượng “mất trí nhớ” vì giỏ hàng đang được lưu trong HttpServletRequest:

request.setAttribute("myCart", cart);

HttpServletRequest chỉ tồn tại trong một request hiện tại.

Luồng chạy như sau:

1. Khi người dùng gọi /add-to-cart:
- Hệ thống tạo một request mới
- Lấy giỏ hàng từ request
- Thêm sản phẩm vào giỏ
- Lưu lại vào request

2. Sau đó controller trả về:
   return "redirect:/checkout";

Lệnh redirect sẽ yêu cầu trình duyệt tạo ra một HTTP request hoàn toàn mới đến /checkout.

3. Khi sang /checkout:
- request cũ đã bị hủy
- dữ liệu lưu trong request không còn tồn tại
- request.getAttribute("myCart") trả về null

=> Kết quả: giỏ hàng luôn rỗng

## Kết luận

Nguyên nhân chính là do dùng sai nơi lưu dữ liệu:

- HttpServletRequest: chỉ sống trong 1 request
- redirect: tạo request mới
- giỏ hàng cần tồn tại qua nhiều request

=> Phải dùng HttpSession để lưu giỏ hàng
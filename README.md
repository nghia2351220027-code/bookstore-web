# 📚 BookStore - Cửa hàng bán sách trực tuyến

Một ứng dụng web bán sách hiện đại, responsive và dễ sử dụng được xây dựng bằng HTML, CSS và JavaScript vanilla.

## ✨ Tính năng chính

✅ **Trang chủ** - Hiển thị danh sách sách với lưới responsive
✅ **Chi tiết sách** - Xem thông tin đầy đủ: tiêu đề, tác giả, giá, mô tả
✅ **Giỏ hàng** - Thêm, xóa, cập nhật số lượng sách
✅ **Tìm kiếm** - Tìm sách theo tên, tác giả, hoặc mô tả
✅ **Responsive Design** - Hoạt động hoàn hảo trên mobile, tablet, desktop
✅ **LocalStorage** - Lưu giỏ hàng để tồn tại giữa các phiên
✅ **Giao diện Modern** - Design đẹp, màu sắc hài hòa và dễ sử dụng

## 🛠️ Công nghệ sử dụng

- **HTML5** - Cấu trúc trang web
- **CSS3** - Styling và responsive design
- **JavaScript (Vanilla)** - Xử lý logic và tương tác
- **LocalStorage API** - Lưu trữ dữ liệu giỏ hàng

## 📁 Cấu trúc dự án

```
bookstore-web/
├── index.html          # Trang chính
├── css/
│   └── styles.css     # Tất cả các style
├── js/
│   ├── books.js       # Dữ liệu sách và hàm tìm kiếm
│   ├── cart.js        # Quản lý giỏ hàng
│   └── app.js         # Logic ứng dụng chính
└── README.md          # Tệp này
```

## 🚀 Cách sử dụng

### Cách 1: Mở trực tiếp
1. Tải xuống hoặc clone repository
2. Mở file `index.html` trong trình duyệt web
3. Bắt đầu mua sắm!

### Cách 2: Dùng Live Server (VS Code)
1. Cài đặt extension "Live Server" trong VS Code
2. Click phải vào `index.html` → "Open with Live Server"
3. Ứng dụng sẽ mở trên `http://localhost:5500`

### Cách 3: Clone từ GitHub
```bash
git clone https://github.com/nghia2351220027-code/bookstore-web.git
cd bookstore-web
# Sau đó mở index.html trong trình duyệt
```

## 📖 Hướng dẫn sử dụng ứng dụng

### Trang chủ
- Xem danh sách tất cả sách có sẵn
- Click vào card sách để xem chi tiết
- Click "Thêm vào giỏ" để thêm sách vào giỏ hàng

### Tìm kiếm
- Sử dụng thanh tìm kiếm ở trên cùng trang chủ
- Tìm theo tên sách, tác giả, hoặc mô tả
- Kết quả tìm kiếm cập nhật tức thời

### Chi tiết sách
- Xem thông tin chi tiết về sách
- Xem giá và mô tả đầy đủ
- Thêm vào giỏ hàng từ đây

### Giỏ hàng
- Xem tất cả sách đã thêm
- Cập nhật số lượng sách bằng nút +/-
- Xóa sách khỏi giỏ nếu cần
- Xem tổng số tiền phải trả
- Click "Thanh toán" để hoàn tất đơn hàng

## 💾 Lưu trữ dữ liệu

Ứng dụng sử dụng **LocalStorage** để lưu giỏ hàng của bạn. Điều này có nghĩa:
- Giỏ hàng sẽ được lưu lại ngay cả khi bạn đóng trình duyệt
- Khi quay lại trang web, giỏ hàng của bạn vẫn còn
- Dữ liệu được lưu trực tiếp trên máy của bạn (không cần server)

## 📱 Responsive Design

Ứng dụng hoạt động tốt trên tất cả kích thước màn hình:
- 🖥️ **Desktop** (1200px+) - Lưới 4 cột
- 📱 **Tablet** (768px - 1199px) - Lưới 2-3 cột
- 📱 **Mobile** (< 768px) - Lưới 2 cột
- 📱 **Small Mobile** (< 480px) - Lưới 1 cột

## 🎨 Giao diện

- **Màu chính**: Xanh dương đậm (#2c3e50)
- **Màu phụ**: Đỏ (#e74c3c)
- **Màu accent**: Xanh dương sáng (#3498db)
- **Font**: Segoe UI, Tahoma, Geneva

## 📚 Dữ liệu sách

Ứng dụng hiện có 12 cuốn sách mẫu bao gồm:
1. Nhà Giả Kim - Paulo Coelho
2. Đắc Nhân Tâm - Dale Carnegie
3. 1984 - George Orwell
4. Thư Viện Giác Ngộ - Haruki Murakami
5. Sapiens - Yuval Noah Harari
6. Lão Nhân Và Biển Cả - Ernest Hemingway
7. Những Người Khốn Khổ - Victor Hugo
8. Dumb Money - Ben Mezrich
9. Atomic Habits - James Clear
10. Tư Duy Nhanh và Chậm - Daniel Kahneman
11. Chúng Ta Đã Thất Bại Như Thế Nào - Malcolm Gladwell
12. Kiếp Ngoài Hành Tinh - Douglas Adams

## 🔧 Tùy chỉnh

### Thêm sách mới
Mở file `js/books.js` và thêm object vào mảng `booksDatabase`:

```javascript
{
    id: 13,
    title: "Tên sách",
    author: "Tác giả",
    price: 100000,
    description: "Mô tả sách",
    emoji: "📖"
}
```

### Thay đổi màu sắc
Mở file `css/styles.css` và sửa các biến CSS:

```css
:root {
    --primary-color: #2c3e50;      /* Màu chính */
    --secondary-color: #e74c3c;    /* Màu phụ */
    --accent-color: #3498db;       /* Màu accent */
}
```

## 🐛 Khắc phục sự cố

### Giỏ hàng không được lưu
- Kiểm tra xem trình duyệt có cho phép LocalStorage không
- Thử xóa cache và cookie của trình duyệt
- Thử một trình duyệt khác

### Ứng dụng tải chậm
- Kiểm tra kết nối internet
- Xóa cache trình duyệt
- Thử tải lại trang (Ctrl+Shift+R hoặc Cmd+Shift+R)

## 📈 Nâng cao trong tương lai

- [ ] Thêm tính năng đăng nhập/đăng ký
- [ ] Kết nối với backend API
- [ ] Hệ thống thanh toán thực tế
- [ ] Đánh giá và bình luận sách
- [ ] Thêm các danh mục sách
- [ ] Wishlist/Yêu thích
- [ ] Lịch sử mua hàng

## 📄 Giấy phép

Dự án này được cấp giấy phép dưới MIT License.

## 👨‍💻 Tác giả

Được phát triển với ❤️ bởi **nghia2351220027-code**

## 📞 Liên hệ

Nếu có bất kỳ câu hỏi hoặc gợi ý, vui lòng mở một Issue trên GitHub.

---

**Cảm ơn bạn đã sử dụng BookStore! 📚✨**
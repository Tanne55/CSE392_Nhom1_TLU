# Checklist phạm vi ĐATN – Hệ thống thương mại điện tử B2C trên nền tảng Flutter

**Đầu vào** · Bản tóm tắt đề cương `TomTatDeCuongDATN.docx`, đề tài bán lẻ sản phẩm công nghệ. Khách hàng mua hàng trên website. Người quản lý cập nhật danh mục, sản phẩm, giá, tồn kho và đơn hàng.

## Mục tiêu trích từ đề cương

| Mục tiêu | Kết quả cần trình bày |
| --- | --- |
| 1. Xây dựng website trực quan, dễ sử dụng | Mở website đã triển khai, tìm một sản phẩm và xem ảnh, mô tả, thông số kỹ thuật. |
| 2. Quản lý hoạt động bán hàng | Sửa giá và tồn kho của một sản phẩm, kiểm tra thông tin ngoài cửa hàng rồi tra đơn vừa đặt. |
| 3. Mua sắm thuận tiện, an toàn | Khách đăng nhập, cập nhật giỏ, thanh toán và xem đúng đơn của mình. |
| 4. Tương tác và hỗ trợ khách hàng | Khách đánh giá sản phẩm và tìm được kênh liên hệ khi cần hỗ trợ. |

## Phạm vi và mức ưu tiên đề xuất

**Must** là phần cần có để nghiệm thu luồng bán hàng. **Should** là phần thuộc mục tiêu đề tài, triển khai sau luồng chính. **Could** là phần bổ sung nếu còn thời gian. **Won’t** là phần để ngoài phiên bản này. Các mức ưu tiên, phương thức thanh toán và tiêu chí kiểm thử dưới đây là đề xuất của nhóm. Đánh dấu ô sau khi đã kiểm tra kết quả tương ứng.

### 1. Công nghệ

- [ ] **Must · Flutter và Dart.** Biên dịch được bản Flutter Web và mở được danh sách sản phẩm từ bản đã triển khai.
- [ ] **Must · PHP.** Khi người quản lý sửa giá qua giao diện, PHP lưu thay đổi và ứng dụng Flutter hiển thị giá mới sau khi tải lại.
- [ ] **Must · Cơ sở dữ liệu.** Lưu được tài khoản, danh mục, sản phẩm, đơn và chi tiết đơn. Đề cương nêu phpMyAdmin để quản trị dữ liệu. Đề xuất dùng MySQL làm hệ quản trị cơ sở dữ liệu và kiểm tra đơn mẫu bằng phpMyAdmin.

### 2. Hạ tầng và API

- [ ] **Must · Triển khai.** Từ một thiết bị khác, mở được URL website và tải được danh mục qua API PHP bằng HTTPS.
- [ ] **Must · Tài khoản và quyền truy cập.** Đăng ký, đăng nhập, đọc và cập nhật được hồ sơ cá nhân. API từ chối khi khách đọc đơn của tài khoản khác hoặc sửa giá sản phẩm.
- [ ] **Must · Danh mục và tồn kho.** Người quản lý thêm, sửa và ẩn sản phẩm, gán danh mục, cập nhật giá và số lượng. Tìm theo tên trả về sản phẩm phù hợp cùng giá và tình trạng hàng hiện tại.
- [ ] **Must · Giỏ hàng.** Thêm sản phẩm, đổi số lượng và xóa dòng hàng. Tổng tiền khớp với các dòng còn lại, hệ thống báo lỗi nếu số lượng đặt vượt tồn kho.
- [ ] **Must · Thanh toán và đặt hàng.** Đề xuất thanh toán khi nhận hàng (COD) cho bản đầu. Khi khách xác nhận, hệ thống tạo một đơn, lưu phương thức thanh toán, ghi đúng tổng tiền và cập nhật tồn kho. Đơn COD mới tạo có trạng thái chưa thanh toán.
- [ ] **Must · Quản lý đơn.** Khách tra được lịch sử và chi tiết đơn của mình. Người quản lý xem được đơn mới, cập nhật trạng thái xử lý và khách thấy trạng thái mới khi mở lại đơn.
- [ ] **Should · Đánh giá sản phẩm.** Khách đăng nhập gửi đánh giá. Khi mở lại sản phẩm, đánh giá xuất hiện đúng ở sản phẩm đã chọn.

### 3. Giao diện người dùng (UI)

- [ ] **Must · Tìm và xem hàng.** Từ trang chủ, khách duyệt danh mục hoặc nhập tên để tìm. Trang chi tiết hiển thị ảnh, mô tả, thông số kỹ thuật, giá và nút thêm vào giỏ. Khi tìm không thấy, giao diện báo rõ kết quả trống.
- [ ] **Must · Mua hàng.** Khách sửa giỏ, xem tổng tiền, nhập thông tin nhận hàng, chọn phương thức thanh toán và xác nhận. Màn hình kết quả hiển thị mã đơn để tra lại.
- [ ] **Must · Tài khoản.** Từ giao diện khách hàng, thực hiện được đăng ký, đăng nhập, sửa hồ sơ và mở lịch sử đơn.
- [ ] **Must · Màn hình quản lý.** Người quản lý sửa được danh mục, sản phẩm, giá, tồn kho và trạng thái đơn từ giao diện.
- [ ] **Must · Tương thích.** Thử luồng tìm hàng → đặt hàng ở kích thước màn hình điện thoại và máy tính, trên ít nhất hai trình duyệt. Người thử đọc được giá, nhập được địa chỉ và bấm được nút xác nhận ở mỗi cấu hình.
- [ ] **Should · Đánh giá và hỗ trợ.** Trang sản phẩm cho phép đọc, gửi đánh giá. Mục hỗ trợ cung cấp email hoặc số điện thoại và mở đúng ứng dụng liên hệ khi bấm.
- [ ] **Could · Chat trực tuyến.** Nếu còn thời gian, bổ sung kênh chat đã nêu trong đề cương. Kiểm tra bằng một tin nhắn của khách và một phản hồi của người hỗ trợ.

### Ranh giới phiên bản

| Mức | Quyết định phạm vi đề xuất | Lý do |
| --- | --- | --- |
| Won’t | Tích hợp cổng thanh toán thẻ hoặc ví điện tử trong phiên bản đầu. | Đề cương yêu cầu thanh toán nhưng chưa chỉ định nhà cung cấp. Luồng COD ở trên đáp ứng phương án nghiệm thu đề xuất. |
| Won’t | Phát hành ứng dụng riêng lên Google Play hoặc App Store. | Sản phẩm dự kiến trong đề cương là website truy cập được trên nhiều thiết bị. |

## Kịch bản trình bày

1. Mở URL website trên điện thoại. Tìm một sản phẩm công nghệ và chỉ ra ảnh, giá, mô tả, thông số kỹ thuật.
2. Đăng nhập tài khoản khách, thêm sản phẩm vào giỏ và thử đặt quá số lượng tồn. Sửa về số lượng hợp lệ, kiểm tra tổng tiền, đặt đơn COD và ghi lại mã đơn.
3. Dùng tài khoản quản lý để tìm mã đơn, đối chiếu số lượng tồn và cập nhật trạng thái. Mở lại lịch sử mua hàng của khách để kiểm tra kết quả.
4. Đối chiếu các mục Should và Could đã hoàn thành. Trình bày kênh hỗ trợ thực tế và các hạng mục Won’t đã thống nhất cho phiên bản đầu.

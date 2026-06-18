1. NỘI DUNG PROMPT SAU KHI TỐI ƯU
   Vai trò: Bạn là một chuyên gia lập trình Java Senior và chuyên gia bảo mật ứng dụng.

Bối cảnh: Tôi cần viết một lớp dịch vụ bằng Java có tên là VNPayPaymentService để thực hiện tích hợp tính năng thanh toán trực tuyến qua cổng VNPay.

Yêu cầu kỹ thuật & Bảo mật:

Tuyệt đối không hardcode: Không đưa bất kỳ khóa bí mật (HASH_SECRET), API Key thật hay thông tin cấu hình nhạy cảm nào vào trong mã nguồn.

Quản lý cấu hình an toàn: Hãy sử dụng biến môi trường (Environment Variable) thông qua hàm System.getenv("VNPAY_HASH_SECRET") để nạp khóa bí mật này khi ứng dụng khởi chạy.

Ràng buộc bảo mật & Kiểm soát lỗi: Viết thêm logic kiểm tra nghiêm ngặt (Validation). Nếu biến môi trường bị thiếu (null hoặc chuỗi rỗng), hệ thống phải lập tức ném ra một ngoại lệ phù hợp (ví dụ: IllegalStateException) kèm thông báo rõ ràng để ngăn chặn hệ thống vận hành trong trạng thái không an toàn.

Tính năng bổ sung: Khởi tạo thêm một hằng số cho URL sandbox của VNPay: https://sandbox.vnpayment.vn/paymentv2/vpcpay.html.

Yêu cầu đầu ra: Hãy sinh mã nguồn lớp VNPayPaymentService hoàn chỉnh, viết code sạch (Clean Code), có chú thích rõ ràng.

2. MÃ NGUỒN JAVA HOÀN CHỈNH VÀ AN TOÀN (DO AI SINH RA)
   Java
   package com.vnpay.service;

import java.util.logging.Logger;

/\*\*

- Service xử lý tích hợp thanh toán qua cổng VNPay.
- Đảm bảo tuân thủ các nguyên tắc bảo mật, không hardcode thông tin nhạy cảm.
  \*/
  public class VNPayPaymentService {

      private static final Logger LOGGER = Logger.getLogger(VNPayPaymentService.class.getName());

      // URL môi trường thử nghiệm (Sandbox) của VNPay
      public static final String VNP_URL = "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html";

      // Khóa bí mật được nạp từ biến môi trường để đảm bảo an toàn thông tin
      private static final String HASH_SECRET;

      // Khối static dùng để kiểm tra và nạp cấu hình ngay khi class được load
      static {
          String secret = System.getenv("VNPAY_HASH_SECRET");

          // Kiểm tra nghiêm ngặt: Nếu biến môi trường bị null hoặc rỗng
          if (secret == null || secret.trim().isEmpty()) {
              LOGGER.severe("CRITICAL ERROR: Biến môi trường 'VNPAY_HASH_SECRET' chưa được cấu hình!");
              throw new IllegalStateException(
                  "Hệ thống không thể khởi tạo: Thiếu cấu hình bảo mật VNPAY_HASH_SECRET. " +
                  "Vui lòng thiết lập biến môi trường trước khi vận hành."
              );
          }

          HASH_SECRET = secret;
          LOGGER.info("Cấu hình VNPay đã được nạp thành công và an toàn từ Environment Variable.");
      }

      /**
       * Phương thức giả định thực hiện xử lý giao dịch thanh toán
       * @param orderId Mã đơn hàng
       * @param amount Số tiền thanh toán
       */
      public void processPayment(String orderId, long amount) {
          // Logic tạo chuỗi hash và gửi request lên VNPay sử dụng HASH_SECRET và VNP_URL
          System.out.println("Đang tạo giao dịch thanh toán cho đơn hàng: " + orderId);
          System.out.println("Số tiền: " + amount + " VND");
          System.out.println("Sử dụng URL kết nối: " + VNP_URL);

          // Ví dụ minh họa việc sử dụng hash_secret (đã được bảo mật)
          // String secureHash = Utils.hmacSHA512(HASH_SECRET, data);
      }

  }
  Điểm cải tiến và phân tích độ an toàn của giải pháp:
  Tách biệt dữ liệu nhạy cảm: Chuỗi bí mật VNPAY_SECRET_KEY_123456_ABCD_XYZ đã hoàn toàn biến mất khỏi mã nguồn. Khi deploy lên server (Docker, AWS, hay Local PC), lập trình viên chỉ cần cấu hình biến VNPAY_HASH_SECRET trong hệ điều hành.

Fail-fast (Thất bại sớm): Nhờ đặt logic kiểm tra trong khối static {}, ngay khi ứng dụng vừa khởi chạy và gọi tới Service này, nếu thiếu biến môi trường, chương trình sẽ dừng lập tức (throw new IllegalStateException). Điều này ngăn chặn việc hệ thống chạy lỗi hoặc phát sinh giao dịch lỗi khi thiếu khóa mã hóa.

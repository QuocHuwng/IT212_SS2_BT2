BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)
1. Nội dung Prompt sau khi tối ưu

Hãy viết cho tôi một class Java tên là VNPayPaymentService để thực hiện thanh toán trực tuyến thông qua cổng thanh toán VNPay.

Yêu cầu bảo mật bắt buộc:
- Tuyệt đối không hardcode bất kỳ API Key, Secret Key, Access Token hoặc thông tin nhạy cảm nào trong mã nguồn.
- Sử dụng biến môi trường (Environment Variable) để nạp khóa bí mật bằng hàm System.getenv().
- Tên biến môi trường chứa khóa bí mật là VNPAY_HASH_SECRET.
- Khi khởi tạo dịch vụ hoặc trước khi thực hiện giao dịch, phải kiểm tra giá trị của biến môi trường.
- Nếu biến môi trường bị thiếu (null), rỗng hoặc chỉ chứa khoảng trắng thì phải ném ra ngoại lệ IllegalStateException với thông báo rõ ràng.
- Viết mã nguồn theo chuẩn Java, dễ bảo trì và có chú thích giải thích các bước xử lý.
- Bao gồm phương thức lấy khóa bí mật từ Environment Variable và phương thức tạo chữ ký bảo mật SHA-512 cho dữ liệu thanh toán.
- Đảm bảo mã nguồn tuân thủ các nguyên tắc bảo mật và không làm lộ thông tin nhạy cảm trong log hoặc exception.

2. Mã nguồn Java hoàn chỉnh, an toàn

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;

public class VNPayPaymentService {

    private static final String ENV_SECRET_KEY = "VNPAY_HASH_SECRET";

    private String getHashSecret() {
        String secret = System.getenv(ENV_SECRET_KEY);

        if (secret == null || secret.trim().isEmpty()) {
            throw new IllegalStateException(
                    "Environment variable '" + ENV_SECRET_KEY + "' is missing or empty.");
        }

        return secret;
    }

    public String generateSecureHash(String data) {
        try {
            String secret = getHashSecret();

            String input = secret + data;

            MessageDigest md = MessageDigest.getInstance("SHA-512");
            byte[] hashBytes = md.digest(input.getBytes(StandardCharsets.UTF_8));

            StringBuilder hash = new StringBuilder();
            for (byte b : hashBytes) {
                hash.append(String.format("%02x", b));
            }

            return hash.toString();

        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeException("Unable to generate secure hash.", e);
        }
    }

    public void processPayment(String orderId, long amount) {

        String paymentData = orderId + "|" + amount;

        String secureHash = generateSecureHash(paymentData);

        System.out.println("Processing payment...");
        System.out.println("Order ID: " + orderId);
        System.out.println("Amount: " + amount);

        System.out.println("Generated Secure Hash: " + secureHash);

        // Thực hiện gọi API VNPay tại đây
    }
}

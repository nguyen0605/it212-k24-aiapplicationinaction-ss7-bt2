# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger). Tôi đang chạy thử nghiệm một lớp PaymentProcessor trong dự án Spring Boot và gặp lỗi sụp chương trình kèm theo dấu vết lỗi hiển thị trên console.

Dưới đây là mã nguồn gây lỗi:
```java
import java.util.Map;

public class PaymentProcessor {
    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
        return amount * rate;
    }
}
```

Và đây là Stack Trace hiển thị ở Console:
```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null at PaymentProcessor.processPayment(PaymentProcessor.java:7) at Main.main(Main.java:8)
```

Nhiệm vụ của bạn:
1. Giải nghĩa thông báo lỗi và chỉ ra nguyên nhân gốc rễ (Root Cause) của lỗi.
2. Đề xuất cách sửa chữa an toàn nhất (khởi tạo map bằng ConcurrentHashMap) nhằm hỗ trợ đa luồng và bảo mật an toàn luồng dữ liệu, đồng thời bảo vệ tính bao đóng (Encapsulation) của OOP (không để lộ trực tiếp map nội bộ ra ngoài).
3. Cung cấp mã nguồn Java đã sửa đổi hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt.
```

---

## 2. Minh chứng thực tế (Prompt & Phản hồi của AI)

```markdown
### Lượt Chat: Gỡ lỗi NullPointerException trong PaymentProcessor

**User Prompt:**
> [Nội dung Prompt tối ưu ở trên]

**AI Response:**
Chào bạn, tôi là Java Debugger. Dưới đây là phân tích chi tiết lỗi và mã nguồn đã được khắc phục lỗi NullPointerException an toàn:

### 1. Phân tích nguyên nhân gốc rễ (Root Cause)
* **Thông báo lỗi:** `java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null` chỉ ra rằng đối tượng bản đồ `exchangeRates` đang mang giá trị `null` tại thời điểm chạy chương trình.
* **Nguyên nhân:** Thuộc tính `exchangeRates` mới chỉ được khai báo kiểu dữ liệu `Map<String, Double>` nhưng chưa hề được gán hay khởi tạo bằng một đối tượng Map thực tế (như `new HashMap<>()` hay `new ConcurrentHashMap<>()`). Do đó, khi phương thức `processPayment` được gọi và thực thi dòng lệnh `exchangeRates.get(currency)`, JVM cố gắng gọi phương thức `get` trên một đối tượng `null`, dẫn đến sập ứng dụng.

### 2. Giải pháp khắc phục an toàn & Đảm bảo tính bao đóng OOP
- **Khởi tạo bằng ConcurrentHashMap:** Sử dụng `ConcurrentHashMap` thay vì `HashMap` thông thường để đảm bảo an toàn đa luồng (Thread-safety) khi hệ thống Spring Boot xử lý nhiều giao dịch đồng thời truy cập vào bảng tỷ giá.
- **Bảo vệ tính bao đóng:** Thuộc tính `exchangeRates` được khai báo là `private final` và không cung cấp setter. Thay vào đó, chúng ta cung cấp một phương thức để cập nhật tỷ giá một cách có kiểm soát (`updateExchangeRate`).

### 3. Mã nguồn Java PaymentProcessor đã sửa đổi hoàn chỉnh

```java
import java.util.Collections;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {
    // Khởi tạo ConcurrentHashMap để đảm bảo an toàn đa luồng và tránh NullPointerException
    private final Map<String, Double> exchangeRates = new ConcurrentHashMap<>();

    // Constructor mặc định có thể nạp sẵn một số tỷ giá cơ bản nếu cần
    public PaymentProcessor() {
        // Mặc định tỷ giá nội tệ USD là 1.0
        exchangeRates.put("USD", 1.0);
    }

    public double processPayment(String currency, double amount) {
        if (currency == null || currency.trim().isEmpty()) {
            throw new IllegalArgumentException("Loại tiền tệ không hợp lệ");
        }
        if (amount < 0) {
            throw new IllegalArgumentException("Số tiền thanh toán không được âm");
        }

        // Kiểm tra xem tỷ giá của đồng tiền yêu cầu có tồn tại không
        Double rate = exchangeRates.get(currency);
        if (rate == null) {
            throw new IllegalArgumentException("Không tìm thấy tỷ giá quy đổi cho đồng tiền: " + currency);
        }

        return amount * rate;
    }

    // Phương thức cập nhật tỷ giá an toàn, kiểm soát dữ liệu đầu vào (Encapsulation)
    public void updateExchangeRate(String currency, double rate) {
        if (currency == null || currency.trim().isEmpty() || rate <= 0) {
            throw new IllegalArgumentException("Thông tin tỷ giá cập nhật không hợp lệ");
        }
        this.exchangeRates.put(currency, rate);
    }

    // Trả về map tỷ giá ở dạng read-only để tránh bị sửa đổi trực tiếp từ bên ngoài
    public Map<String, Double> getExchangeRates() {
        return Collections.unmodifiableMap(this.exchangeRates);
    }
}
```
```

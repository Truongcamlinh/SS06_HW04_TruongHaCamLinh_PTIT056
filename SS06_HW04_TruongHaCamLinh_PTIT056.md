# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ

## Technical Learning Prompts

## 1. Prompt học tập kiến thức kỹ thuật nâng cao

```text
Bạn là một Senior Java Backend Developer kiêm giảng viên kỹ thuật có khả năng giải thích dễ hiểu.

Bối cảnh:
Tôi đang xây dựng hệ thống SpeedyCart. Sau khi đơn hàng được đặt thành công, hệ thống cần đồng bộ thông tin đơn hàng sang API vận chuyển của bên thứ ba như Giao Hàng Nhanh hoặc Viettel Post. Để không làm chậm luồng xử lý chính của người dùng, Tech Lead yêu cầu gọi API vận chuyển theo hướng bất đồng bộ / non-blocking bằng WebClient trong Spring WebFlux.

Mục tiêu:
Hãy giúp tôi học hiểu WebClient và sinh mã nguồn Java Spring Boot để gọi API vận chuyển bất đồng bộ.

Yêu cầu học tập:
1. Level-based Explanation:
   - Cấp độ 1: Giải thích cho người mới bắt đầu bằng phép ẩn dụ đời sống, ví dụ đặt món ăn tại nhà hàng.
   - Cấp độ 2: Giải thích cho Senior Developer với các thuật ngữ Event Loop, Reactive Streams, Mono, Flux, non-blocking I/O.

2. Comparative Analysis:
   - Lập bảng so sánh RestTemplate và WebClient.
   - So sánh theo các tiêu chí:
     + Blocking hay Non-blocking
     + Mức tiêu thụ Thread
     + Mức tiêu thụ RAM
     + Khả năng xử lý 10,000 request đồng thời
     + Tình huống nên sử dụng

3. Practical Example:
   - Viết class Java Spring Boot tên DeliveryIntegrationService.
   - Sử dụng WebClient để gửi POST request chứa thông tin đơn hàng sang API vận chuyển.
   - Cấu hình connection timeout là 5 giây.
   - Retry tối đa 3 lần nếu gặp lỗi mạng hoặc timeout.
   - Nếu retry vẫn thất bại, ném DeliveryIntegrationException.
   - Ghi log bằng @Slf4j.
   - Code cần rõ ràng, có chú thích tiếng Việt ở các bước quan trọng.

Định dạng đầu ra:
- Phần giải thích đa cấp độ.
- Bảng so sánh RestTemplate và WebClient.
- Mã nguồn Java hoàn chỉnh trong khối code markdown.
```

## 2. Minh chứng chạy thực tế - Text log phản hồi AI

````markdown
# Phản hồi AI

## 1. Giải thích đa cấp độ về WebClient

### Cấp độ 1 - Cho người mới bắt đầu

Hãy tưởng tượng bạn vào một nhà hàng.

Nếu dùng cách **blocking** giống như `RestTemplate`, bạn gọi món xong rồi đứng yên tại quầy chờ đến khi món ăn được làm xong. Trong lúc đó, bạn không làm được việc khác và người phía sau cũng phải chờ lâu hơn.

Nếu dùng cách **non-blocking** giống như `WebClient`, bạn gọi món, nhận số thứ tự rồi quay về bàn ngồi. Khi món ăn xong, nhân viên sẽ gọi bạn ra nhận. Trong lúc chờ món, bạn vẫn có thể nói chuyện, đọc menu hoặc làm việc khác.

Trong lập trình, `WebClient` giúp hệ thống gửi request tới API vận chuyển mà không giữ chặt một thread trong lúc chờ phản hồi. Nhờ vậy hệ thống có thể xử lý nhiều request hơn với cùng lượng tài nguyên.

### Cấp độ 2 - Cho Senior Developer

`WebClient` là HTTP client thuộc Spring WebFlux, được xây dựng theo mô hình reactive và non-blocking. Thay vì mỗi request chiếm một thread trong suốt thời gian chờ I/O, WebClient dựa trên cơ chế event loop và non-blocking I/O để xử lý sự kiện khi có dữ liệu trả về.

Các khái niệm chính:

- **Event Loop:** Một số lượng nhỏ thread có thể quản lý nhiều kết nối I/O bằng cách phản ứng khi có sự kiện xảy ra.
- **Reactive Streams:** Chuẩn xử lý dữ liệu bất đồng bộ có hỗ trợ backpressure.
- **Mono:** Đại diện cho luồng dữ liệu bất đồng bộ có 0 hoặc 1 kết quả.
- **Flux:** Đại diện cho luồng dữ liệu bất đồng bộ có 0 đến nhiều kết quả.
- **Non-blocking I/O:** Thread không bị giữ lại trong lúc chờ network response.

Với việc gọi API vận chuyển, `WebClient` phù hợp vì request tới bên thứ ba thường tốn thời gian chờ mạng. Non-blocking giúp giảm số lượng thread bị chiếm dụng khi hệ thống có nhiều đơn hàng cần đồng bộ cùng lúc.

---

## 2. Bảng so sánh RestTemplate và WebClient

| Tiêu chí | RestTemplate | WebClient |
|---|---|---|
| Cơ chế xử lý | Blocking | Non-blocking |
| Cách hoạt động | Thread gửi request sẽ chờ đến khi có response | Thread không bị chặn trong lúc chờ response |
| Mức tiêu thụ Thread | Cao khi có nhiều request đồng thời | Thấp hơn vì dùng event loop |
| Mức tiêu thụ RAM | Có thể tăng mạnh do nhiều thread | Tối ưu hơn khi xử lý nhiều kết nối |
| 10,000 request đồng thời | Dễ nghẽn thread pool, timeout hoặc cần rất nhiều thread | Phù hợp hơn vì quản lý nhiều kết nối bằng ít thread hơn |
| Mô hình lập trình | Dễ hiểu, tuyến tính | Cần hiểu Mono/Flux và reactive pipeline |
| Phù hợp khi | Hệ thống nhỏ, ít request, logic đơn giản | Hệ thống cần gọi API bên ngoài nhiều, cần chịu tải cao |
| Trạng thái hiện nay | Không còn là lựa chọn ưu tiên cho hệ thống reactive mới | Được khuyến nghị cho các luồng non-blocking trong Spring WebFlux |

---

## 3. Mã nguồn Java DeliveryIntegrationService

```java
import io.netty.channel.ChannelOption;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.MediaType;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.netty.http.client.HttpClient;
import reactor.util.retry.Retry;

import java.math.BigDecimal;
import java.time.Duration;

@Configuration
class WebClientConfig {

    /*
     * Cấu hình HttpClient với connection timeout 5 giây.
     * Nếu không kết nối được tới API vận chuyển trong 5 giây,
     * request sẽ bị xem là thất bại.
     */
    @Bean
    public WebClient deliveryWebClient() {
        HttpClient httpClient = HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000)
                .responseTimeout(Duration.ofSeconds(5));

        return WebClient.builder()
                .baseUrl("https://api.delivery-partner.example.com")
                .clientConnector(
                        new ReactorClientHttpConnector(httpClient)
                )
                .build();
    }
}

@Service
@RequiredArgsConstructor
@Slf4j
public class DeliveryIntegrationService {

    private final WebClient deliveryWebClient;

    public Mono<DeliveryResponse> createDeliveryOrder(
            DeliveryOrderRequest request
    ) {
        log.info(
                "Start sending order to delivery partner: orderId={}",
                request.getOrderId()
        );

        return deliveryWebClient
                .post()
                .uri("/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .bodyValue(request)
                .retrieve()
                .onStatus(
                        HttpStatusCode::isError,
                        response -> response.bodyToMono(String.class)
                                .map(errorBody -> new DeliveryIntegrationException(
                                        "Delivery API returned error: " + errorBody
                                ))
                )
                .bodyToMono(DeliveryResponse.class)
                .retryWhen(
                        Retry.backoff(3, Duration.ofSeconds(1))
                                .filter(this::isRetryableError)
                                .doBeforeRetry(retrySignal ->
                                        log.warn(
                                                "Retry delivery API call, attempt={}, reason={}",
                                                retrySignal.totalRetries() + 1,
                                                retrySignal.failure().getMessage()
                                        )
                                )
                )
                .doOnSuccess(response ->
                        log.info(
                                "Delivery order created successfully: orderId={}, trackingCode={}",
                                request.getOrderId(),
                                response.getTrackingCode()
                        )
                )
                .doOnError(error ->
                        log.error(
                                "Failed to create delivery order: orderId={}, reason={}",
                                request.getOrderId(),
                                error.getMessage(),
                                error
                        )
                )
                .onErrorMap(error -> {
                    if (error instanceof DeliveryIntegrationException) {
                        return error;
                    }

                    return new DeliveryIntegrationException(
                            "Failed to integrate with delivery partner",
                            error
                    );
                });
    }

    /*
     * Chỉ retry với các lỗi có khả năng tạm thời:
     * - lỗi mạng
     * - timeout
     * - lỗi 5xx từ hệ thống đối tác
     */
    private boolean isRetryableError(Throwable error) {
        return !(error instanceof DeliveryIntegrationException);
    }
}
```

```java
import java.math.BigDecimal;

public class DeliveryOrderRequest {

    private Long orderId;
    private Long customerId;
    private String receiverName;
    private String receiverPhone;
    private String receiverAddress;
    private BigDecimal totalAmount;

    public Long getOrderId() {
        return orderId;
    }

    public Long getCustomerId() {
        return customerId;
    }

    public String getReceiverName() {
        return receiverName;
    }

    public String getReceiverPhone() {
        return receiverPhone;
    }

    public String getReceiverAddress() {
        return receiverAddress;
    }

    public BigDecimal getTotalAmount() {
        return totalAmount;
    }
}
```

```java
public class DeliveryResponse {

    private String trackingCode;
    private String status;

    public String getTrackingCode() {
        return trackingCode;
    }

    public String getStatus() {
        return status;
    }
}
```

```java
public class DeliveryIntegrationException extends RuntimeException {

    public DeliveryIntegrationException(String message) {
        super(message);
    }

    public DeliveryIntegrationException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

## 4. Ghi chú triển khai

Trong luồng đặt hàng thực tế, không nên gọi `.block()` ngay trong request chính nếu mục tiêu là non-blocking. Có thể publish event `OrderPlacedEvent`, sau đó một worker hoặc listener xử lý việc gọi API vận chuyển bằng `WebClient`.

Nếu hệ thống vẫn là Spring MVC blocking, vẫn có thể dùng WebClient nhưng cần cẩn thận khi gọi `.block()`, vì gọi `.block()` sẽ làm mất lợi ích non-blocking ở tầng hiện tại.

---

## 5. Kết luận

WebClient phù hợp với bài toán gọi API vận chuyển bất đồng bộ vì giúp giảm số lượng thread bị chặn khi chờ API bên thứ ba. So với RestTemplate, WebClient phù hợp hơn khi hệ thống cần xử lý nhiều request đồng thời hoặc tích hợp nhiều dịch vụ bên ngoài.
````

## 3. Kết luận

Prompt trên vận dụng đủ 4 kỹ năng học kiến thức kỹ thuật:

* **Level-based Explanation:** Giải thích cho cả người mới và Senior Developer.
* **Comparative Analysis:** So sánh RestTemplate và WebClient.
* **Practical Examples:** Có class `DeliveryIntegrationService`.
* **Ràng buộc kỹ thuật rõ ràng:** Timeout 5 giây, retry 3 lần, log bằng `@Slf4j`, xử lý exception.

Nhờ vậy, người học vừa hiểu lý thuyết WebClient, vừa có mã nguồn thực tế để áp dụng vào SpeedyCart.

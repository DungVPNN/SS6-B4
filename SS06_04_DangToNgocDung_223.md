# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ (Technical Learning Prompts)

## 1. Prompt học tập kiến thức kỹ thuật nâng cao

```
[VAI TRÒ]
Bạn là một Senior Java Developer và Technical Trainer chuyên về Spring Boot, 
Spring WebFlux và Reactive Programming. Bạn có khả năng giải thích kiến thức kỹ thuật 
phức tạp ở nhiều cấp độ khác nhau, từ người mới bắt đầu đến Senior Developer.

[BỐI CẢNH]
Hệ thống SpeedyCart cần tích hợp API vận chuyển của đối tác bên thứ ba 
(Giao Hàng Nhanh / Viettel Post). Sau khi đơn hàng đặt thành công, thông tin đơn hàng 
cần được gửi sang hệ thống vận chuyển qua API (POST request). 

Tech Lead yêu cầu gọi API này theo cách bất đồng bộ (Asynchronous/Non-blocking) 
bằng WebClient (Spring WebFlux) thay vì RestTemplate truyền thống, để không làm chậm 
luồng xử lý chính của người dùng.

Tôi là một lập trình viên Java chưa từng sử dụng WebClient.

[NHIỆM VỤ]
Hãy hướng dẫn tôi theo 3 phần sau:

**Phần 1 — Level-based Explanation (Giải thích đa cấp độ):**
Giải thích cơ chế hoạt động bất đồng bộ và Non-blocking của WebClient ở 2 cấp độ:
- Cấp độ 1 (Beginner): Sử dụng phép ẩn dụ trong cuộc sống thực tế — ví dụ so sánh 
  với việc đặt món ăn tại nhà hàng (khách không cần đứng chờ ở quầy bếp, 
  có thể làm việc khác trong lúc chờ).
- Cấp độ 2 (Senior Developer): Giải thích với thuật ngữ chuyên sâu — Event Loop, 
  Reactive Streams specification, Mono/Flux, Backpressure, Netty NIO.

**Phần 2 — Comparative Analysis (So sánh kỹ thuật):**
Lập bảng so sánh chi tiết giữa RestTemplate (Blocking) và WebClient (Non-blocking) 
theo các tiêu chí:
- Mô hình xử lý (Threading model)
- Mức tiêu thụ tài nguyên hệ thống (Thread, RAM)
- Số lượng kết nối tối đa khi hệ thống xử lý 10,000 yêu cầu đồng thời
- Khả năng mở rộng (Scalability)
- Trường hợp sử dụng phù hợp (Use cases)

**Phần 3 — Practical Examples (Mã nguồn thực tế):**
Viết class Java Spring Boot `DeliveryIntegrationService` sử dụng WebClient để gửi 
thông tin đơn hàng đến API vận chuyển (POST request). Ràng buộc kỹ thuật:
- Cấu hình Connection Timeout: 5 giây.
- Cơ chế tự động Retry 3 lần nếu gặp lỗi mạng hoặc Timeout.
- Ghi log bằng @Slf4j: INFO khi gửi thành công, ERROR khi thất bại sau 3 lần retry.
- Code production-ready với cấu hình WebClient Bean riêng biệt.

[ĐỊNH DẠNG]
- Phần 1: Chia rõ 2 cấp độ, mỗi cấp độ dùng heading riêng.
- Phần 2: Bảng Markdown với các cột rõ ràng.
- Phần 3: Code Java trong code block, có comment giải thích từng phần.

[RÀNG BUỘC]
- Sử dụng Spring Boot 3.x và Spring WebFlux.
- Không dùng RestTemplate.
- Code phải có xử lý lỗi đầy đủ và logging.
- Giải thích phải chính xác về mặt kỹ thuật.
```

---

## 2. Minh chứng chạy thực tế (AI Response Log)

> **Công cụ AI sử dụng:** ChatGPT / Gemini / Claude  
> **Thời gian chạy:** [Điền ngày giờ chạy]

### Prompt đã gửi:

*(Nội dung prompt như phần 1 ở trên)*

### Phản hồi của AI:

```
# Phần 1: Giải thích cơ chế Bất đồng bộ & Non-blocking của WebClient

## Cấp độ 1 — Dành cho Beginner (Phép ẩn dụ nhà hàng)

Hãy tưởng tượng bạn đến một nhà hàng:

**Cách truyền thống (Blocking — RestTemplate):**
Bạn đến quầy gọi món, rồi đứng nguyên tại quầy chờ đầu bếp nấu xong. Trong suốt 
thời gian chờ (có thể 15-20 phút), bạn không làm được gì khác. Nếu có 100 khách đến 
cùng lúc, nhà hàng cần 100 nhân viên phục vụ — mỗi người đứng chờ cùng một khách. 
Rất tốn nhân lực!

**Cách bất đồng bộ (Non-blocking — WebClient):**
Bạn đến quầy gọi món, nhân viên ghi nhận order và đưa bạn một số thứ tự. Bạn quay 
về bàn ngồi, lướt điện thoại, nói chuyện với bạn bè — làm bất cứ việc gì bạn muốn. 
Khi món ăn xong, nhà hàng gọi số thứ tự của bạn. Chỉ cần 2-3 nhân viên cũng phục vụ 
được 100 khách, vì không ai phải đứng chờ cùng khách cả.

**Ánh xạ sang lập trình:**
| Nhà hàng | Lập trình |
|---|---|
| Khách hàng | Request từ người dùng |
| Nhân viên phục vụ | Thread |
| Đầu bếp nấu ăn | API bên thứ ba (vận chuyển) |
| Đứng chờ ở quầy | Thread bị block, chờ response |
| Số thứ tự | Mono/Flux (lời hứa trả kết quả) |
| Gọi số khi xong | Callback khi response trả về |

Với RestTemplate, mỗi request chiếm một thread và giữ nguyên cho đến khi nhận response. 
Với WebClient, thread gửi request xong được giải phóng ngay, sẵn sàng xử lý request khác. 
Khi response trả về, hệ thống tự động xử lý tiếp — không thread nào bị "đứng chờ" cả.

---

## Cấp độ 2 — Dành cho Senior Developer (Thuật ngữ chuyên sâu)

### Event Loop & Netty NIO

WebClient được xây dựng trên **Project Reactor** và sử dụng **Netty** làm HTTP client 
mặc định. Netty hoạt động theo mô hình **Event Loop**:

- **Event Loop** là một single-threaded loop liên tục kiểm tra các I/O events 
  (socket readable, writable, connection established...).
- Thay vì dùng mô hình Thread-per-Request (1 thread cho mỗi request), Netty sử dụng 
  **NIO (Non-blocking I/O)** với **Selector** — một thread có thể giám sát hàng nghìn 
  connections đồng thời.
- Khi gửi HTTP request, thread chỉ đăng ký interest (OP_WRITE) với Selector rồi 
  trở về Event Loop. Khi response sẵn sàng, Selector thông báo (OP_READ) và Event Loop 
  xử lý tiếp.

### Reactive Streams & Mono/Flux

WebClient tuân theo **Reactive Streams specification** (Publisher-Subscriber pattern):

- **Publisher**: Nguồn phát dữ liệu. Trong Spring WebFlux:
  - `Mono<T>`: Publisher phát tối đa 1 phần tử (dùng cho single response).
  - `Flux<T>`: Publisher phát 0 đến N phần tử (dùng cho stream/collection).
- **Subscriber**: Đăng ký nhận dữ liệu từ Publisher.
- **Subscription**: Kết nối giữa Publisher và Subscriber, hỗ trợ **Backpressure**.
- **Backpressure**: Cơ chế cho phép Subscriber thông báo cho Publisher biết nó đang 
  xử lý được bao nhiêu phần tử, tránh bị overwhelm.

**Luồng xử lý khi gọi WebClient:**
1. `webClient.post().bodyValue(data).retrieve()` — Tạo reactive pipeline (chưa thực thi).
2. `.bodyToMono(Response.class)` — Khai báo kiểu dữ liệu mong đợi, trả về `Mono<Response>`.
3. `.subscribe()` hoặc `.block()` — Trigger thực thi pipeline.
4. Netty Event Loop gửi HTTP request qua NIO channel.
5. Thread trở về Event Loop, sẵn sàng xử lý event khác.
6. Khi response đến, Event Loop phát signal qua Reactive Streams → Subscriber nhận data.

**Lazy Evaluation**: Pipeline chỉ thực thi khi có subscriber. Đây là điểm khác biệt 
quan trọng — khai báo pipeline không phải là thực thi.

---

# Phần 2: Bảng so sánh RestTemplate vs WebClient

| Tiêu chí | RestTemplate (Blocking) | WebClient (Non-blocking) |
|---|---|---|
| **Mô hình xử lý** | Thread-per-Request: mỗi request chiếm 1 thread suốt vòng đời | Event Loop + NIO: thread gửi request rồi giải phóng, xử lý tiếp khi response đến |
| **Thread tiêu thụ (10,000 requests)** | ~10,000 threads (1 thread/request), mỗi thread ~1MB stack → ~10GB RAM chỉ cho thread stack | ~4-16 threads (Event Loop threads = số CPU cores), xử lý tất cả 10,000 requests |
| **RAM tiêu thụ** | Rất cao — 10,000 threads × 1MB = ~10GB. Thêm heap cho objects → dễ OOM | Rất thấp — 8 threads × 1MB = ~8MB thread stack. Dùng buffer nhỏ cho mỗi connection |
| **Số kết nối tối đa (10,000 đồng thời)** | Bị giới hạn bởi thread pool (thường max 200-500). Requests vượt quá phải xếp hàng chờ | Xử lý được toàn bộ 10,000 kết nối đồng thời nhờ NIO multiplexing trên ít threads |
| **Latency dưới tải cao** | Tăng đáng kể khi thread pool hết — requests bị queued, latency P99 có thể lên hàng chục giây | Ổn định — latency chỉ phụ thuộc vào thời gian phản hồi của upstream service |
| **Khả năng mở rộng** | Giới hạn — vertical scaling (tăng RAM, CPU). Tốn kém | Rất cao — horizontal scaling dễ dàng, sử dụng tài nguyên hiệu quả |
| **Độ phức tạp code** | Đơn giản — code tuần tự, dễ đọc, dễ debug | Phức tạp hơn — cần hiểu Reactive paradigm, Mono/Flux, error handling khác |
| **Error Handling** | try-catch truyền thống | .onErrorResume(), .doOnError(), .retryWhen() trong reactive chain |
| **Use cases phù hợp** | Ứng dụng ít traffic, internal microservices gọi nhau, batch jobs | Ứng dụng traffic cao, API Gateway, tích hợp bên thứ ba, real-time streaming |
| **Trạng thái trong Spring** | Deprecated từ Spring 5.0 (khuyến nghị chuyển sang WebClient) | Recommended — là lựa chọn chính thức của Spring cho HTTP client |

**Kết luận:** Với bài toán của SpeedyCart — gọi API vận chuyển cho mỗi đơn hàng thành công, 
có thể lên đến hàng nghìn đơn/phút trong giờ cao điểm — WebClient là lựa chọn phù hợp 
vì không block thread, tiêu thụ ít tài nguyên, và xử lý được lượng lớn request đồng thời.

---

# Phần 3: Class DeliveryIntegrationService

## 3.1. Cấu hình WebClient Bean — WebClientConfig.java

```java
package com.speedycart.config;

import io.netty.channel.ChannelOption;
import io.netty.handler.timeout.ReadTimeoutHandler;
import io.netty.handler.timeout.WriteTimeoutHandler;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.netty.http.client.HttpClient;

import java.time.Duration;
import java.util.concurrent.TimeUnit;

@Configuration
public class WebClientConfig {

    @Value("${delivery.api.base-url}")
    private String deliveryApiBaseUrl;

    @Value("${delivery.api.token}")
    private String apiToken;

    @Bean(name = "deliveryWebClient")
    public WebClient deliveryWebClient() {
        HttpClient httpClient = HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000) // Connection timeout 5s
                .responseTimeout(Duration.ofSeconds(5))             // Response timeout 5s
                .doOnConnected(conn -> conn
                        .addHandlerLast(new ReadTimeoutHandler(5, TimeUnit.SECONDS))
                        .addHandlerLast(new WriteTimeoutHandler(5, TimeUnit.SECONDS))
                );

        return WebClient.builder()
                .baseUrl(deliveryApiBaseUrl)
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                .defaultHeader(HttpHeaders.AUTHORIZATION, "Bearer " + apiToken)
                .build();
    }
}
```

## 3.2. DTO — DeliveryRequest.java & DeliveryResponse.java

```java
package com.speedycart.dto;

import java.math.BigDecimal;

public class DeliveryRequest {
    private String orderId;
    private String customerName;
    private String customerPhone;
    private String deliveryAddress;
    private BigDecimal totalWeight;    // kg
    private BigDecimal codAmount;      // Tiền thu hộ (COD)

    public DeliveryRequest() {}

    public DeliveryRequest(String orderId, String customerName, String customerPhone,
                           String deliveryAddress, BigDecimal totalWeight, BigDecimal codAmount) {
        this.orderId = orderId;
        this.customerName = customerName;
        this.customerPhone = customerPhone;
        this.deliveryAddress = deliveryAddress;
        this.totalWeight = totalWeight;
        this.codAmount = codAmount;
    }

    // Getters & Setters
    public String getOrderId() { return orderId; }
    public void setOrderId(String orderId) { this.orderId = orderId; }
    public String getCustomerName() { return customerName; }
    public void setCustomerName(String customerName) { this.customerName = customerName; }
    public String getCustomerPhone() { return customerPhone; }
    public void setCustomerPhone(String customerPhone) { this.customerPhone = customerPhone; }
    public String getDeliveryAddress() { return deliveryAddress; }
    public void setDeliveryAddress(String deliveryAddress) { this.deliveryAddress = deliveryAddress; }
    public BigDecimal getTotalWeight() { return totalWeight; }
    public void setTotalWeight(BigDecimal totalWeight) { this.totalWeight = totalWeight; }
    public BigDecimal getCodAmount() { return codAmount; }
    public void setCodAmount(BigDecimal codAmount) { this.codAmount = codAmount; }
}
```

```java
package com.speedycart.dto;

public class DeliveryResponse {
    private String trackingCode;
    private String status;
    private String estimatedDeliveryDate;
    private String message;

    public DeliveryResponse() {}

    // Getters & Setters
    public String getTrackingCode() { return trackingCode; }
    public void setTrackingCode(String trackingCode) { this.trackingCode = trackingCode; }
    public String getStatus() { return status; }
    public void setStatus(String status) { this.status = status; }
    public String getEstimatedDeliveryDate() { return estimatedDeliveryDate; }
    public void setEstimatedDeliveryDate(String estimatedDeliveryDate) { 
        this.estimatedDeliveryDate = estimatedDeliveryDate; 
    }
    public String getMessage() { return message; }
    public void setMessage(String message) { this.message = message; }
}
```

## 3.3. DeliveryIntegrationService.java

```java
package com.speedycart.service;

import com.speedycart.dto.DeliveryRequest;
import com.speedycart.dto.DeliveryResponse;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.http.HttpStatusCode;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import org.springframework.web.reactive.function.client.WebClientRequestException;
import org.springframework.web.reactive.function.client.WebClientResponseException;
import reactor.core.publisher.Mono;
import reactor.util.retry.Retry;

import java.time.Duration;

@Service
@Slf4j
public class DeliveryIntegrationService {

    private final WebClient deliveryWebClient;

    public DeliveryIntegrationService(
            @Qualifier("deliveryWebClient") WebClient deliveryWebClient) {
        this.deliveryWebClient = deliveryWebClient;
    }

    /**
     * Gửi thông tin đơn hàng đến API vận chuyển (bất đồng bộ).
     * Tự động retry 3 lần nếu gặp lỗi mạng hoặc timeout.
     */
    public Mono<DeliveryResponse> sendOrderToDelivery(DeliveryRequest request) {
        log.info("Bắt đầu gửi đơn hàng {} đến hệ thống vận chuyển", request.getOrderId());

        return deliveryWebClient
                .post()
                .uri("/api/v1/shipments/create")
                .bodyValue(request)
                .retrieve()
                .onStatus(HttpStatusCode::is5xxServerError, response -> {
                    log.warn("Server error từ API vận chuyển: {}", response.statusCode());
                    return Mono.error(new RuntimeException(
                            "Delivery API server error: " + response.statusCode()));
                })
                .onStatus(HttpStatusCode::is4xxClientError, response ->
                    response.bodyToMono(String.class)
                            .flatMap(body -> {
                                log.error("Client error từ API vận chuyển: {} - {}",
                                        response.statusCode(), body);
                                return Mono.error(new RuntimeException(
                                        "Delivery API client error: " + body));
                            })
                )
                .bodyToMono(DeliveryResponse.class)
                // Retry 3 lần cho lỗi mạng và timeout
                .retryWhen(Retry.backoff(3, Duration.ofSeconds(1))
                        .maxBackoff(Duration.ofSeconds(5))
                        .filter(throwable ->
                                throwable instanceof WebClientRequestException ||
                                throwable instanceof java.util.concurrent.TimeoutException
                        )
                        .doBeforeRetry(retrySignal ->
                                log.warn("Retry lần {} cho đơn hàng {} - Lỗi: {}",
                                        retrySignal.totalRetries() + 1,
                                        request.getOrderId(),
                                        retrySignal.failure().getMessage())
                        )
                )
                // Log kết quả
                .doOnSuccess(response ->
                        log.info("Gửi đơn hàng {} thành công - Tracking: {}, " +
                                        "Dự kiến giao: {}",
                                request.getOrderId(),
                                response.getTrackingCode(),
                                response.getEstimatedDeliveryDate())
                )
                .doOnError(error ->
                        log.error("Gửi đơn hàng {} thất bại sau 3 lần retry: {}",
                                request.getOrderId(), error.getMessage())
                );
    }
}
```

## 3.4. Cấu hình application.yml

```yaml
delivery:
  api:
    base-url: https://api.giaohangnhanh.vn
    token: ${DELIVERY_API_TOKEN}
```

## 3.5. Ví dụ sử dụng trong Controller/Service khác

```java
// Gọi bất đồng bộ — không block thread chính
deliveryIntegrationService.sendOrderToDelivery(deliveryRequest)
        .subscribe(
                response -> log.info("Đã tạo vận đơn: {}", response.getTrackingCode()),
                error -> log.error("Không thể tạo vận đơn: {}", error.getMessage())
        );

// Hoặc nếu cần chờ kết quả (blocking — dùng trong test hoặc batch job)
DeliveryResponse response = deliveryIntegrationService
        .sendOrderToDelivery(deliveryRequest)
        .block();
```

**Giải thích luồng hoạt động:**
1. `sendOrderToDelivery()` trả về `Mono<DeliveryResponse>` — một "lời hứa" sẽ có kết quả 
   trong tương lai. Thread gọi hàm này KHÔNG bị block.
2. Khi `.subscribe()` được gọi, Netty Event Loop gửi POST request qua NIO channel.
3. Nếu API trả về lỗi 5xx hoặc mạng bị lỗi/timeout → hệ thống tự retry (backoff 1s, 2s, 4s).
4. Sau 3 lần retry thất bại → log ERROR và propagate exception.
5. Nếu thành công → log INFO với tracking code và ngày giao dự kiến.
```

---

**Lưu ý:** Sinh viên cần tự chạy prompt trên công cụ AI (ChatGPT, Gemini, Claude...), sau đó thay thế phần "Phản hồi của AI" bằng kết quả thực tế nhận được.

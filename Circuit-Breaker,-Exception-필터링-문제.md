### 문제

상품 주문 메서드에 CircuitBreaker, Retry 처리를 하고, Error Code를 등록해 둔 Custom Exception이면 Fallback 처리를 하지 않고, ServiceUnavailableException인 경우에만 Fallback을 실행하게 하려고 했다. 

⇒ 그런데 계속해서 모든 Exception이 Fallback으로 넘어가는 문제가 발생했다.

- 코드
    
    ```java
    resilience4j:
      circuitbreaker:
        instances:
          myCircuitBreaker: 
            (...) //생략 
            ignore-exceptions:
              - com.madeBy.shared.exception.MadeByException
    ```
    
    ```java
        @Transactional
        @CircuitBreaker(name = "myCircuitBreaker", fallbackMethod = "placeOrderFallback")
        @Retry(name = "myCBRetry")
        public PaymentStatus placeOrder(Long userId, Long productInfoId, int quantity) {
    
            // 상품 정보 가져오기 (Feign Client 사용)
            ProductInfoDto productInfoDto = productServiceClient.getProductInfo(productInfoId);
            if (productInfoDto == null) {
                throw new MadeByException(MadeByErrorCode.NO_PRODUCT);
            }
        
            try {
                (내부 로직)
            }catch (MadeByException ex) {
                // 재고 부족 처리: 서킷브레이커와 무관하며 재고 예약을 취소
                log.warn("[Exception]: 예외 종류 ={}, productInfoId={}, userId={}, quantity={}", ex.getMessage(), productInfoId, userId, quantity);
                stockReservationService.cancelReservation(productInfoId, quantity); // 재고 예약 취소
                throw ex; // 이 예외는 서킷브레이커 무시 대상
            }
        }
    ```
    
    ```java
        public PaymentStatus placeOrderFallback(Long userId, Long productInfoId, int quantity, Throwable throwable) {
    			(Fallback 발생 시 예외 처리 로직) 
        }
    ```
    

---

### 시도해 본 방법

- `CircuitBreakerConfiguration` 으로 커스텀 세팅을 을 만들어서 처리 ⇒ 실패
- `placeOrderFallback` 에서 예외의 종류를 나누어 처리 ⇒ 예외를 하나하나 구분하느라 TPS가 1/3로 줄어들었고, 내가 원했던 근본적인 처리 방식이 아님
- **생각해보니 애초에 Fallback 처리 주체가 잘못 설정 된 것 같음**

---

### Fallback을 어디서 처리해야 할까?

서킷브레이커는 다른 서비스와 통신을 할 때 장애가 생기는 경우를 대비해서 적용하는 안전장치다.  

- 지금은 `productServiceClient.getProductInfo` 만 다른 서비스와 통신을 포함하고 있기 때문에 `CircuitBreaker`를 `placeOrder`가 아니라 **Product Service를 호출하는 부분**에 적용하는 것이 더 적절한 처리라는 생각이 들었다.
- 그리고 이렇게 처리하는 게 통신 장애를 `CircuitBreaker`로 처리하고, CustomException들은 비즈니스 로직 상의 예외로 처리하도록 하려던 설계에도 더 부합한다.

---

### 변경

기존 FeignClient 인터페이스를 Service로 한 번 래핑해서 CircuitBreaker 처리했다. 

이렇게 처리하니까 CustomException은 따로 비즈니스 로직에서 처리되고, 서버 장애가 생겼을 경우에만 Fallback을 시도하게 되었고 TPS도 서킷브레이커 추가 전과 동일하게 나왔다. 

- 코드
    
    ```java
    
    @FeignClient(name = "product-service")
    public interface ProductServiceFeignClient {
        @GetMapping("/api/products/{productId}")
        ProductsDto getProduct(@PathVariable("productId") Long productId);
    
        @GetMapping("/api/products/info/{productInfoId}")
        ProductInfoDto getProductInfo(@PathVariable("productInfoId") Long productInfoId);
    
        @PostMapping("/api/products/{productInfoId}/decrement-stock")
        void decrementStock(@PathVariable("productInfoId") Long productInfoId, @RequestParam("quantity") int quantity);
    
        @PostMapping("/api/products/{productInfoId}/update-stock")
        boolean updateStock(@PathVariable("productInfoId") Long productInfoId, @RequestParam("quantity") int quantity);
    }
    
    ```
    
    ```java
    @Service
    @Slf4j
    @RequiredArgsConstructor
    public class ProductServiceClient {
    
        private final ProductServiceFeignClient feignClient;
        @CircuitBreaker(name = "productServiceCircuitBreaker", fallbackMethod = "getProductFallback")
        @Retry(name = "productServiceRetry")
        public ProductsDto getProduct(Long productId) {
            return feignClient.getProduct(productId);
        }
    
        public ProductsDto getProductFallback(Long productId, Throwable throwable) {
            log.error("[Fallback] 제품 정보 가져오기 실패. productId={}, error={}", productId, throwable.getMessage());
            return null; // 기본값 반환 또는 에러 처리
        }
    
        @CircuitBreaker(name = "productServiceCircuitBreaker", fallbackMethod = "getProductInfoFallback")
        @Retry(name = "productServiceRetry")
        public ProductInfoDto getProductInfo(Long productInfoId) {
            return feignClient.getProductInfo(productInfoId);
        }
    
        public ProductInfoDto getProductInfoFallback(Long productInfoId, Throwable throwable) {
            log.error("[Fallback] 제품 상세 정보 가져오기 실패. productInfoId={}, error={}", productInfoId, throwable.getMessage());
            return null;
        }
    
        @CircuitBreaker(name = "productServiceCircuitBreaker", fallbackMethod = "decrementStockFallback")
        @Retry(name = "productServiceRetry")
        public void decrementStock(Long productInfoId, int quantity) {
            feignClient.decrementStock(productInfoId, quantity);
        }
    
        public void decrementStockFallback(Long productInfoId, int quantity, Throwable throwable) {
            log.error("[Fallback] 재고 차감 실패. productInfoId={}, quantity={}, error={}", productInfoId, quantity, throwable.getMessage());
        }
    
        @CircuitBreaker(name = "productServiceCircuitBreaker", fallbackMethod = "updateStockFallback")
        @Retry(name = "productServiceRetry")
        public boolean updateStock(Long productInfoId, int quantity) {
            return feignClient.updateStock(productInfoId, quantity);
        }
    
        public boolean updateStockFallback(Long productInfoId, int quantity, Throwable throwable) {
            log.error("[Fallback] 재고 업데이트 실패. productInfoId={}, quantity={}, error={}", productInfoId, quantity, throwable.getMessage());
            return false;
        }
    }
    
    ```
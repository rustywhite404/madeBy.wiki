### 성능 개선을 위한 아이디어

- **As is** : 상품 주문 시 상품 정보를 매번 Feign Client로 상품 서비스에서 조회
- **To be** : 한정 상품은 상품 정보를 Redis에 미리 등록해두고 Redis에서 조회, 일반 상품은 Redis에 정보가 없으므로 Feign Client로 조회

---

### 아이디어 적용 후 생긴 문제

- Vuser 50명에서는 코드 변경 후 30%정도 성능이 개선되었다. (**TPS** `198.3 → 320.7`)
- 문제는 Vuser 100명 이상이 되었을 때다. 이전의 Feign Client에서 바로 조회하는 방식보다 **현저히 성능이 떨어졌다.**  
(**TPS** `416.6 → 304.8`, **지연시간** `446.50ms → 614.70ms`)

---

### 생각 해 본 가능성

Redis가 일정 수준 이상의 동시 처리량을 견디지 못하고 병목이 발생했을 것이다. 

⇒ 왜 동시 처리량을 견디지 못했을까? 

- Redis가 사용할 수 있는 메모리 범위를 초과했는가 : Redis 메모리 사용량 제한은 무제한으로 설정되어 있었고, 그렇다면 호스트 머신의 RAM을 제한 없이 사용할 수 있을 것이다.
- Docker 컨테이너에 메모리 제한이 있었는가 : 따로 메모리 제한 설정을 해두지 않았다면 이론상 Docker 컨테이너는 호스트 머신의 전체 자원을 사용 할 수 있다.
- 메모리 부족 문제가 아니라면, **직렬화/역직렬화 과정에서 지연이 발생**하는가 : 코드를 보니 가능성이 다분하다. 
만약 직렬화/역직렬화 코드를 개선하고도 해결되지 않으면 Redis Cluster를 도입하는 방법도 고려해보기도 했다.  
<u>⇒ 결론부터 말하자면 직렬화/역직렬화 코드가 지연을 유발하는 게 맞았다.</u>

---

### 역직렬화 문제가 발생한 코드

다른 Redis 사용처에서도 직렬화/역직렬화 포맷을 공유하고 있다 보니, 기존 ObjectMapper를 최대한 수정하지 않고 메서드 내부에서 수동으로 데이터를 변환하려 했었다. 이 과정에서 **불필요한 데이터 변환**과 **다양한 타입 캐스팅**이 생겨 처리 비용이 증가했다. 


<details><summary>코드 보기 </summary>  

  ```java
    @Transactional
        public PaymentStatus placeOrder(Long userId, Long productInfoId, int quantity) {
    
            String redisKey = "product_info:" + productInfoId;
            ProductInfoDto productInfoDto = null;
    
            try {
                String jsonStr = (String) redisTemplate.opsForValue().get(redisKey);
                if (jsonStr != null) {
    
                    Map<String, Object> productMap = objectMapper.readValue(jsonStr, Map.class);
    
                    // 배열로 저장된 값들을 처리
                    ArrayList<Object> idArray = (ArrayList<Object>) productMap.get("id");
                    ArrayList<Object> productIdArray = (ArrayList<Object>) productMap.get("productId");
                    ArrayList<Object> priceArray = (ArrayList<Object>) productMap.get("price");
    
                    productInfoDto = ProductInfoDto.builder()
                            .id(Long.valueOf(String.valueOf(idArray.get(1))))         // 배열의 두 번째 요소 사용
                            .productId(Long.valueOf(String.valueOf(productIdArray.get(1))))  // 배열의 두 번째 요소 사용
                            .color((String) productMap.get("color"))
                            .size((String) productMap.get("size"))
                            .price(new BigDecimal(String.valueOf(priceArray.get(1))))  // 배열의 두 번째 요소 사용
                            .stock((Integer) productMap.get("stock"))
                            .isVisible((Boolean) productMap.get("visible"))
                            .build();
                }
            } catch (Exception e) {
            }
    
            
            if (productInfoDto == null) {
                // Redis에서 조회 실패시 Feign Client를 이용하여 DB에서 조회 
            }
         
        }
  ```  

  </details>  

### 개선한 코드

직접 데이터를 파싱하지 않고, 모든 역직렬화 과정에서 Jackson이 JSON을 Java 객체로 바로 매핑하도록 변경했다. 

<details><summary> 코드 보기</summary>

    ```java  
    @Transactional
        public PaymentStatus placeOrder(Long userId, Long productInfoId, int quantity) {
    
            String redisKey = "product_info:" + productInfoId;
            ProductInfoDto productInfoDto = null;
    
            try {
                String jsonStr = (String) redisTemplate.opsForValue().get(redisKey);
                if (jsonStr != null) {
                    productInfoDto = objectMapper.readValue(jsonStr, ProductInfoDto.class);
                }
            } catch (Exception e) {
                (...) 
            }
      ```
</details>

### 개선 결과

- 처음 기대했던 대로 Vuser 수와 관계 없이, 모든 구간에서 Feign Client와 직접 통신할 때보다 성능이 **평균 40% 이상 개선**됨
    
    
    |  | Vuser 200명 | Vuser 400명 |
    | --- | --- | --- |
    | 개선 전 | **416.6** | **367.4** |
    | 개선 후 | **1,017.5** | **595.7** |
- 코드의 직관성이 개선됨에 따라 유지보수성도 증대.
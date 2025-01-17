### 문제 상황

Cart, Product 관련 Dto들 내부에 fromEntity를 만들어뒀더니 순환참조 문제가 발생해서 구조를 바꾸느라 애를 먹었다.  
> 정확히는 fromEntity를 만들어 놓은 것 자체가 문제인 게 아니라,  
엔티티 간 연관 관계를 제대로 고려하지 않고 변환하려 했기 때문이다.   

```java
// as-is (CartProductsDto)
// Entity -> DTO 변환
public static CartProductsDto fromEntity(CartProduct cartProduct) {
    ProductInfo productInfo = cartProduct.getProductInfo();
    return CartProductsDto.builder()
            .productInfoId(productInfo.getId())
            **.productName(productInfo.getProducts().getName())**
            .quantity(cartProduct.getQuantity())
            .price(productInfo.getPrice())
            .size(productInfo.getSize())
            .color(productInfo.getColor())
            .build();
}
```

예를 들어 위 코드에서 CartProduct → ProductInfo → Products → (양방향 필드) → ProductInfo 라는 식으로 연쇄 접근이 이뤄질 경우,  
**엔티티 간 양방향 매핑**이 걸려 있으면 Jackson에서 순환참조 문제가 생길 수 있다. 

---

### 문제 해결

`@JsonIgnore`이나 `@JsonManagedReference, @JsonBackReference` 같은 어노테이션을 이용해 상호 참조를 해결할 수도 있지만,  
**근본적으로 순환 참조가 일어나지 않도록 엔티티를 구성**하는 게 더 올바른 방법인 것 같다.  
그래서 requestDto와 responseDto를 필요에 따라 적절하게 추가해서 사용하려 한다. 

```java
// to-be
@Getter
@AllArgsConstructor
public class CartProductRequestDto {
    private Long productInfoId; //상품 상세 ID
    private int quantity;
}

```

```java
// to-be
// 따로 requestDto 클래스를 두기
@Getter
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class CartProductsDto {
    private Long productInfoId; // ProductInfo ID
    private String productName; // Product Name
    private int quantity;
    private BigDecimal price;
    private String size;
    private String color;

    // Entity -> DTO 변환 메서드
    public static CartProductsDto fromEntity(CartProduct cartProduct) {
        ProductInfo productInfo = cartProduct.getProductInfo();
        return CartProductsDto.builder()
                .productInfoId(productInfo.getId())
                .productName(productInfo.getProducts().getName()) // Product name 추가
                .quantity(cartProduct.getQuantity())
                .price(productInfo.getPrice())
                .size(productInfo.getSize())
                .color(productInfo.getColor())
                .build();
    }
}

```
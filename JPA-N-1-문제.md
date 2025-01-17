### 문제 상황

Product의 검색 결과를 조회 할 때, ProductInfo까지 N+1번 조회하고 있다.  
즉, 20개의 Product를 가져오는 동안 20번의 ProductInfo가 호출되는 상황. 

![image.png](https://i.imgur.com/Y9uF2ji.png)

---

### 고민/시도해 본 방법

- **fetch = FetchType.LAZY 명시**  
⇒ 이것만으로는 Hibernate가 동적으로 연관 Entity를 불러오는 것을 막지 못함 
- **Hibernate 기본 설정 변경**  
⇒ 이 기능 하나만을 위해 동적 프록시 로드를 막는 건 다른 사이드이펙트가 우려됨  
- 쿼리 레벨에서 ProductInfo가 포함되지 않은 **Dto 추가 생성**    
⇒ Dto가 늘어나지만 제일 명확하게 해결됨 

---

### 트레이드오프

- 유지보수성 vs. 코드 명확성
    
    유지보수성을 위해 Dto는 가급적 꼭 필요한 것만 만들고 싶다. 하지만 ProductInfo를 여기에서만 null 처리를 하는 등의 방식은 다른 사람이 봤을 때 왜 이렇게 코드를 작성했는지 바로 파악하기 어려울 것 같았다. 
    
    Product 관련 Dto는 이 세 가지(Product 정보만 포함하는 Dto, ProductInfo만 포함하는 Dto, 둘 다 가져오는 Dto)에서 더 이상 늘어나지 않을 것 같고, 다른 메서드에서도 활용의 여지가 있을 것 같아 `Dto 추가`로 해결법을 결정했다.
    

---

### 새로 알게 된 것

원래 `@AllArgsConstructor` 으로 생성자를 주입하고 있었는데, **JPA의 `@Query`에서 사용하는 `SELECT new` 구문**은 **클래스 파일에 명시적으로 선언된 생성자만 인식**한다. 

```java
@Getter
@Setter
@NoArgsConstructor
@Builder
public class ProductsWithoutInfoDto {
    private Long id;
    private String name;
    private String image;
    private String description;
    private String category;

    public ProductsWithoutInfoDto(Long id, String name, String image, String description, String category) {
        this.id = id;
        this.name = name;
        this.image = image;
        this.description = description;
        this.category = category;
    }
}
```

---

### 결과

Product 정보만 받아오는 Dto를 명시하여 쿼리를 작성하였고, N+1 문제는 더이상 발생하지 않는다.  

```java
@Query("SELECT new com.madeby.productservice.dto.ProductsWithoutInfoDto(p.id, p.name, p.image, p.description, p.category) " +
            "FROM Products p " +
            "WHERE p.isVisible = true " +
            "AND LOWER(p.name) LIKE LOWER(CONCAT('%', :name, '%')) " +
            "AND (p.id < :cursor OR :cursor IS NULL) " +
            "ORDER BY p.id DESC")
    List<ProductsWithoutInfoDto> searchByNameWithCursor(@Param("name") String name,
                                                        @Param("cursor") Long cursor,
                                                        Pageable pageable);
```
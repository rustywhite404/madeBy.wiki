<details><summary> 사전 설정 
</summary>  

 - 한글 형태소 분석기인 nori가 설치되어 있지 않을 경우 플러그인을 수동으로 설치한다.  
        
   ```java
    docker exec -it elasticsearch bin/elasticsearch-plugin install analysis-nori 
    docker restart elasticsearch 
    ```  
- 설치 후 POSTMAN이나 cURL 등으로 다음 내용을 PUT 요청하여 standard 분석기 대신 nori를 사용하도록 한다.  
        - `nori_tokenizer`는 기본적으로 `nori` 토크나이저를 사용  
        - `nori_analyzer`는 `nori_tokenizer`를 참조하여 한글 텍스트를 분석한다.
        
        ```java
        PUT /products
        {
          "settings": {
            "analysis": {
              "analyzer": {
                "nori_analyzer": {
                  "type": "custom",
                  "tokenizer": "nori_tokenizer"
                }
              }
            }
          },
          "mappings": {
            "properties": {
              "name": {
                "type": "text",
                "analyzer": "nori_analyzer"
              },
              "category": {
                "type": "keyword"
              },
              "image": {
                "type": "text"
              },
              "description": {
                "type": "text",
                "analyzer": "nori_analyzer"
              },
              "isVisible": {
                "type": "boolean"
              }
            }
          }
        }
        ```
</details>


---
### 형태소 검색 테스트 

테스트 대상 단어 : `피자붕어빵1, 팥붕어빵2, 슈크림붕어빵3, 옥수수 붕어빵4, 크림 붕어빵 5` 

- 검색어 : `붕어빵`
⇒ 띄어쓰기와 관계 없이 모든 단어가 검색되었다.  

  <details><summary> 검색 결과 캡쳐</summary>  
  
  ![image.png](https://i.imgur.com/mFdiiMZ.png)  

</details>

- 검색어 : `크림`
⇒ ‘크림’이라는 단어가 포함된 크림 붕어빵5, 슈크림붕어빵3 모두 검색되었다.         
       <details><summary> 검색 결과 캡쳐</summary>    
      ![image.png](https://i.imgur.com/84XsFSq.png)  
    </details>
        
- 검색어 : **`슈크림`**
    
    ⇒  **크림 붕어빵5, 슈크림붕어빵3** 모두 검색되었다.  
    ⇒ nori 분석기가 단어를 형태소 단위로 구분하여, ‘크림’과 ‘슈크림’ 사이의 **어절 유사성을 파악하고 함께 검색**됨. 

- 검색되지 않는 경우 : ‘림붕’ 등 의미 없는 단어 조각은 Elastic search가 색인하지 않는다.

### 비정형 텍스트를 처리하는 방법

엘라스틱 서치 기능으로 처리하는 방법 : 

- **`wildcard`** 사용 : 부분 문자열 검색을 지원한다. 단, 대규모 데이터에서 성능이 저하  될 수 있다.
- **`Edge NGram`** : 슈크림 붕어빵 → 슈, 슈크, 슈크림, 크, 크림 등으로 색인되도록 부분 문자열로 저장한다. 
성능도 우수하지만 색인 크기가 커질 수 있다.
- **`fuzzy`** : 오타나 비슷한 패턴의 텍스트를 검색할 때 사용. 유사 텍스트를 검색 가능, 부분 문자열 검색에는 부적합.

### 결정한 방법

- **Elastic Search 적용 전에 구현해 둔 기능 :** 
현재 검색 결과가 Caffeine 캐시에 존재하면 가져와서 사용하고, 없으면 DB에서 조회해온다. 
이 기능에서 `LIKE '%keyword%' 검색`으로 부분 문자열 검색을 수행이 가능하다.
- 검색 결과가 중요한 커머스 사이트이므로 **검색 결과가 없는 경우를 최대한 줄이고 싶지만, 
대규모 트래픽에서도 성능이 너무 저하되지 않았으면** 했다.
    
    ⇒ 기본적으로 `Caffeine캐시`를 통해 캐싱 된 데이터를 사용하고, 데이터가 없을 경우 **`Elastic Search`를 사용**하도록 했다.  
    ⇒ Elastic Search에서 검색되지 않는 비정형 텍스트의 경우 `DB조회`를 통해 처리하고, 마찬가지로 캐싱 처리한다. 
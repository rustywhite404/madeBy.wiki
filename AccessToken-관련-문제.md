## 1. AccessToken이 발급 되었는데도 사용자를 찾을 수 없는 문제  

### 문제상황

로그인 API에서 무사히 AccessToken이 발급됐다. 그런데 이 AccessToken을 헤더에 담고 로그인 후 접근 가능한 기능을 호출하려 하니 ‘존재하지 않는 사용자’ 라는 예외가 발생했다. 

---

### 접근

시큐리티 내부 로직이 복잡하다 보니 디버깅 보다 로그를 먼저 찍어보기로 했다. 확인이 필요해 보이는 지점에서 로그를 찍어보았다. 

```jsx
2024-12-21T16:06:48.094+09:00  INFO 23048 --- [nio-8080-exec-3] JWT 검증 및 인가                              : -----------tokenValue:null
2024-12-21T16:06:48.157+09:00  INFO 23048 --- [nio-8080-exec-3] c.m.security.UserDetailsServiceImpl      : --------------입력된 email:myEmail@test.com
2024-12-21T16:06:48.157+09:00  INFO 23048 --- [nio-8080-exec-3] c.m.security.UserDetailsServiceImpl      : --------------email Hash 생성:sGTw2CSRabQoo+JnERD1d9x3XZx7j31MHJEE46j2rWU=
2024-12-21T16:06:48.318+09:00  INFO 23048 --- [nio-8080-exec-3] 로그인 및 JWT 생성                             : 생성된 Access Token: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzR1R3MkNTUmFiUW9vK0puRVJEMWQ5eDNYWng3ajMxTUhKRUU0NmoycldVPSIsImF1dGgiOiJVU0VSIiwiZXhwIjoxNzM0NzY4NDA4LCJpYXQiOjE3MzQ3NjQ4MDh9.smd5cT0iPHMANeQqSQ7aiR0PGRm3GZDeEk5DZ-vstjE
2024-12-21T16:06:48.544+09:00  INFO 23048 --- [nio-8080-exec-3] 로그인 및 JWT 생성                             : 생성된 refresh Token: eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzR1R3MkNTUmFiUW9vK0puRVJEMWQ5eDNYWng3ajMxTUhKRUU0NmoycldVPSIsImV4cCI6MTczNTg5MzE4MywiaWF0IjoxNzM0NjgzNTgzfQ.7JSfC9jAn0c-s-cmiNQUm_QJrCUwo2cc_8Y7BDEkFDk
2024-12-21T16:07:26.067+09:00  INFO 23048 --- [nio-8080-exec-2] JWT 검증 및 인가                              : -----------tokenValue:eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzR1R3MkNTUmFiUW9vK0puRVJEMWQ5eDNYWng3ajMxTUhKRUU0NmoycldVPSIsImF1dGgiOiJVU0VSIiwiZXhwIjoxNzM0NzY4NDA4LCJpYXQiOjE3MzQ3NjQ4MDh9.smd5cT0iPHMANeQqSQ7aiR0PGRm3GZDeEk5DZ-vstjE
2024-12-21T16:07:26.079+09:00  INFO 23048 --- [nio-8080-exec-2] c.m.security.UserDetailsServiceImpl      : --------------입력된 email:sGTw2CSRabQoo+JnERD1d9x3XZx7j31MHJEE46j2rWU=
2024-12-21T16:07:26.079+09:00  INFO 23048 --- [nio-8080-exec-2] c.m.security.UserDetailsServiceImpl      : --------------email Hash 생성:rIVLH1YC3ApTZDfpyOs3LEzdBmRPFDzcYb/0C4GSLEI=
2024-12-21T16:07:26.083+09:00 ERROR 23048 --- [nio-8080-exec-2] JWT 검증 및 인가                              : 존재하지 않는 사용자입니다.
```

로그를 찍어보니 원인을 바로 알 수 있었다. **로그인 시 입력된 평문 이메일**과 **JWT에서 추출된 해시된 이메일**이 모두 `loadUserByUsername` 메서드로 전달되는데, 이 메서드에서 두 경우를 나누어서 처리하지 못해서 발생한 오류다. 

---

### 정리

1. **로그인 시:**
    - `email`로 평문 이메일이 전달됨.
    - 이 이메일을 `AES256Util.hashEmail`로 해시한 후 DB에서 비교.
    - 정상 동작.
2. **JWT 인증 시:**
    - 이메일 해시값을 그대로 `email` 매개변수로 전달.
    - 전달된 해시값을 다시 해시하려고 하면서, DB에 저장된 해시값과 다르게 됨.
    - 결과적으로 `MadeByErrorCode.USER_NOT_FOUND` 예외 발생.

---

### 해결

`loadUserByUsername` 메서드에서, 입력된 `email`이 평문인지 이미 해시된 값인지 확인 후 나누어 처리했다. 해시값으로 생성된 문자열에는 @가 포함되지 않으므로 @를 구분자로 사용했다. 

```jsx
// 입력된 email이 이미 해시된 값인지 확인
    if (email.contains("@")) { // 평문 이메일일 경우
        try {
            emailHash = AES256Util.hashEmail(email);
        } catch (Exception e) {
            throw new RuntimeException("이메일 해시 처리 중 오류 발생", e);
        }
    } else { // 이미 해시된 값일 경우
        emailHash = email;
    }
```  

---
## 2. AccessToken 재발급 단계에서 루프 발생  
### 문제 상황

만료 된 AccessToken이 들어오면 자동으로 /api/user/refresh을 호출하고 있으며, 그 과정에서 불필요한 루프가 발생하며 에러 발생.  

<details><summary>User service 모듈 로그</summary>  

   ```java
    2025-01-02T00:29:50.588+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-4] o.s.security.web.FilterChainProxy        : Securing POST /api/user/refresh
    2025-01-02T00:29:50.588+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-4] o.s.s.w.a.AnonymousAuthenticationFilter  : Set SecurityContextHolder to anonymous SecurityContext
    2025-01-02T00:29:50.588+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-4] o.s.security.web.FilterChainProxy        : Secured POST /api/user/refresh
    2025-01-02T00:29:50.589+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-4] o.s.web.servlet.DispatcherServlet        : POST "/api/user/refresh", parameters={}
    2025-01-02T00:29:50.589+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-4] s.w.s.m.m.a.RequestMappingHandlerMapping : Mapped to com.madeby.userservice.controller.UserController#refreshAccessToken(String, HttpServletRequest)
    2025-01-02T00:29:50.589+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] c.m.u.controller.UserController          : [expiredToken] :eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIyOSIsImVtYWlsSGFzaCI6IktiWUJUWkhjbkh0eHBKZXdTK3ZyUkRObXVXZU0wWWI5bkJ3U3czVU81c289IiwiYXV0aCI6IlVTRVIiLCJlbmFibGVkIjp0cnVlLCJleHAiOjE3MzU3MzgxNTksImlhdCI6MTczNTczODA5OX0.xTdTu49aM7F6rH2TX6SBFr6paTilSmNVen6A5Uf_-3o
    2025-01-02T00:29:50.589+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] c.m.u.controller.UserController          : 헤더 이름: accept-encoding, 값: gzip
    2025-01-02T00:29:50.589+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] c.m.u.controller.UserController          : 헤더 이름: user-agent, 값: ReactorNetty/1.2.1
    2025-01-02T00:29:50.589+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] c.m.u.controller.UserController          : 헤더 이름: host, 값: localhost:8082
    2025-01-02T00:29:50.589+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] c.m.u.controller.UserController          : 헤더 이름: accept, 값: */*
    2025-01-02T00:29:50.589+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] c.m.u.controller.UserController          : 헤더 이름: refresh-token, 값: eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJLYllCVFpIY25IdHhwSmV3Uyt2clJETm11V2VNMFliOW5Cd1N3M1VPNXNvPSIsImV4cCI6MTczNjk0NzcwMCwiaWF0IjoxNzM1NzM4MTAwfQ.flHZcX1rPBlTx3f0IvL2F-TpOFmc9i4VSzUsedh8s-8
    2025-01-02T00:29:50.589+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] c.m.u.controller.UserController          : 헤더 이름: x-expired-token, 값: eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIyOSIsImVtYWlsSGFzaCI6IktiWUJUWkhjbkh0eHBKZXdTK3ZyUkRObXVXZU0wWWI5bkJ3U3czVU81c289IiwiYXV0aCI6IlVTRVIiLCJlbmFibGVkIjp0cnVlLCJleHAiOjE3MzU3MzgxNTksImlhdCI6MTczNTczODA5OX0.xTdTu49aM7F6rH2TX6SBFr6paTilSmNVen6A5Uf_-3o
    2025-01-02T00:29:50.589+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] c.m.u.controller.UserController          : 헤더 이름: content-length, 값: 0
    2025-01-02T00:29:50.591+09:00  WARN 17016 --- [user-service] [nio-8082-exec-4] JwtUtil                                  : [JWT 정보 추출] 만료된 토큰 허용 - Claims 반환
    2025-01-02T00:29:50.591+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] JwtUtil                                  : [Refresh Token 검증] 시작 - 이메일 해시: KbYBTZHcnHtxpJewS+vrRDNmuWeM0Yb9nBwSw3UO5so=
    2025-01-02T00:29:50.591+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] JwtUtil                                  : 
    2025-01-02T00:29:50.591+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] JwtUtil                                  : [Refresh Token 검증] 성공
    2025-01-02T00:29:50.591+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] JwtUtil                                  : [JWT 생성] 시작 - 사용자 ID: null, 이메일 해시: KbYBTZHcnHtxpJewS+vrRDNmuWeM0Yb9nBwSw3UO5so=, 권한: USER, 활성화 여부: true
    2025-01-02T00:29:50.591+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] JwtUtil                                  : [JWT 생성] 현재 시간: Thu Jan 02 00:29:50 KST 2025
    2025-01-02T00:29:50.591+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] JwtUtil                                  : [JWT 생성] 만료 시간: Thu Jan 02 00:30:50 KST 2025
    2025-01-02T00:29:50.593+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] JwtUtil                                  : [JWT 생성] 성공 - 생성된 Access 토큰: 
    2025-01-02T00:29:50.593+09:00  INFO 17016 --- [user-service] [nio-8082-exec-4] c.m.u.controller.UserController          : [Token Refresh 성공] 새 Access Token 생성: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJudWxsIiwiZW1haWxIYXNoIjoiS2JZQlRaSGNuSHR4cEpld1MrdnJSRE5tdVdlTTBZYjluQndTdzNVTzVzbz0iLCJhdXRoIjoiVVNFUiIsImVuYWJsZWQiOnRydWUsImV4cCI6MTczNTc0NTQ1MCwiaWF0IjoxNzM1NzQ1MzkwfQ.9niIwstY9Km6Tp3b-cEmTqMQbIq4pvZp5q2MvWDVmuo
    2025-01-02T00:29:50.593+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-4] o.s.w.s.m.m.a.HttpEntityMethodProcessor  : Using 'application/json', given [*/*] and supported [application/json, application/*+json]
    2025-01-02T00:29:50.593+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-4] o.s.w.s.m.m.a.HttpEntityMethodProcessor  : Writing [{accessToken=Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJudWxsIiwiZW1haWxIYXNoIjoiS2JZQlRaSGNuSHR4cEpld1M (truncated)...]
    2025-01-02T00:29:50.593+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-4] o.s.web.servlet.DispatcherServlet        : Completed 200 OK
    2025-01-02T00:29:50.636+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-5] o.s.security.web.FilterChainProxy        : Securing POST /api/user/refresh
    2025-01-02T00:29:50.636+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-5] o.s.s.w.a.AnonymousAuthenticationFilter  : Set SecurityContextHolder to anonymous SecurityContext
    2025-01-02T00:29:50.636+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-5] o.s.security.web.FilterChainProxy        : Secured POST /api/user/refresh
    2025-01-02T00:29:50.636+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-5] o.s.web.servlet.DispatcherServlet        : POST "/api/user/refresh", parameters={}
    2025-01-02T00:29:50.636+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-5] s.w.s.m.m.a.RequestMappingHandlerMapping : Mapped to com.madeby.userservice.controller.UserController#refreshAccessToken(String, HttpServletRequest)
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : [expiredToken] :null
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: refresh-token, 값: eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJLYllCVFpIY25IdHhwSmV3Uyt2clJETm11V2VNMFliOW5Cd1N3M1VPNXNvPSIsImV4cCI6MTczNjk0NzcwMCwiaWF0IjoxNzM1NzM4MTAwfQ.flHZcX1rPBlTx3f0IvL2F-TpOFmc9i4VSzUsedh8s-8
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: api-key, 값: yFlMjSup.IbHOCjyRiTb8QOO9Ltsbr
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: user-agent, 값: PostmanRuntime/7.43.0
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: accept, 값: */*
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: postman-token, 값: 5f34977f-7ae0-4402-8472-396f05903b8f
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: accept-encoding, 값: gzip, deflate, br
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: authorization, 값: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJudWxsIiwiZW1haWxIYXNoIjoiS2JZQlRaSGNuSHR4cEpld1MrdnJSRE5tdVdlTTBZYjluQndTdzNVTzVzbz0iLCJhdXRoIjoiVVNFUiIsImVuYWJsZWQiOnRydWUsImV4cCI6MTczNTc0NTQ1MCwiaWF0IjoxNzM1NzQ1MzkwfQ.9niIwstY9Km6Tp3b-cEmTqMQbIq4pvZp5q2MvWDVmuo
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: forwarded, 값: proto=http;host="localhost:9000";for="[0:0:0:0:0:0:0:1]:53410"
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: x-forwarded-for, 값: 0:0:0:0:0:0:0:1
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: x-forwarded-proto, 값: http
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: x-forwarded-port, 값: 9000
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: x-forwarded-host, 값: localhost:9000
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: host, 값: localhost:8082
    2025-01-02T00:29:50.636+09:00  INFO 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : 헤더 이름: content-length, 값: 0
    2025-01-02T00:29:50.636+09:00 ERROR 17016 --- [user-service] [nio-8082-exec-5] c.m.u.controller.UserController          : [Token Refresh 실패] 'X-Expired-Token' 헤더가 누락되었습니다.
    2025-01-02T00:29:50.637+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-5] o.s.w.s.m.m.a.HttpEntityMethodProcessor  : Using 'application/json', given [*/*] and supported [application/json, application/*+json]
    2025-01-02T00:29:50.637+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-5] o.s.w.s.m.m.a.HttpEntityMethodProcessor  : Writing [{error=Missing X-Expired-Token, message=Expired token must be provided.}]
    2025-01-02T00:29:50.637+09:00 DEBUG 17016 --- [user-service] [nio-8082-exec-5] o.s.web.servlet.DispatcherServlet        : Completed 400 BAD_REQUEST
    2025-01-02T00:30:09.365+09:00 DEBUG 17016 --- [user-service] [beatExecutor-%d] o.s.web.client.RestTemplate              : HTTP PUT http://localhost:8761/eureka/apps/USER-SERVICE/user-service:6f3848f7dacc6d18d70458a4f4c2d874?status=UP&lastDirtyTimestamp=1735743758106
    2025-01-02T00:30:09.367+09:00 DEBUG 17016 --- [user-service] [beatExecutor-%d] o.s.web.client.RestTemplate              : Accept=[application/json, application/*+json]
    2025-01-02T00:30:09.370+09:00 DEBUG 17016 --- [user-service] [beatExecutor-%d] o.s.web.client.RestTemplate              : Response 200 OK
   ```
</details>   

<details><summary>Api gateway 로그</summary>  

```java
    Header: api-key Value: [yFlMjSup.IbHOCjyRiTb8QOO9Ltsbr]
    Header: user-agent Value: [PostmanRuntime/7.43.0]
    Header: accept Value: [*/*]
    Header: postman-token Value: [5f34977f-7ae0-4402-8472-396f05903b8f]
    Header: host Value: [localhost:9000]
    Header: accept-encoding Value: [gzip, deflate, br]
    Header: connection Value: [keep-alive]
    Header: content-length Value: [0]
    2025-01-02T00:29:50.392+09:00  INFO 28140 --- [api-gateway] [     parallel-1] com.madeby.apigateway.filter.JwtFilter   : --------------authHeader:Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIyOSIsImVtYWlsSGFzaCI6IktiWUJUWkhjbkh0eHBKZXdTK3ZyUkRObXVXZU0wWWI5bkJ3U3czVU81c289IiwiYXV0aCI6IlVTRVIiLCJlbmFibGVkIjp0cnVlLCJleHAiOjE3MzU3MzgxNTksImlhdCI6MTczNTczODA5OX0.xTdTu49aM7F6rH2TX6SBFr6paTilSmNVen6A5Uf_-3o
    2025-01-02T00:29:50.419+09:00  WARN 28140 --- [api-gateway] [     parallel-1] com.madeby.apigateway.filter.JwtFilter   : [Access Token 만료] 사용자 ID: 29
    2025-01-02T00:29:50.419+09:00  INFO 28140 --- [api-gateway] [     parallel-1] com.madeby.apigateway.filter.JwtFilter   : [Token Refresh] 시작 - 만료된 Access Token: eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIyOSIsImVtYWlsSGFzaCI6IktiWUJUWkhjbkh0eHBKZXdTK3ZyUkRObXVXZU0wWWI5bkJ3U3czVU81c289IiwiYXV0aCI6IlVTRVIiLCJlbmFibGVkIjp0cnVlLCJleHAiOjE3MzU3MzgxNTksImlhdCI6MTczNTczODA5OX0.xTdTu49aM7F6rH2TX6SBFr6paTilSmNVen6A5Uf_-3o, Refresh Token: eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJLYllCVFpIY25IdHhwSmV3Uyt2clJETm11V2VNMFliOW5Cd1N3M1VPNXNvPSIsImV4cCI6MTczNjk0NzcwMCwiaWF0IjoxNzM1NzM4MTAwfQ.flHZcX1rPBlTx3f0IvL2F-TpOFmc9i4VSzUsedh8s-8
    2025-01-02T00:29:50.451+09:00 DEBUG 28140 --- [api-gateway] [     parallel-1] o.s.w.r.f.client.ExchangeFunctions       : [32507adb] HTTP POST http://localhost:8082/api/user/refresh
    2025-01-02T00:29:50.606+09:00 DEBUG 28140 --- [api-gateway] [ctor-http-nio-2] o.s.w.r.f.client.ExchangeFunctions       : [32507adb] [a52d5f91-1] Response 200 OK
    2025-01-02T00:29:50.622+09:00  INFO 28140 --- [api-gateway] [ctor-http-nio-2] com.madeby.apigateway.filter.JwtFilter   : [Token Refresh] 성공 - 새 Access Token 수신: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJudWxsIiwiZW1haWxIYXNoIjoiS2JZQlRaSGNuSHR4cEpld1MrdnJSRE5tdVdlTTBZYjluQndTdzNVTzVzbz0iLCJhdXRoIjoiVVNFUiIsImVuYWJsZWQiOnRydWUsImV4cCI6MTczNTc0NTQ1MCwiaWF0IjoxNzM1NzQ1MzkwfQ.9niIwstY9Km6Tp3b-cEmTqMQbIq4pvZp5q2MvWDVmuo
    2025-01-02T00:30:16.343+09:00 DEBUG 28140 --- [api-gateway] [reshExecutor-%d] o.s.c.g.r.RouteDefinitionRouteLocator    : RouteDefinition user-service applying {_genkey_0=/api/user/**} to Path
    2025-01-02T00:30:16.344+09:00 DEBUG 28140 --- [api-gateway] [reshExecutor-%d] o.s.c.g.r.RouteDefinitionRouteLocator    : RouteDefinition user-service applying filter {} to JwtFilter
    2025-01-02T00:30:16.344+09:00 DEBUG 28140 --- [api-gateway] [reshExecutor-%d] o.s.c.g.r.RouteDefinitionRouteLocator    : RouteDefinition matched: user-service
   ```
</details>

### 판단

- Api gateway에서 refresh Token을 이용해서 User service에 Access Token 재발급 요청을 바로 시키는 현재 구조 자체가 gateway에 불필요한 책임을 맡기고 있는 것 같다.
- 역할 분리를 명확히 하면 루프 발생 문제도 함께 해결 될 것으로 판단.

---

### 해결

- gateway에서는 토큰 검증만 하고, 만료 되었을 때 클라이언트로 401만 반환하도록 처리한다.
- 클라이언트에서 AccessToken 재발급 요청(을 한다고 가정)이 오면 User service에서 Refresh Token 조회 후 AccessToken 재발급 진행  
- Api gateway는 들어온 JWT가 유효한지 아닌지만 검증, 추가 로직은 user service에서 수행  

### 변경된 구조

1. 로그인이 정상적으로 되는지 먼저 확인 

    ![image.png](https://i.imgur.com/IYDE759.png)

2. AccessToken 유효기간이 끝나면 클라이언트에 401 반환 

    ![image.png](https://i.imgur.com/h4SIwTQ.png)

3. 클라이언트에서 토큰 재발행 요청을 보낸다고 가정하고, 요청이 호출되면 Refresh Token을 검증해서 새 AccessToken 발급(헤더의 Access Token도 갱신) 

    ![image.png](https://i.imgur.com/WiHfLVV.png)

4. 재발행 받은 Access Token으로 다시 기능 수행  
![image.png](https://i.imgur.com/7Gxs9fl.png)

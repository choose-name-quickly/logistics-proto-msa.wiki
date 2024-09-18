# ⭐ 문제 상황  
POSTMAN으로 테스트 중 Header에 임의로 Role 값을 설정하고, `@PreAuthorize("hasRole('')")` 기능을 이용해 권한 체크를 시도하였습니다.  
Header의 key와 value, 그리고 hasRole 내부의 Role name이 모두 올바르게 설정되었음에도 불구하고 계속해서 Access Denied 에러가 발생하였습니다.

### 참고 이미지
**1. POSTMAN으로 보낸 값**  
![image](https://github.com/user-attachments/assets/7afd55fc-fd93-4645-9ec2-88a99c66235e)  
  
**2. 코드**  
![image](https://github.com/user-attachments/assets/7de2cdd3-ee34-4b5a-86b6-6512d83643a2)
 
  
<br>
<br>
<br>
  
  
# ⭐ 해결 방안
1. 스프링 공식 문서를 통해 `hasRole()`의 경우 Spring Security를 통해 제공되는 기본 Prefix("ROLE_")이 자동으로 붙음을 알게됨!   
출처 : https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html#authorize-requests
2. 만약 Prefix 붙이고 싶지 않다면, `hasAuthority()`를 이용하면 됨!  
2. POSTMAN으로 보낼 때 Header 쪽에 "ROLE_"을 붙여서 보내기로 함!

### 참고 이미지
**1. POSTMAN으로 보낸 값**  
![image](https://github.com/user-attachments/assets/ca6de4f3-454a-45f6-9ae4-215e938c8f2e)  
  
<br>
<br>
<br>

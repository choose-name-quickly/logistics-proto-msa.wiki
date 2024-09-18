# ⭐ 문제 상황  
1. POSTMAN으로 테스트를 진행하기 위해 Header에 임의의 Role 값을 입력하였습니다.   
<img src="https://github.com/user-attachments/assets/7afd55fc-fd93-4645-9ec2-88a99c66235e" alt="" style="border: 1px solid #000;">  <br> <br>
2. 권한 체크를 위하여 `@PreAuthorize("hasAnyRole('MASTER','HUBMANAGER','COMPANY')")` 코드를 구현하였습니다.  <br><br>
3. 올바른 설정에도 불구하고 계속해서 **Access Denied 에러**가 발생하였습니다.  <br><br>

 
  
<br>
<br>
<br>
  
  
# ⭐ 해결 방안
1. 스프링 공식 문서를 통해 `hasRole()`의 경우 Spring Security를 통해 제공되는 기본 Prefix("ROLE_")이 자동으로 붙음을 알게됨!    
출처 : https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html#authorize-requests<br><br>
2. 만약 Prefix 붙이고 싶지 않다면, `hasAuthority()`를 이용하면 됨!  <br><br>
2. POSTMAN으로 보낼 때 Header 쪽에 "ROLE_"을 붙여서 보내기로 함!  
<img src="https://github.com/user-attachments/assets/ca6de4f3-454a-45f6-9ae4-215e938c8f2e" alt="" style="border: 1px solid #000;"> <br>

  
 
<br>
<br>
<br>

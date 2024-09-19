`문제상황` : mapper 를 이용해 Dto <-> Entity 매핑시 모든 값이 null 이 되는 에러를 마주함  
  
`해결 과정` : Mapstruct 와 lombok annotationProcessor 의 의존성 순서에 따라서 빌드시 mapperImpl 의 내용이 달라짐을 이해하고, Dto 와 엔티티에서 @getter, @setter 등의 annotation 을 주의깊게 관리함.

`개선 결과` : 각자 발생하는 에러 디버깅 시간을 줄일 수 있었음.
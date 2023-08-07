클래스 네이밍 규칙을 정합니다

## Controller

`xxxController` - 클라이언트 화면 이동 처리  
`xxxApiController` - 클라이언트 화면에서 특정 기능 요청 처리  
#  

## Service
`xxxService` - `xxxController`, `xxxApiController`의 요청을 기능 단위로 나누어 처리  
`xxxSeriesFactory` - 복수 개의 도메인 스트림 처리  
#  

## Infrastructure
`JpaxxRepository` - Spring Data Jpa를 활용해 DB 접근  
`xxxRepositoryCustom` - Spring Data Jpa가 제공하지 않은 새로운 질의 정의  
`JpaxxxRepositoryImpl` - `xxxRepositoryCustom`를 구현
#  

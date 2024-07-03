상품등록API 개발 시 해야할 것


1. @Vail에 대해 공부하고 @Vaild을 통해 유효성 검증 메세지를 확인해본다.
  - 스프링부트가 요청을 받았을 때 요청한 값이 null 이나 blank 일 경우 어노테이션에 지정한 메세지가 응답 바디에 나오는지 테스트한다.
  - 스프링부트가 요청을 받았을 때 요청한 값이 null 이나 blank 일 경우 어떠한 응답 상태가 나오는지 테스트한다.

* 예상 : ProductRequestDTO 에서 사용한 @NotNull 혹은 @NotBlank 등의 어노테이션으로 내가 지정한 메세지인 
"상품코드는 필수 값입니다."와 같은 메세지들이 나올 것이다. 

* 결과 :  "status": 400,
       "error": "Bad Request" 가 나오게 된다. 


이렇게 기본적으로 지정된 상태코드와 에러메세지가 아닌 정확하게 메세지를 전달하기 위해서는 예외처리하는 방법이 있다. 
- @ExceptionHandler : 이것만 쓰면 각 컨트롤러마다 메서드를 작성해주어야함
- @RestControllerAdvice 
여기서 전역적으로 예외처리를 하기 위해서는 @RestControllerAdvice 사용하는 것이다. 

1. @Valid실패할 때 발생하는 예외는 MethodArgumentNotValidException 로 해당 예외가 발생하면 지정한 메세지를 받을 수 있는 지 확인해보았다. 

* 실행 : @NotEmpty(message = "상품코드는 필수 값입니다.") 상품코드 ""로 /product호출 
* 결과 : "statusCode": 400,(지정한 상태코드 입니다.)
      "message": "상품코드는 필수 값입니다."

2. 지정한 응답상태로 나올 수 있는지 (ErrorCode 관리 )

ErrorCode 관리는 enum
어떠한 에러가 발생했을 때 나타내고자 하는 상태코드와 에러메세지를 관리한다. 
MethodArgumentNotValidException 에러로 확인해본 결과 해당 에러가 발생하면 내가 지정한 상태코드와, 메세지가 나타난다. 

* 임의 지정: 
INTERNAL_SERVER_ERROR(500, "상품코드를 입력하세요.");

* 결과: 
{
    "statusCode": 500,
    "message": "상품코드를 입력하세요."
}



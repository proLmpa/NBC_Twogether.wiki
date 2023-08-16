- Git Convention
    - 브랜치 단위로 작업을 할 때, 기능 단위로 push, merge 하기
        
        > 덱 이동 기능까지 구현하고 푸쉬해야지~ (X)
        덱 CRUD 완성했다 푸쉬해야지 → 덱 보관/복구 기능 완성했다 푸쉬해야지 → 덱 순서 이동 기능 구현했다 푸쉬해야지 (O)
        > 
    
    - 커밋 메시지 형식
        
        > [init] 기능 구현 시 필요한 파일 생성 (ex. [init] 회원가입 파일 생성)
        [update] 기능 구현 중 수정 (ex. [update] 로그인 기능 수정)
        [complete] 기능 구현 완료 (ex. [complete] 회원가입 완료)
        [refactor] 리팩터링 (ex. [refactor] 안 쓰는 임포트 제거, 코드 개선)
        > 
        
    - 브랜치 명 규칙
        
        > ex. 기능 추가: feature/이슈 번호/{기능 설명}
        > 
        > 
        > ex. 버그 수정: hotfix/이슈 번호/{짧은 설명}
        > 
        > ex. 문서 관리: docs/이슈 번호/readme
        > 
        
    - PR로 피드백 받기
        
        > git push origin <브랜치명> 
        → 작업하던 브랜치에서 push 하기
        → PR이 생성되고 다른 사람으로부터 피드백 받을 수 있음
        → 피드백에 따라 수정 후 다시 동일한 방식으로 push
        → 하면 기존에 작업하던 PR에 새롭게 수정한 push commit 들이 쌓여있음
        > 
        
    - 머지 원칙
        
        > 무조건 동료 1인 이상으로부터 피드백을 받고 수정 후 승인 받기
        머지는 무조건 `PR 작업자`가 `Squash 머지`
        > 
        > 
        > 기능 완성 시 삭제
        > 
        > 기능 개발 중이면 계속 사용
        > 
    
    - 머지 후 새 브랜치 생성 과정
        
        > git checkout dev
        > 
        > 
        > git branch -d <브랜치명>
        > 
        > git pull origin dev
        > 
        > git branch <새로 할거>
        > 
        > git checkout <새로판브랜치>
        > 
        > 또 작업하기
        > 
    
- Code Convention
    1. Mapping 경로 작성 시 복수형 (user***s***)
    2. entity table 명은 단수로!
    3. entity 필드 명은 camel 스타일(ex. userId), DB 컬럼 명은 snake 스타일로 (ex. user_id)
    4. DTO 에는 @Builder 방식, entity에는 Setter 방식 (생성자는 안 씀!) 
        1. entity에 필드가 너무 많다!(5 개 초과) 할 시 @Builder 방식 사용하기
    5. orphanRemoval 옵션 사용하지 않고 삭제 기능 구현하기
    6. 자신이 구현한 Controller에 Swagger @Tag 와 @Operation 어노테이션 작성하기
        
        ```java
        // UserContoller.java
        
        @Tag(name = "사용자 API", description = "사용자의 회원 가입 기능과 관련된 API 정보를 담고 있습니다.")
        public class UserController {
        	...
        	    @PostMapping("/signup")
        			@Operation(summary = "회원 가입", description = "SignupRequesetDto를 통해 회원이 제출한 정보의 유효성 검사 후 통과 시 DB에 저장하고 성공 메시지를 반환합니다.")
        	    public ResponseEntity<ApiResponseDto> signup(@Valid @RequestBody SignupRequestDto requestDto) throws IllegalAccessException {
        	...
        }
        ```
        
    7. 에러 메시지 발생 시에만 log.error() 쓰기
    8. ResponseEntity 반환 형식
        
        > Controller 에서 응답 반환 시 반환 타입은 ResponseEntity<ApiResponseDto>
        반환 형식은 ResponseEntity.ok().body(new ApiResponseDto().builder().statusCode(200).statusMessage(”Good!”);)
        > 
    9. 푸시 전에 정렬
        
        > 코드 정렬 : Ctrl + Alt + L
        > 
        > 
        > 안 쓰는 import문 삭제 : Ctrl + Alt(Shift?) + O
        > 
    10. 인텔리제이 코드에 구글 스타일 적용하기
    11. 테스트 코드 작성도 시킬 겁니다.
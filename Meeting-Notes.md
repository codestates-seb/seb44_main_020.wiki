## Week1 | 6/28 ~ 6/30
<details>
<summary>6월 28일(수) - 아이디어 회의</summary>

<!-- Summary 아래 한칸 공백 두어야함 -->
## Summary
<br>

* 영화 분류/검색 기능 (장르, 나라, 연령 등)
* 영화 추천 질문/답변 기능
* 별점/한줄평 시스템
* 본 영화/볼 영화 목록
* 메인 화면에서 실시간 박스오피스 순위를 보여준다.
* OPEN API를 반드시 사용해야 하는데 아무도 사용해본 경험이 없다.
<br>
</details>


<details>
<summary>6월 29일(목) - 아이디어, 기능 회의 </summary>

<!-- Summary 아래 한칸 공백 두어야함 -->
## Summary
<br>

* [FE] 헬프 센터에 멘토링 줌 링크 요청 필요 => <s>요청 완료</s>
* 질문 상세 페이지
* 질문: 포스터 없이 내용만 추가
* 답변: 포스터 추가
* 검색어 자동완성 결정 유무 => <s>자동완성 삭제</s>

<br>

</details>

<details>
<summary>6월 30일(금) - 사용자 요구사항 정의서, 화면 정의서 회의</summary>

<!-- Summary 아래 한칸 공백 두어야함 -->
## Summary
<br>

* 상세 페이지에 별점만 클릭시 볼 영화에 추가할지 
  - 별점과 코멘트 작성시 + @
* 추천 답변 폼에 포스터 검색
  - 데이터 post, get 요청을 어떻게 할 지 고려
* 유효성 검사
  - 상세 페이지 코멘트 작성, 수정: 사용자는 최소 10자 이상 40자 이하의 내용을 입력
  - 질문 페이지 질문 작성, 수정: 질문 제목은 5자 이상 30자 이하 / 질문 내용은 10자 이상
  - 질문 페이지 답변 작성, 수정: 답변 내용은 10자 이상
* 평균 별점
  - 평균 별점 데이터 요청
* 자체 회원가입 기능 삭제
  - 구글 로그인만 가능
  - 일반 로그인 기능 삭제
* 메인 페이지 폼 변경
  - 화면 좌측 페이지 소개
  - 화면 우측 포스터 2개 랜덤으로 노출
* 마이페이지 볼 영화, 본 영화 페이지
  - 볼 영화, 본 영화 한 마이페이지 안에 노출
* 마이페이지
  - 회원 삭제 기능 추가
  - 회원 수정 기능 삭제
<br>
</details>

## Week2 | 7/3 ~ 7/7

<details>

<summary>7월 3일(월) - API 명세서 수정, 초기 세팅</summary>

<!-- Summary 아래 한칸 공백 두어야함 -->
## Summary <br></br>

<br>

* 마이페이지 별점순 정렬을 후순위로 미뤘다.
* 볼 영화에는 당연히 별점 기능을 넣을 수 없다.
  - 볼 영화 별점 삭제
* 본 영화에는 본인이 매긴 별점이 보인다.
* 영화 상세 페이지에 나라, 장르 등 다양한 정보를 추가했다.
* 코멘트 생성 날짜를 프론트 쪽에 넘겨주기로 결정했다.
* 질문과 답변에 생성 시각과 수정 시각을 추가했다. 
  - 화면에선 몇 시간 전에 작성했는지 알기 위함
* 답변 영화 등록에서 영화 검색 시 검색 목록에 영화 포스터, 타이틀, 출시년도를 제공한다.
* 질문 리스트에서 질문 조회수 표시 기능은 뺀다.
* 영화 필터 페이지에서 제목, 감독, 배우명으로 검색이 가능하도록 구현한다.
</br>

* Sprint 단위로 각자 회고를 작성해서 업로드한다. 
* 규모가 너무 크지 않게 기능별로 PR한다.
* Milestone은 기능별로 생성하기로 결정했다.
* FE/BE 초기 세팅을 완료했다.
<br>
</details>

<details>
<summary>7월 4일(화) - 개발 시작, Rule 숙지</summary>

<!-- Summary 아래 한칸 공백 두어야함 -->


## Summary <br>
<br>

* 질문 수정 페이지를 추가하기로 결정했다.
* FE, BE 초기 세팅을 마치고 개발을 시작했다.
* Commit, PR, issue 등 정한 Rule이 아직 미숙해 실수가 있어 각각 더 신경 쓰기로 하였다.
* [BE] 테이블, 칼럼, 변수 등 이름 규칙을 정하기로 했다.

<br>
</details>

<details>
<summary>7월 5일(수) - 개발 진행 및 수정</summary>

<!-- Summary 아래 한칸 공백 두어야함 -->


## Summary <br>
<br>

* API 명세서 수정 요청 (toWatch-id -> movie-id)
* 내일부터 ToDo 리스트 작성
* 배우, 제작진 프로필 이미지 구현을 후순위로 미뤘다.
* 메인 화면 우측 영화 포스터를 어떻게 가져올지 고민


<br>
</details>

<details>
<summary>7월 6일(목) - 개발 진행, 배포 일정</summary>

<!-- Summary 아래 한칸 공백 두어야함 -->


## Summary <br>
<br>

* [FE] axios 유지, tsx -> tx 확장자 변경, next.js로 변경, redux-toolkit 유지
* [BE] 반드시 로컬에서 테스트 해보고 PR 해야 함.
* API 명세서 수정 요청 '-' -> '_'
* 다음주에 서버 배포 시도 
* 스태프 수 최대 8명
* 코멘트 페이지네이션을 어떻게 처리할지 고민 -> 일단 무한 스크롤로 결정
* 내일 1차 개발자 테스트 체크리스트 작성

<br>

</details>

<details>
<summary>7월 7일(금) - 개발 진행 및 수정</summary>

<!-- Summary 아래 한칸 공백 두어야함 -->

## Summary <br>
<br>

* 질문 작성 페이지로 바로 이동하지 않고, 질문 리스트로 이동 후 글 작성으로 이동하도록 수정
* 질문 조회 페이지네이션 -> 페이지당 데이터 10개
* 화면에서 회원가입 삭제
* 코멘트 페이지네이션 처리 방법 고민
* 코멘트, 댓글, 답변에서 프로필 클릭시 해당 멤버 조회 페이지로 이동
* 다음주 수요일 쯤 배포 시도, AWS IAM 계정 필요

<br>

</details>

## Week3 | 7/10 ~ 7/14

<details>

<summary>7월 10일(월) - Sprint 1 종료, 회고 작성</summary>

<!-- Summary 아래 한칸 공백 두어야함 -->

## Summary <br></br>
<br>

* Sprint 1 종료, 각자 wiki에 회고 작성
* 사용한 브랜치 제거하기
* AWS, IAM 계정 및 MFA 설정 요청
* Member nickname -> name 수정
* [BE] 맡은 부분에서 멘토링 질문 작성
* [BE] 패키지 구조 정리하기(Global, Module)


<br>


</br>


<br>
</details>

<details>
<summary>7월 11일(화) - Guest Mode, AWS 서버 유지</summary>

<!-- Summary 아래 한칸 공백 두어야함 -->


## Summary <br>
<br>

* 게스트 모드를 만들어 따로 로그인 없이 모든 기능을 이용할 수 있도록 한다.
* 서버 배포 기간은 약 1년
* API 명세서에 예외 처리 응답 추가
* 코멘트 수정 시 작성했던 내용 그대로 렌더링, 데이터 중 하나만 수정해도 모든 데이터 전송
* 영화에 코멘트 중복 작성 시 작성 버튼 안보이도록 구현
* 댓글 수정, 삭제 시 해당 유저가 아니면 에러 처리



<br>
</details>

<details>
<summary>7월 12일(수) - 기능 수정</summary>

<!-- Summary 아래 한칸 공백 두어야함 -->


## Summary <br>
<br>

* 볼 영화에 추가하고, 코멘트를 남기면 본 영화에 추가되고 볼 영화는 삭제되어야 한다.
* 영화 필터별 각 1개씩만 선택 가능하도록 수정
* 영화 별점 필터 범위로 지정하도록 수정
* 답변 웹 에디터 사용하지 않도록 결정
* 금요일 배포 테스트



<br>
</details>

<details>
<summary>7월 13일(목) - AWS 세팅 </summary>

<!-- Summary 아래 한칸 공백 두어야함 -->


## Summary <br>
<br>

* 가능한 페이지네이션을 적용할 것
* 영화 상세 조회 코멘트 ID 추가
* 영화 필터 화면 평균 별점 추가, 추후에 별점순 정렬 추가 가능
* 볼 영화 추가 여부, 본 영화 추가 여부, 코멘트 좋아요 여부에 따라 화면이 달라야 됨, true/false로 넘겨줄 예정
* EC2, RDS, 파라미터 스토어 세팅, 빌드까지 완료, SecurityConfiguration에서 에러
* 파이프라인 구축 예정


<br>

</details>

<details>
<summary>7월 14일(금) - 첫 배포 테스트 </summary>

<!-- Summary 아래 한칸 공백 두어야함 -->

## Summary <br>
<br>

* Security 에러로 영화 상세 조회만 테스트 -> 성공
* 다음주 월요일 전까지 각자 맡은 부분 테스트 준비
* 명세서 상세하게 수정


<br>

</details>

## Week4 | 7/17 ~ 7/21

<details>

<summary>7월 17일(월) - Sprint2 종료, 회고 작성 </summary>

<!-- Summary 아래 한칸 공백 두어야함 -->

## Summary <br></br>
<br>

* 서버 배포 이후 테스트
> 메인 페이지. 영화 상세 조회. 본 영화. 볼 영화. 코멘트 작성 성공
* 화, 수 작업 이후 목, 금 배포 테스트
* 마지막까지 Rule 신경쓰기
* 주말까지 투자할 수 있음
* 다음주 월요일 README, 발표 영상 제작



<br>


</br>


<br>
</details>

<details>
<summary>7월 18일(화) - 테스트 및 수정 </summary>

<!-- Summary 아래 한칸 공백 두어야함 -->


## Summary <br>
<br>

* 질문 작성, 조회, 영화 필터 기능 테스트 성공
* 목요일 S3 구성
* 답변 영화 검색 API 추가(페이지네이션 없이)
* 영화 검색 -> 제목, 배우, 감독 가능
* OAuth2를 포함한 통합 테스트




<br>
</details>

<details>
<summary>7월 19일(수) - AWS 비용 관련</summary>

<!-- Summary 아래 한칸 공백 두어야함 -->


## Summary <br>
<br>

* AWS Data Transfer 사용량이 높게 나옴.
> 가능한 페이지네이션을 추가해야 함. <br>
> 비용이 발생할 수 있음


<br>
</details>

<details>
<summary>7월 20일(목) - 배포 테스트 및 수정 </summary>

<!-- Summary 아래 한칸 공백 두어야함 -->


## Summary <br>
<br>

* 프론트 Vercel로 배포
> EC2는 HTTP, 프론트는 HTTPS -> 에러 // EC2 HTTP를 HTTPS로 설정해야함
* 답변 영화 검색에 페이지네이션 적용
* 주말에 인덱싱 적용해보기



<br>

</details>

<details>
<summary>7월 21일(금) -  HTTPS 설정 및 도메인 구매 </summary>

<!-- Summary 아래 한칸 공백 두어야함 -->

## Summary <br>
<br>

* EC2 HTTPS 설정을 위해 도메인을 가비아에서 구매
> moovda.com
* Vercel, EC2 연결 실패
* 체크리스트, README, 발표 영상, PT 등 과제 나누기


<br>

</details>


## Week5 | 7/24


<details>

<summary>7월 24일(월) -  </summary>

<!-- Summary 아래 한칸 공백 두어야함 -->

## Summary <br></br>
<br>



<br>


</br>


<br>
</details>

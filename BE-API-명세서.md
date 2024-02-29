# API 명세서

| Endpoint| HTTP method| Description|
|--------|--------|--------|
| /surveys/{surveyId}/responses| POST | 설문 응답 제출|
| /surveys| GET| 설문조사 조회 |
| /retrospectives| GET| 회고 리스트 반환 (필터 로직 필요)|
| /retrospectives| POST | image upload 가능하려면 S3가 필요할 수도 있을 것 같습니다.|
| /retrospectives | PUT | 회고 정보 수정| 
| /retrospectives | DELETE | 회고 삭제| 
| /retrospectives/{retrospectiveId}| GET|  회고 단일 조회 |
| /retrospectives/{retrospectiveId}/share-url| GET| 공유 링크 |
| /sections/{sectionId}| POST | 특정 섹션 추가| 
| /sections/{sectionId} | PUT | 특정 섹션 내용 수정| 
| /sections/{sectionId}| DELETE | 특정 섹션 삭제| 
| /sections/{sectionId}/likes| POST | 특정 세션 좋아요 기능| 
| /comments| POST | 댓글 추가| 
| /comments/{commentId} | PUT | 댓글 수정|
| /comments/{commentId} | DELETE | 댓글 삭제|
| /comments/{commentId}/likes | POST | 댓글 좋아요|
| /teams/{teamId}/invitation-url | GET| 초대 링크 | 

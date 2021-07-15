
### BaseURL: http://52.78.210.107:3000 
<br>

> *jwt: 로그인 후 생성된 accessToken으로 사용하면 됨! 각 명세서에도 예시로 넣어놓은 jwt 사용 가능
> \
> *chatDetailsIdx: 아포니머스 각 채팅에 대한 고유 아이디
> \
> chatDetailsIdx 아이디와 정리된 스크립트 참고: [엑셀 스프레드시트](https://docs.google.com/spreadsheets/d/1Nlm8H5-LHWgwUg_waXwTQj49y5D5WrZTwr_7qD44UEA/edit#gid=984867763)


***
**릴리즈용 API (7/15 update)**
**채팅**
| Method | 기능 | 담당자 | URL  |
| ----- | ---- | ---- | ---- |
| GET | [아포니머스 채팅 조회](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EC%B1%84%ED%8C%85%5D-%EC%95%84%ED%8F%AC%EB%8B%88%EB%A8%B8%EC%8A%A4-%EC%B1%84%ED%8C%85-%EC%A1%B0%ED%9A%8C) | 류세화 | /chat/:chatDetailsIdx| 
| POST | [사용자 대답 입력 (문장 한 개)](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EC%B1%84%ED%8C%85%5D--%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%8C%80%EB%8B%B5-%EC%9E%85%EB%A0%A5-(%EB%AC%B8%EC%9E%A5-%ED%95%9C-%EA%B0%9C)) | 이수진 | /reply/:chatDetailsIdx/1|

<br/>
**📌 아래 담당자에게 문의 주세요**

**채팅**
| Method | 기능 | 담당자 | URL  |
| ----- | ---- | ---- | ---- |
| GET | [아포니머스 채팅 조회](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EC%B1%84%ED%8C%85%5D-%EC%95%84%ED%8F%AC%EB%8B%88%EB%A8%B8%EC%8A%A4-%EC%B1%84%ED%8C%85-%EC%A1%B0%ED%9A%8C) | 류세화 | /chat/:chatDetailsIdx| 
| GET | [대화창 선택지 상세 조회](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EC%B1%84%ED%8C%85%5D-%EB%8C%80%ED%99%94%EC%B0%BD-%EC%84%A0%ED%83%9D%EC%A7%80-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C) | 류세화 |/choice/:chatDetailsIdx|
| POST | [사용자 대답 입력 (이미지 + 문장)](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EC%B1%84%ED%8C%85%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%8C%80%EB%8B%B5-%EC%9E%85%EB%A0%A5-(%EC%9D%B4%EB%AF%B8%EC%A7%80---%EB%AC%B8%EC%9E%A5)) | 이수진 | /reply/:chatDetailsIdx/0| |
| POST | [사용자 대답 입력 (문장 한 개)](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EC%B1%84%ED%8C%85%5D--%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%8C%80%EB%8B%B5-%EC%9E%85%EB%A0%A5-(%EB%AC%B8%EC%9E%A5-%ED%95%9C-%EA%B0%9C)) | 이수진 | /reply/:chatDetailsIdx/1|
 POST | [사용자 대답 입력 (사용자 작성문장 두 개)](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EC%B1%84%ED%8C%85%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%8C%80%EB%8B%B5-%EC%9E%85%EB%A0%A5-(%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9E%91%EC%84%B1%EB%AC%B8%EC%9E%A5-%EB%91%90-%EA%B0%9C)))|  류세화 | /reply/:chatDetailsIdx/2|
 POST | [사용자 대답 입력 (문장 + 단어 세 개)](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EC%B1%84%ED%8C%85%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%8C%80%EB%8B%B5-%EC%9E%85%EB%A0%A5-(%EB%AC%B8%EC%9E%A5---%EB%8B%A8%EC%96%B4-%EC%84%B8-%EA%B0%9C)) | 이수진 | /reply/:chatDetailsIdx/3|
| POST |[사용자 대답 입력 (고정문장 한 개 + 사용자 작성문장 세 개)](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EC%B1%84%ED%8C%85%5D%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%8C%80%EB%8B%B5-%EC%9E%85%EB%A0%A5-(%EA%B3%A0%EC%A0%95%EB%AC%B8%EC%9E%A5-%ED%95%9C-%EA%B0%9C---%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9E%91%EC%84%B1%EB%AC%B8%EC%9E%A5-%EC%84%B8-%EA%B0%9C))|  류세화 | /reply/:chatDetailsIdx/4|
| POST |[사용자 대답 입력 (음성녹음 입력)](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EC%B1%84%ED%8C%85%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%8C%80%EB%8B%B5-%EC%9E%85%EB%A0%A5-(%EC%9D%8C%EC%84%B1%EB%85%B9%EC%9D%8C-%EC%9E%85%EB%A0%A5))| 류세화 |  /reply/:chatDetailsIdx/100|

<br>

**로그인**
| Method | 기능 | 담당자 | URL  |
| ----- |  ---- | ---- | ---- |
| POST | [소셜 로그인 (애플, 카카오, 구글)](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EB%A1%9C%EA%B7%B8%EC%9D%B8%5D-%EC%86%8C%EC%85%9C%EB%A1%9C%EA%B7%B8%EC%9D%B8)| 이수진 |/user/login |
| POST | 사용자 정보 입력 받기 (릴리즈)| ||

<br>

**메인뷰** 
| Method | 기능 | 담당자 | URL  |
| ----- |  ---- | ---- | ---- |
| GET | [아포니머스와 사용자의 일차별 채팅 전체 조회](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EB%A9%94%EC%9D%B8%5D-%EC%95%84%ED%8F%AC%EB%8B%88%EB%A8%B8%EC%8A%A4%EC%99%80-%EC%82%AC%EC%9A%A9%EC%9E%90%EC%9D%98-%EC%9D%BC%EC%B0%A8%EB%B3%84-%EC%B1%84%ED%8C%85-%EC%A0%84%EC%B2%B4-%EC%A1%B0%ED%9A%8C) | 류세화 | /chat/day/:day |
| POST | [편지 쓰기](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EB%A9%94%EC%9D%B8%5D-%ED%8E%B8%EC%A7%80-%EC%93%B0%EA%B8%B0) | 류세화 | /letter |
| GET | [새 편지 받기](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EB%A9%94%EC%9D%B8%5D-%ED%8E%B8%EC%A7%80-%EB%B0%9B%EA%B8%B0) | 류세화 | /letter/new |
| GET |[받은 편지 조회]() | 류세화 | /letter/view |
| POST | [버킷리스트 입력](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EB%A9%94%EC%9D%B8%5D-%EB%B2%84%ED%82%B7%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%9E%85%EB%A0%A5) | 이수진 | /bucket|
| GET |[버킷리스트 조회](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EB%A9%94%EC%9D%B8%5D-%EB%B2%84%ED%82%B7%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C) | 이수진 | /bucket|
| PUT |버킷리스트 수정 (릴리즈)| 이수진 | /|
| DELETE |버킷리스트 삭제 (릴리즈)| 류세화 | /|








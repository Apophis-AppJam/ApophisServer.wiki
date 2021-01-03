
### BaseURL: 

*chatIdx: 아포니머스 각 채팅에 대한 고유 아이디
\
*chatAction: 아포니머스 채팅 후 보여지는 대화창 선택지에 대한 고유 아이디
\
*chatView: 아포니머스 채팅 후 보여지는 파생뷰 (나침반 등)에 대한 고유 아이디
\
`해당 아이디들은 서버 측에서 피그마에 말풍선별로 레이블링 해둘 예정`

**메인 기능**
| 기능| 뷰| URL  | Method |
| ----- | ---- | ---- | ---- |
| [아포니머스 채팅 조회](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EC%B1%84%ED%8C%85%5D-%EC%95%84%ED%8F%AC%EB%8B%88%EB%A8%B8%EC%8A%A4-%EC%B1%84%ED%8C%85-%EC%A1%B0%ED%9A%8C) | 채팅창| /chat/:day/:chatIdx| GET |
| 사용자 대답 입력 | 채팅창 | | POST | 
| [대화창 선택지 상세 조회](https://github.com/Apophis-AppJam/ApophisServer/wiki/%5B%EC%B1%84%ED%8C%85%5D-%EB%8C%80%ED%99%94%EC%B0%BD-%EC%84%A0%ED%83%9D%EC%A7%80-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C) | 채팅창 | /choice/:day/:chatActionIdx| GET |
| 소셜 로그인 | 홈뷰| | POST |
| 편지 보내기 | | | POST |
| 편지 받기 | | | GET |
| 아포니머스와 사용자의 채팅 전체 조회 | | | GET |
| 버킷리스트 | | | POST |




**1일차**
| 기능| 뷰| URL  | Method |
| ----- | ---- | ---- | ---- |
|  | | | |
|  | | | |


# 참고 자료와 새로 설계한 부분

## 웹 진행과 광고형 퍼즐

2026년 12월 13일 검토했다. 첨부 정지 화면에는 실제 입력 과정이나 전체 규칙이 보이지 않는다. 광고 분석 기사와 스토어의 소개도 실제 계정으로 플레이한 기록과 구별한다. 한국 사용자별 광고 노출 빈도나 학습 효과를 추정하지 않았다.

| 검토한 자료 | 자료에서 확인한 범위 | Mid_duo의 변경 |
|---|---|---|
| [Duolingo 공식 학습 경로 안내](https://blog.duolingo.com/duolingo-101-how-to-learn-a-language-on-duolingo/) | 다음 학습과 복습을 한 경로에 배치한다. | 진행 점 하나가 수학 레슨 하나다. 첫 방문은 즉시 무료 배틀, 복귀 시에는 현재 신호를 보여 준다. |
| 첨부 1000038969, 1000038971 왼쪽 아래 | 막대를 고리로 움직일 수 있는 장면 | L01에서 소수 핀 선택으로 등분과 나머지를 보인다. |
| 첨부 1000038970, 1000038971 오른쪽 위 | 층마다 값과 인물이 보인다. | L07과 L14에서 지수의 최댓값과 음수의 위치를 비교한다. |
| 첨부 1000038971 왼쪽 위·오른쪽 아래 | 발밑의 적층과 통 사이의 이동 | L17의 부호 이동, L03의 반복 인수 묶기로 바꿨다. |
| 첨부 1000038972 | 이동 뒤에 드러나는 길과 수집물 | L05에서 같은 소수 두 개가 걷히고 공통 인수 한 개가 남는다. |
| [CreativeScope · Slice Away!](https://www.creativescope.ai/blog/slice-away-physics-puzzle-ads) · 2026.11.20 | 한 번 자르는 퍼즐과 10~11월 인터랙티브 광고 사례 | L10에서 수직선을 한 번 등분하고 길이를 포갠다. |
| [CreativeScope · Block Out!](https://www.creativescope.ai/blog/block-out-ads-first-year) · 2026.10.16, [제작사 게임 소개](https://play.google.com/store/apps/details?id=com.smartbyte.blockout) | 맞는 출구에 밀어 보내고 앞이 열려야 이동하는 조작 | L11의 조건은 수의 동치다. 출구 위치, 모양, 제한, 종료 조건을 새로 구성했다. |
| [AdMapix의 광고 비교](https://www.admapix.com/blog/ad-intelligence/pixel-flow-ad-strategy-2026), [Arrows 공식 소개](https://play.google.com/store/apps/details?gl=US&hl=en&id=com.ecffri.arrows) | 충돌을 피하며 꺼내는 순서를 정하는 퍼즐 | L15에서 두 줄의 수를 비교하며 작은 순서로 내보낸다. |
| [Pixel Flow! 공식 소개](https://play.google.com/store/apps/details?id=com.loomgames.pixelflow)와 위 광고 비교 | 한정된 대기 공간과 처리 순서 | L20에서 서로 독립인 계산을 두 칸에 모아 원래 식으로 되돌린다. |

특정 게임의 레벨 구도, 시각물, 상표, 사운드, 광고 대사, 튜토리얼 순서와 보상 구성을 통째로 가져오지 않는다. 게임의 구성요소를 선택하고 배열한 결과도 고려한 [대법원 2017다212095 판결](https://www.scourt.go.kr/supreme/news/NewsViewAction2.work?gubun=4&searchOption=&searchWord=&seqnum=6713)을 참고했다. 공개 전 완성본을 다시 비교한다. 과잠에 들어간 표식은 원본에 포함돼 있으며 학교와의 공식 제휴를 표시하지 않는다. 이 기획만으로 권리 문제가 전혀 없다고 확정할 수는 없다.

## 수학 자료

12월 10일의 파일럿 조사 원고에서 다시 연결한 링크와 당시 관찰이다. 이번에는 레슨 번호와 활동을 새 판에 맞췄다.

| 자료 | 이전에 확인한 장면·동작 | 이번 연결 |
|---|---|---|
| [Math Antics · Prime Factorization](https://www.youtube.com/watch?v=XGbOiYhHY2c&t=359s) | 05:59에 42가 2와 21로, 21이 3과 7로 갈라진다. | A2·A3에서 앞의 소수와 마지막 수를 함께 기록한다. |
| [Math with Mr. J · Prime Factorization](https://www.youtube.com/watch?v=XBnUWjo3TgM&t=157s) | 02:37에 24의 다른 시작을 비교한다. | A4에서 같은 곱의 두 순서를 확인한다. |
| [Numberblocks · Arrays and Multiplication](https://www.youtube.com/watch?v=_zlHw_g4bJI&t=2244s) | 37:24에 6의 직사각형 배열이 보인다. | H1에서 줄 밖의 두 점을 센다. |
| [Math Playground · Factor Trees](https://www.mathplayground.com/factortrees.html) | 18에 2와 9를 넣으면 9만 다음 가지로 이어진다. | B1·B1a에서 같은 3을 두 개 살린다. |
| [NRICH · Factors and Multiples Game](https://nrich.maths.org/games/factors-and-multiples-game) | 앞서 고른 수에 따라 뒤에 연결할 수가 달라진다. | A2에서 지금 수를 기준으로 다시 판단한다. 같은 핀도 재사용한다. |
| [Mathigon · Divisibility and Primes](https://mathigon.org/course/divisibility/primes) | 1의 예외, 13의 약수와 소수 판별 | B4에서 직접 멈추고 B4b에서 1을 따로 분류한다. |
| [인공지능수학 깨봉 · 소인수분해 더 똑똑하게!](https://www.youtube.com/shorts/nzXgez0Dwgw) | 36을 6 × 6으로도 나눈다. 쇼츠의 초 단위 시각은 확인하지 못했다. | A1에서는 약수인 점을 인정하고 B5a에서 6을 더 나눈다. |
| [EBS 수학의 답 · 소수와 합성수](https://www.youtube.com/watch?v=Ag7J3J-4_dk&t=69s) | 01:09에 2와 6을 만드는 곱을 비교한다. | H2에서 약수 개수를 눈으로 확인한다. |

### 학생이 먼저 예상하게 하는 것

영상에서는 다음 장면이 나오기 전 스스로 예상하는 활동을 제안한다. 사이트는 실제 입력과 그 결과를 활용한다.

| 자료 | 예측과 행동 | 학생이 확인하는 개념 |
|---|---|---|
| Math Antics | 42를 2로 가른 후 어느 쪽이 또 갈라질지 예상한다. | 소인수와 아직 더 분해할 수 있는 수를 구별한다. |
| Math with Mr. J | 출발이 다르면 마지막 수들도 달라질지 예상해 두 줄을 맞춘다. | 같은 소인수의 순서와 개수는 구별해야 한다. |
| Numberblocks | 점의 줄 수를 바꾸면 직사각형이 될지 예상하고 남는 점을 센다. | 같은 수씩 배열할 때 나머지와 배수 관계가 보인다. |
| Math Playground | 9에 들어갈 두 수를 예상하고 가지에 넣는다. | 같은 소인수도 나온 횟수만큼 곱해야 한다. |
| NRICH | 다음으로 연결할 수를 고르고 연속해서 다음 후보를 찾는다. | 약수와 배수는 현재 선택에 따라 달라진다. |
| Mathigon | 13과 1이 같은 종류인지 예상한 뒤 각 수의 약수를 센다. | 소수는 약수가 정확히 두 개다. |
| 깨봉 | 6 두 개를 찾은 다음 더 나눌 수 있는지 예상한다. | 약수로 분해한 상태와 소인수분해를 구별한다. |
| EBS | 두 수의 곱셈 짝을 만들고 서로 다른 약수만 세어 본다. | 2와 6을 각각 소수와 합성수로 분류한다. |

**해외 도달 규모**　12월 13일 확인한 YouTube 검색 색인에서 위 Math Antics 영상은 약 347만 조회였다. [영국 의회에 제출한 YouTube 자료 6쪽](https://committees.parliament.uk/publications/53107/documents/297159/default/#page=6)에는 2026년 5월 Numberblocks 채널 구독자가 1,440만 명으로 기재돼 있다. 각각 영상과 채널 지표다. 특정 연령의 인기 순위나 학습 효과는 알 수 없다. Numberblocks에서는 배열이라는 시각 원리만 쓴다.

### 국내 기준과 대조

교육과정의 [9수01-01]~[9수01-05]를 [레벨 표](curriculum.md)에 연결했다. L01과 L02에서는 약수 중 소수인 수를 ‘소인수’로 부르고 ×로 곱을 적는다. 1은 따로 분류한다. 거듭제곱과 밑·지수는 L03에서 도입한다. 음수 기호와 뺄셈은 −로 표시하고 0을 양수나 음수에 포함하지 않는다.

[교육부 고시 별책 8](https://www.moe.go.kr/boardCnts/viewRenew.do?boardID=141&boardSeq=93458&lev=0&search=)  /  [NE능률 중학교 수학 1 목차](https://m.nebooks.co.kr/pages/book/view.asp?c=BE05010001)  /  [미래엔 중학교 수학 1 차례와 본문](https://textbook-miraen.cdn.x-cdn.com/textbook/newbook/mid/math/%EC%A4%91_%EC%88%98%ED%95%991_%EA%B5%90%EA%B3%BC%EC%84%9C_%EC%96%91%EB%A9%B4.pdf#page=6)

## 기존 앱에서 확인한 범위

Duo Math의 AGENTS, CLAUDE, 개발·디자인 안내, 첫 샘플 수업, 커리큘럼, 화면 피드백 및 12월 8일 보고서, 설정, 진행 기록과 캐릭터 표시 부분을 참조했다. 기존 [Duo Math 운영 주소](https://duomath-blush.vercel.app/)는 별도 미적분 프로젝트다. 원본 운영 설정이나 계정 데이터는 이 저장소에 포함하지 않는다.

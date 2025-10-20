# 주식 뉴스레터 구독 서비스

개인화된 주식 뉴스레터 서비스의 프론트엔드 웹페이지입니다.

## 기능

- 📧 이메일 주소 입력
- 📈 관심 주식 티커 선택 (쉼표로 구분)
- ⏰ 뉴스레터 수신 시간 설정 (0-23시)
- 🚀 Make.com 웹훅으로 데이터 전송

## 사용 방법

1. `index.html` 파일을 웹 브라우저에서 열기
2. **중요**: 코드에서 `WEBHOOK_URL` 변수를 실제 Make.com 웹훅 URL로 교체
3. 폼 작성 후 구독하기 버튼 클릭

## 웹훅 URL 설정

`index.html` 파일의 다음 부분을 수정하세요:

```javascript
// 웹훅 URL - 실제 Make.com 웹훅 URL로 교체하세요
const WEBHOOK_URL = 'https://hook.make.com/YOUR_WEBHOOK_URL_HERE';
```

## 전송 데이터 형식

```json
{
  "email": "user@example.com",
  "tickers": ["AAPL", "GOOGL", "TSLA"],
  "delivery_hour": 9
}
```

## 입력 검증

- 이메일: 유효한 이메일 형식 확인
- 티커: 1-5자의 영문자, 쉼표로 구분
- 시간: 0-23 범위의 정수

## 반응형 디자인

- 모바일 및 데스크톱 환경 모두 지원
- 현대적인 카드 스타일 레이아웃
- 부드러운 애니메이션 효과

## 브라우저 호환성

- Chrome, Firefox, Safari, Edge 최신 버전
- ES6+ 기능 사용 (fetch API, async/await)


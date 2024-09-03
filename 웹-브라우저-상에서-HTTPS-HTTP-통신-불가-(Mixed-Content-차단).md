백엔드의 AWS EC2 인스턴스와 무료 호스팅 서비스 GitHub Pages를 활용한 통신이 안 됨.

보안상 HTTPS와 HTTP 사이의 통신을 막아둠.


### 해결방안

1. 백엔드의 HTTP 통신을 HTTPS로 마이그레이션.

=> 로드밸런싱과 SSL 인증서 등 추가 비용 발생.

2. CORS 설정

=> 배포된 github pages URL로부터 오는 HTTP 사용자 요청을 임의로 허용해줌.

3. Netlify 사용

=> github pages와 같은 웹호스팅 서비스지만, 리다이렉션 기능이 있음. (서버리스)
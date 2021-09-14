<p align="center">
<img width="200" src="https://user-images.githubusercontent.com/78771384/131532741-954d547d-331a-4a59-9c67-e95b0593298f.png       ">
</p>

# Security
" 패스워드는 속옷과 같다.

남에게 보여서도 안되고, 자주 바꿔야 하며, 타인과 공유해서도 안된다"

** **

<br/>

# 취약점 정리

 먼저 부족했던 점 부터 적어야 할 것 같다. 다음은 구현한 보안 체계에 비해 OWASP top 10 등에서 제시하는 위험들을 적절히 대비하였는지 나름대로 분석해본 것이다.

## 암호화 방식
PBKDF2의 SHA방식으로 인한 Brute Force공격 취약 가능성

-> scrypt 혹은 argon2를 활용하여 취약점 상쇄가능(appendix에 상술)

## OWASP top 10과 비교한 분석
  1. injection - sql injection방어 외 다른 injection은 방어되어있지 않음
  2. 취약한 인증 - 완벽히 보안되었는지 확신할 수 없음. 잠재적 위혐 존재
  3. 민감한 데이터 노출 - 개인 정보는 전화번호가 유일. 중복검사 및 비밀번호 찾기에만 활용. 항상 https로 통신
  4. XXE - 방어되지 않음.XML이 외부 Entity를 참조할 수 없도록 설정하지 않았음
  5. 취약한 접근 통제 - 방어. 사용자가 서버에 요청할때마다 무조건 인증을 실행중
  6. 잘못된 보안구성 - 잠재된 위협 존재. 정확히 파악했는지 확신할 수 없음(app.disable('X-Powered-By'), sever tokens off;)등의 노력을 기울임
  7. XSS - 잠재 위협 존재. XSS filter를 적용하긴 했지만 XSS에 대한 완벽한 방어는 불가능 하다고 알려져 있음
  8. 안전하지 않은 역직렬화 - 방어되지 않음. 입력 값에 대한 check는 xssFilter로만 이루어지고 있음
  9. 알려진 취약점이 있는 구성요소 사용 - 잠재 위협 존재. 모든 package의 최신버전 및 deprecated 사용 지양, 알고 있는 지식 수준내에서 보안 가이드를 준수하였지만 100% 확신 할 수 없음
  10. 불충분한 로깅과 모니터링 - 방어. error와 exception을 구분하여 로그처리하고 있고, 통합적으로 loggly에서 모니터링 되고있으며, 슬랙 훅으로 에러 발생 즉시 인지 가능.


# hang의 보안 체계

## CSRF protection

Double-Submit-Cookie방식으로 구현했다. 확장성을 고려했을 때, 서버의 부담도 적고 절차도 간단한 DSC가 최적의 솔루션으로 느껴졌다. https가 선행되어야 했다. secure옵션을 적용하기 위해서였는데, httpOnly옵션도 추가하여 스크립트를 통한 쿠키탈취(XSS)를 방지하였다. 아무리 https여도 CSRF로부터 안전하지는 않다. 서브도메인을 통한 공격이 가능하기 때문인데, HSTS를 적용하여 https프로토콜로만 이동할 수 있도록 강제하여 해결했다.

## XSS
helmet은 x-xss-filter를 0, 즉 비활성화 시킨다. 왜냐면 대부분의 브라우저가 xss filter관리를 종료한다고 선언했기 때문이다. 브라우저단에서 실시하는 xss방어는 불안정함을 너무 많이 일으킨다고 한다. 그러므로 대체 방어수단이 필요하다.

기본적으로 프론트에서 사용한 react는 XSS에 대한 어느정도의 대처가 된다고 한다. 물론 완벽하지는 않고 디테일하게 손을 봐야하지만 백엔드가 담당한 영역이 아니라서 자세한 정보는 알 수 없었다. 내가 처리한 방식은 DOMPurify를 이용해 재귀적으로 request body 의 모든 영역을 필터링하는 것이다.

```javascript
import { JSDOM } from 'jsdom'
import DOMPurify from 'dompurify'

const { window } = new JSDOM('')
const { sanitize } = DOMPurify(window)

const purifier = async(body) => {
  if (!body) return
  for (let prop of Object.keys(body)) {
    if (typeof body[prop] === 'string'){ 
      if (body[prop] !== '0') body[prop] = await sanitize(body[prop])
    }
    else if (typeof body[prop] === 'object') {
      body[prop] = await purifier(body[prop])
    }
  }
  return body
}

const xssFilter = async(req, res, next) => {
  const sanitized = await purifier(req.body)
  if (sanitized) req.body = sanitized
  next()
}
```
이를 미들웨어로 구현해 필요한 라우터마다 배치하는 식으로 문제를 해결했다.

## DDoS

처음에는 express-rate-limit이라는 패키지를 사용해 단순히 요청 횟수를 제한하는 식으로 구현했었다. 그러나 NginX를 통해 조금 더 다양하게 제한을 둘 수 있었다. 일단 초당 요청횟수를 5회로 제한했고, 동시요청 갯수는 10개로 제한했다. 요청횟수가 5회 이상이라면 burst옵션을 통해 10개까지는 추가적으로 순차처리할 수 있도록 했다. 또한 client body timeout옵션을 5초로 제한해 slowloris방식의 공격도 어느정도 대비를 하게 되었다.

## SQL Injection

mysql에서 제공하는 prepared statements 기능으로 비교적 간단히 해결 할 수 있었다. 
```javascript
await connection.query('UPDATE trips SET partner=NULL WHERE (userPk=? AND partner=?) OR (userPk=? AND partner=?)', pksAndReversed)
```
sequel에 ?를 표시하면 두 번째 인자로 입력되는 array 혹은 object 등이 자동으로 대입된다. 이것이 왜 SQL Injection을 방어해주느냐면, 자동으로 mysql이 두 번째 인자로 파싱해 문자열 혹은 숫자로 처리해버리기 때문이다. 만약 sequel에 직접 대입해 쿼리를 보내는 형식이었다면 간단히 데이터를 탈취할 수 있다. ; select * from users; 등으로 대입 부분에 새로운 sequel을 대입해 조회할 수 있기 때문이다. 그렇지만 prepared statements를 사용한다면 인자로 입력된 공격 sequel문 자체를 문자열로 인식해버려 실행이 되지 않는다.

## PBKDF2
회원가입 시 안전한 비밀번호 저장을 위해 사용했다. 단방향 해쉬의 대표주자 중 하나이며 실제로 현업에서도 널리 사용된다고 알고 있다. DBA도 사용자의 패스워드를 알 수 없어 안전하고, 해커가 rainbow table을 이용하여 패스워드 탈취를 시도한다고 해도 극단적으로 시간이 오래걸리게 만들어 효용성 자체를 상실시켜버리는 방식이다. salt와 hashed password를 함께 저장하며, salt자체도 무작위로 생성된 버퍼 혹은 문자열이기 때문에 salt하나를 탈취한다고해서 다른 유저의 salt와 일치할 확률은 극단적으로 낮다. 해쉬 횟수는 일반적으로 10만번 이상이 안전하다고 알려져있으며, 더욱 강력한 암호화 알고리즘들을 활용함으로써 안전도는 증대된다.

## 무작위 문자열 생성
```javascript
crypto.randomBytes(number).toString(encoding)
```
private key, db password등에 랜덤 버퍼 생성 후 문자열로 인코딩한 무작위 문자열을 환경변수로 지정해 사용하였다.

## helmet
보안 패키지 helmet이다. 하나 하나 열거하기에는 사소한 내용들도 포함되어있으니 자세한 내용은  https://www.npmjs.com/package/helmet 을 참조하길 바란다.

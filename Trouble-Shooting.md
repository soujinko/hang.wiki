<p align="center">
<img width="200" src="https://user-images.githubusercontent.com/78771384/131664802-e244221f-269e-49d7-b976-c5fa9448fbe6.png">
</p>

# Trouble Shooting
개발과정에서 생긴 문제들과, 이를 해결하는 과정을 담았습니다.
****
## XSS Filtering
XSS방어시 데이터를 입력 받는 부분에서 필터링하면 되지 않을까 싶었지만 프론트엔드의 개발 기간 내에 적용이 어렵다는 문제가 생겨 서버에서 데이터를 받을 때 필터를 해야 할 필요성이 생겼다. 내가 직접 태그를 제거하는 필터를 작성하는 것은 굉장히 비효율적으로 느껴져서 금방 생각을 접었다. 패키지를 선택해야했다. 다운로드 수가 높고, 유지보수가 잘 되고 있으며, 각종 글에서 평가가 좋은 패키지를 찾아보기로 했다. DOMPurify는 모든 조건에 부합했다. 주간 다운로드수는 100만 후반 대에, last publish는 2주전, 그리고 개발자들은 보안 전문가 그룹이었다. 게다가 굉장히 세부적인 설정이 가능하다는 점이 마음에 들었다.

그러나 문제가 생겼다. DOMPurify의 sanitize가 작동하는 방식은 직접 메소드의 인자로 필터링 해야할 문자열을 넣어줘야했다. 라우터마다 sanitize를 직접 작성하는건 지나친 반복이 될게 뻔했다. 미들웨어로 만들기로 결정했다.

* 첫 번쨰로 작성한 필터
```javascript
const purifier = async(body) => {
  for (let prop of Object.keys(body)) {
    body[prop] = await sanitize(body[prop])
  }
  return body
}
```
일단 hang에서 nested된 구조로 데이터를 입력할 수 있는 부분이 없기때문에 위 코드로도 충분했지만 마음에 들지 않았다. 이번에 쓰고 말 것이 아니라, 코드가 변경되더라도, 다른 프로젝트를 하더라도 항상 적용 가능한 미들웨어를 만들고 싶었다. 문자열을 필터링 하는 것만으로는 부족하다. nested된 구조 속에 XSS공격 스크립트를 숨겨둘 수도 있다. type이 object인 데이터를 만나면 재귀적으로 실행되게 개선했다.

* nested object를 모두 필터링하기 위해 재귀적으로 동작하도록 바꾼 필터
```javascript
const purifier = async(body) => {
  if (!body) return
  for (let prop of Object.keys(body)) {
    if (typeof body[prop] === 'string'){ 
      if (body[prop] !== '0') body[prop] = await sanitize(body[prop])
    }
    else if (typeof body[prop] == 'object') {
      body[prop] = await purifier(body[prop])
    }
  }
  return body
}
```
~~여전히 부족하다. [Object object]가 문자열로 반환되고 있고, root에서 미들웨어로 사용하려면 res.locals에 값을 담아야할 것 같다. 현재는 필요한 라우터마다 라우터 콜백 앞에 미들웨어로 붙여둔 상태이다. 추후 개선할 예정이다.~~
* 개선 완료
모든 depth에 대해서 정확히 필터링 된 값을 반환하도록 수정
* 전체 코드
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
    else if (typeof body[prop] == 'object') {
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

## Chat

sticky session이 필요하게 되었다. hang은 로그인을 double-submit-cookie방식으로 처리하고 있으므로 로그인에 관한 세션은 필요하지 않았다. 그러나 채팅은 여러가지 문제가 생겼는데, 첫 번째로 프로세스가 분리되니 연결된 소켓이 각각 달라 소켓끼리 통신을 할 수 없는 문제가 발생했다. 이는 socket.io가 제공하는 redis adapter를 통해서 해결하였다. redis의 pub/sub을 활용해 주고 받는 모든 신호를 redis를 통해 처리하는 것이었다. 두 번째 문제는 통신할 소켓을 지정할때 cluster방식을 쓰기전에는 접속한 사용자를 담는 hash변수를 하나 선언해 요청을 보낼 주소를 지정하고 있었는데, 프로세스가 나뉘어지니 변수에 담기는 주소들이 일치하지 않는 현상이 발생했다. 바로 여기서 sticky session이 필요하게 되었다. 기존의 해쉬를 redis로 모두 이전시켜 주솟값을 찾을 때도 redis에서 조회하게 하니 해결되었다.
```javascript
redis.hset(`currentOn`, userPk, id ...);
redis.hget(`currentOn`, userPk, ...
```

정상적인 로그아웃 외에 다른 상황들에서 발생하는 소켓의 'disconnect' 이벤트가 발생했을 때 삭제할 key값을 받을수가 없는 문제가 생겼다. 로그아웃을 하면 프론트에서 이벤트를 발생시켜 삭제할 값을 넘겨줄 수 있지만 disconnect 이벤트에는 프론트에서 어떤 데이터도 넘겨줄 수가 없었다.

다행히 currentOn이라는 hash는 유저의 Primary Key를 key값으로 socket id 를 저장하고 있었으므로 array like object를 만들기에 최적의 상태였다. 책에서 본 내용을 떠올리며 Array.prototype.indexOf를 활용하기로 했다. 이후 정상적으로 삭제되는 모습을 볼 수 있었다.
```javascript
socket.on("disconnect", async () => {
    let currentOn = await redis.hgetall("currentOn");
    Object.assign(currentOn, {
      length: Math.max(...Object.keys(currentOn).map((x) => +x)),
    });
    await redis.hdel(
      "currentOn",
      Array.prototype.indexOf.call(currentOn, socket.id) + ""
    );
  });
```

hang의 채팅 서비스에는 사용자가 접속시 자신이 읽지 않은 채팅이 존재하는지 알람을 표시하는 기능이 있다. 모든 채팅방은 각 유저를 key로 redis의 sorted set으로 관리되고 있으므로, zscan으로 유저의 모든 방의 정보에서 0<인 숫자가 있는지 검증하는 방식으로 구현했었다. 그러나 모든 유저가 접속할때마다 반복문을 도는 경우가 생기는 것은 아무래도 이상하게 생각되었다. 공식문서를 읽다보니 좋은 커맨드가 존재했다. zrevrange로 WITHSCORE옵션과 함께 sorted set을 조회하면 값이 가장 큰 member를 즉시 조회 가능했다. 즉 가장 score가 높은 member하나를 조회했을때 0보다 크다면 읽지 않는 메세지가 있다는 이벤트를 발생시키는 것으로 마무리 할 수 있었다.
```javascript
const [room, unchecked] = await redis.zrevrange(userPk + "", 0, 0, "WITHSCORES");
if (unchecked > 0) await io.sockets.to(id).emit("unchecked");
``` 
채팅 전체 코드:

https://github.com/soujinko/hang/blob/main/socket.js
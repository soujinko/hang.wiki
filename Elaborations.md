<p align="center">
<img width="200" src="https://user-images.githubusercontent.com/78771384/131552610-35bcffe8-9eaa-465b-b0ea-d8f1c8047892.png       ">
</p>

# Elaboration
프로젝트의 코드를 자세히 살펴볼 수 있도록 예시들을 담았습니다.

****

## Chat
redis와 socket.io를 이용해 개발하였다. 다양한 상황을 가정해 그에 맞는 적절한 이벤트를 발생시킬 수 있도록 하였고, 클러스터 환경에서 소켓 연결이 원활하도록 sticky session을 구현하여 사용하였다.

* 같은 방에 접속하지 않은 상대에게 메세지를 보내는 예
```javascript
socket.on("sendMessage", async (data) => {
    const { roomName, targetPk, message, userPk } = data;
    const curTime = Date.now();
    const currentRoom = await io.of("/").adapter.sockets(new Set([roomName]));
    // 방에 혼자 있다면
    if (currentRoom.size < 2) {
      // 상대방에게 차단당하지 않았다면
      if (!(await redis.sismember(`block:${targetPk}`, userPk))) {
        // 방이 없었다면 상대방의 sorted set에 생성 
        // 있었다면 읽지 않은 채팅마다 + 1
        redis.zadd(targetPk + "", "INCR", 1, roomName, async (err, res) => {
          // 특정 소켓에게 new message이벤트 발송
          const target = await redis.hget("currentOn", targetPk + "");
          // 상대방이 방에는 없지만 접속해 있는 경우:
          if (target)
            await io.sockets
              .to(target)
              .emit("newMessage", { userPk, message, time: curTime });
        });
      }
    }
```
전체 코드:

https://github.com/soujinko/hang/blob/main/socket.js

## Cache
redis를 통해 caching하였다.

* 요청을 redis에서 우선적으로 처리하고, 찾는 결과가 없다면 통과하는 예
```javascript
const checkMypageRedis = (req, res, next) => {
  ...
   redis.hget(`mypage-${pagePk}`, "userInfo", function ...
   redis.hget(`mypage-${pagePk}`, "tripInfo", function ...
   userInfo.like = 
   likes.includes(parseInt(pagePk)) ? true : false;
  ...
  else next()
  ...
  else next()
  ...
  else next()

```

## Transaction & Pool Connection
atomic한 처리를 위해 모든 과정이 하나의 결과로 처리되는 transaction을 이용하였다. 또한 커넥션 연결 또는 종료의 부담을 줄이기 위해 Pool Connection으로 처리하였다.

* try, catch, finally 구조로 transaction을 처리하는 예
```javascript
  try {
    await connection.beginTransaction()
    await connection.query(..., someArguments)
    await connection.commit()
  } catch(err) {
    await connection.rollback()
    next(err)
  } finally {
    await connection.release()
  }
```
* pool connection을 사용하는 예
```javascript
const connection = await mysql2
  .createPool(config)
  .getConnection(async (conn) => conn);
```
## Error Handling
에러를 최대한 한 곳에서 관리할 수 있도록 노력하였으며, 중요한 에러 혹은 분리되어야 할 에러들은 에러핸들러를 분리해놓았다. express의 async-await처리를 위해 wrapper를 작성하였다. 

* csrf에러 핸들러와 분리된 에러 핸들러의 예
```javascript
// csrf error handle
router.use(function (err, req, res, next) {
  if (err.code !== "EBADCSRFTOKEN") return next(err);
  ...
  res.status(403).send({ response: err });
});

// error handle
router.use(function (err, req, res, next) {
  ...
  res.status(err.status || 500).json({ message: err.message });
});
```
* async-await 핸들러의 예
```javascript
const asyncHandle = asyncFn => {
  return (async (req, res, next) => {
    try {
      await asyncFn(req, res, next)
    } catch (err) {
      next(err)
    }
  })  
}
```


## Search & Pagination
검색 쿼리가 느려지는 주된 요인 중 하나는, row-lookup이라는 과정때문이다. 쿼리가 인덱스를 탄다고해서 인덱스'만' 검색하는 것은 아니다. 데이터베이스는 인덱스를 통해 결과물을 찾으면서도 동시에 조건에 맞는 인덱스와 행을 연결하는 작업을 실시한다. 이 때문에 많은 수의 행들 사이에서 결과물을 찾는 과정이 상당히 느려지게 되는데, 이를 방지하기 위해 먼저 index로만 검색하고 조건에 맞는 index들과 행들을 join시키게 되는데 이를 late-row-lookup이라 한다.

또한 문자열 검색 쿼리를 최적화하기 위해 fulltext search 를 적용하였고, 접미에만 와일드카드가 사용가능한 boolean mode의 약점을 극복하기 위해 ngram parser를 추가하였다. 또한 min_token설정과 ngram을 통해 한 글자 단위 형태소 검색이 가능하도록 하였다.

* late-row-lookup의 예
```javascript
let sequel = '... FROM (SELECT userPk FROM users WHERE userPk NOT IN (?'
sequel += ` LIMIT ?, 10) a JOIN users b ON a.userPk = b.userPk ORDER BY RAND()`;
```
* fulltext search를 적용하는 예
```sql
ALTER TABLE users ADD FULLTEXT INDEX index_name (column_name) WITH PARSER ngram;

OPTIMIZE TABLE 'TABLE_NAME'
```

전체코드:

https://github.com/soujinko/hang/blob/main/functions/search_paginate.js

## Logging
로그를 분리해서 저장하는 것 뿐 아니라 분석 및 시각화로 실제 트러블 슈팅과 연결될 가능성을 높이기 위한 노력들을 기울였다.
Winston과 PM2로 로그를 관리하고 info, error, exception 세 단계로 로그를 분할해서 저장했다. 로그 분석 및 시각화는 로그 파일을 Loggly와 연동시켜 구현하였다.

* logging의 예 (info, error, exception)
```javascript
 new Daily({
      level: "info",
      datePattern: "YYYY-MM-DD",
      dirname: "logs/",
      filename: `%DATE%.log`,
      ...
 new Daily({
      level: "error",
      datePattern: "YYYY-MM-DD",
      dirname: "logs/",
      filename: `%DATE%.error.log`,
      ...
 exceptionHandlers: [
    new File({
      filename: "logs/" + "exceptions.log",
      maxsize: 5242880,
      ...
```
* Loggly와 연동된 모습
<p align="center">
<img width="300" src="https://user-images.githubusercontent.com/78771384/132133536-6489d775-25c5-4ac8-b62d-e7f6b9d0e747.PNG">
</p>

## Test Code
제대로 된 unit test를 목표로 테스트 코드를 작성 중이다. Dependency Injection을 위해 기존 함수를 수정하며 진행했고, 결과적으로 모든 의존성을 잘라내고 직접 주입할 수 있게 되었다.

* 함수에 의존성을 주입하는 예(수정 전)
```javascript
import { connection } from '../models/db.js'
import jwt from 'jswonwebtoken'
import dotenv from 'dotenv'

dotenv.config()

const verification = (req, res, next) => {
  ...
}
```
* 함수에 의존성을 주입하는 예(수정 후)
```javascript
import dotenv from 'dotenv'

dotenv.config()

const verification = (req, res, next, connection, jwt) => {
  ...
}
```

* 테스트 코드를 작성하는 예(middleware/verification)
```javascript
// jwt 만료 && 변형되지 않음 && refresh 유효한 경우
it('middleware/verification case 4', async() => {
  const connection = {
    beginTransaction: () => {},
    query:jest.fn().mockReturnValue([[{refreshToken:'refresh'}]]),
    release: () => {}
  }
  const req = { 
    cookies: {jwt:'user', refresh: 'refresh'}, 
    headers: {token:'user'}}
  const res = {
    status: code => ({
      cookie: (tokenType, option, algorithm) => ({
        json: data => ({code, tokenType, option, algorithm, data})
      })
    }),
  };
  const next = jest.fn()
  const jwt = {
    verify: jest.fn().mockReturnValueOnce(new Error()).mockReturnValue(1),
    sign: () => {}
  }
  
  const result = await verification(req, res, next, connection, jwt)
  
  expect(next).toHaveBeenCalledTimes(0)
  expect(result.code).toBe(307)
})
```



<p align="center">
<img width="200" src="https://user-images.githubusercontent.com/78771384/132133303-f43a3474-26dd-42a6-89fe-6fef6a01a0be.png">
</p>

프로젝트 관련 추가적인 정보를 담았습니다.
****

## ORM적용 하지 않은 이유 
SQL을 전혀 모르는 상태에서 DB를 다루는 것이 낯설게 느껴졌다. ORM을 사용하더라도 쿼리가 내가 의도한 대로 생성되고 있는지, index를 의도한 대로 타고 있는지는 알아야 트러블 슈팅을 잘 할 수 있다는 글을 보게 되었고 배우는 입장으로서 최대한 추상화가 되지 않은 low-level로 접근하고자 했다. 또한 vendor lock-in을 해제하고자 했다. SQL을 사용할 줄 알면 sequelize뿐 아니라 어떤 ORM에도 종속될 필요가 없이 개발방식을 자유롭게 선택할 수 있다고 생각한다.

## pbkdf2를 선택한 이유:
가장 많이 사용되며 NIST(미국 국립 표준기술 연구소)에서 승인된 알고리즘이다. bcrypt혹은 scrypt와 같은 것들이 pbkdf2에 비해 덜 안전하다는 것이 아니라 pbkdf2정도면 충분히 안전하다고 판단한 것으로 사료된다. 또한 NIST는 FIPS(연방정보처리표준)을 따르는데, 여기에 SHA 256/512는 포함되어있지만 blowfish는 포함되어있지 않기때문에 pbkdf2를 추천하는 것으로 생각된다. 실제로 brute-force공격이 발생했을때, 서버 자원이 한정적인 hang의 서비스로서는 pbkdf2가 적절하다고 느꼈다. 다른 이유는 배우는 입장에선 일단 가장 많이 쓰는 것들을 알아둘 필요가 있다고 느꼈기 때문이다.
 
### PBKDF2와의 비교

vs bcrypt 

Blowfish를 기반으로 설계되었고 현재까지 가장 강력한 해시중 하나. 연산에 많은 메모리가 소모되어 Brute-force로부터 상당히 안전. 그러나 많은 메모리가 소모되는 만큼 공격을 받았을때 과부하가 걸려 서버가 다운될 확률도 높음

vs scrypt 

많은 메모리와 cpu를 사용, cpu비용과 메모리 비용을 설정할 수 있어 병렬화가 매우 어려움. 매우 민감한 정보를 다루며 보안 시스템을 구현하는데 많은 비용을 투자할 수 있다면 scrypt가 좋다.

vs argon2 

PHC(암호 해싱 대회)에서 우승한 argon2도 자주 선택됨. 기존의 ph전용 알고리즘인 bcrypt나 scrypt는 현재보다 컴퓨팅 파워가 훨씬 낮은 시대에 설계된 알고리즘들이므로 이를 대체할 필요성.

PBKDF2나 bcrypt가 가장 많이 사용되기는 하지만 이는 오늘날의 GPU나 ASIC의 성능과 병렬처리로 인해 뚫릴 위험이 있고, 병렬처리에 대한 최적의 방어법은 memory-hard.
이런 memory hardening에 가장 적합한 것은 scrypt로 알려져있지만, argon2가 가지는 상대적인 이점은 
1. scrypt는 memory-hardness와 iteration옵션이 하나의 팩터로 묶이기 때문에 위협 모델에 따른 상세한 조정이 불가능하다.
2. FPGA 의 처리를 훨씬 더 어렵게 만든다.
3. 상황에 맞는 구현을 선택할 수 있다.
argond2d, argon2i, argon2id로 나뉘는데, argond2d의 경우 계산 비용이 가장 많이 들고 메모리 대역폭이 제한된  gpu, fpga, asic에게 저항성이 높다.
그러나 side-channel attack의 경우 비밀번호가 노출 될 수 있다. argon2i는 이러한 단점을 보완하여 암호와 독립적인 메모리주소를 선택한다. gpu에 대한
저항은 약해지지만 side-channel attack을 제거 할 수있다.
argon2id는 argon2i로 접근했다가 argon2d로 접근하는 하이브리드 방식으로, 상세한 위협 모델 평가가 없다면 argon2id가 가장 적절한 방식이다.

pbkdf2의 약점은 상대적으로 적은 메모리가 소모되므로 빠른 연산을 수행해 brute force공격이 여전히 먹힐 수 있다는 점. 즉 SHA의 약점과 동일하다. GPU연산이 SHA가 사용하는 32비트 논리 및 산술 연산에 유리하기 때문에 공격 용이하다. 즉 pbkdf2가 bcrypt만큼 안전하려면 bcrypt의 연산속도와 동일하거나 느린 지점까지 iteration을 수행해야 한다. OWASP에서는 특별한 경우가 아니라면 bcrypt를 사용할 것은 권고하고 있고 pbkdf2를 사용한다면 iteration횟수는 최소 1000번이상,
높은 보안이 필요하다면 100000번 이상의 iteration을 수행할 것을 권고하고 있다. hang의 pbkdf2 iteration 횟수는 10만번 이상으로 구현되어 있다.

참고자료:
https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-132.pdf

https://security.stackexchange.com/questions/193351/in-2018-what-is-the-recommended-hash-to-store-passwords-bcrypt-scrypt-argon2


## Redis-Adapter의 작동원리(Pub/Sub)

클러스터 환경에서 채팅을 구현하는 수단으로 Socket.io에서 제공하는 redis-adapter를 사용하였는데, 추후 Socket.io가 아니더라도 같은 원리로 기능을 구현할 준비를 할 수 있도록 원리를 공부해보았다.
****
* 간단한 Pub/Sub 구현 테스트
<p align="center">
<img width="400" src="https://user-images.githubusercontent.com/78771384/132133655-4de869fd-f99a-496c-826a-07a41540b9e1.PNG">
</p>

* Redis-Adapter의 작동 원리
<p align="center">
<img width="400" src="https://user-images.githubusercontent.com/78771384/132133658-d8be9aba-43d6-42d9-9cc3-de5d192829b8.PNG">
</p>

분리된 프로세스에서 소켓이 다른 프로세스와 연결된 소켓과도 통신할 수 있도록 Redis의 Pub/Sub을 통해서 모든 신호를 주고 받게 된다.

* Redis-Adapter의 source code(Pub/Sub)
<p align="center">
<img width="450" src="https://user-images.githubusercontent.com/78771384/132133659-d9671dfe-78dc-4655-854e-875f9dfe154a.PNG">
</p>

## PM2의 로드 밸런싱 테스트
클러스터 모드 적용 전과 적용 후. Artillery를 사용하여 초당 100 Request와 100동시접속하는 상황을 테스트하였다.
****
* 클러스터 모드 적용 전
<p align="center">
<img width="460" src="https://user-images.githubusercontent.com/78771384/132133882-b954b308-a4b3-49ca-8705-c668bce0088e.PNG">
</p>

* 클러스터 적용 후. 정상작동 확인
<p align="center">
<img width="460" src="https://user-images.githubusercontent.com/78771384/132133881-0c9cd40b-9dcc-42b5-8383-1b9c0791f17f.PNG">
</p>

## XSS Filter & Request limit
* XSS Filter 테스트
<p align="center">
<img width="360" src="https://user-images.githubusercontent.com/78771384/132144707-58b0f26c-4fce-48da-b6ff-8da51717b06b.PNG">
</p>
<p align="center">
<img width="360" src="https://user-images.githubusercontent.com/78771384/132144708-2cab6253-4c62-4a98-9090-4f10b536ee33.PNG">
</p>

* 초당 요청 제한 및 동시 요청 제한
1. 초당 요청 10 동시 연결 1
<p align="center">
<img width="360" src="https://user-images.githubusercontent.com/78771384/132144737-46314586-c77e-4564-8e1d-98d8866076b6.PNG">
</p>

2. 초당 요청 20 동시 연결 1. burst로 인해 추가 처리 확인
<p align="center">
<img width="360" src="https://user-images.githubusercontent.com/78771384/132144739-68cd57be-cd2f-44ca-a2ad-434de26db568.PNG">
</p>

3. 초당 요청 1 동시 연결 10
<p align="center">
<img width="360" src="https://user-images.githubusercontent.com/78771384/132144740-b5204666-1d0c-4253-8c86-a638f619fd66.PNG">
</p>

4. 초당 요청 1 동시 연결 20
<p align="center">
<img width="360" src="https://user-images.githubusercontent.com/78771384/132144741-a651bef7-9989-4818-8c31-68057732f95d.PNG">
</p>

5. 초당 요청 10 동시 연결 20
<p align="center">
<img width="360" src="https://user-images.githubusercontent.com/78771384/132144742-ceb655ab-ccdd-4b9a-af08-a55324980ecf.PNG">
</p>






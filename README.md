# Online Boutique 시작 저장소

[Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo)(Google, Apache 2.0) **v0.10.7**에서 미니 프로젝트에 필요한 것만 골라 담은 저장소입니다.

## 들어 있는 것

| 경로 | 내용 |
|---|---|
| `src/frontend/` | frontend 서비스 소스와 Dockerfile (원본 그대로) — 직접 빌드하고 고쳐서 새 버전을 만드는 데 씁니다 |
| `LICENSE` | 원본 라이선스 (Apache 2.0) |

## 나머지 서비스

빌드하지 않고 이미 만들어진 이미지를 씁니다.

```
us-central1-docker.pkg.dev/online-boutique-ci/microservices-demo/<서비스>:v0.10.7
```

| 서비스 |
|---|
| productcatalogservice · currencyservice · cartservice · recommendationservice · shippingservice · checkoutservice · paymentservice · emailservice · adservice · loadgenerator |

redis는 `redis:alpine`을 씁니다.

서비스 이름·포트·환경변수는 원본의 [release/kubernetes-manifests.yaml](https://github.com/GoogleCloudPlatform/microservices-demo/blob/v0.10.7/release/kubernetes-manifests.yaml)에서 찾을 수 있습니다. 매니페스트는 복사하지 말고 직접 작성하세요.

## 사용법

이 저장소 오른쪽 위 **Use this template** → **Create a new repository**로 내 저장소를 만들어 시작합니다.

## 출처

`src/frontend/`와 `LICENSE`는 [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo) v0.10.7에서 가져왔습니다. Copyright Google LLC, Apache License 2.0.

## 진행 기록

### #1 로컬 환경
- 도구 : kind(v0.33.0), git(2.56.0), WSL(docker-desktop 하나 Running, VERSION 2), Docker Desktop(Desktop 4.99.0 / 엔진 29.9.3, Client·Server 둘 다 응답),kubectl(v1.36.1)
- 늘 보내던곳이 api 서버였는데 정작 입으로 말하거나 생각해본적이없었음

### #2 클러스터
- kind 로  노드 cp 1대 와 워커노드 2대를 만들었음
(이유: 노드 하나만 해버리면 장애가일어낫을때 대처도 안되고 복구하는동안 모든서비스가 다 죽어버림)
- 이중화를 보여주기 위해 한번 노드를 껏다가 켜봄 결과로는 멈추자 워커노드2가 NotReady가 됏고 다시켜자 worker2 안의 파드의 컨테이너들이 재시작 되었음 없어지고 만들어진게 아님!

### #4 frontend 이미지 빌드
- docker build -t frontend:v1 ./src/frontend
- 원본 자체를 가져오면 크기가 너무큼 그래서 만드는 단계와 실행하는 단계를 나눠서, 실행용에는 결과물만 담았다 그러면 내가 원하는것만 가져와서 불필요하게 크게 설계를 안하고 너무 복잡하게 설계가 안되어있으니 안전하고 
- 혼자 켜 봣더니  frontend가 스스로 멈춤(panic). 삼품 목록 서비스 주소(환경변수)가 없어서 

### #5 배포
- 상품 목록(productcatalogservice): 디플로이먼트 와 서비스를 한 yaml 파일에 쓰고 환경변수는 디플로이먼트에만 선언
- 실험: 셀렉터를 틀렷을때 엔드포인트로 확인해보니 비어있어서  yaml파일에 서비스 셀렉터의 app과 파드에 app을 같이해줫다 
- 실험: DISABLE_PROFILER 넣기 전에는 Profiling이 켜짐이라 GCP 밖에서 켜려다 실패, warning이 4줄 나오고 3번 다시 시도하다 포기함.
  넣은 뒤에는 Profiling 꺼짐, warning 0줄. 서비스는 둘 다 정상이었고, 쓸모없는 재시도와 로그 소음만 없어짐.
- 올린 순서: 6개의 서비스를 먼저 올리고 그다음 결제를 만들었다 왜냐하면 주문할 때 이름을 못찾는 에러를 발생시키지 않게 하기위해서
- 상태 있는 것: redis는 파드 1개만 생성 파드가 2개면 어디서 데이터를 가져올지 정해주지 않았음 혼동방지 그리고 파드를 지우면 데이터는 다시 비워진다
- 포트: emailservice 처럼 targetPort 와port 중에 port번호를 부른다 부르는쪽은 5000(port) 프로그램은 8080(targetport)에서 받음
- 결과: 홈화면 장바구니 주문까지 된걸 확인했다

### #6 내가 만든 frontend 이미지를 클러스터에서 쓰기

- 내 PC 도커 창고와 kind 노드 창고는 창고가 따로다. 그래서 `kind load docker-image frontend:v1 --name boutique`로 노드 창고에 복사해 넣었다.
- `frontend.yaml`의 image를 `frontend:v1`으로 바꾸고 apply하니까 파드 이름 가운데 해시가 바뀌었다. image는 속 종이라서 새롭게 생성됫다.
- 망가뜨리기: 태그를 `v9`로 바꾸니 `ErrImagePull`. Events를 보니 v9라는 이미지를찾지못했다 . 새 파드가 Ready가 안 돼서 옛날 파드를 안 치웠다  그래서 쇼핑몰은 계속 열렸다.
- `latest`를 안 쓴 이유: 1. latest면 창고에 있어도 항상 도커 허브에서 받으려 해서 실패 2. 이름이 그대로라 틀 지문이 안 바뀌어서 새 버전이 안 올라감
- 이상했던 점: `kind load`를 두 번 해도 매번 "not yet present"라고 나왔다.  crictl images 로 직접 확인하니 창고에는 실제로 들어 있었다

### #7 화면 고쳐서 v2 올리고 되돌리기

- `home.html`의 Hot Products를 인기 상품으로 바꿨다. HTML은 이미지 안에 들어 있어서 이미지를 다시생성했다. 태그를 v1 그대로 쓰면 새로운 이미지 적용이 안되서 그래서 v2로 빌드했다.
- 다시 빌드할 때 빨랐던 이유: html만 바뀌어서 그 단계만 다시 하고, 안 바뀐 단계는 CACHED로 저장해 둔 걸 다시 써서.
- v2를 apply하니 레플리카셋이 하나 더 생겼고 옛날 v1 레플리카셋은 파드 0개로 보관됐다.
- `kubectl rollout undo`로 v1으로 되돌렸다. 새 레플리카셋이 안 생긴 이유: 원래 있던걸 다시 재가동.
- 주의: undo는 파일을 안 바꿔 준다. 그대로 두면 다른사람이 적용할때 문제가 생길수도있고 파일을 안바꾼상태에서 적용시킬 우려도 있음. 그래서 `frontend.yaml`도 v1으로 고쳐서 apply했다.

### #8 설정값을 ConfigMap으로 분리

- frontend와 checkout이 같이 쓰는 주소 두 개를 `service-addresses` ConfigMap에 모았다. 좋은 점: 같이쓰는 주소를  번거롭게 여러번 하지않구 한꺼번에 바꿀수있다.
- 디플로이먼트 env는 값 대신 `valueFrom.configMapKeyRef`로 어느 주소록의 어느 칸을 볼지 적는다(값은 안적음).
- 망가뜨리기: 주소록의 환율 주소를 7001로 바꿨는데 화면이 계속 잘 됐다. 이유: 생성된 파드에는 이미 전 7000이 들어가있다.
- `rollout restart`로 파드를 다시 띄우니 `i/o timeout` 에러. 뜻: 한참 불러봣지만 대답이 안옴. 한참 기다린 이유: 7001번 문이 없어서 대답 없이 사라졌고, 정해진 시간까지 기다리다 포기.
- 정리: ConfigMap을 고치면 그 주소록을 쓰는 서비스 전부 rollout restart.
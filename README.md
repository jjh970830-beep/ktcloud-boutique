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

### #5 배포 (진행 중)
- 상품 목록(productcatalogservice): 디플로이먼트 와 서비스를 한 yaml 파일에 쓰고 환경변수는 디플로이먼트에만 선언
- 실험: 셀렉터를 틀렷을때 엔드포인트로 확인해보니 비어있어서  yaml파일에 서비스 셀렉터의 app과 파드에 app을 같이해줫다 
- 실험: DISABLE_PROFILER 넣기 전에는 Profiling이 켜짐이라 GCP 밖에서 켜려다 실패, warning이 4줄 나오고 3번 다시 시도하다 포기함.
  넣은 뒤에는 Profiling 꺼짐, warning 0줄. 서비스는 둘 다 정상이었고, 쓸모없는 재시도와 로그 소음만 없어짐.
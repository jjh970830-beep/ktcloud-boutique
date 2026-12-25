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

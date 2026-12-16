# Delivery Pipeline Demo

[Delivery Pipeline](https://github.com/hskhsmm/delivery-pipeline)의 Jenkins Shared Library를 실제 서비스 저장소에서 호출하는 Java 21 / Gradle 샘플입니다. `GET /health`로 준비 상태를 확인하고, `GET /shipping-quote`로 주문 금액에 따른 배송비를 계산합니다.

## 로컬 실행

```sh
./gradlew --no-daemon build
java -Dservice.port=18080 -jar build/libs/service.jar
```

브라우저에서 `http://localhost:18080`을 열면 배송비 계산 화면이 나옵니다. 화면은 현재 서버의 `/version`에서 버전과 배송 정책을 읽고 `/shipping-quote`로 계산을 요청합니다.

다른 터미널에서 API를 호출합니다.

```sh
curl -i 'http://127.0.0.1:18080/health'
curl -i 'http://127.0.0.1:18080/shipping-quote?subtotal=29999'
curl -i 'http://127.0.0.1:18080/shipping-quote?subtotal=30000'
```

`subtotal`은 원 단위로 최대 아홉 자리의 숫자를 받습니다. 40,000원 미만이면 배송비 3,000원을 더하고, 그 이상이면 배송비를 0원으로 계산합니다. 금액이 없거나 형식이 잘못됐으면 HTTP 400을 돌려줍니다.

```json
{"subtotal":29999,"shippingFee":3000,"total":32999}
```

`delivery=standard` 또는 `delivery=express`를 추가할 수 있습니다. 생략하면 일반 배송입니다. 빠른 배송은 기본 배송비에 2,000원을 추가하며, 무료배송 기준을 충족해도 추가 요금은 적용됩니다.

`./gradlew build`는 `httpTest`도 실행합니다. 실제 HTTP 요청으로 배송비 경계값, 잘못된 입력, HTTP 메서드와 `/health` 응답을 검증합니다.

## Jenkins 연결

1. 기존 로컬 환경을 사용할 때는 `docker start delivery-publish-engine`을 실행한 뒤 `docker start delivery-jenkins-publish`를 실행합니다. Jenkins는 `http://localhost:8081`에서 열립니다.
2. Jenkins의 공유 라이브러리 이름을 `delivery-pipeline`로 설정하고, Git 소스를 `https://github.com/hskhsmm/delivery-pipeline.git`으로 지정합니다. [공유 라이브러리 설정 가이드](https://github.com/hskhsmm/delivery-pipeline/blob/main/docs/getting-started.md)
3. 로컬 Jenkins의 `delivery-github-demo` 잡이 이 저장소에 연결되어 있습니다. 새 Jenkins에서 설정할 때는 **Pipeline from SCM**의 Git URL을 `git@github.com:hskhsmm/delivery-pipeline-demo.git`, 브랜치를 `*/main`, Script Path를 `Jenkinsfile`로 지정합니다. 테스트 레포에 읽기 전용 배포 키를 추가하고, 대응하는 개인 키를 Jenkins의 **SSH Username with private key** 자격 증명으로 등록합니다. 로컬 잡은 사용자명 `git`, 자격 증명 ID `delivery-demo-github-readonly`를 사용합니다. Jenkins에서 GitHub SSH 호스트 키도 검증하도록 설정합니다. [GitHub 배포 키](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys) · [Jenkins SSH 호스트 키 검증](https://plugins.jenkins.io/git-client/#ssh-host-key-verification)
4. `java` 라벨 에이전트에서 JDK 21과 Docker Buildx를 사용할 수 있는지 확인합니다. `jenkins.yml`의 `dockerhub-publisher`는 Docker Hub 발행 자격 증명 ID입니다.
5. **Build Now**를 실행한 뒤 `Checkout → Configure → Verify → Publish Image → Open GitOps PR`이 통과하는지 확인합니다. Jenkins의 `published-image.json`에서 `sourceRevision`과 이미지 digest를 확인하고, 같은 digest를 담은 GitOps PR을 검토해 병합합니다. Argo CD가 병합 커밋을 자동 적용하면 두 API를 호출해 배포를 확인합니다.

`Dockerfile`은 로컬 Jenkins 발행 검증에 사용한 경량 Java 런타임 구성을 포함합니다. `jenkins.yml`의 이미지 목적지는 공개 Docker Hub 데모 저장소입니다.


## 샌드박스 검증과 운영 승격

별도 **Pipeline from SCM** 잡의 Script Path를 `Jenkinsfile.promote`로 지정합니다. 검증 에이전트에는 `kubectl`, `curl`, `jq`, Git, `gh`가 필요합니다. Jenkins에 샌드박스 접근용 kubeconfig를 Secret file `delivery-sandbox-kubeconfig`로 등록하고, 운영 실습 경로에 PR을 열 때 기존 `delivery-gitops-publisher` 자격 증명을 사용합니다. [공유 라이브러리의 승격 설정](https://github.com/hskhsmm/delivery-pipeline/blob/main/docs/reference.md#deploypromoteoptions)

1. 샌드박스 GitOps PR을 병합하고 Argo CD에서 해당 이미지가 배포됐는지 확인합니다.
2. 검증 잡에서 발행 아티팩트의 `image`와 `sourceRevision`, Argo CD의 샌드박스 GitOps 커밋 SHA를 입력합니다.
3. 잡이 기대 digest의 롤아웃과 `/health`, 배송비 API를 확인합니다. 성공하면 `sandbox-verification.json`을 남기고 같은 이미지의 운영 실습 PR을 엽니다. 운영 실습 경로가 이미 같은 이미지를 사용 중이면 검증 기록만 남깁니다.

## 검증 결과

Jenkins 빌드 #6에서 배송비 API의 HTTP 테스트 10개가 통과했습니다. Jenkins가 이미지를 발행하고 GitOps PR #2를 열었습니다. PR을 검토해 병합한 뒤 Argo CD가 `delivery-sandbox`에 새 이미지를 적용했고, 배포된 서비스에 직접 요청해 정상 응답, 무료 배송 경계값, 오류 응답을 확인했습니다. [배송비 API 배포 검증과 캡처](docs/evidence/shipping-quote.md)

초기 검증에서는 Jenkins 빌드 #3이 서비스 커밋 `01c4f84`의 이미지를 발행했습니다. 당시에는 digest를 GitOps 저장소에 직접 커밋하고 Argo CD 동기화와 `/health`의 응답을 확인했습니다.

## 화면을 보며 직접 배포하기

화면과 `/version`의 `shipping-ui-v2`로 서비스 버전을 확인할 수 있습니다. 실제 배포된 이미지는 Jenkins의 `published-image.json`, GitOps PR의 이미지 변경 줄, Pod에 적용된 이미지 참조에서 digest를 비교해 확인합니다.

[직접 배포와 롤백 실습 가이드](docs/manual-deployment.md)를 따라 화면이 바뀌는 과정을 확인할 수 있습니다.

## 실패와 복구 검증

GitOps PR로 readiness 검사 경로를 잘못 지정해 새 Pod 0/1, HTTP 404, Argo CD Degraded를 재현했습니다. 기존 Pod의 준비된 엔드포인트와 API 정상 응답을 확인한 뒤, Git revert PR 병합으로 Synced · Healthy 복구를 검증했습니다. [실험 과정과 실패·복구 캡처](docs/evidence/readiness.md)

## 주문 미리보기 v2

장바구니 수량과 일반·빠른 배송을 선택해 결제 예상 금액을 확인합니다. 샘플 상품 가격과 수량 합산은 브라우저에서 처리하고 배송비는 Java API가 계산합니다. 실제 주문·결제 기능은 제공하지 않습니다. 무료배송 기준은 40,000원이며 `releaseName`과 `/version`을 `shipping-ui-v2`로 맞췄습니다.

35,000원 주문은 일반 배송에서 배송비 3,000원·합계 38,000원, 빠른 배송에서 배송비 5,000원·합계 40,000원입니다. 이전 v1의 같은 주문은 무료배송이므로 배포 전후를 비교할 수 있습니다.

서비스 PR #2 병합 후 Jenkins #8이 v2 이미지를 발행하고 GitOps PR #6을 자동 생성했습니다. PR 병합 후 Argo CD가 새 이미지를 배포했고, Kubernetes Service를 통해 일반·빠른 배송 결과를 모두 확인했습니다. [단계별 배포 검증과 캡처](docs/evidence/checkout-v2.md)

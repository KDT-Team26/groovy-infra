# ArgoCD 웹훅 노출 범위 축소 (#258)

## 배경

#193에서 ArgoCD 폴링 지연을 없애려고 GitHub push 웹훅(`/api/webhook`)을 추가하면서, 같은
퍼블릭 Ingress에 ArgoCD UI/API 경로(`/`)도 함께 열었다(`docs/argocd-webhook-setup.md` 참고).
웹훅에 필요한 ALB/서브도메인/인증서 인프라가 UI 브라우저 접속에 필요한 것과 동일해서 겸사겸사
연 것인데, 그 결과 웹훅 하나만 외부에 필요했던 상황에서 ArgoCD 로그인 화면과 전체 REST API가
그대로 인터넷에 노출됐다. ALB에는 WAF나 IP 제한 같은 별도 방어 수단도 없었다.

이번 작업에서 세 가지를 적용해 노출 범위를 webhook에 실제로 필요한 만큼으로 줄인다.

## 적용한 조치

### 1. 경로 분리

`argocd-ingress.yaml`(퍼블릭 ALB, `groovy-shared-alb` 그룹)에서 `/` 규칙을 제거하고
`/api/webhook` 하나만 남겼다. UI/API는 아래 2)의 internal ALB로 이전했다.

### 2. GitHub IP 허용목록

`/api/webhook`은 GitHub가 보내는 push 이벤트만 받으면 되므로, GitHub가 공개하는 웹훅 발신
IP 대역(`api.github.com/meta`의 `hooks` 필드) 외의 요청은 ALB 보안그룹 단계에서 차단한다.

```
alb.ingress.kubernetes.io/inbound-cidrs: 192.30.252.0/22,185.199.108.0/22,140.82.112.0/20,...
alb.ingress.kubernetes.io/inbound-ipv6-cidrs: 2a0a:a440::/29,2606:50c0::/32
```

GitHub가 이 대역을 바꿀 수 있으므로 주기적으로 재조회해서 갱신해야 한다.

```
curl -s https://api.github.com/meta | jq '.hooks'
```

### 3. 내부망 분리 (internal ALB)

`argocd-ingress-internal.yaml`을 신규로 추가해 ArgoCD UI/API를 `scheme: internal` ALB로
옮겼다. `terraform/network.tf`의 private subnet에 이미 `kubernetes.io/role/internal-elb: 1`
태그가 있어서 AWS Load Balancer Controller가 별도 Terraform 변경 없이 이 subnet에 internal
ALB를 올린다. 이 ALB는 인터넷 게이트웨이로 가는 라우팅이 없어, VPC 내부(또는 VPC에 연결된
VPN/SSM 터널)가 아니면 애초에 도달할 경로가 없다. 추가로 `inbound-cidrs`를 VPC CIDR로
한 번 더 제한해 VPC 내부에서의 임의 접근도 줄였다.

TLS는 생략했다 — 트래픽이 VPC 내부로 한정되고 argocd-server가 이미 평문 HTTP로 서빙 중이라
(`argocd-cmd-params-cm.yaml`의 `server.insecure`) 같은 백엔드를 그대로 쓴다.

## 적용 순서

1. `kubectl apply -f argocd/bootstrap/argocd-ingress-internal.yaml` — internal ALB 생성
2. internal ALB가 `healthy` 상태인지 확인 후 `kubectl apply -f argocd/bootstrap/argocd-ingress.yaml`로 퍼블릭 Ingress를 webhook 전용으로 교체
3. GitHub 레포 Settings → Webhooks에서 최근 Delivery가 여전히 200인지 확인(경로 변경 없음, IP 허용목록만 추가됐으므로 GitHub 자체 발신이면 영향 없음)
4. 팀원들에게 UI 접근 방법 공지: VPC 내부/VPN·SSM 경유, 또는 `kubectl port-forward svc/argocd-server -n argocd 8080:443`

## 알려진 한계 / 후속 과제

- 현재 팀에 VPN이나 bastion이 없어 internal ALB로의 실제 접근 경로는 `kubectl port-forward`뿐이다. 팀 VPN(AWS Client VPN 등)을 구축하면 `argocd-ingress-internal.yaml`의 `inbound-cidrs`에 VPN 클라이언트 CIDR을 추가해 바로 쓸 수 있다.
- Grafana UI(`helm/observability/templates/grafana-ingress.yaml`)는 아직 퍼블릭 ALB에 그대로 노출돼 있다 — 같은 방식(internal ALB 분리)으로 후속 조치가 필요하다.
- ArgoCD는 여전히 SSO 없이 admin 계정 하나로 로그인한다. internal ALB로 노출 범위를 줄였지만, OIDC 연동으로 인증 자체를 강화하는 것도 검토할 만하다.

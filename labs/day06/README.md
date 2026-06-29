# Day 6 실습 · Gateway API 경로 라우팅

이론: [Day 6 · Gateway API & Service Mesh](https://kwonci.github.io/hello-study-template/day06/index.html)

## 목표
- Gateway API CRD를 설치하고 Cilium의 GatewayClass를 활성화한다.
- HTTPRoute로 `/foo`, `/bar` 경로를 서로 다른 백엔드로 라우팅한다.

## 사전조건
- [Day 1~2](../day01/README.md) 클러스터(또는 새 클러스터). helm 필요.

## 단계

### 1) Gateway API CRD 설치
```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.1.0/standard-install.yaml
```

### 2) Cilium에서 Gateway API 활성화
```bash
helm upgrade cilium cilium/cilium --version 1.16.3 \
  --namespace kube-system --reuse-values \
  --set gatewayAPI.enabled=true
kubectl -n kube-system rollout restart deploy/cilium-operator
kubectl -n kube-system rollout restart ds/cilium
cilium status --wait
```

### 3) 데모 앱 + Gateway/HTTPRoute 배포
```bash
kubectl apply -f apps.yaml
kubectl wait --for=condition=ready pod --all --timeout=120s
kubectl apply -f gateway.yaml
kubectl get gateway web-gw          # PROGRAMMED=True, ADDRESS 확인
```

### 4) 라우팅 검증
```bash
GW=$(kubectl get gateway web-gw -o jsonpath='{.status.addresses[0].value}')
# Gateway 서비스로 포트포워딩(환경에 LB IP가 없을 때)
kubectl -n kube-system port-forward svc/cilium-gateway-web-gw 8080:80 &
curl -s http://localhost:8080/foo    # → this is FOO
curl -s http://localhost:8080/bar    # → this is BAR
```

## 기대 출력
- `/foo` → `this is FOO`
- `/bar` → `this is BAR`

## 정리
```bash
kill %1 2>/dev/null || true
kubectl delete -f gateway.yaml -f apps.yaml --ignore-not-found
```

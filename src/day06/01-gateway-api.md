# Ingress & Gateway API

## Gateway API란
Kubernetes Ingress의 후속 표준. 역할을 **GatewayClass**(인프라 제공자) /
**Gateway**(리스너/포트) / **HTTPRoute**(라우팅 규칙)로 분리해 표현력과 권한 분리를 개선했다.
Cilium은 이 표준을 자체 데이터패스로 구현한다.

```
              Gateway(:80)
                  │
        ┌─────────┴─────────┐
   HTTPRoute /foo      HTTPRoute /bar
        │                   │
     svc-foo             svc-bar
```

## 활성화
```bash
# Gateway API CRD 설치 후
helm upgrade cilium cilium/cilium --version 1.16.3 \
  --namespace kube-system --reuse-values \
  --set gatewayAPI.enabled=true
```

## 예시 (경로 기반 라우팅)
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: web-gw
spec:
  gatewayClassName: cilium
  listeners:
    - name: http
      port: 80
      protocol: HTTP
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web-route
spec:
  parentRefs:
    - name: web-gw
  rules:
    - matches:
        - path: { type: PathPrefix, value: /foo }
      backendRefs:
        - name: svc-foo
          port: 8080
```

## 사이드카 없는 메시
전통 메시는 파드마다 사이드카 프록시를 주입한다. Cilium은 노드 단위 eBPF/Envoy로 L7
기능을 제공해 사이드카 주입·자원 오버헤드를 줄인다(메시 기능 범위는 버전에 따라 다름).

> 실습: [`labs/day06`](https://github.com/kwonci/hello-study-template/tree/main/labs/day06)

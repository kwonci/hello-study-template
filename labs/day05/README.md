# Day 5 실습 · kube-proxy replacement & LoadBalancing

이론: [Day 5 · Service & LoadBalancing](https://kwonci.github.io/hello-study-template/day05/index.html)

## 목표
- kube-proxy 없는 클러스터에서 Cilium이 서비스를 처리함을 확인한다.
- LB IPAM으로 LoadBalancer 타입 서비스에 외부 IP를 할당한다.

## 사전조건
- 공통 도구 + helm. **이 실습은 전용 클러스터를 새로 만든다**(kube-proxy 없는 구성).

## 단계

### 1) 전용 클러스터 생성
```bash
kind create cluster --config kind-config.yaml
```

### 2) kube-proxy replacement로 Cilium 설치
kind API 서버 주소를 helm 값으로 넘긴다.
```bash
API_IP=$(docker inspect cilium-kpr-control-plane \
  -f '{{ .NetworkSettings.Networks.kind.IPAddress }}')

helm repo add cilium https://helm.cilium.io
helm install cilium cilium/cilium --version 1.16.3 \
  --namespace kube-system \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=$API_IP \
  --set k8sServicePort=6443

cilium status --wait
```

### 3) replacement 활성 확인
```bash
cilium status | grep KubeProxyReplacement
# KubeProxyReplacement:   True

kubectl -n kube-system exec ds/cilium -- cilium service list
```

### 4) 서비스 동작 확인
```bash
kubectl create deploy web --image=hashicorp/http-echo:1.0 -- -text="hi" -listen=:5678
kubectl expose deploy web --port=80 --target-port=5678
kubectl run client --image=curlimages/curl:8.10.1 --restart=Never -- sleep infinity
kubectl wait --for=condition=ready pod/client --timeout=60s
kubectl exec client -- curl -s web      # → hi  (kube-proxy 없이 ClusterIP 동작)
```

### 5) LoadBalancer + LB IPAM (선택)
```bash
kubectl apply -f lb-pool.yaml
kubectl expose deploy web --name=web-lb --port=80 --target-port=5678 --type=LoadBalancer
kubectl get svc web-lb            # EXTERNAL-IP가 풀에서 할당됨
```

## 기대 출력 (요지)
- `KubeProxyReplacement: True`
- `cilium service list`에 ClusterIP 서비스가 보임
- 4단계 curl: `hi`

## 정리
```bash
kind delete cluster --name cilium-kpr
```

# Day 7 실습 · 전송 암호화 (+ 선택: Cluster Mesh)

이론: [Day 7 · 암호화 & Cluster Mesh](https://kwonci.github.io/hello-study-template/day07/index.html)

## 목표 (필수)
- WireGuard 전송 암호화를 활성화하고 노드 간 트래픽이 암호화됨을 확인한다.

## 목표 (선택 / advanced)
- kind 클러스터 2개를 Cluster Mesh로 연결하고 글로벌 서비스를 확인한다.

## 사전조건
- [Day 1~2](../day01/README.md) 클러스터(멀티 노드). helm 필요.

---

## Part A · WireGuard 암호화 (필수)

### 1) 암호화 활성화
```bash
helm upgrade cilium cilium/cilium --version 1.16.3 \
  --namespace kube-system --reuse-values \
  --set encryption.enabled=true \
  --set encryption.type=wireguard
kubectl -n kube-system rollout restart ds/cilium
cilium status --wait
```

### 2) 확인
```bash
cilium status | grep Encryption
# Encryption: Wireguard       [cilium_wg0 ...]

kubectl -n kube-system exec ds/cilium -- cilium encrypt status
```

### 기대 출력
```
Encryption: Wireguard
```
노드마다 `cilium_wg0` 인터페이스가 생성되고, 노드 간 파드 트래픽이 이 인터페이스로 암호화된다.

---

## Part B · Cluster Mesh (선택)

> kind 클러스터 2개 + 노드 간 라우팅 설정이 필요해 무겁다. 시간이 없으면 건너뛴다.

개요만 따라간다:
```bash
# 각 클러스터 cluster-id/이름과 비겹침 PodCIDR로 생성 후
cilium clustermesh enable  --context kind-c1
cilium clustermesh enable  --context kind-c2
cilium clustermesh connect --context kind-c1 --destination-context kind-c2
cilium clustermesh status  --context kind-c1 --wait
```
글로벌 서비스: 양 클러스터 동일 이름 서비스에 어노테이션
`service.cilium.io/global: "true"` 추가 → 멀티클러스터 LB/페일오버.

자세한 절차: [Cilium Cluster Mesh 공식 가이드](https://docs.cilium.io/en/stable/network/clustermesh/clustermesh/)

---

## 정리 (스터디 종료)
```bash
kind delete cluster --name cilium-study
# (Cluster Mesh를 했다면 추가 클러스터도 삭제)
```

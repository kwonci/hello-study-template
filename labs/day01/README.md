# Day 1 실습 · 환경 준비 & Cilium 첫 설치

이론: [Day 1 · eBPF & Cilium 개요](https://kwonci.github.io/hello-study-template/day01/index.html)

## 목표
- kind로 CNI 없는 클러스터를 만들고 Cilium을 CNI로 설치한다.
- `cilium status`로 eBPF 데이터패스가 동작함을 확인한다.

## 사전조건
- [공통 사전 준비물](../README.md) 설치 완료 (Docker, kind, kubectl, helm, cilium CLI)

## 단계

### 1) 클러스터 생성 (기본 CNI 비활성)
```bash
kind create cluster --config kind-config.yaml
```
이 시점에는 CNI가 없어 노드가 `NotReady`다 — 정상이다.
```bash
kubectl get nodes
# STATUS: NotReady (CNI 미설치)
```

### 2) Cilium 설치
```bash
cilium install --version 1.16.3
cilium status --wait
```

### 3) 확인
```bash
kubectl get nodes                       # 모두 Ready
kubectl -n kube-system get pods -l k8s-app=cilium
cilium status
```

## 기대 출력 (요지)
```
$ cilium status
    /¯¯\
 /¯¯\__/¯¯\    Cilium:             OK
 \__/¯¯\__/    Operator:           OK
 ...
Cluster Pods:   3/3 managed by Cilium
```
```
$ kubectl get nodes
NAME                         STATUS   ROLES           AGE
cilium-study-control-plane   Ready    control-plane   3m
cilium-study-worker          Ready    <none>          2m
cilium-study-worker2         Ready    <none>          2m
```

## 정리
이 클러스터는 **Day 2에서 이어서 사용**한다. 계속 진행하려면 삭제하지 말 것.
세션을 끝내려면:
```bash
kind delete cluster --name cilium-study
```

## 트러블슈팅
- 노드가 계속 `NotReady`: `cilium status`로 agent 상태 확인, `kubectl -n kube-system logs ds/cilium`.
- 이미지 풀 지연: 첫 설치는 시간이 걸릴 수 있다. `cilium status --wait` 재실행.

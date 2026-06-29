# Day 2 실습 · 아키텍처 들여다보기 & 연결성 테스트

이론: [Day 2 · 설치 & 아키텍처](https://kwonci.github.io/hello-study-template/day02/index.html)

## 목표
- endpoint/identity 등 Cilium의 핵심 객체를 직접 확인한다.
- `cilium connectivity test`로 데이터패스 전반을 검증한다.

## 사전조건
- [Day 1](../day01/README.md) 클러스터가 살아 있어야 한다(`kind get clusters`로 `cilium-study` 확인).
  없으면 Day 1의 1~2단계를 다시 수행한다.

## 단계

### 1) endpoint / identity 확인
```bash
kubectl -n kube-system exec ds/cilium -- cilium endpoint list
kubectl -n kube-system exec ds/cilium -- cilium identity list
```
파드(엔드포인트)마다 라벨 기반 identity가 부여됨을 확인한다.

### 2) 데이터패스 모드 확인
```bash
kubectl -n kube-system exec ds/cilium -- cilium status --verbose | grep -A3 "Routing\|Encapsulation"
```

### 3) 연결성 종합 테스트
```bash
cilium connectivity test
```
> 이 테스트는 임시 네임스페이스에 테스트 파드를 띄워 파드↔파드, 파드↔서비스, DNS 등을
> 점검한다. 수 분 걸릴 수 있다.

## 기대 출력 (요지)
```
✅ All 42 tests (XXX actions) successful ...
```
endpoint list에 `default` 네임스페이스 파드가 보이고, identity가 숫자로 매핑되어 있어야 한다.

## 정리
계속 Day 3에서 사용한다. 연결성 테스트가 만든 네임스페이스만 정리하려면:
```bash
kubectl delete ns cilium-test-1 --ignore-not-found
```

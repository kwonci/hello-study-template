# Day 3 · Network Policy

## 학습 목표
- 기본 허용(default allow) 상태와 정책 적용 후의 차단을 이해한다.
- L3/L4 정책과 L7 정책의 차이를 설명할 수 있다.
- `CiliumNetworkPolicy`(CNP)로 identity 기반 정책을 작성한다.

## 이론
1. [L3/L4 정책](01-l3l4.md)
2. [L7 정책과 CiliumNetworkPolicy](02-l7.md)

## 핵심 요약
- Kubernetes `NetworkPolicy`는 L3/L4까지만 다룬다. Cilium의 `CiliumNetworkPolicy`는 L7(HTTP 메서드/경로 등)까지 제어한다.
- 정책은 라벨 기반 identity로 평가된다. "ingress 없는 정책이 붙으면 해당 파드로의 인입이 기본 차단"되는 의미를 이해해야 한다.
- `cilium monitor`, Hubble로 drop/allow를 관찰하며 정책을 디버깅한다.

## ▶ 실습
👉 [`labs/day03`](https://github.com/kwonci/hello-study-template/tree/main/labs/day03) — 데모 앱 배포 → L3/L4 차단 → L7(HTTP) 정책 적용. (이론 1:n 실습 예시)

## 점검 질문
- `CiliumNetworkPolicy`와 표준 `NetworkPolicy`의 차이는?
- L7 정책이 가능한 이유(eBPF + 프록시)는?

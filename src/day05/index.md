# Day 5 · Service & LoadBalancing

## 학습 목표
- Cilium의 kube-proxy replacement 동작을 이해한다.
- eBPF 기반 서비스 로드밸런싱(Maglev 등)의 이점을 설명한다.
- LoadBalancer 타입 서비스와 LB IPAM 개념을 안다.

## 이론
1. [kube-proxy replacement](01-kpr.md)

## 핵심 요약
- kube-proxy replacement는 ClusterIP/NodePort/LoadBalancer 서비스를 eBPF 맵으로 처리한다.
- iptables 규칙 폭증 없이 서비스가 늘어도 일정한 성능을 유지한다.
- LB IPAM으로 온프레미스/kind에서도 LoadBalancer IP를 할당할 수 있다.

## ▶ 실습
👉 [`labs/day05`](https://github.com/kwonci/hello-study-template/tree/main/labs/day05) — kube-proxy 없는 클러스터에서 서비스 동작 확인.

## 점검 질문
- kube-proxy replacement가 켜졌는지 어떻게 확인하는가(`cilium status`)?
- Maglev 해싱이 해결하는 문제는?

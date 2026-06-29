# Day 7 · 암호화 & Cluster Mesh

## 학습 목표
- 노드 간 전송 암호화(WireGuard/IPsec)의 차이와 활성화를 이해한다.
- Cluster Mesh로 여러 클러스터를 연결하는 개념을 설명한다.
- 멀티클러스터 서비스 디스커버리/페일오버를 안다.

## 이론
1. [전송 암호화](01-encryption.md)
2. [Cluster Mesh](02-cluster-mesh.md)

## 핵심 요약
- Cilium은 노드 간 트래픽을 **WireGuard** 또는 **IPsec**으로 투명하게 암호화한다.
- **Cluster Mesh**는 여러 Kubernetes 클러스터의 Cilium을 연결해 파드 라우팅·서비스 디스커버리·정책을 공유한다.
- 글로벌 서비스로 멀티클러스터 로드밸런싱과 페일오버를 구현한다.

## ▶ 실습
👉 [`labs/day07`](https://github.com/kwonci/hello-study-template/tree/main/labs/day07) — WireGuard 암호화 활성화 확인, (선택) 2-클러스터 Cluster Mesh 연결.

## 점검 질문
- WireGuard와 IPsec 모드의 선택 기준은?
- 글로벌 서비스(`service.cilium.io/global`)는 어떻게 동작하는가?

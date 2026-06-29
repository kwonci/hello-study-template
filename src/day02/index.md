# Day 2 · 설치 & 아키텍처

## 학습 목표
- kind 클러스터에 helm/cilium CLI로 Cilium을 설치할 수 있다.
- 데이터패스 모드(터널 vs native routing)와 IPAM 개념을 이해한다.
- agent/operator/엔드포인트의 상호작용을 설명할 수 있다.

## 이론
1. [Cilium 설치](01-install.md)
2. [데이터패스와 IPAM](02-architecture.md)

## 핵심 요약
- kind는 별도 CNI 없이 클러스터를 만들고, Cilium을 CNI로 설치한다(`--set` 옵션으로 기능 조정).
- `cilium status`, `cilium connectivity test`로 설치 상태와 연결성을 검증한다.
- IPAM은 파드에 IP를 어떻게 분배할지 결정한다(Cluster Scope, Kubernetes Host Scope 등).

## ▶ 실습
👉 [`labs/day02`](https://github.com/kwonci/hello-study-template/tree/main/labs/day02) — kind + Cilium 설치, 상태 확인, connectivity test.

## 점검 질문
- 터널 모드와 native routing 모드의 트레이드오프는?
- `cilium connectivity test`는 무엇을 검증하는가?

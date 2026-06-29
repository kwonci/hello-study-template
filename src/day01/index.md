# Day 1 · eBPF & Cilium 개요

## 학습 목표
- eBPF가 무엇이고 왜 네트워킹/관측성에 적합한지 설명할 수 있다.
- 기존 iptables/kube-proxy 방식의 한계와 Cilium의 접근을 비교할 수 있다.
- Cilium의 구성 요소(agent, operator, CNI)의 역할을 안다.

## 이론
1. [eBPF 기초](01-ebpf.md) — eBPF/XDP, 커널 훅, 검증기, 맵
2. [Cilium이란](02-cilium-intro.md) — 왜 Cilium인가, kube-proxy 비교, 구성 요소

## 핵심 요약
- **eBPF**는 커널을 재컴파일/모듈 없이 안전하게 확장하는 기술. 패킷 경로(XDP, tc)에 프로그램을 붙여 라우팅·필터링·관측을 수행한다.
- **Cilium**은 eBPF로 CNI(파드 네트워킹), 네트워크 정책, 로드밸런싱(kube-proxy 대체), 관측성(Hubble)을 제공한다.
- iptables는 규칙 수 증가 시 선형 탐색으로 성능이 저하되지만, eBPF 맵은 해시 기반으로 규모 확장에 유리하다.

## ▶ 실습
이 날의 실습은 **로컬 kind 클러스터 준비 + eBPF 프로그램 맛보기**입니다.

👉 [`labs/day01`](https://github.com/kwonci/hello-study-template/tree/main/labs/day01) 의 `README.md`를 따라 진행하세요.

## 점검 질문
- iptables 기반 kube-proxy의 확장성 문제는 무엇인가?
- eBPF 검증기(verifier)는 어떤 안전성을 보장하는가?
- Cilium agent와 operator의 책임 분리는?

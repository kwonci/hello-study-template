# Day 4 · Hubble 관측성

## 학습 목표
- Hubble의 구성(agent embedded, Relay, UI)을 이해한다.
- flow를 CLI/UI로 관찰하고 서비스 의존성을 파악한다.
- L7 flow와 정책 verdict(allow/drop)를 관측한다.

## 이론
1. [Hubble 아키텍처](01-hubble.md)

## 핵심 요약
- **Hubble**은 Cilium의 eBPF 데이터패스에서 직접 flow를 수집해 네트워크 가시성을 제공한다.
- `hubble observe`로 실시간 flow를, Hubble UI로 서비스 맵을 본다.
- 정책 디버깅(Day 3)과 결합하면 "왜 막혔는지"를 flow verdict로 즉시 확인할 수 있다.

## ▶ 실습
👉 [`labs/day04`](https://github.com/kwonci/hello-study-template/tree/main/labs/day04) — Hubble 활성화, UI 포트포워딩, flow 관찰.

## 점검 질문
- Hubble Relay의 역할은 무엇인가(단일 노드 vs 클러스터 전역)?
- flow verdict로 정책 문제를 어떻게 진단하는가?

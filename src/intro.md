# Cilium Study

> 이 사이트는 스터디 자료 템플릿의 **이론자료** 렌더링 영역입니다(mdBook + GitHub Pages).
> 일정·담당자 등 레포 전체 개요는 [레포 README](https://github.com/kwonci/hello-study-template#readme)를,
> 실습자료(코드)는 [`labs/`](https://github.com/kwonci/hello-study-template/tree/main/labs)를 참고하세요.

## 스터디 개요

[Cilium](https://cilium.io)은 eBPF 기반의 Kubernetes 네트워킹·관측성·보안 솔루션입니다. 본
스터디는 7일에 걸쳐 eBPF 기초부터 멀티클러스터(Cluster Mesh)까지를 **이론 + 실습**으로
다룹니다. 매일 이론자료를 읽고, 대응되는 실습을 직접 `kind` 클러스터에서 재연합니다.

## 진행 방식

- 매일 **이론자료**(이 사이트의 해당 Day)를 먼저 학습합니다.
- 각 Day 문서 하단의 **▶ 실습** 링크를 따라 `labs/dayNN/README.md` 절차를 0부터 재연합니다.
- 담당자는 해당 Day의 이론을 발표하고, 실습 데모를 시연합니다.

## 7일 아웃라인

| Day | 주제 | 핵심 키워드 |
|-----|------|-------------|
| [1](day01/index.md) | eBPF & Cilium 개요 | eBPF, XDP, 왜 Cilium, kube-proxy 비교 |
| [2](day02/index.md) | 설치 & 아키텍처 | kind, helm, agent/operator, IPAM, datapath |
| [3](day03/index.md) | Network Policy | L3/L4, L7, `CiliumNetworkPolicy`, 기본 차단 |
| [4](day04/index.md) | Hubble 관측성 | Hubble Relay/UI/CLI, flow 관찰 |
| [5](day05/index.md) | Service & LoadBalancing | kube-proxy replacement, Maglev, LB IPAM |
| [6](day06/index.md) | Gateway API & Service Mesh | Ingress, Gateway API, L7 라우팅 |
| [7](day07/index.md) | 암호화 & Cluster Mesh | WireGuard/IPsec, 멀티클러스터 |

## 사전 준비물

실습 환경은 모든 Day가 공통으로 사용합니다. 자세한 설치 절차는
[`labs/README.md`](https://github.com/kwonci/hello-study-template/blob/main/labs/README.md)를 참고하세요.

| 도구 | 권장 버전 | 용도 |
|------|-----------|------|
| Docker | 24+ | kind 노드 컨테이너 런타임 |
| [kind](https://kind.sigs.k8s.io/) | 0.23+ | 로컬 Kubernetes 클러스터 |
| kubectl | 1.30+ | 클러스터 조작 |
| [helm](https://helm.sh/) | 3.14+ | Cilium 설치 |
| [cilium CLI](https://github.com/cilium/cilium-cli) | 0.16+ | Cilium 설치/상태 확인 |

> 본 스터디 실습은 **Cilium 1.16.x** 기준으로 작성되었습니다.

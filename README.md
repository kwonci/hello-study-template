# Cilium Study

> 이 레포는 스터디 자료 템플릿(아웃라인 · 이론자료 · 실습자료)을 **Cilium 7일 스터디** 예시로
> 채운 것입니다. 이 문서 하나로 스터디 전체 개요를 파악할 수 있습니다. 새 스터디를 시작할 때는
> [`README.md.template`](README.md.template)을 복제해 내용만 교체하세요.

- 📖 **이론자료(렌더링)**: https://kwonci.github.io/hello-study-template/ (mdBook + GitHub Pages)
- 🧪 **실습자료(코드)**: [`labs/`](labs/) — Day별 재연 가능한 README + 매니페스트
- 📁 **이론 소스**: [`src/`](src/) — mdBook 마크다운

## 스터디 개요

[Cilium](https://cilium.io)은 eBPF 기반의 Kubernetes 네트워킹·관측성·보안 솔루션입니다. 본
스터디는 7일에 걸쳐 eBPF 기초부터 멀티클러스터(Cluster Mesh)까지를 **이론 + 실습**으로
다룹니다. 매일 이론자료를 읽고, 대응되는 실습을 직접 `kind` 클러스터에서 재연합니다.

## 진행 방식

- 매일 **이론자료**(Pages 사이트의 해당 Day)를 먼저 학습합니다.
- 각 Day 문서 하단의 **▶ 실습** 링크를 따라 `labs/dayNN/README.md` 절차를 0부터 재연합니다.
- 담당자는 해당 Day의 이론을 발표하고, 실습 데모를 시연합니다.

## 일정 · 아웃라인 · 담당자

| Day | 주제 | 핵심 키워드 | 이론자료 | 실습자료 | 담당자 |
|-----|------|-------------|----------|----------|--------|
| 1 | eBPF & Cilium 개요 | eBPF, XDP, 왜 Cilium, kube-proxy 비교 | [src/day01](src/day01/index.md) | [labs/day01](labs/day01/) | @TBD |
| 2 | 설치 & 아키텍처 | kind, helm, agent/operator, IPAM, datapath | [src/day02](src/day02/index.md) | [labs/day02](labs/day02/) | @TBD |
| 3 | Network Policy | L3/L4, L7, `CiliumNetworkPolicy`, 기본 차단 | [src/day03](src/day03/index.md) | [labs/day03](labs/day03/) | @TBD |
| 4 | Hubble 관측성 | Hubble Relay/UI/CLI, flow 관찰 | [src/day04](src/day04/index.md) | [labs/day04](labs/day04/) | @TBD |
| 5 | Service & LoadBalancing | kube-proxy replacement, Maglev, LB IPAM | [src/day05](src/day05/index.md) | [labs/day05](labs/day05/) | @TBD |
| 6 | Gateway API & Service Mesh | Ingress, Gateway API, L7 라우팅 | [src/day06](src/day06/index.md) | [labs/day06](labs/day06/) | @TBD |
| 7 | 암호화 & Cluster Mesh | WireGuard/IPsec, 멀티클러스터 | [src/day07](src/day07/index.md) | [labs/day07](labs/day07/) | @TBD |

> `@TBD`를 각자의 GitHub 핸들로 교체하세요.

## 사전 준비물

실습 환경은 모든 Day가 공통으로 사용합니다. 자세한 설치 절차는 [`labs/README.md`](labs/README.md)를 참고하세요.

| 도구 | 권장 버전 | 용도 |
|------|-----------|------|
| Docker | 24+ | kind 노드 컨테이너 런타임 |
| [kind](https://kind.sigs.k8s.io/) | 0.23+ | 로컬 Kubernetes 클러스터 |
| kubectl | 1.30+ | 클러스터 조작 |
| [helm](https://helm.sh/) | 3.14+ | Cilium 설치 |
| [cilium CLI](https://github.com/cilium/cilium-cli) | 0.16+ | Cilium 설치/상태 확인 |

> 버전은 예시입니다. 본 스터디 실습은 **Cilium 1.16.x** 기준으로 작성되었습니다.

## 시작하기

### 이론자료 보기
- 온라인: 위 Pages URL
- 로컬:
  ```bash
  cargo install mdbook        # 또는 릴리스 바이너리 다운로드
  mdbook serve                # http://localhost:3000
  ```

### 실습 시작하기
[`labs/README.md`](labs/README.md)의 공통 사전 준비물을 설치한 뒤,
[`labs/day01`](labs/day01/)부터 순서대로 진행합니다.

## 참고 자료

**공식 문서**
- [Cilium Docs](https://docs.cilium.io/) · [Cilium GitHub](https://github.com/cilium/cilium)
- [Hubble](https://github.com/cilium/hubble) · [cilium-cli](https://github.com/cilium/cilium-cli)
- [eBPF.io](https://ebpf.io/)

**핵심 개념**
- [BPF and XDP Reference Guide](https://docs.cilium.io/en/stable/bpf/)
- [Cilium Network Policy](https://docs.cilium.io/en/stable/security/policy/)
- [kube-proxy replacement](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)
- [Cluster Mesh](https://docs.cilium.io/en/stable/network/clustermesh/)

**도구**
- [kind](https://kind.sigs.k8s.io/) · [Gateway API](https://gateway-api.sigs.k8s.io/)

## 레포 구조

```
.
├── README.md            # (이 문서) 스터디 전체 개요 — 일정·담당자·아웃라인·참고
├── README.md.template   # 새 스터디용 빈 템플릿 + 재사용 가이드
├── book.toml            # mdBook 설정
├── src/                 # 이론자료 (mdBook → Pages 렌더링)
│   ├── SUMMARY.md       # mdBook 목차(빌드 필수 구조 파일)
│   └── dayNN/           # 일차별 이론 (index.md + 세부 .md, 이론 1:n 가능)
├── labs/                # 실습자료 (재연 가능한 코드)
│   ├── README.md        # 공통 실습 환경
│   └── dayNN/           # 일차별 실습 (README + 매니페스트/스크립트, 실습 1:n 가능)
└── .github/workflows/
    └── deploy-docs.yml  # mdbook build → GitHub Pages 배포
```

**이론 ↔ 실습 대응**: `src/dayNN/index.md`의 *▶ 실습* 링크가 `labs/dayNN/README.md`로,
실습 README의 *이론* 링크가 다시 이론 챕터로 연결됩니다(1:1 또는 1:n).

## GitHub Pages 배포 설정 (최초 1회)
1. 레포 **Settings → Pages → Build and deployment → Source** 를 **GitHub Actions** 로 설정.
2. `main`에 push하면 [`deploy-docs.yml`](.github/workflows/deploy-docs.yml)이 `mdbook build` 후 Pages에 배포합니다.

## 유지보수 규칙
이 repo의 구조 invariant와 작성 컨벤션은 [`CLAUDE.md`](CLAUDE.md)가 정본입니다.
새 Day 추가·새 스터디 복제 절차도 거기에 있습니다.

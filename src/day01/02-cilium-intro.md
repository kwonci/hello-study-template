# Cilium이란

## 왜 Cilium인가
Cilium은 eBPF를 기반으로 한 Kubernetes용 네트워킹·보안·관측성 플랫폼이다. 단순 CNI를 넘어
다음을 한 데이터패스에서 제공한다.

- **CNI / 파드 네트워킹**: 파드 IP 할당과 노드 간 라우팅.
- **네트워크 정책**: L3/L4뿐 아니라 L7(HTTP, gRPC, Kafka 등)까지 식별자(identity) 기반으로 제어.
- **로드밸런싱**: kube-proxy를 대체하는 eBPF 기반 서비스 처리.
- **관측성(Hubble)**: 서비스 의존성, flow, L7 메타데이터를 실시간 관측.

## kube-proxy 비교
기존 kube-proxy는 Service ↔ Endpoint 매핑을 iptables/IPVS 규칙으로 구현한다. 서비스 수가
늘면 규칙이 폭증하고, 변경 시 리로드 비용이 커진다. Cilium의 **kube-proxy replacement**는
eBPF 맵으로 서비스를 처리해 규모 확장과 지연에서 유리하다. (자세히는 [Day 5](../day05/index.md))

## 구성 요소
```
            ┌──────────────────────────────┐
   각 노드  │  cilium-agent (DaemonSet)     │  ← eBPF 프로그램 적재, 엔드포인트/정책/서비스 맵 관리
            └──────────────────────────────┘
            ┌──────────────────────────────┐
  클러스터 │  cilium-operator (Deployment) │  ← IPAM, CRD 가비지컬렉션 등 클러스터 단위 작업
            └──────────────────────────────┘
            ┌──────────────────────────────┐
  관측성   │  hubble-relay / hubble-ui     │  ← flow 수집·시각화 (Day 4)
            └──────────────────────────────┘
```

- **cilium-agent**: 노드마다 실행되는 핵심. 파드가 뜨면 엔드포인트로 등록하고 eBPF 프로그램과 맵을 설정한다.
- **cilium-operator**: 노드 단위가 아닌 클러스터 단위 작업(IPAM 풀, CRD 정리 등)을 담당.
- **identity**: Cilium은 IP가 아니라 파드의 라벨에서 파생한 **보안 식별자(identity)**로 정책을 평가한다. 이것이 L7·동적 환경에서 정책을 견고하게 만든다.

## 데이터패스 모드 (맛보기)
- **터널링(VXLAN/Geneve)**: 노드 간 캡슐화. 기본값으로 설정이 단순.
- **Native Routing**: 캡슐화 없이 라우팅. 성능 유리하나 네트워크 라우팅 전제 필요.

자세한 설치와 데이터패스는 [Day 2](../day02/index.md)에서 다룬다.

> 이전: [eBPF 기초](01-ebpf.md) · 실습: [`labs/day01`](https://github.com/kwonci/hello-study-template/tree/main/labs/day01)

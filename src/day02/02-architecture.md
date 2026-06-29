# 데이터패스와 IPAM

## 데이터패스 모드
- **터널(Encapsulation, VXLAN/Geneve)**: 노드 간 트래픽을 캡슐화. 하부 네트워크 라우팅 가정이 적어 설치가 단순. kind 실습 기본값.
- **Native Routing**: 캡슐화 없이 파드 CIDR을 실제 라우팅. 오버헤드가 적지만 라우팅 경로(클라우드 라우트/BGP)가 파드 CIDR을 알아야 함.

```
[pod A]─veth─┤cilium eBPF├─(VXLAN)─ node ─── network ─── node ─(VXLAN)─┤cilium eBPF├─veth─[pod B]
```

## IPAM (IP Address Management)
파드에 IP를 어떻게 줄지 결정한다. 주요 모드:
- **Kubernetes Host Scope**: 노드의 `podCIDR`을 사용(가장 단순, 실습 권장).
- **Cluster Scope**: Cilium operator가 클러스터 풀에서 노드별 CIDR을 할당.
- **클라우드(ENI/Azure 등)**: 클라우드 네이티브 IP를 파드에 직접 부여.

## endpoint와 identity
- 파드가 생성되면 cilium-agent가 이를 **endpoint**로 등록하고 eBPF 맵에 반영한다.
- 각 endpoint는 라벨에서 파생한 **identity(숫자 ID)**를 갖는다. 정책은 IP가 아니라 identity로 평가되어, 파드가 재스케줄되어 IP가 바뀌어도 정책이 유지된다.

```bash
kubectl -n kube-system exec ds/cilium -- cilium endpoint list
kubectl -n kube-system exec ds/cilium -- cilium identity list
```

> 정책이 identity 기반이라는 점은 [Day 3](../day03/index.md)의 핵심 전제다.

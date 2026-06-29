# 전송 암호화

## 왜 필요한가
파드 간 트래픽이 노드 경계를 넘을 때 평문이면 도청 위험이 있다. Cilium은 노드 간
트래픽을 투명하게 암호화한다(애플리케이션 변경 불필요).

## WireGuard vs IPsec
| 항목 | WireGuard | IPsec |
|------|-----------|-------|
| 설정 복잡도 | 단순 | 상대적으로 복잡 |
| 키 관리 | Cilium 자동 | 키/정책 관리 필요 |
| 권장 | 신규 환경 기본 권장 | 규제/기존 IPsec 요구 시 |

## WireGuard 활성화
```bash
helm upgrade cilium cilium/cilium --version 1.16.3 \
  --namespace kube-system --reuse-values \
  --set encryption.enabled=true \
  --set encryption.type=wireguard
```

## 확인
```bash
cilium status | grep Encryption          # Wireguard: OK
kubectl -n kube-system exec ds/cilium -- cilium encrypt status
```

> 다음: [Cluster Mesh](02-cluster-mesh.md)

# kube-proxy replacement

## 개념
Cilium은 kube-proxy를 완전히 대체할 수 있다(`kubeProxyReplacement=true`). Service →
Endpoint 변환을 iptables/IPVS 대신 **eBPF 맵**으로 수행한다.

```
client ─▶ NodePort/ClusterIP ─[eBPF (tc/XDP) 서비스 맵 조회]▶ backend pod
```

## 설치 옵션
kind에서 `kubeProxyMode: none`으로 kube-proxy를 빼고 Cilium에 위임한다.
```bash
helm install cilium cilium/cilium --version 1.16.3 \
  --namespace kube-system \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=<API-SERVER-IP> \
  --set k8sServicePort=6443
```

## 확인
```bash
cilium status | grep KubeProxyReplacement   # True 여야 함
kubectl -n kube-system exec ds/cilium -- cilium service list
```

## 로드밸런싱 알고리즘
- **Random / Maglev**: Maglev는 백엔드 변경 시 재해싱 영향을 최소화하는 일관 해싱으로, 연결 안정성과 분산을 동시에 추구.
- **DSR(Direct Server Return)**: 응답이 로드밸런서를 거치지 않고 직접 클라이언트로 → 지연/대역폭 이점.

## LoadBalancer 서비스 (LB IPAM)
온프레미스/kind에는 클라우드 LB가 없으므로, Cilium **LB IPAM**으로 풀에서 외부 IP를 할당한다.
```yaml
apiVersion: cilium.io/v2alpha1
kind: CiliumLoadBalancerIPPool
metadata:
  name: pool
spec:
  blocks:
    - cidr: "172.18.255.0/24"
```

> 실습: [`labs/day05`](https://github.com/kwonci/hello-study-template/tree/main/labs/day05)

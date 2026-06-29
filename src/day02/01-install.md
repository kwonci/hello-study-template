# Cilium 설치

## kind 클러스터 (CNI 비활성)
kind는 기본 CNI를 끄고 Cilium을 직접 설치한다. 핵심은 `disableDefaultCNI: true`다.

```yaml
# kind-config.yaml (요지)
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  disableDefaultCNI: true   # Cilium을 CNI로 사용
  kubeProxyMode: none       # (선택) kube-proxy 대체 실습 시
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

## helm으로 설치
```bash
helm repo add cilium https://helm.cilium.io
helm install cilium cilium/cilium --version 1.16.3 \
  --namespace kube-system \
  --set image.pullPolicy=IfNotPresent \
  --set ipam.mode=kubernetes
```

## cilium CLI로 설치 (대안)
```bash
cilium install --version 1.16.3
cilium status --wait
```

## 검증
```bash
cilium status            # agent/operator 상태
cilium connectivity test # 파드 간/서비스 연결성 종합 테스트
kubectl -n kube-system get pods -l k8s-app=cilium
```

> 실제 명령과 기대 출력은 [`labs/day02/README.md`](https://github.com/kwonci/hello-study-template/tree/main/labs/day02) 참고.

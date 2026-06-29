# Cluster Mesh

## 개념
Cluster Mesh는 **여러 Kubernetes 클러스터**의 Cilium을 연결해 하나의 네트워크처럼 동작하게
한다. 클러스터 간 파드 라우팅, 서비스 디스커버리, 네트워크 정책을 공유한다.

```
   Cluster 1 (cilium) ───clustermesh-apiserver───┐
                                                  ├─ 파드/서비스/identity 공유
   Cluster 2 (cilium) ───clustermesh-apiserver───┘
```

전제: 클러스터들은 **고유한 cluster ID/이름**과 **겹치지 않는 PodCIDR**을 가져야 한다.

## 연결
```bash
# 각 클러스터에서 Cluster Mesh 활성화
cilium clustermesh enable --context $C1
cilium clustermesh enable --context $C2

# 두 클러스터 연결
cilium clustermesh connect --context $C1 --destination-context $C2
cilium clustermesh status --context $C1 --wait
```

## 글로벌 서비스
양쪽 클러스터에 같은 이름의 서비스를 두고 어노테이션으로 글로벌화하면, 멀티클러스터
로드밸런싱과 페일오버가 동작한다.
```yaml
metadata:
  annotations:
    service.cilium.io/global: "true"
```

## 실습 주의
2-클러스터 실습은 kind 클러스터 2개와 네트워크 연결 설정이 필요해 무겁다. 본 실습은
**선택(advanced)** 으로 두고, 단일 클러스터 WireGuard 확인을 필수로 한다.

> 이전: [전송 암호화](01-encryption.md) · 실습: [`labs/day07`](https://github.com/kwonci/hello-study-template/tree/main/labs/day07)

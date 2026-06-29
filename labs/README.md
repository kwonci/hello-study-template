# 실습자료 (labs)

이론자료([Pages 사이트](https://kwonci.github.io/hello-study-template/))의 각 Day에 1:1 또는
1:n로 대응하는 **재연 가능한 실습 코드**입니다. 모든 실습은 로컬 `kind` 클러스터에서 동작합니다.

## 공통 사전 준비물

| 도구 | 권장 버전 | 설치 |
|------|-----------|------|
| Docker | 24+ | https://docs.docker.com/get-docker/ |
| kind | 0.23+ | `go install sigs.k8s.io/kind@latest` 또는 [릴리스 바이너리](https://github.com/kubernetes-sigs/kind/releases) |
| kubectl | 1.30+ | https://kubernetes.io/docs/tasks/tools/ |
| helm | 3.14+ | https://helm.sh/docs/intro/install/ |
| cilium CLI | 0.16+ | https://github.com/cilium/cilium-cli#installation |

> 본 실습은 **Cilium 1.16.x** 기준입니다. 버전을 바꾸면 `--version` 값과 일부 플래그를 조정하세요.

## 설치 확인
```bash
docker version
kind version
kubectl version --client
helm version
cilium version --client
```

## 디렉터리 구조
```
labs/
├── README.md          # (이 파일) 공통 환경
├── day01/             # eBPF & Cilium 개요 — 환경 준비
├── day02/             # 설치 & 아키텍처
├── day03/             # Network Policy (L3/L4 + L7, 1:n 실습)
├── day04/             # Hubble 관측성
├── day05/             # Service & LoadBalancing
├── day06/             # Gateway API
└── day07/             # 암호화 & Cluster Mesh
```

## 진행 규칙
- 각 `dayNN/README.md`는 **사전조건 → 단계 → 기대 출력 → 정리(cleanup)** 순서로 0부터 재연 가능합니다.
- 실습이 끝나면 반드시 **정리** 단계로 클러스터를 삭제해 자원을 회수하세요(`kind delete cluster`).
- 문제가 생기면 `cilium status`, `kubectl get pods -A`, `cilium connectivity test`로 진단합니다.

## 공통 클러스터 생성/삭제
대부분의 Day는 자체 `kind-config.yaml`을 제공합니다. 기본 흐름:
```bash
kind create cluster --name cilium-study --config kind-config.yaml
# ... 실습 ...
kind delete cluster --name cilium-study
```

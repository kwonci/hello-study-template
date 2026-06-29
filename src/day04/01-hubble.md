# Hubble 아키텍처

## 구성 요소
```
cilium-agent(노드) ──flow──▶ Hubble (agent 내장)
                                  │
                          hubble-relay ── 클러스터 전역 flow 집계
                                  │
                       hubble-ui / hubble CLI
```
- **Hubble(agent 내장)**: 각 노드의 eBPF 데이터패스에서 flow 이벤트를 생성.
- **hubble-relay**: 모든 노드의 Hubble을 모아 **클러스터 전역** 관측을 제공.
- **hubble-ui**: 서비스 의존성 그래프를 시각화.
- **hubble CLI**: `hubble observe`로 flow를 필터링/스트리밍.

## 활성화
```bash
cilium hubble enable --ui
cilium status            # Hubble Relay: OK 확인
cilium hubble ui         # 브라우저로 UI 오픈(포트포워딩)
```

## flow 관찰 예시
```bash
hubble observe --namespace default --follow
hubble observe --pod frontend --protocol http
hubble observe --verdict DROPPED          # 차단된 트래픽만
```

## 무엇을 볼 수 있나
- 출발/도착 identity(라벨), 포트, 프로토콜
- L7 메타데이터(HTTP 메서드/경로/상태코드)
- 정책 verdict(FORWARDED/DROPPED)와 drop 사유

> 실습: [`labs/day04`](https://github.com/kwonci/hello-study-template/tree/main/labs/day04)

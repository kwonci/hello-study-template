# Day 4 실습 · Hubble 관측성

이론: [Day 4 · Hubble 관측성](https://kwonci.github.io/hello-study-template/day04/index.html)

## 목표
- Hubble과 Hubble UI를 활성화한다.
- flow를 CLI로 관찰하고, 정책 verdict(allow/drop)를 확인한다.

## 사전조건
- [Day 1~2](../day01/README.md) 클러스터 동작 중.
- (권장) [Day 3](../day03/README.md)의 `sample-app.yaml`이 배포돼 있으면 관찰 대상이 풍부하다.

## 단계

### 1) Hubble 활성화
```bash
cilium hubble enable --ui
cilium status --wait
```

### 2) Hubble CLI 포트포워딩
```bash
cilium hubble port-forward &
hubble status
```

### 3) flow 관찰
```bash
# 트래픽 발생
FRONTEND=$(kubectl -n demo get pod -l app=frontend -o name)
kubectl -n demo exec $FRONTEND -- curl -s backend:8080 >/dev/null

# 관찰
hubble observe --namespace demo --last 20
hubble observe --namespace demo --protocol http
hubble observe --verdict DROPPED            # 차단된 트래픽
```

### 4) Hubble UI (선택)
```bash
cilium hubble ui     # 브라우저로 서비스 맵 오픈
```

## 기대 출력 (요지)
```
demo/frontend ... -> demo/backend:8080 ... FORWARDED (HTTP GET / 200)
```
Day 3의 L7 정책이 적용돼 있다면 POST 요청은 `DROPPED`로 보인다.

## 정리
```bash
# 포트포워딩 종료
kill %1 2>/dev/null || true
# Hubble만 끄려면
cilium hubble disable
```

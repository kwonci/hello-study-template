# Day 3 실습 · Network Policy (L3/L4 → L7)

이론: [Day 3 · Network Policy](https://kwonci.github.io/hello-study-template/day03/index.html)
(이론 1개 ↔ 실습 2시나리오의 **1:n 대응** 예시)

## 목표
1. 정책이 없을 때 통신이 열려 있음을 확인한다.
2. **L3/L4** 정책으로 frontend만 backend에 접근하도록 제한한다.
3. **L7(HTTP)** 정책으로 `GET /`만 허용하고 `POST`는 차단한다.

## 사전조건
- [Day 1~2](../day01/README.md) 클러스터 동작 중.

## 단계

### 0) 데모 앱 배포
```bash
kubectl apply -f sample-app.yaml
kubectl -n demo wait --for=condition=ready pod --all --timeout=120s
FRONTEND=$(kubectl -n demo get pod -l app=frontend -o name)
```

### 1) 정책 없음 — 통신 성공 확인
```bash
kubectl -n demo exec $FRONTEND -- curl -s backend:8080
# → hello from backend
```

### 2) L3/L4 정책 적용
```bash
kubectl apply -f 01-l3l4-policy.yaml
kubectl -n demo exec $FRONTEND -- curl -s --max-time 5 backend:8080
# → 여전히 성공 (frontend는 허용 대상)
```
다른 라벨의 파드를 띄워 차단을 확인(선택):
```bash
kubectl -n demo run tester --image=curlimages/curl:8.10.1 --labels="app=other" \
  --restart=Never -- sleep infinity
kubectl -n demo exec tester -- curl -s --max-time 5 backend:8080 || echo "BLOCKED (기대대로)"
```

### 3) L7 정책 적용
```bash
kubectl apply -f 02-l7-policy.yaml
kubectl -n demo exec $FRONTEND -- curl -s backend:8080            # GET → 성공
kubectl -n demo exec $FRONTEND -- curl -s -XPOST backend:8080     # POST → 403
```

### 4) 관측
```bash
kubectl -n kube-system exec ds/cilium -- cilium monitor --type drop
# (Day 4에서 Hubble로 더 깔끔하게 관찰)
```

## 기대 출력 (요지)
- 1단계: `hello from backend`
- 3단계 POST: `Access denied` 또는 HTTP 403

## 정리
```bash
kubectl delete -f 02-l7-policy.yaml -f 01-l3l4-policy.yaml --ignore-not-found
kubectl delete -f sample-app.yaml --ignore-not-found
```
데모 앱은 **Day 4에서 재사용**하므로, 바로 Day 4로 간다면 `sample-app.yaml`은 남겨둔다.

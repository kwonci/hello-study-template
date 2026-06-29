# Day 6 · Gateway API & Service Mesh

## 학습 목표
- Cilium Ingress와 Gateway API 지원을 이해한다.
- L7 라우팅(HTTPRoute)을 작성해 트래픽을 분기한다.
- 사이드카 없는(sidecar-free) 서비스 메시 개념을 안다.

## 이론
1. [Ingress & Gateway API](01-gateway-api.md)

## 핵심 요약
- Cilium은 표준 **Gateway API**(GatewayClass/Gateway/HTTPRoute)를 구현해 L7 인그레스를 제공한다.
- 별도 인그레스 컨트롤러 없이 Cilium 데이터패스(Envoy)로 L7 라우팅을 처리한다.
- 사이드카 프록시 없이 노드 단위 프록시로 메시 기능을 제공해 오버헤드를 줄인다.

## ▶ 실습
👉 [`labs/day06`](https://github.com/kwonci/hello-study-template/tree/main/labs/day06) — Gateway API CRD 설치 → Gateway/HTTPRoute로 경로 기반 라우팅.

## 점검 질문
- Ingress와 Gateway API의 차이는?
- 사이드카 메시(Istio 전통 방식) 대비 Cilium 접근의 장단점은?

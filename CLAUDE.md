# CLAUDE.md

이 파일은 이 repo의 **구조 invariant와 작성 컨벤션의 정본(single source of truth)** 입니다.
편집·생성 작업 전에 반드시 따르세요. (CI는 없으므로 아래 "로컬 검증"을 직접 돌려야 합니다.)

## 목적
이 repo는 **스터디 자료 템플릿**입니다. 현재는 Cilium 7일 스터디 예시로 채워져 있습니다.
새 스터디는 이 repo를 복제해 내용만 교체합니다.

## 구조 맵
- `src/` — **이론자료**. markdown, mdBook으로 GitHub Pages에 렌더링됨.
- `labs/` — **실습자료**. 재연 가능한 코드 + README.
- `README.md` — 스터디 전체 개요의 **정본**(일정·담당자·아웃라인).
- `README.md.template` — 새 스터디용 **빈 템플릿**(주제 무관).
- `book.toml` / `src/SUMMARY.md` — mdBook 설정·목차(빌드 필수).
- `.github/workflows/deploy-docs.yml` — push→mdBook 빌드→Pages 배포.

## Invariants (반드시 유지)
- [ ] `src/dayNN/index.md` 와 `labs/dayNN/` 는 **1:1 대응**. 한쪽만 추가 금지.
- [ ] `src/`의 모든 `.md`(SUMMARY 제외)는 `src/SUMMARY.md`에 등재. SUMMARY가 가리키는 파일은 모두 실제 존재해야 함. (없으면 mdBook이 빈 stub을 자동 생성해 버림.)
- [ ] 각 `src/dayNN/index.md`엔 `labs/dayNN`로 가는 **실습 링크**, 각 `labs/dayNN/README.md`엔 이론으로 가는 **역링크**가 있어야 함.
- [ ] 각 `labs/dayNN/`엔 `README.md`가 있어야 함.
- [ ] `src/intro.md`(prefix=랜딩 페이지)와 `src/references.md`(suffix=부록)는 mdBook 역할이 있음. 삭제하면 사이트 랜딩/부록이 깨짐.
- [ ] `book/`(빌드 산출물)은 **절대 커밋 금지**. `.gitignore`의 `/book` 유지.

## 컨벤션
- 이론: 한국어 markdown. 하루 = `src/dayNN/index.md`(학습목표·핵심요약·실습링크·점검질문) + 필요 시 세부 페이지 `0N-*.md`. 이론 1:n은 세부 페이지 복수로.
- 실습: `labs/dayNN/README.md`는 **이론 역링크 → 목표 → 사전조건 → 단계 → 기대 출력 → 정리(cleanup)** 순서. **0부터 재연 가능**해야 함. 동작 파일(yaml/스크립트)은 같은 폴더에. 실습 1:n은 하위 시나리오 파일/폴더로.
- 버전 핀은 한 곳에 명시(현재: **Cilium 1.16.x**). 바꾸면 관련 명령·`--version`도 같이 갱신.
- `README.md`와 `README.md.template`은 **구조를 동기화**(섹션 추가/삭제 시 양쪽 반영).

## Runbook: 새 Day(dayNN) 추가
1. `src/dayNN/index.md` 작성(+ 필요 시 `0N-*.md`). 하단에 `labs/dayNN` 실습 링크 포함.
2. `src/SUMMARY.md`에 새 Day 챕터 등재.
3. `labs/dayNN/README.md` 작성(상단에 이론 역링크) + 동작 파일 추가.
4. `README.md` 일정 표에 행 추가(주제·키워드·이론·실습·담당자).
5. "로컬 검증" 실행.

## Runbook: 새 스터디로 복제
1. `README.md.template` → `README.md`로 복사 후 `<...>`·`@TBD`·`<org>/<repo>` 플레이스홀더 교체.
2. `book.toml`의 `title`, `git-repository-url`, `edit-url-template` 교체.
3. `src/dayNN/`·`labs/dayNN/` 내용과 `src/SUMMARY.md`를 새 주제로 교체.
4. 문서 내 `your-org`(또는 이전 소유자) 링크를 새 소유자/repo로 일괄 치환.
5. 새 repo에서 Pages 활성화: Settings → Pages → Source = **GitHub Actions** (또는 `gh api -X POST repos/<owner>/<repo>/pages -f build_type=workflow`).

## 하지 말 것
- `book/` 커밋.
- `src/SUMMARY.md`에 고아 페이지/없는 파일 링크 방치.
- `src/dayNN`만 또는 `labs/dayNN`만 추가(대응 깨짐).
- `README.md`와 `README.md.template` 구조 불일치 방치.

## 로컬 검증 (CI 없음 — 직접 실행)
```bash
mdbook build          # 무경고로 통과해야 함 (dangling 링크 시 경고/ stub 생성)
# 대응·역링크 점검
ls src | grep day; ls labs | grep day          # day 디렉터리 1:1 확인
grep -rL "labs/day" src/day*/index.md          # 실습 링크 누락된 이론 index
grep -rL "index.html" labs/day*/README.md      # 이론 역링크 누락된 실습 README
```

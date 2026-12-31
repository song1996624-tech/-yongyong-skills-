---
name: motion-design
description: UI 모션(등장/퇴장, 버튼·카드 상태 피드백, 스태거, 페이지 전환) 설계 시 보조 체크리스트로 사용. 캐릭터 움직임은 character-rigging v2가 본체이며 이 스킬보다 우선한다.
version: 1.0.0
updated: 2026-12-31
sources:
  - LottieFiles/motion-design-skill (MIT, v1.0.0) https://github.com/LottieFiles/motion-design-skill
  - 설치·검수 기록: ~/workspace/your_files/tools/install-motion-design-skill-2026-12-31.md
---

# motion-design — 우리 적용판

## 우선순위 (충돌 시 이 순서가 이긴다)
1. 수용님 규칙: 미리보기 승인 후 적용, 움직임 끄기 옵션 필수, 장단점·한계 먼저 알리기.
2. `~/workspace/custom-skills/character-rigging/SKILL.md` v2: 관절 피벗 회전만 허용,
   이미지 조각 통째 이동(translate) 금지, 장면별 모션 성격, 프레임 캡처/GIF 검수.
3. 이 스킬(motion-design): UI 모션 보조 체크리스트로만 쓴다.

## 절대 금지
- **Creator MCP 연결·제안 금지.** 원본 문서가 렌더 파일 내보내기를 위해 로그인 필요한
  LottieFiles Creator MCP 연결을 제안하라고 지시하지만, 수용님 명시 승인 없이는
  연결도 제안도 하지 않는다. 돈·로그인·API 키 단계는 멈추고 묻는다.
- 캐릭터 파츠에 UI식 position 이동 적용 금지 (관절 피벗 회전만).
- 레이아웃 속성(width/height/top/left/margin) 애니메이션 금지 — transform+opacity만.
  원본이 일부 허용해도 우리는 쓰지 않는다.
- linear 이징으로 공간 이동 금지 (스피너·진행바 제외).

## 기존 character-rigging v2와 겹치는 부분 (이미 반영됨)
- 감정 목표 먼저, 모션 성격 1개 고정, 시그니처 이징·지속시간 토큰
- Primary/Secondary/Ambient 3층 구조와 진폭 비율, secondary 지연
- 디즈니 원칙(anticipation, slow in/out, arcs, follow-through, staging, timing 등)
- 동시 움직임 1/3 규칙, ambient 요소 제한, reduced-motion 존중, idle 수치

## 새로 배워 쓰는 부분
- **Energetic 성격** (100~250ms, ease-out-expo, 오버슈트 15~30%): 릴스 후킹·축하 장면 전용.
  상담·공부 스튜디오의 차분한 성격에는 쓰지 않는다.
- **UI 상태 패턴**: 버튼 눌림(scale 소폭), 성공 체크마크 그리기, 오류 흔들림(작게),
  호버, 토글, 로딩 스켈레톤, 포커스 링 — 성격별 수치로 스튜디오 버튼·카드에 적용 후보.
  화면 변경은 미리보기 GIF/캡처 승인 후에만 본 적용.
- **등장/퇴장 4전략**(직접·확대·리빌·조립), 퇴장 시간은 등장의 65~75%.
- **스태거 예산**: 마이크로 <200ms / 표준 <400ms / 웨이브 <500ms.
  원본 내부 모순(500ms 미만 필수 vs 드라마틱 <600ms)은 더 엄격한 500ms를 택한다.
- **결정 프레임워크**: 목적·관객·맥락 3질문, 방향의 의미(위=성장, 오른쪽=전진).
- **접근성 세부**: 전정기관 자극 목록, reduced-motion 대체표.
  단, 움직임 끄기 상태에서는 transform 정지 + opacity 페이드 ≤0.2s만 허용하는 우리 규칙 우선.

## 스튜디오별 적용 기준
- 인스타툰 곰 사무실: 장난·귀여움 성격 유지. UI 상태 패턴·스태거는 미리보기 승인 대기.
  곰 캐릭터 움직임 자체는 character-rigging v2로만 판단한다.
- 듣기 선생 상담 스튜디오: 차분·Premium 성격, 32초 주기 고요함 유지. 체크리스트 대조만,
  과한 모션·Energetic 금지.
- 출근길 공부 스튜디오: 듣기 중심, 화면 움직임은 최소. 전환 효과는 미리보기 승인 후에만.

## 한계
- 원본은 마크다운 문서뿐이라 렌더링·측정·자동 검수 기능이 없다.
  품질 판단은 프레임 캡처(시작·중간·끝)/GIF 눈 검수에 의존한다.
- skills.sh 설치 수·보안 감사 상태는 직접 확인하지 못했고 2차 출처 수치가 엇갈린다.
- 설치 위치·버전·재검수 결과는 설치 기록 파일을 정본으로 한다.

---
name: voice-scene-timing
description: 실제 목소리 타임스탬프에 자막·컷 장면 타이밍을 맞추는 절차. 통화 녹음 릴스에서 대사 자막과 그림 컷 전환을 동기화할 때 사용.
---

# voice-scene-timing — 목소리·장면 타이밍 적용판

## 출처와 확인 정보
- 원본: Remotion 공식 `remotion-dev/skills`의 `remotion-captions` (버전 4.0.552 확인)
  - https://github.com/remotion-dev/skills
  - https://skills.sh/remotion-dev/skills/remotion-captions
- 확인 날짜: 2026-12-31
- 설치: Claude Code 전역 `~/.claude/skills/remotion-captions` (수용님 지시로 설치, `npx skills list -g` 확인)
- 검수: 스킬 폴더는 마크다운 4개 + agents/openai.yaml + 아이콘 SVG뿐, 실행 스크립트 없음. 파일 삭제·자격증명 요구 없음. 원격 SRT URL fetch 경로는 쓰지 않는다.
- 보안 감사: skills.sh 페이지에서 감사 상세를 직접 확인하지 못함(페이지에 수치 없음, 설치 시 GitHub API 한도로 감사 건너뜀). 제3자 기록상 Gen/Socket Pass, Snyk Warn→이후 Pass 기록이 혼재하므로 참고만 한다.
- 이 파일은 원문 복제가 아니라 우리 파이프라인에 맞게 재구성한 것이다.

## 핵심 원리 (학습)
- 자막은 JSON 배열로 처리한다. 토큰(단어)마다 `text, startMs, endMs, timestampMs, confidence`를 갖는다.
- 타임스탬프는 원본 음성 파일 시작 기준을 유지한다. 편집 오프셋을 더하거나 여러 전사를 합쳐 평탄화하지 않는다. 컷·속도 변경은 장면 배치 단계(`from, trimBefore, durationInFrames, playbackRate`)에서 처리해 자막 원본은 하나로 유지한다.
- 단어 사이 공백은 다음 토큰 앞에 붙여 보존한다. 문장 끝에는 `pageBreakAfter`로 자막 페이지 전환을 강제할 수 있다.
- SRT가 있으면 파싱해 같은 형식으로 변환할 수 있다.

## 우리 파이프라인 연결
1. 전사: whisperX(CPU, 설치됨)로 단어 단위 타임스탬프를 뽑는다. Remotion 자체 전사(`@remotion/whisper-webgpu`)는 GPU가 필요해 우리 환경에 맞지 않으므로 쓰지 않는다.
2. 변환: whisperX 단어 구간을 위 JSON 형식(startMs/endMs)으로 바꾼다. 화자 정보가 있으면 토큰에 화자를 함께 기록해 남/녀 자막 색·위치를 나눈다.
3. 컷 배치: 대사 구간 시작에 컷 전환을 맞추고, 컷 길이는 대사 구간 + 0.2~0.4초 여유로 잡는다. 핑크 착지 컷은 마지막 대사 끝 + 1.5~3초 유지.
4. 자막 표시: 한 화면 1~2줄, 단어 하이라이트는 선택. 무음 시청 기준으로도 읽히게 한다.
5. 렌더링: Remotion 프로젝트가 필요하며 아직 설치하지 않았다. CPU 렌더링은 가능하지만 느릴 수 있어, 도입 시 작은 시험 렌더로 속도를 먼저 확인하고 수용님 승인을 받는다. 대안으로 ffmpeg 자막 합성도 가능하다.

## 한계
- whisperX base 모델은 고유명사 오인식이 있어 자막 검수가 필요하다.
- 실제 목소리 공개는 별도 동의가 필요하며, 동의 전에는 자막+효과음으로만 제작한다.
- Remotion 라이선스 조건은 상업 사용 시 확인이 필요하다.

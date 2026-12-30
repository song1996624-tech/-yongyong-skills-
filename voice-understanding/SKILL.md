---
name: voice-understanding
description: 한국어 통화 녹음을 정확히 전사할 때 사용. whisperX 모델 크기·VAD·hotwords·initial_prompt 설정과 정확도 검증 절차.
---

# voice-understanding — 우리 워크플로 적용판

## 출처와 확인 정보
- 설치한 스킬: `guia-matthieu/clawfu-skills@whisper-transcription` (설치 약 1.2K, 저장소 별 153, MIT, 2026-12-31 Claude Code 전역 설치 `~/.claude/skills/whisper-transcription`)
  - https://github.com/guia-matthieu/clawfu-skills
  - https://skills.sh/guia-matthieu/clawfu-skills/whisper-transcription
- 실제 전사 엔진은 보유 중인 whisperX 3.8.6 (https://github.com/m-bain/whisperX) + faster-whisper 1.2.1을 쓴다. 설치 스킬은 openai-whisper 기반이라 우리 환경에서는 보조 참고용이다.
- 확인 날짜: 2026-12-31. 이 파일은 원문 복제가 아닌 재구성이다.

## 후보 비교에서 제외한 것
- `spirit-sh/superpowers@speech-to-text` (설치 69K): 저장소 별 0, belt CLI 로그인 필요 → 제외.
- `elevenlabs/skills@speech-to-text` (설치 23.9K, 공식, 별 690, MIT): ElevenLabs API 키 필수, 유료 가능성 → 설치 안 함, 보고만.
- `theplasmak/faster-whisper@faster-whisper` (설치 3.2K): 별 13으로 기준 미달, 스크립트·setup 포함, 백신 오탐 주의 문구 → 제외.

## 검수 결과 (설치 스킬)
- 파일 3개(SKILL.md, scripts/main.py, scripts/requirements.txt). 스크립트는 로컬 openai-whisper 호출과 결과 파일 쓰기만 하며, 파일 삭제·외부 전송·자격증명 요구 없음.
- skills.sh 보안 감사는 GitHub API 한도로 설치 시 건너뛰어져 직접 확인 못 함.
- 저장소는 archived 상태라 업데이트 기대 어려움.

## 전사 파이프라인 (기본)
```bash
TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1 HF_HUB_DISABLE_XET=1 TMPDIR=~/workspace/tools/tmp \
~/workspace/tools/whisperx-venv/bin/whisperx <오디오파일> \
  --model base --language ko --device cpu --compute_type int8 \
  --batch_size 4 --output_format json --output_dir <출력폴더>
```
- `--language ko`를 항상 고정한다 (자동 감지 오류 방지).
- 화자 분리는 sherpa-onnx 적용판(`speaker-diarization`)을 따로 쓴다. whisperX diarize는 HF 토큰이 필요해 쓰지 않는다.
- 전사본은 분석 후 삭제하고, 개인정보·민감 세부는 기록에 남기지 않는다.

## 정확도 높이는 법 (우선순위)
1. **모델 크기**: base(74M) → small(244M) → medium(769M) → large-v3(1.55B) 순으로 정확도 상승, 속도 하락. CPU int8 기준 small이 실용 균형점, medium은 small보다 수 배 느림. 모델 파일 용량은 대략 small 약 500MB, medium 약 1.5GB, large-v3 약 3GB (CTranslate2 변환본 기준 추정, 다운로드 전 확인 필요). 무거운 모델은 수용님 승인 후 다운로드한다.
2. **hotwords**: 자주 나오는 고유명사·호칭을 `--hotwords "단어1, 단어2"`로 넣어 인식 확률을 높인다. 개인정보 단어는 기록 파일에 남기지 말고 실행 시에만 쓴다.
3. **initial_prompt**: `--initial_prompt "한국어 일상 통화 대화입니다."`처럼 짧은 맥락 문장으로 문체·어휘를 유도한다. 길게 쓰면 오히려 왜곡될 수 있어 짧게 유지한다.
4. **VAD**: whisperX 기본 VAD(pyannote)가 무음 구간 환각을 줄인다. 작은 목소리가 잘리면 `--vad_onset`을 낮추고, 잡음이 말로 인식되면 높여 시험한다. `--vad_method silero`도 대안이다.
5. **beam_size**: 기본 5 유지. 정확도 우선 구간만 8~10으로 올려 비교한다 (속도 하락).
6. **condition_on_previous_text**: 긴 통화에서 반복·환각이 생기면 끄는 쪽을 시험한다.
7. **한국어 정렬**: 단어 타임스탬프는 한국어 정렬 모델이 이미 캐시돼 있다. 숫자 정렬이 빠지면 `--suppress_numerals`를 시험한다.
8. **검증**: 같은 짧은 구간을 base와 small로 각각 전사해 오인식률을 비교한 뒤 배치 모델을 정한다. 통화 녹음으로 시험할 때도 전사본은 분석 후 삭제한다.

## 한계
- base 모델은 고유명사 오인식이 확인됐다 (예: 용용→용룡).
- 겹쳐 말하기, 작은 목소리, 통화 압축 음질에서는 어떤 모델도 오류가 남는다. 소재 선정 시 원음을 다시 들어 확인한다.
- 설치한 whisper-transcription 스킬 자체는 openai-whisper 의존성이 별도 필요해, 실제 작업은 whisperX로 한다.

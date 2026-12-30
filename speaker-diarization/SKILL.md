---
name: speaker-diarization
description: 대화 녹음에서 누가 언제 말했는지 화자를 구별할 때 사용. sherpa-onnx 오프라인 CPU, 토큰·로그인 불필요. 통화 녹음 2명 분리와 전사 결합 절차 포함.
---

# speaker-diarization — 우리 워크플로 적용판

## 출처와 확인 정보
- 엔진: k2-fsa/sherpa-onnx (Apache-2.0) https://github.com/k2-fsa/sherpa-onnx
- 구간 모델: pyannote segmentation-3.0 변환본 (MIT) — sherpa-onnx GitHub 릴리스에서 다운로드
- 목소리 임베딩 모델: 3D-Speaker ERes2Net base (Apache-2.0) — 같은 릴리스
- 확인·설치 날짜: 2026-12-31, sherpa-onnx 2.0.4
- 이 파일은 원문 복제가 아니라 우리 환경 적용 절차다.

## 왜 이걸 골랐나 (후보 비교, 2026-12-31)
| 후보 | 토큰 | 라이선스 | CPU | 비고 |
|---|---|---|---|---|
| **sherpa-onnx** | 불필요 | Apache-2.0/MIT | 빠름(RTF 약 0.1~0.25) | 구간+임베딩+클러스터링 완성형, 모델 약 44MB |
| pyannote community-1 | HF 토큰+동의 필요 | CC-BY-4.0 | 느림 | 정확도 최고 수준이나 토큰 규칙에 걸림 |
| whisperX diarize | HF 토큰 필요 | BSD 등 | 느림 | 내부가 pyannote라 같은 문제 |
| Resemblyzer | 불필요 | Apache-2.0 | 빠름 | 임베딩만, 구간·클러스터링 직접 구현, 2023년 이후 방치, 영어 위주 |
| SpeechBrain ECAPA | 불필요(공개 모델) | Apache-2.0 | 중간 | 임베딩만, 파이프라인 직접 조립 필요 |

skills.sh의 "speaker diarization" 스킬 후보들은 설치 1~2회로 기준 미달이라 설치하지 않았다.

## 설치 상태 (완료)
- venv: `~/workspace/tools/sherpa-venv` (sherpa-onnx 2.0.4, soundfile)
- 모델·스크립트: `~/workspace/tools/sherpa-models/`
  - `sherpa-onnx-pyannote-segmentation-3-0/model.onnx` (5.8MB)
  - `3dspeaker_speech_eres2net_base_sv_zh-cn_3dspeaker_16k.onnx` (38MB)
  - `diarize.py` (우리 스크립트)
- 시험: 공개 샘플 `0-four-speakers-zh.wav` 56.9초, 화자 4명 정확히 분리, 처리 13.4초 (RTF 0.24, 스레드 2개)

## 사용법
```bash
# 1) 16kHz 모노 WAV로 변환
ffmpeg -i 통화녹음.m4a -ar 16000 -ac 1 통화.wav
# 2) 화자 분리 (통화는 2명 고정)
~/workspace/tools/sherpa-venv/bin/python ~/workspace/tools/sherpa-models/diarize.py 통화.wav --speakers 2 --rttm 통화.rttm
```
출력: `시작 --> 끝  speaker_00/01` 구간 목록 + RTTM 파일.

## 2명 통화 설정
- `--speakers 2` 고정 (수 모르면 threshold 방식은 과분리 위험).
- `min_duration_on=0.3` (0.3초 미만 조각 제거), `min_duration_off=0.5` (0.5초 이내 간격 병합) — 스크립트 기본값.
- 남녀 목소리처럼 음높이가 다르면 정확도가 높다. 비슷한 목소리·겹쳐 말하기·웃음·짧은 맞장구는 오분류 가능.
- speaker_00/01이 누구인지는 파일마다 다를 수 있다. 첫 발화나 전사 내용으로 매핑하고, 매핑을 기록에 남기지 않는다(개인정보 규칙).

## 전사와 결합
1. whisperX로 전사해 단어·문장 타임스탬프를 얻는다 (my-tools.md 참조).
2. 각 문장의 중간 시점이 속한 화자 구간을 찾아 화자 라벨을 붙인다.
3. 구간 경계에 걸친 문장은 시작 시점 기준으로 배정하고, 겹침 구간은 불확실 표시.
4. 분석이 끝난 전사본은 삭제한다 (개인정보 규칙).

## 한계
- 한국어 전용 모델이 아니다. 구간 모델은 언어 무관, 임베딩은 중국어 데이터 학습이라 한국어 통화 정확도는 실측 전 미확인.
- 전화 음질(좁은 대역, 압축), 배경 소음, 동시 발화에서 오류 증가.
- 화자 라벨은 익명 번호일 뿐 신원 확인이 아니다. 목소리 지문을 저장·비교해 사람을 식별하는 용도로 쓰지 않는다.
- 정확도가 부족하면 대안은 pyannote community-1이며 HF 토큰 발급이 필요하므로 수용님 승인 후 진행.

## 재설치 (필요 시)
```bash
python3 -m venv ~/workspace/tools/sherpa-venv
~/workspace/tools/sherpa-venv/bin/pip install sherpa-onnx soundfile
# 모델은 github.com/k2-fsa/sherpa-onnx/releases 의 speaker-segmentation-models / speaker-recongition-models 태그에서 다운로드 (토큰 불필요)
```

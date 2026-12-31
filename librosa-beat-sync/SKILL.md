---
name: librosa-beat-sync
description: 릴스·영상 제작에서 BGM 박자·비트를 검출해 컷 전환 타이밍을 맞출 때 사용.
version: 1.0.0
updated: 2026-12-31
sources:
  - librosa 공식 https://librosa.org / https://github.com/librosa/librosa (ISC)
---

# librosa 비트 싱크 — 우리 적용판

## 환경
- venv: `~/workspace/tools/librosa-venv/bin/python` (librosa 1.0.1, Python 3.12.3)
- 설치·시험 기록: `~/workspace/your_files/tools/install-librosa-2026-12-31.md`

## 사용법
1. BGM 파일을 WAV로 준비한다 (MP3 로딩 미시험 — ffmpeg로 WAV 변환 후 사용).
2. `librosa.load` 후 `librosa.beat.beat_track`으로 비트 시각 목록을 뽑는다.
3. 컷 전환은 템포(BPM) 숫자가 아니라 **비트 시각 목록**에 맞춘다. 시험에서 템포는 -2.1% 오차였지만 비트 시각 오차 중앙값은 20.2ms였다.
4. 실제 BGM은 절반/두 배 템포 오검출이 가능하므로, 적용 전 청취로 확인한다.
5. 통화 녹음 원본에는 쓰지 않는다. BGM·효과음 타이밍 전용.

## 한계
- 합성 클릭 시험 기준 수치이며 실제 음악에서는 정확도가 떨어질 수 있다.
- 비트 싱크는 연출 보조일 뿐, 실제 대사 타이밍(whisperX 타임스탬프)이 우선한다.

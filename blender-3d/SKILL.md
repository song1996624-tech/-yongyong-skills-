---
name: blender-3d
description: Blender로 3D 정지 컷·소품·썸네일을 렌더할 때 사용. 이 VM에서는 CPU 렌더 한계를 먼저 확인한다.
version: 1.0.0
updated: 2026-12-31
sources:
  - Blender 공식 https://www.blender.org (GPL)
---

# Blender 3D — 우리 적용판

## 환경
- Blender 5.3.1 포터블: `~/workspace/tools/blender/blender` (약 1.7GB)
- 설치·시험 기록: `~/workspace/your_files/tools/install-blender-2026-12-31.md`

## 쓸 곳 / 안 쓸 곳
- 쓸 곳: 정지 3D 컷, 소품·썸네일, 곰 사무실 소품 시안 같은 한 장 렌더.
- 안 쓸 곳: 릴스 영상 애니메이션 렌더. Cycles CPU로 단순 장면 640×480 한 장에 약 22초라 영상은 비실용적이다. Eevee/Workbench는 Vulkan·libEGL 문제로 현재 동작하지 않는다.
- 영상 본작업은 기존 2D 파이프라인(hyperframes/FFmpeg/Remotion)이 맞다.

## 규칙
- 헤드리스 렌더 전 해상도·샘플 수를 낮게 잡아 시험 렌더부터 한다.
- 확정 화면(곰 사무실 등)을 Blender 결과물로 바꾸는 것은 미리보기 승인 후에만 한다.
- 렌더 시간·설정을 결과와 함께 기록한다.

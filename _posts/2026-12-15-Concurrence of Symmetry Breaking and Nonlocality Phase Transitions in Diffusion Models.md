---
title: 'Concurrence of Symmetry Breaking and Nonlocality Phase Transitions in Diffusion Models'
description: Diffusion Model의 생성 과정에서 의미적 구조가 결정되는 시점(Symmetry Breaking)과 전역적 정보가 중요해지는 시점(Nonlocality Phase Transition)이 거의 일치함을 실험적으로 밝힌 논문.
date: 2026-12-15
tags: [Diffusion, Diffusion Theory]
venue: NeurIPS 2026 (Poster)
authors: Yifan F. Zhang et al.
---

## Motivation 
이 논문의 저자는 Diffusion Model이 이미지를 생성할 때 여러 요인들이 있고 그 요인들이 겹치는 특정 t가 존재한다고 주장한다. 
대표적인 예시로 Conditioning이 있고 CNN같은 경우를 생각해보면 이미지의 local한 지점을 얼마나 볼지를 결정하는 파라미터들이 있다.
스케쥴러나 디노이징 솔버 등 추가적으로도 있다.

논문의 저자는 통계학을 전공한 사람으로 이미지 생성과정을 Symmetry Breaking(대칭성 깨짐), Phase Transition(상 전이) 라는 관점으로 본다.


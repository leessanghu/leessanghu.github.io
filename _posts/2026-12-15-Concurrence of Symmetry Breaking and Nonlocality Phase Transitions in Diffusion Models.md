---
title: 'Concurrence of Symmetry Breaking and Nonlocality Phase Transitions in Diffusion Models'
description: Diffusion Model의 생성 과정에서 의미적 구조가 결정되는 시점(Symmetry Breaking)과 전역적 정보가 중요해지는 시점(Nonlocality Phase Transition)이 거의 일치함을 실험적으로 밝힌 논문.
date: 2026-12-15
tags: [CV]
keywords: [Diffusion, Diffusion Theory]
venue: NeurIPS 2026 (Poster)
authors: Yifan F. Zhang et al.
---

## Motivation 
이 논문의 저자는 Diffusion Model이 이미지를 생성할 때 여러 요인들이 있고 그 요인들이 겹치는 특정 t가 존재한다고 주장한다. 
대표적인 예시로 Conditioning이 있고 CNN같은 경우를 생각해보면 이미지의 local한 지점을 얼마나 볼지를 결정하는 파라미터들이 있다.
스케쥴러나 디노이징 솔버 등 추가적으로도 있다.

논문의 저자는 통계학을 전공한 사람으로 이미지 생성과정을 Symmetry Breaking(대칭성 깨짐), Phase Transition(상 전이) 라는 관점으로 본다.

Symmetry Breaking은 일반적으로 시스템이 실제로 선택한 상태는 그 대칭성을 유지하지 않는 현상이다. 
Phase Transition은 온도, 압력과 같은 외부 조건이 특정 임계점을 통과할 때, 시스템의 거시적인 성질이 질적으로 변화하는 현상이다.

이러한 개념들을 diffusion모델로 접목 시켰는데 Symmetry Breaking은 여러 의미적 산태가 가능한 상황에서 특정 의미적 클래스나 구조가 선택되는 과정이라고 말하고
Phase Transition은 노이즈 레벨을 경계로 Denoising dynamic의 성질이 질적으로 변화하는 현상이라고 말한다.

즉 이 논문은 Denoising 과정을 단순히 노이즈 제거만으로 보지않고 상전이(phase transition)이 발생하고 의미적 구조가 결정되는 과정(symmetry breaking)이라 말한다.

그리고 논문 저자는 이전 논문들이 이런 디노이징 과정에서 공간적 정보가 언제 중요한지 고려하지않는다고 주장한다.
기존 모델들은 모든 timestep에서 global attention을 사용하지만 실제로 local한 정보만으로 가능한지, 언제 global한 정보가 필요한지 규명한 바가 없는 것이 가장 큰 Motivation이다.

## Methodology

사실 이 논문의 방법론은 아주 간단하게 이뤄진다
1. Local Denoiser 구성
   - 기존 pretrained model에 attention mask를 적용
   - 반경 r을 조절하여 참조 가능한 공간적 정보의 범위 제한

2. Score Gap 정의
   - 우리가 알고 있는 Conditional Gap
   - 그리고 앞에서 정의한 local denoiser가지고 global/local score gap
   - 두 Gap을 통해 Conditioning과 Nonlocality의 시간적 중요도를 측정함


## Experiment

총 4개의 실험이 진행됐다. 

1. Instantaneous Score Gap
   - Conditioning이 중요해지는 시점과 global 정보가 중요해지는 시점이 유사한지 확인하고자 함
   <img width="1000" height="515" alt="image" src="https://github.com/user-attachments/assets/0117399e-69db-46f8-9828-c33eda7c8817" />

   - 각 timestep에서의 score gap을 확인
   - 동일한 noise latent에서 conditioning 유무에 따른 score 차이
   - 동일한 noise latent와 conditioning에서 attention 반경에 따른 socre차이
   - 위쪽 그래프는 conditioning gap, 아래 그래프는 locality gap

> Conditioning Gap과 Locality Gap이 크게 나타나는 시간 구간이 유사함
> 즉 각 정보에 민감하게 반응하는 시점이 비슷함



2. Integrated Probe: Forward-Backward Error Correction                    
  - 앞선 실험에서 condtioning과 global 정보에 모델이 민감하게 반응하는 시점이 유사하다는 것 확인
  - 하지만 위에 실험만으론 실제 생성 결과에 얼마나 영향 미치는지 알 수 없음
  - 그래서 노이즈 수준과 attention 반경에 따라 기존 이미지의 의미적 정보가 얼마나 잘 복원되는지 확인하고자 함

<img width="1000" height="439" alt="image" src="https://github.com/user-attachments/assets/f499db7c-ee57-405f-b54e-3153b007f0d5" />

   - 깨끗한 이미지의 특정 t까지의 노이즈 추가
   - Global/local denoiser 이용해 디노이징 진행
   - 최종 복원된 이미지의 class가 유지되는지 확인

| Model  | Attention Radius | 오분류율 급증 구간 |
|--------|------------------|-------------------|
| DiT-XL | r=1              | 0.1~0.2           |
| DiT-XL | Global           | 0.4~0.6           |
| SD3    | r=2              | 0.25~0.4          |
| SD3    | Global           | 0.65~0.8          |

  - 특정 Noise Level을 넘어가면 오분류율이 급격하게 증가함.
  - \(r\)이 커질수록 오분류율이 급증하는 시점이 오른쪽으로 이동함.
  - \(r\)이 커질수록, 즉 global한 정보 많이 활용할수록 높은 노이즈 레벨에서도 기존 class 잘 복원


3. Integrated probe: windowed conditioning
   - 실제 Sampling Trajectory에서 어느 구간에 Conditioning이 필요한지 확인하고자 함.
  
   <img width="1273" height="711" alt="image" src="https://github.com/user-attachments/assets/651ba9cb-bd6f-4f4d-9c52-566811520b5f" />

  - Window 크기를 0.1로 줄이고 위치를 변경하면서 Classifier Error와 FID를 측정함.
  - DiT-XL에서는 [0.4, 0.5]에서 Classifier Error와 FID가 가장 낮게 나타남.


4. Integrated Probe: Windowed Local/Global Denoising
  - 실제 Sampling Trajectory에서 어느 구간에 Global Information이 필요한지 확인하고, 3.4에서 확인한 Conditioning의 Critical Window와 비교하고자 함.
<img width="1299" height="635" alt="image" src="https://github.com/user-attachments/assets/aafd754e-86f4-4d2e-aa41-bb1a28b93683" />

  - Always Global과 Always Local Denoiser의 생성 결과를 비교함.
  - [0.2, 0.7] 내부에서 Global Denoiser를 사용한 경우와 외부에서 사용한 경우를 비교함.
  - Conditioning의 영향도 확인하기 위해 Window 외부의 Local Denoiser를 Conditional / Unconditional로 변경하여 비교함.
  - 이후 Window 크기를 0.4로 설정하고 위치를 변경하면서 Classifier Error와 FID를 측정함. 이때 Window 내부는 Global Conditional, 외부는 Local Unconditional Denoiser를 사용함.

## Experimental Result

<img width="764" height="499" alt="image" src="https://github.com/user-attachments/assets/cfb9bb41-8e9e-4afc-aba8-c9c19e9f209f" />

- DiT - XL 기준으로 봤을 때 Symmetry Breaking과 Nonlocality의 Critical Window가 유사하게 나타남을 실험적으로 확인함.
> 3.3을 이용해 기존 의미적 정보가 손실되기 시작하는 시점을 확인
> 3.4를 이용해 Conditioning을 어느 구간에 제공했을 때 실제 성능이 가장 좋은지 확인
> 3.5를 이용해 Global 정보를 어느 구간에 제공했을 때 실제 성능이 가장 좋은지 확인
> 의미적 정보가 손실되어 추가적인 정보가 필요할 것으로 예상되는 구간과 실제 Conditioning 및 Global Information을 제공했을 때 성능이 가장 좋은 구간이 유사하게 나타남

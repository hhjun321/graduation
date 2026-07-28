# published 논문 모음

## 1. 객체탐지 모델기반 장비 결함검출 방법에 대한 연구
D:\project\graduation\article\articles\1.객체탐지 모델기반 장비 결함검출 방법에 대한 연구.md
Ho-Jun Han and Il-Young Moon. "Research on Object Detection Model-Based Equipment Defect Detection Method" Journal of Advanced Navigation Technology 29, no.6 (2025) : 859-866.doi: 10.12673/jant.2025.29.6.859

## 2. 결함검출 모델 성능 개선을 위한 결함데이터 증강 방법에 대한 연구
D:\project\graduation\article\articles\2.결함검출 모델 성능 개선을 위한 결함데이터 증강 방법에 대한 연구.md
Ho-Jun Han and Il-Young Moon. "A Study on Defect Data Augmentation Methods to Improve Defect Detection Model Performance" Journal of Advanced Navigation Technology 30, no.1 (2026) : 54-60.

## 3. AROMA: Adaptive ROI-based Morphology-Aware
D:\project\graduation\article\articles\3.AROMA.md
HO-JUN, Han; IL-YOUNG, Moon. AROMA: Adaptive ROI-based Morphology-Aware. Applied Sciences

## 4. CASDA: Enhancing Steel Defect Detection Through Context-Aware Data Augmentation Framework
D:\project\graduation\article\articles\4.CASDA.md
HO-JUN, Han; IL-YOUNG, Moon. CASDA: Enhancing Steel Defect Detection Through Context-Aware Data Augmentation Framework. Applied Sciences, 2026, 16.12: 6137.

# 논문 서사
## related work
augmentataion dataset 을 추가하기 위한 기존 방식.

### 1. 기존 roi -> copy-paste
참조논문 : 1. 객체탐지 모델기반 장비 결함검출 방법에 대한 연구

### 2. 주변부 pixel 으로 유사 roi search -> copy-paste
참조논문 : 2. 결함검출 모델 성능 개선을 위한 결함데이터 증강 방법에 대한 연구

### 3. 다중 도메인의 defect_type, background_type 고려하여 roi search -> copy-paste
참조논문 : 3. AROMA: Adaptive ROI-based Morphology-Aware

### 4. 특정 도메인의 defect_type, background_type 고려하여 prompt generate -> controlnet -> new image -> copy-paste 
참조논문 : 4. CASDA: Enhancing Steel Defect Detection Through Context-Aware Data Augmentation Framework

## 한계점.
본 연구는 background 의 surface texture 의 특징을 기반으로 한 roi 영역 후보군의 추출이 중점이다. 하지만 이러한 방법은 다양한 제조현장의 결함 방식을 모두 설명하지 못한다.

### surface 관점
- controlnet 을 통한 결함 이미지 생성 시, 다양한 roi 사이즈에 대한 대응도 가능해야 한다. 결함의 사이즈는 다양하다. 현재 학습을 통한 생성 이미지의 사이즈는 fix 되어있어서 제한적이다. 이 한계도 극복해야 한다.

### surface 에서 확장의 관점
- 예를들어 실제 결함이 있는 위치가 roi 인 셋의 경우, 기존 surface texture 를 수행하기 전에 object detection 먼저 수행하여 roi 범위를 한정하고 수행해야 한다.

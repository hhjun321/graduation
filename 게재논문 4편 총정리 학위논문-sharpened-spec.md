# 게재논문 4편 총정리 학위논문 — 명세서

**명확성**: 76/100 (6라운드)
**작성일**: 2026-07-28

---

## 한 줄 요약
게재된 4편의 논문(객체탐지 기반 결함검출 → 결함데이터 증강 → AROMA → CASDA)을 순서대로 배치해 총정리하는 학위논문을 작성한다.

## 대상 (Who)
논문 작성자 본인. 제출 대상은 심사위원회.
(미확인 항목: 소속 프로그램/지도교수/제출 기한)

## 배경 (Why)
4편 논문이 "background surface texture 기반 roi 후보군 추출"이라는 한 문제를, 이전 방법의 한계를 순차적으로 극복하며 발전시킨 서사를 이루고 있음:
1. 기존 roi → copy-paste
2. 주변부 pixel 유사 roi search → copy-paste
3. 다중 도메인(defect_type, background_type) 고려 roi search → copy-paste
4. 특정 도메인 고려 prompt generate → controlnet → new image → copy-paste (CASDA)

이 발전 서사를 하나의 학위논문으로 통합·총정리할 필요가 있음.

## 결과물 (What)
`D:\project\graduation\article\articles\` 경로의 4개 논문 파일 내용을 순서대로 배치·재구성한, 심사위원회 제출용 학위논문.
- `1.객체탐지 모델기반 장비 결함검출 방법에 대한 연구.md`
- `2.결함검출 모델 성능 개선을 위한 결함데이터 증강 방법에 대한 연구.md`
- `3.AROMA.md`
- `4.CASDA.md`

related work 챕터에 위 4편의 순차 발전 서사 포함.
(미확인 항목: 서론/결론 등 부가 챕터 구성, 총 분량)

## 범위 (Scope)
**포함**:
- 4편 논문(1→2→3→4)을 순서대로 배치·재구성
- related work 챕터의 발전 서사 정리

**제외**:
- future work 챕터 (CASDA 한계점 2가지 — 가변 ROI 사이즈 대응, 결함위치 roi 케이스의 object detection 선행) — 이번 범위에서 배제, 별도 작업으로 분리
- 추가 실험 수행 — 서술/재구성만 수행, 신규 실험 없음

## 성공 기준 (Measure)
심사위원회 제출본 완성. 학교 지정 포맷 규정 없음(사용자 확인).
(미확인 항목: 필수 챕터 체크리스트, 지도교수 사전 검토 통과 여부 등 세부 완성 기준)

## 리스크 (Risk)
추가 실험 없이 서술/재구성만으로 심사 통과 가능한가 — 사용자는 선행 학위논문 사례로 통과 가능하다고 판단함.
(미확인 항목: 구체적 선행 사례명, 심사위원 반박 시 대안(plan B))

---

## 원본 아이디어

```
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
```

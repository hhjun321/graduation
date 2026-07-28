# 학위논문 초안 — 게재논문 4편 총정리

> future work 챕터는 이번 초안 범위에서 제외 (사용자 지시).

---

## 국문 초록

제조 현장의 품질보증은 제품 신뢰성 확보와 경제적 손실 방지의 핵심 요소이며, 딥러닝 기반 자동 외관 검사(Automated Visual Inspection, AVI)의 도입으로 검사 효율성과 정확도가 크게 향상되어 왔다. 그러나 실제 산업 환경에서는 결함 발생률 자체가 낮아 결함 샘플이 근본적으로 희소하고, 정상/결함 클래스 간 데이터 불균형이 심각하여 모델이 소수 결함 클래스에 과소적합되는 문제가 반복적으로 발생한다. 본 학위논문은 이러한 데이터 희소성·불균형 문제를 데이터 증강으로 해결하고자 저자가 수행한 4편의 게재 논문을 하나의 연구 궤적으로 통합한다. 각 연구는 "결함 후보 영역(ROI)을 어떻게 찾고, 무엇을 그 자리에 배치할 것인가"라는 단일한 문제의식 위에서 이전 단계의 결과물을 이어받아 좁히거나 확장하는 방식으로 발전하였다: (1) 생성모델(GAN/Diffusion) 기반 결함 patch 증강, (2) 배경 밝기 유사도 기반 ROI 탐색의 도입, (3) 다중 산업 데이터셋에 재설계 없이 일반화되는 데이터 기반 ROI 자동화(AROMA), (4) 이를 강철 표면이라는 특정 도메인에 특화시키고 ControlNet 기반 생성으로 결함 자체까지 새로 합성한 context-aware 프레임워크(CASDA). 각 장은 방법론·실험 결과와 함께 다음 장으로 이어지는 한계를 명시하여, 네 편의 연구가 우연한 나열이 아니라 하나의 연속된 발전 과정임을 보인다.

**주요어**: 결함 검출, 데이터 증강, 관심 영역(ROI), ControlNet, Context-Aware Synthesis, 클래스 불균형

## Abstract

Quality assurance in manufacturing is central to product reliability and cost control, and deep learning–based Automated Visual Inspection (AVI) has substantially improved inspection efficiency and accuracy. However, real industrial settings suffer from intrinsic defect rarity and severe class imbalance, causing detection models to underfit minority defect classes. This dissertation integrates four published papers authored by the candidate into a single research trajectory addressing this data-scarcity problem through defect data augmentation. Each study builds on the prior one's output around a single question — where to place a candidate defect region (ROI) and what to place there: (1) GAN/Diffusion-based defect-patch augmentation, (2) introduction of background-brightness-similarity-based ROI search, (3) data-driven automation of ROI compatibility that generalizes across industrial datasets without per-domain re-engineering (AROMA), and (4) specialization of that automated framework to the steel-surface domain combined with ControlNet-based generative synthesis of the defect content itself (CASDA). Each chapter reports its methodology and results together with the specific limitation carried forward into the next, showing that the four studies form one continuous progression rather than an incidental list.

**Keywords**: Defect Detection, Data Augmentation, Region of Interest (ROI), ControlNet, Context-Aware Synthesis, Class Imbalance

---

## 목차

- 국문 초록 / Abstract
- 제1장 서론 (1.1 연구 배경, 1.2 연구의 발전 서사, 1.3 논문 구성, 1.4 연구의 기여)
- 제2장 객체탐지 모델기반 장비 결함검출 방법에 대한 연구
- 제3장 결함검출 모델 성능 개선을 위한 결함데이터 증강 방법에 대한 연구
- 제4장 AROMA: Adaptive ROI-based Morphology-Aware Augmentation
- 제5장 CASDA: Context-Aware Steel Defect Augmentation
- 제6장 결론

(각 장은 개요·방법론·실험 결과·한계 및 다음 단계로의 연결·참고문헌 순으로 구성)

---

## 제1장 서론

### 1.1 연구 배경

품질보증은 장비의 원활한 작동을 보장하는 핵심 요소이며, 결함을 조기에 발견하지 못하면 장비 수명 저하와 불량 제품 생산으로 이어져 제조 공정 전반의 경제적 손실을 초래한다. 과거에는 작업자의 육안 검사에 의존했으나, 이는 작업자 상태에 따른 판단 편차와 대량 생산 환경에서의 확장성 부족이라는 한계를 지닌다. 이를 극복하기 위해 딥러닝 기반 자동 외관 검사(Automated Visual Inspection, AVI)가 PCB, 철강, 섬유, 세라믹 등 다양한 산업 분야에 빠르게 도입되고 있으며, 결함 검출 시장은 지속적인 성장세를 보이고 있다.

그러나 딥러닝 기반 결함 검출 모델은 대규모·고품질 학습 데이터에 크게 의존한다. 제조 공정 특성상 불량 발생률이 낮아 결함 데이터 수집 자체가 제한적이며, 이로 인해 정상/결함 클래스 간 심각한 불균형이 발생해 모델이 정상 데이터에 과적합되고 다양한 결함 유형을 충분히 일반화하지 못하는 문제가 반복적으로 관측된다. 전통적인 기하학적·색상 기반 데이터 증강은 기존 이미지의 단순 변형에 그쳐 결함의 구조적 특성이나 배경과의 맥락적 관계를 반영하지 못한다는 한계가 있다.

본 학위논문은 이러한 데이터 희소성·불균형 문제를 데이터 증강을 통해 해결하고자 저자가 수행한 4편의 게재 논문을 하나의 서사로 통합한다. 네 편의 연구는 모두 "데이터 증강을 통한 결함 검출 성능 개선"이라는 단일한 문제의식 위에서, ROI(Region of Interest) 후보군을 추출하고 결함 이미지를 배치·합성하는 방식을 순차적으로 정교화해 온 발전 과정을 이룬다.

### 1.2 연구의 발전 서사

| 단계 | 논문 | 핵심 방식 |
| --- | --- | --- |
| 1 | 객체탐지 모델기반 장비 결함검출 방법에 대한 연구 | YOLOv8 기반 객체탐지 + GAN/Diffusion 생성모델을 이용한 결함 patch 증강 (기존 ROI → copy-paste) |
| 2 | 결함검출 모델 성능 개선을 위한 결함데이터 증강 방법에 대한 연구 | 주변부 pixel 유사도 기반 ROI search → copy-paste |
| 3 | AROMA: Adaptive ROI-based Morphology-Aware Augmentation | 다중 도메인의 defect_type/background_type을 데이터 기반으로 고려한 ROI search → copy-paste |
| 4 | CASDA: Context-Aware Steel Defect Augmentation | 특정 도메인의 defect_type/background_type 고려 prompt 생성 → ControlNet → 신규 이미지 생성 → copy-paste |

각 단계는 이전 단계의 한계를 다음 지점에서 극복한다:

- 1번 논문: 생성모델(GAN/Diffusion)로 결함 patch 자체를 증강하지만, 증강된 결함을 원본 이미지의 동일 위치에 그대로 재배치 — 배경과의 호환성(어느 위치에 배치할지)은 고려하지 않음
- 2번 논문: 1번의 "위치 무관 재배치" 한계를 넘어, 결함 주변 배경과의 통계적 유사도(밝기)를 슬라이딩 윈도우로 탐색해 배치 위치(ROI) 자체를 선정하고 합성 이질감을 줄임
- 3번 논문(AROMA): 2번 방식의 수작업 규칙 의존성을 데이터 기반 호환성 게이트로 대체하여, 여러 산업 데이터셋에 재설계 없이 일반화되는 자동화된 ROI 검출·copy-paste 프레임워크를 확립함
- 4번 논문(CASDA): 자동화된 ROI 검출 방식을 강철 표면(Severstal)이라는 특정 도메인에 특화시키고, 여기에 ControlNet 기반 생성모델을 결합하여 결함 자체를 새로 합성함으로써, 실제 patch를 그대로 재사용하는 copy-paste의 다양성 한계를 넘어섬

### 1.3 논문 구성

본 논문은 제2장에서 객체탐지 기반 결함검출 연구(YOLOv8 + GAN/Diffusion 증강), 제3장에서 결함데이터 증강 연구(ControlNet + 유효영역 ROI + Poisson blending), 제4장에서 AROMA(데이터 기반 defect–background 호환성 모델), 제5장에서 CASDA(ControlNet 기반 context-aware 합성 프레임워크)를 순서대로 다룬다.

### 1.4 연구의 기여

본 논문의 학술적 기여는 개별 논문의 성과를 합산한 것이 아니라, 네 편의 연구가 하나의 축을 따라 일관되게 발전했다는 점 자체에 있다. 구체적인 기여는 다음과 같다.

1. **ROI 문제의 명시적 분리**: "무엇을 생성할 것인가(결함 patch)"와 "어디에 배치할 것인가(ROI)"라는 두 하위 문제를 분리하여, 1번 논문의 결함 생성 중심 접근에서 2번 논문의 배치 위치 탐색으로 문제의식이 확장되는 과정을 보인다.
2. **수작업 의존성의 데이터 기반 대체**: 2번 논문의 휴리스틱(밝기 유사도) 기반 ROI 탐색을, AROMA(3번)에서 patch-level 공존 통계로부터 자동 도출되는 호환성 게이트로 일반화하여, 데이터셋마다 규칙을 재설계할 필요를 제거하였다.
3. **일반화에서 특화로의 전환과 생성적 확장**: AROMA가 확보한 다중 도메인 일반화 프레임워크를 CASDA(4번)에서 강철 표면이라는 단일 도메인에 특화시키고, ControlNet 기반 생성모델을 결합하여 결함 patch의 재사용을 넘어 결함 내용 자체를 새로 합성하는 단계로 발전시켰다.
4. **일관된 실증 검증**: 각 연구는 산업 표면 결함 데이터셋(KolektorSDD, Severstal, AITeX, MTD, MVTec, PKU-HRI PCB)에서 mIoU·mAP·Dice 등 정량 지표로 데이터 증강의 효과와 한계(아키텍처 의존성, 배경 균질성에 따른 효과 소멸 등)를 함께 보고하여, 제안 기법의 적용 조건을 실증적으로 규명하였다.

---

## 제2장: 객체탐지 모델기반 장비 결함검출 방법에 대한 연구

### 2.1 개요

본 장은 PCB(인쇄회로기판) 제조 공정에서 발생하는 6가지 결함(open, short, mouse bite, spur, pinhole/missing hole, spurious copper)을 YOLOv8 기반 객체탐지 모델로 자동 검출하는 연구를 다룬다. PKU-HRI PCB_DATASET(총 693장)을 사용하며, 학습 데이터 부족 문제를 GAN과 Diffusion 두 가지 생성모델 기반 증강으로 보완한다.

### 2.2 방법론

1. **데이터셋 준비**: 원본 이미지를 결함 카테고리별(missing_hole, mouse_bite, open_circuit, short, spur, spurious_copper)로 분리하여 생성모델이 유형별 결함 특징을 명확히 학습하도록 구성
2. **GAN 기반 증강**: 생성자–판별자 적대적 학습으로 기존 데이터셋에 없는 결함 이미지를 생성, 결함 라벨 정보에 맞춰 동일 원본 이미지 내 위치에 재배치
3. **Diffusion 기반 증강**: 순방향(노이즈 추가)–역방향(노이즈 제거) 과정으로 결함의 미세한 구조적 특징까지 정교하게 복원해 신규 결함 이미지 생성
4. **데이터 통합**: 원본 693장 + 증강 이미지를 합쳐 총 972장 구성(클래스별 약 115장 → 최대 144장), 학습:검증 90:10으로 분할
5. **검출 모델**: YOLOv8s, YOLOv8m 두 모델로 Basic(원본만)/GAN 증강/Diffusion 증강 3개 조건을 비교

### 2.3 실험 결과

- **모델 크기 효과**: Basic 조건에서 YOLOv8m(Precision 0.96, Recall 0.96, mAP50 0.97, mAP50-95 0.54)이 YOLOv8s 대비 전 지표 우수 — 파라미터 수 증가에 따른 복잡 특징 학습 능력 향상
- **증강 기법 비교**: Diffusion 증강 모델이 YOLOv8s·YOLOv8m 모두에서 GAN 대비 높은 mAP50-95(0.51/0.53 vs 0.49/0.52) 기록
- **과적합 분석**: Box Loss 기준 Train–Test Gap은 Basic_s 0.02(최소 과적합) < Gan_s 0.52 ≈ Diffusion_s 0.53 — 검출 지표상 Diffusion이 우수하지만, 일반화 안정성은 GAN이 더 신뢰할 만함
- 결론적으로 성능(mAP)과 일반화 안정성(과적합) 사이에 트레이드오프가 존재하며, 실서비스 적용 시에는 GAN 증강 모델이 더 안정적인 선택지로 제시됨

### 2.4 한계 및 다음 단계로의 연결

본 연구는 증강된 결함 이미지를 원본과 "동일한 위치"에 그대로 재배치하는 방식을 사용해, 결함이 배치될 배경과의 통계적·형태적 호환성은 고려하지 않는다. 즉 결함 patch 자체의 다양성은 확보했지만 "어디에 배치할 것인가"라는 ROI(관심영역) 선정 문제는 다루지 않았다. 이 한계는 제3장(결함데이터 증강 연구)에서 배경 밝기 유사도 기반 ROI 탐색으로 처음 다뤄지기 시작한다.

### 2.5 참고문헌

[1] 한국PCB&반도체패키징산업협회(KPCA), 세부제조공정 (KPCA 자료), Seoul, South Korea, Available: <https://www.kpca.or.kr/file/cont2_t6>
[2] IPC, Acceptability of Printed Boards (IPC-A-600G), Bannockburn, IL, USA, 2004.
[3] L. Liu, W. Ouyang, X. Wang, P. Fieguth, J. Chen, X. Liu, M. Pietikäinen, "Deep learning for generic object detection: A survey", International Journal of Computer Vision, Vol. 128, No. 2, pp. 261-318, 2020. DOI: 10.1007/s11263-019-01247-4
[4] S. Ren, K. He, R. Girshick, J. Sun, "Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks", in Advances in Neural Information Processing Systems (NIPS), Montreal: Canada, pp. 91-99, 2015. DOI: 10.1109/TPAMI.2016.2577031
[5] J. Redmon, S. Divvala, R. Girshick, A. Farhadi, "You Only Look Once: Unified, Real-Time Object Detection", in Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR), Las Vegas: NV, pp. 779-788, 2016. DOI: 10.1109/CVPR.2016.91
[6] C. Shorten, M. Khoshgoftaar, "A survey on image data augmentation for deep learning", Journal of Big Data, Vol. 6, No. 1, pp. 60, 2019. DOI: 10.1186/s40537-019-0197-0
[7] I. Goodfellow, J. Pouget-Abadie, M. Mirza, B. Xu, D. Warde-Farley, S. Ozair, A. Courvile, Y. Bengio, "Generative Adversarial Networks", in Advances in Neural Information Processing Systems (NIPS), Montreal: Canada, pp. 2672-2680, 2014. DOI: 10.1145/3422622
[8] M. Frid-Adar, O. Raviv, A. Amitai, I. Dar, H. Greenspan, "Synthetic Data Augmentation using GAN for improved medical image analysis", IEEE Transactions on Medical Imaging, Vol. 37, No. 10, pp. 2320-2331, 2018. DOI: 10.1109/ISBI.2018.8363576
[9] J. Ho, A. Jain, P. Abbeel, "Denoising Diffusion Probabilistic Models", in Advances in Neural Information Processing Systems (NIPS), Vancouver: Canada, pp. 6840-6851, 2020. DOI: 10.48550/arXiv.2006.11239
[10] J. H. Yoon and C. H. Kim, "Conditional Diffusion Model based Data Augmentation Method for Efficient Classification in Class Imbalance Dataset", Journal of the Korea Institute of Information Technology, Vol. 22, No. 4, pp. 11-18, 2024. DOI: 10.14801/jkiit.2024.22.4.79

---

## 제3장: 결함검출 모델 성능 개선을 위한 결함데이터 증강 방법에 대한 연구

### 3.1 개요

본 장은 ControlNet 기반 생성 모델, 유효영역(ROI) 추출, Poisson blending을 결합한 데이터 증강 기법을 다룬다. KolektorSDD 데이터셋(전기 정류기 표면 결함, 총 399장 중 결함 52장)을 대상으로, 결함이 희소한 산업 환경에서 결함 검출 모델의 성능을 개선하는 것이 목표다.

### 3.2 방법론

1. **결함 패턴 생성**: Stable Diffusion v1.5 기반 ControlNet을 사용해 결함 마스크를 조건으로 결함 패치 이미지를 생성한다. 프롬프트는 "a surface defect on a metallic background"로 고정.
2. **유효영역(ROI) 추출**: 결함 주변 배경의 밝기 통계(μ_bg)를 계산하고, 정상 이미지에서 128×128 패치를 32픽셀 간격 슬라이딩 윈도우로 스캔하여 밝기가 가장 유사한 상위 k개 후보 중 하나를 무작위로 선택, 유효 ROI로 정의한다.
3. **Poisson blending**: 선택된 ROI에 생성 결함 이미지를 삽입할 때 경계 gradient를 유지하며 색상을 재구성해 단순 copy-paste 대비 경계 이질감을 제거한다.

데이터 분할은 8:2(학습:검증)로, 사전 실험(6:4, 7:3, 8:2 비교)에서 EfficientNet 기준 8:2 비율이 mIoU 0.2348로 가장 우수했기 때문에 채택했다.

### 3.3 실험 결과

- ResNet34: 원본 데이터만 사용 시 mIoU 0.5667 → 증강 비율 0.5 적용 시 mIoU 0.8919 (약 57.4% 향상), Dice 0.94에 근접
- EfficientNet: 증강 비율이 높아질수록(0.7에서 mIoU 0.686) 지속적으로 성능 향상, 원본 대비 약 10배 이상 개선
- 증강 비율이 과도(0.7)해지면 ResNet34는 오히려 소폭 성능 하락 — 증강 데이터 다양성이 일정 수준을 넘으면 원본 데이터 분포를 왜곡할 수 있음을 시사

### 3.4 한계 및 다음 단계로의 연결

ROI 추출이 결함 주변 픽셀의 평균 밝기 기반으로만 이뤄져, 실제 산업 이미지의 복잡한 배경 텍스처·결함의 구조적 특성을 충분히 반영하지 못하는 한계가 있다. 이 한계는 제4장(AROMA)에서 배경의 형태학적·통계적 특성을 다차원으로 프로파일링하는 방식으로 확장된다.

### 3.5 참고문헌

[1] Y. Torres, S. Nadeau, and K. Landau, "Classification and quantification of human error in manufacturing: A case study in complex manual assembly," Applied Sciences, Vol. 11, No. 2, Article No: 749, 2021. DOI: 10.3390/app11020749.
[2] Q. Luo, X. Fang, L. Liu, C. Yang, and Y. Sun, "Automated visual defect detection for flat steel surface: A survey," IEEE Transactions On Instrumentation And Measurement, Vol. 69, No. 3, pp. 626–644, Mar. 2020. DOI: 10.1109/TIM.2019.2963555.
[3] E. Cumbajin, N. Ruiz, P. Castillo, R. Moreno, L. Figueroa, N. Córdova, ..., A. Pineda, "A systematic review on deep learning with CNNs applied to surface defect detection," Journal Of Imaging, Vol. 9, No. 10, Article No: 193, 2023. DOI: 10.3390/jimaging9100193.
[4] A. De Giorgio et al., "Systematic review of class imbalance problems in manufacturing domain with ML/DL solutions," Journal, 2023.
[5] X. Tao, X. Gong, X. Zhang, S. Yan, and C. Adak, "Deep learning for unsupervised anomaly localization in industrial images: A survey," IEEE Transactions On Instrumentation And Measurement, Vol. 71, pp. 1–21, 2022. DOI: 10.1109/TIM.2022.3196436.
[6] A. Hernandez-Garcia and P. König, "Data augmentation: A comprehensive survey of modern approaches," Array, Vol. 16, Article No: 100258, 2022.
[7] T. Kumar, R. Brennan, A. Mileo, and M. Bendechache, "Image data augmentation approaches: A comprehensive survey and future directions," IEEE Access, Vol. 12, pp. 187536–187571, 2024. DOI: 10.1109/ACCESS.2024.3470122.
[8] Z. Hu et al., "Utilizing generative adversarial networks for image data augmentation and classification of semiconductor wafer dicing induced defects," arXiv, 2407.20268, 2024.
[9] Y. Tai, Z. Huang, T. Peng, and Z. Zhang, "DefFiller: Mask-conditioned diffusion for salient steel surface defect generation," arXiv, 2412.15570, 2024.
[10] D. Tabernik, S. Šela, J. Skvarč, and D. Skočaj, "Segmentation-based deep-learning approach for surface-defect detection," Journal Of Intelligent Manufacturing, Vol. 31, pp. 759–776, 2019. DOI: 10.1007/s10845-019-01476-x.
[11] C. Shorten and M. Khoshgoftaar, "A survey on image data augmentation for deep learning," Journal Of Big Data, Vol. 6, No. 1, pp. 60, 2019. DOI: 10.1186/s40537-019-0197-0.
[12] I. Goodfellow et al., "Generative adversarial networks," in Advances In Neural Information Processing Systems, pp. 2672–2680, 2014.
[13] G. Zhang, K. Cui, T.-Y. Hung, and S. Lu, "Defect-GAN: High-fidelity defect synthesis for automated defect inspection," arXiv, 2103.15158, 2021.
[14] J. Ho, A. Jain, and P. Abbeel, "Denoising diffusion probabilistic models," in Advances In Neural Information Processing Systems, Vol. 33, pp. 6840–6851, 2020.
[15] P. Dhariwal and A. Nichol, "Diffusion models beat GANs on image synthesis," in Advances In Neural Information Processing Systems (NeurIPS), 2021.

---

## 제4장: AROMA (Adaptive ROI-based Morphology-Aware Augmentation)

### 4.1 개요

AROMA는 제3장에서 다룬 배경 유사도 기반 ROI 탐색을, 수작업 규칙 없이 데이터로부터 자동으로 도출하는 방향으로 확장한 프레임워크다. defect–background 호환성을 patch-level 공존 통계로부터 직접 산출하는 대칭 호환성 게이트를 제안하여, 산업 현장마다 새로 설계해야 했던 수작업 규칙 의존성을 제거하고, 5개 산업 데이터셋(AITeX-섬유, Kolektor-금속, Severstal-철강, MTD-자기타일, MVTec Leather-가죽)에 재설계 없이 적용 가능함을 검증한다.

### 4.2 방법론

- **복잡도 지표**: 결함 형태의 구조적 다양성을 나타내는 MCI(Morphology Complexity Index), 배경 이질성을 나타내는 CCI(Context Complexity Index, 텍스처 엔트로피·클러스터 수·주파수 복잡도·방향성 분산의 평균)를 각 데이터셋별로 산출
- **호환성 게이트**: 결함 형태 클러스터 k와 64픽셀 배경 셀 c 사이의 호환성을 `ctx_prior(k,c) ∝ √(P_def(k,c)·P_clean(c))`로 계산하는 대칭 호환성 게이트를 통해, 수작업 매트릭스 없이 배치 위치를 결정
- **평가 방식**: 생성모델 품질과 배치 정책의 효과를 분리하기 위해, 학습이 필요 없는(training-free) copy-paste 합성 엔진(gradient-domain/alpha blending)을 사용해 AROMA와 Random 배치를 동일 조건에서 비교

### 4.3 실험 결과

- **AITeX** (고-CCI 0.440, 낮은 baseline 0.204): AROMA 0.4683 mAP@0.5, Random 대비 +4.96 pp, Baseline 대비 +26.44 pp
- **Kolektor** (저-CCI 0.224, 이미 near-ceiling baseline 0.974): AROMA -0.68 pp vs Random — 개선 여지가 없으면 배치 정책의 효과가 사라짐
- **Severstal** (중간 CCI 0.306): AROMA +1.06 pp vs Random
- **MTD, MVTec Leather** (저-CCI, 균질 배경): AROMA가 Random과 수렴하거나 오히려 하락(MVTec Leather -4.91 pp) — 배경이 지나치게 균질하면 배치 위치가 결과에 영향을 주지 못함

핵심 결론: context-aware ROI 선택의 효과는 baseline 개선 여지와 배경 맥락 복잡도(CCI) 두 조건이 동시에 충족될 때만 나타나며, 어느 하나라도 결여되면 무작위 배치와 차이가 없어진다.

### 4.4 한계 및 다음 단계로의 연결

AROMA는 여러 산업 도메인에 재설계 없이 일반화되는 자동화된 ROI 검출·배치 프레임워크를 확립했지만, 여전히 "기존 결함 patch를 재배치"하는 copy-paste 프레임에 머무른다. 결함 자체의 신규 생성이 아니라 배치 위치 최적화에 집중하므로, 결함 형태의 다양성 자체를 확장하지는 못한다. 제5장(CASDA)은 이 자동화된 ROI 접근을 강철 표면(Severstal)이라는 특정 도메인으로 좁혀 특화시키고, 여기에 ControlNet 기반 생성모델을 결합해 결함 자체를 새로 합성함으로써 copy-paste의 재사용 한계를 넘어선다.

### 4.5 참고문헌

[1] Rippel, O.; Merhof, D. Anomaly Detection for Automated Visual Inspection: A Review. In Bildverarbeitung in der Automation; Technologien für die intelligente Automation, Vol. 17; Springer, 2023. DOI: 10.1007/978-3-662-66769-9_1.
[2] Hütten, N.; Alves Gomes, M.; Hölken, F.; Andricevic, K.; Meyes, R.; Meisen, T. Deep Learning for Automated Visual Inspection in Manufacturing and Maintenance: A Survey of Open-Access Papers. Applied System Innovation. 2024, 7(1), 11. DOI: 10.3390/asi7010011.
[3] Bergmann, P.; Batzner, K.; Fauser, M.; Sattlegger, D.; Steger, C. The MVTec Anomaly Detection Dataset: A Comprehensive Real-World Dataset for Unsupervised Anomaly Detection. International Journal of Computer Vision. 2021, 129, 1038–1059. DOI: 10.1007/s11263-020-01400-4.
[4] Shorten, C.; Khoshgoftaar, T. M. A Survey on Image Data Augmentation for Deep Learning. Journal of Big Data. 2019, 6, 60. DOI: 10.1186/s40537-019-0197-0.
[5] Buda, M.; Maki, A.; Mazurowski, M. A. A Systematic Study of the Class Imbalance Problem in Convolutional Neural Networks. Neural Networks. 2018, 106, 249–259. DOI: 10.1016/j.neunet.2018.07.011.
[6] Goodfellow, I.; Pouget-Abadie, J.; Mirza, M.; Xu, B.; Warde-Farley, D.; Ozair, S.; Courville, A.; Bengio, Y. Generative Adversarial Nets. NeurIPS. 2014. DOI: 10.48550/arXiv.1406.2661.
[7] Ho, J.; Jain, A.; Abbeel, P. Denoising Diffusion Probabilistic Models. NeurIPS. 2020. DOI: 10.48550/arXiv.2006.11239.
[8] Han, H. J.; Moon, I. Y. CASDA: Context-Aware Steel Defect Augmentation via ControlNet-Based Conditional Synthesis. Applied Sciences (MDPI). 2025.
[9] Han, H. J.; Moon, I. Y. Research on Object Detection Model-Based Equipment Defect Detection Method. Journal of Advanced Navigation Technology. 2025, 29(6), 859–866. DOI: 10.12673/JANT.2025.29.6.859.
[10] Roth, K.; Pemula, L.; Zepeda, J.; Schölkopf, B.; Brox, T.; Gehler, P. Towards Total Recall in Industrial Anomaly Detection. CVPR. 2022, pp. 14318–14328. DOI: 10.1109/CVPR52688.2022.01392.
[11] Batzner, K.; Heckler, L.; König, R. EfficientAD: Accurate Visual Anomaly Detection at Millisecond-Level Latencies. WACV. 2024, pp. 128–138. DOI: 10.1109/WACV57701.2024.00020.
[12] Liu, Z.; Zhou, Y.; Xu, Y.; Wang, Z. SimpleNet: A Simple Network for Image Anomaly Detection and Localization. CVPR. 2023, pp. 20402–20411. DOI: 10.1109/CVPR52729.2023.01954.
[13] Deng, H.; Li, X. Anomaly Detection via Reverse Distillation from One-Class Embedding. CVPR. 2022, pp. 9737–9746. DOI: 10.1109/CVPR52688.2022.00951.
[14] Li, C.-L.; Sohn, K.; Yoon, J.; Pfister, T. CutPaste: Self-Supervised Learning for Anomaly Detection and Localization. CVPR. 2021, pp. 9664–9674. DOI: 10.1109/CVPR46437.2021.00954.
[15] Zavrtanik, V.; Kristan, M.; Skočaj, D. DRAEM—A Discriminatively Trained Reconstruction Embedding for Surface Anomaly Detection. ICCV. 2021, pp. 8310–8319. DOI: 10.1109/ICCV48922.2021.00822.
[16] Pérez, P.; Gangnet, M.; Blake, A. Poisson Image Editing. ACM Transactions on Graphics. 2003, 22(3), 313–318. DOI: 10.1145/882262.882269.
[17] Zhang, G.; Cui, K.; Hung, T.-Y.; Lu, S. Defect-GAN: High-Fidelity Defect Synthesis for Automated Defect Inspection. WACV. 2021, pp. 2524–2534. DOI: 10.1109/WACV48630.2021.00257.
[18] Niu, S.; Li, B.; Wang, X.; Lin, H. Defect Image Sample Generation With GAN for Improving Defect Recognition. IEEE Transactions on Automation Science and Engineering. 2020, 17(3), 1611–1622. DOI: 10.1109/TASE.2020.2967415.
[19] Rombach, R.; Blattmann, A.; Lorenz, D.; Esser, P.; Ommer, B. High-Resolution Image Synthesis with Latent Diffusion Models. CVPR. 2022, pp. 10684–10695. DOI: 10.1109/CVPR52688.2022.01042.
[20] Zhang, L.; Rao, A.; Agrawala, M. Adding Conditional Control to Text-to-Image Diffusion Models. ICCV. 2023, pp. 3836–3847. DOI: 10.1109/ICCV51070.2023.00355.
[21] Dwibedi, D.; Misra, I.; Hebert, M. Cut, Paste and Learn: Surprisingly Easy Synthesis for Instance Detection. ICCV. 2017, pp. 1310–1319. DOI: 10.1109/ICCV.2017.146.
[22] Ghiasi, G.; Cui, Y.; Srinivas, A.; Qian, R.; Lin, T.-Y.; Cubuk, E. D.; Le, Q. V.; Zoph, B. Simple Copy-Paste Is a Strong Data Augmentation Method for Instance Segmentation. CVPR. 2021, pp. 2918–2928. DOI: 10.1109/CVPR46437.2021.00294.
[23] Dvornik, N.; Mairal, J.; Schmid, C. Modeling Visual Context Is Key to Augmenting Object Detection Datasets. ECCV. 2018, pp. 364–380. DOI: 10.1007/978-3-030-01258-8_23.
[24] Cubuk, E. D.; Zoph, B.; Mané, D.; Vasudevan, V.; Le, Q. V. AutoAugment: Learning Augmentation Strategies from Data. CVPR. 2019, pp. 113–123. DOI: 10.1109/CVPR.2019.00020.
[25] Cubuk, E. D.; Zoph, B.; Shlens, J.; Le, Q. V. RandAugment: Practical Automated Data Augmentation with a Reduced Search Space. CVPRW. 2020, pp. 702–703. DOI: 10.1109/CVPRW50498.2020.00359.
[26] Ho, T. K.; Basu, M. Complexity Measures of Supervised Classification Problems. IEEE TPAMI. 2002, 24(3), 289–300. DOI: 10.1109/34.990132.
[27] Silvestre-Blanes, J.; Albero-Albero, T.; Miralles, I.; Pérez-Llorens, R.; Moreno, J. A Public Fabric Database for Defect Detection Methods and Results. Autex Research Journal. 2019, 19(4), 363–374. DOI: 10.2478/aut-2019-0035.
[28] Tabernik, D.; Šela, S.; Skvarč, J.; Skočaj, D. Segmentation-Based Deep-Learning Approach for Surface-Defect Detection. Journal of Intelligent Manufacturing. 2020, 31, 759–776. DOI: 10.1007/s10845-019-01476-x.
[29] Severstal: Steel Defect Detection. Kaggle Competition. 2019. Available: <https://www.kaggle.com/c/severstal-steel-defect-detection>.
[30] Huang, Y.; Qiu, C.; Yuan, K. Surface Defect Saliency of Magnetic Tile. The Visual Computer. 2020, 36, 85–96. DOI: 10.1007/s00371-018-1588-5.
[31] Kirillov, A.; Mintun, E.; Ravi, N.; Mao, H.; Rolland, C.; Gustafson, L.; Xiao, T.; Whitehead, S.; Berg, A. C.; Lo, W.-Y.; Dollár, P.; Girshick, R. Segment Anything. ICCV. 2023, pp. 4015–4026. DOI: 10.1109/ICCV51070.2023.00371.
[32] Redmon, J.; Divvala, S.; Girshick, R.; Farhadi, A. You Only Look Once: Unified, Real-Time Object Detection. CVPR. 2016, pp. 779–788. DOI: 10.1109/CVPR.2016.91.
[33] Heusel, M.; Ramsauer, H.; Unterthiner, T.; Nessler, B.; Hochreiter, S. GANs Trained by a Two Time-Scale Update Rule Converge to a Local Nash Equilibrium. NeurIPS. 2017. DOI: 10.48550/arXiv.1706.08500.
[34] Bińkowski, M.; Sutherland, D. J.; Arbel, M.; Gretton, A. Demystifying MMD GANs. ICLR. 2018. DOI: 10.48550/arXiv.1801.01401.
[35] Zhang, R.; Isola, P.; Efros, A. A.; Shechtman, E.; Wang, O. The Unreasonable Effectiveness of Deep Features as a Perceptual Metric. CVPR. 2018, pp. 586–595. DOI: 10.1109/CVPR.2018.00068.

---

## 제5장: CASDA (Context-Aware Steel Defect Augmentation)

### 5.1 개요

CASDA는 제4장(AROMA)이 확립한 자동화된 ROI 검출·copy-paste 프레임워크를 강철 표면(Severstal) 단일 도메인에 특화시킨 연구다. 도메인을 좁히는 대신, 결함 형태와 배경 표면 속성의 관계를 인코딩한 호환성 매트릭스를 구성하고, ControlNet 파이프라인으로 3채널 힌트 이미지 기반의 결함 이미지를 새로 생성하여 copy-paste에 결합한다. 즉 "어디에 배치할지"(ROI)뿐 아니라 "무엇을 배치할지"(결함 자체)까지 생성적으로 확장한 5단계 프레임워크이며, Severstal 철강 결함 데이터셋으로 검증하였다.

### 5.2 방법론 (5단계 파이프라인)

1. **기하학적 ROI 특성화**: linearity, solidity, area ratio, aspect ratio 4개 지표로 결함을 linear_scratch/irregular/compact_blob/general로 분류. ROI 적합도 점수는 매칭 품질·공간 연속성·배경 안정성을 통합해 산출 (전체 3,247개 ROI 중 고품질군 61.3%, 사용가능군 31.5%, 제외군 7.2%)
2. **ControlNet 구성**: sd-controlnet-canny 기반, 3채널 힌트 이미지(R=결함 기하, G=Sobel 방향성, B=국소 분산 기반 거칠기)와 F1~F4 4개 시맨틱 필드로 구성된 프롬프트를 사용해 결함별·배경별 맞춤 이미지 생성
3. **맥락 기반 합성**: 결함-배경 공존 확률을 인코딩한 호환성 매트릭스로 배경을 확률적으로 선택 후 Poisson blending으로 합성
4. **품질 검증 게이트**: 형태 일관성(Q_morph), 선명도(Q_sharp), 아티팩트 유무(Q_artifact), 면적비(Q_area) 가중합 Q≥0.7만 채택
5. **데이터셋 통합**: 검증된 합성 이미지를 학습셋에 통합

### 5.3 실험 결과

- 품질 검증 통과율 83.0% (2,500개 후보 중 2,075개 채택)
- 가장 희소한 Class 2에 519개 샘플 추가(기존 247 → 110.1% 증강률)
- **EB-YOLOv8**: mAP@0.5 +2.60 pp (vs Raw), Class 2 AP +22.09 pp (vs Copy-Paste) — context-aware 합성이 단순 patch 재사용보다 우수한 minority-class 샘플을 생성함을 입증
- **YOLO-MFD**: 전체 mAP 개선 없음(-2.50 pp vs Raw) — 성능 개선이 backbone 아키텍처에 의존적임을 시사
- LPIPS Diversity: CASDA 0.448 > Copy-Paste 0.394 — 단순 patch 재조합을 넘어선 구조적 다양성 확보 확인

### 5.4 한계

- 통계적 유의성 미달(n=2 seeds, 소규모 실험) — 기술 통계 위주로 결과 제시
- 아키텍처 의존성: multiscale feature fusion 구조(YOLO-MFD)에서는 이득이 나타나지 않음
- ROI 매칭이 결함 주변 배경의 통계적 속성에 크게 의존 — 다양한 제조현장의 결함 방식을 모두 설명하지 못함 (본 논문 서사의 최종 한계점이며, future work는 별도 챕터에서 다룸 — 이번 초안 범위 외)

### 5.5 참고문헌

[1] Rippel, O.; Merhof, D. Anomaly Detection for Automated Visual Inspection: A Review. Technologien für die intelligente Automation. 2023. DOI: 10.1007/978-3-662-66769-9_1.
[2] Hütten, N.; Gomes, M. A.; Hölken, F.; Andricevic, K.; Meyes, R. Deep Learning for Automated Visual Inspection in Manufacturing and Maintenance: A Survey of Open-Access Papers. Applied System Innovation. 2024. DOI: 10.3390/asi7010011.
[3] Bergmann, P.; Fauser, M.; Sattlegger, D.; Steger, C. MVTec AD A Comprehensive Real-World Dataset for Unsupervised Anomaly Detection. International Journal of Computer Vision. 2021. DOI: 10.1007/s11263-020-01400-4.
[4] Zavrtanik, V.; Kristan, M.; Skočaj, D. DRAEM—A Discriminatively Trained Reconstruction Embedding for Surface Anomaly Detection. ICCV. 2021. DOI: 10.1109/ICCV48922.2021.00836.
[5] Shorten, C.; Khoshgoftaar, T. M. A Survey on Image Data Augmentation for Deep Learning. Journal of Big Data. 2019. DOI: 10.1186/s40537-019-0197-0.
[6] Goodfellow, I.; Pouget-Abadie, J.; Mirza, M.; Xu, B.; Warde-Farley, D.; Ozair, S.; Courville, A.; Bengio, Y. Generative Adversarial Nets. NeurIPS. 2014. DOI: 10.48550/arXiv.1406.2661.
[7] Ho, J.; Jain, A.; Abbeel, P. Denoising Diffusion Probabilistic Models. NeurIPS. 2020. DOI: 10.48550/arXiv.2006.11239.
[8] Redmon, J.; Divvala, S.; Girshick, R.; Farhadi, A. You Only Look Once: Unified, Real-Time Object Detection. CVPR. 2016. DOI: 10.1109/CVPR.2016.91.
[9] Ronneberger, O.; Fischer, P.; Brox, T. U-Net: Convolutional Networks for Biomedical Image Segmentation. MICCAI. 2015. DOI: 10.1007/978-3-319-24574-4_28.
[10] Ruff, L.; Vandermeulen, R.; Görnitz, N.; Binder, A.; Müller, E.; Kloft, M. Deep One-Class Classification. ICML. 2018. DOI: 10.48550/arXiv.1802.06360.
[11] Han, H.J.; Moon, I.Y. Research on Object Detection Model-Based Equipment Defect Detection Method. Journal of Advanced Navigation Technology. 2025, 29(6), 859–866. DOI: 10.12673/JANT.2025.29.6.859.
[12] Dwibedi, D.; Misra, I.; Hebert, M. Cut, Paste and Learn: Surprisingly Easy Synthesis for Instance Detection. ICCV. 2017. DOI: 10.1109/ICCV.2017.328.
[13] Zhang, L.; Rao, A.; Agrawala, M. Adding Conditional Control to Text-to-Image Diffusion Models. ICCV. 2023, pp. 3836–3847. DOI: 10.1109/ICCV51070.2023.00355.
[14] Severstal Steel Defect Detection. Kaggle Competition. 2019. Available: <https://www.kaggle.com/competitions/severstal-steel-defect-detection>.
[15] Frangi, A. F.; Niessen, W. J.; Vincken, K. L.; Viergever, M. A. Multiscale Vessel Enhancement Filtering. MICCAI. 1998, 130, 130–137. DOI: 10.1007/BFb0056195.
[16] van der Walt, S.; Schönberger, J. L.; Nunez-Iglesias, J.; Boulogne, F.; Warner, J. D.; Yager, N.; Gouillart, E.; Yu, T. scikit-image: Image Processing in Python. PeerJ. 2014, 2, e453. DOI: 10.7717/peerj.453.
[17] Rosenfeld, A.; Kak, A. C. Digital Picture Processing, 2nd ed.; Academic Press: New York, USA, 1982.
[18] Ngan, H. Y. T.; Pang, G. K. H.; Yung, N. H. C. Automated Fabric Defect Detection—A Review. Image and Vision Computing. 2011, 29, 442–458. DOI: 10.1016/j.imavis.2011.02.002.
[19] Weimer, D.; Scholz-Reiter, B.; Shpitalni, M. Design of deep convolutional neural network architectures for automated feature extraction in industrial inspection. CIRP Annals. 2016; Synthetic data augmentation for surface defect detection and classification using deep learning. Journal of Intelligent Manufacturing. 2022, 33, 1–17. DOI: 10.1007/s10845-020-01710-x.
[20] Li, H.; Liu, Y.; Liu, C.; Pang, H.; Xu, K. A Few-Shot Steel Surface Defect Generation Method Based on Diffusion Models. Sensors. 2025, 25(10), 3038. DOI: 10.3390/s25103038.
[21] Guclu, E.; Akin, E. Enhanced defect detection on steel surfaces using integrated residual refinement module with synthetic data augmentation. Measurement. 2025. DOI: 10.1016/j.measurement (pii: S0263224125004956).

---

## 제6장 결론 (초안 — 총괄 요약만)

본 논문은 결함 검출 성능 개선을 위한 데이터 증강 연구를 다음 순서로 총정리하였다: 결함 patch 자체의 생성모델 증강(제2장) → 배경 유사도 기반 ROI 탐색의 도입(제3장) → 데이터 기반 호환성 모델링을 통한 다중 도메인 자동화(제4장, AROMA) → 자동화된 ROI 프레임워크의 특정 도메인(강철 표면) 특화 및 ControlNet 기반 결함 생성 결합(제5장, CASDA). 네 편의 연구는 각각 이전 단계의 결과물을 이어받아 좁히거나 확장하는 방식으로 발전했으며, 이는 우연한 나열이 아니라 하나의 연속된 연구 궤적임을 보여준다.

(future work 챕터는 이번 초안에서 제외 — 별도 작업)

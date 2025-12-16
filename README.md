# DigiCon-23

# Overview

---

- 목적: 가정 내 세대 갈등 완화
- 목표
    1. 원활한 소통을 지원할 신조어 탐지 모델 개발
    2. NER Task 경험
    3. 논리적인 프로젝트 진행

# My Role

---

## Planning

- 데이터 수집 → 정제 → 모델링까지 진행한 프로젝트 입니다.
- Connect가 주제였던 대학 과제에서 발전시킨 주제로, **중요하지만 연결되지 못한 것**에 대해 고민한 결과 **한국 사회의 세대 갈등**에 주목하게 되었습니다.
- Ipsos MORI 국제 여론조사 보고서([Culture wars around the world: how countries perceive divisions](https://kclpure.kcl.ac.uk/portal/en/publications/culture-wars-around-the-world-how-countries-perceive-divisions))와 한국 리서치 여론조사([1](https://hrcopinion.co.kr/archives/21358), [2](https://hrcopinion.co.kr/archives/26687))를 봤을 때, **한국의 세대 갈등은 사회적 문제이며 점점 악화**되고 있다고 볼 수 있습니다.
- 세대 갈등의 주요 원인 중 하나는 **각 세대의 서로에 대한 이해 부족**이고, 이해 부족은 **소통이 부족해** 발생합니다. 그리고 소통의 어려움은 고속 압축 성장으로 인한 **세대 별 문화 차이에서 유발**됩니다. ([1인당 국민 총소득](https://www.index.go.kr/unify/idx-info.do?idxCd=8086)
    - “언어와 문화는 불가분의 관계이다.” - Henry Douglas Brown([PRINCIPLES of LANGUAGE LEARNING AND TEACHING](https://www.amazon.com/Principles-Language-Learning-Teaching-6th/dp/0133041948))
- 결과적으로 원활한 소통이 서로의 언어와 문화를 이해하게 하여 갈등 완화로 이어질 수 있다는 가설을 설정하고, 입력된 문장에서 부모 세대는 다른 뜻으로 오해하기 쉽지만 자녀 세대는 일상적으로 사용하는 단어를 탐지, 설명해주어 **부모 세대와 자녀 세대의 원활한 소통을 돕는 언어 모델**을 제작하고자 했습니다.

## Data Source

- [네이버 창원대 NER 데이터셋](https://github.com/naver/nlp-challenge)
- [한국 해양대학교 자연언어처리 연구실 데이터셋](https://github.com/kmounlp/NER)
- [모두의 말뭉치: 개체명 사전 2022](https://kli.korean.go.kr/corpus/main/requestMain.do)
    - 선정 이유: 부모 세대는 다른 뜻으로 오해하기 쉽지만 자녀 세대는 일상적으로 사용하는 단어(게임 용어, 연예인 이름, 신조어, 유행어 등)에 대한 **한국어 NER 데이터**가 필요했습니다.
    - 문장은 위의 공개된 NER 데이터셋이 있었기 때문에 활용할 수 있었지만, 목적에 부합하는 데이터셋이 없었기 때문에 **직접 제작**하게 되었습니다. 게임 용어와 연예인 이름은 관련 협회나 용어 사전을 통해 리스트를 확보하고 신조어, 유행어는 직접 단어 리스트를 제작할 계획을 세웠습니다.
    - 그러나 적합한 리스트가 없거나 크롤링 제한으로 인해 리스트를 제작할 수 없었고, 직접 제작하기엔 시간이 부족했으며 [TTA 표준](https://committee.tta.or.kr/data/standard_view.jsp?kor_standard=%3F%3F&nowSu=7&pk_num=TTAK.KO-10.0852&rn=1&rn1=Y)에서 적합한 태그가 부족했습니다.
    - 결과적으로 처음 구상한 계획이 모두 틀어졌기 때문에, **바로 활용할 수 있는 태그만 활용**하기로 계획을 변경했습니다. 적절한 태그가 존재하며 공개된 데이터에서 활용할 수 있는 데이터가 **연예인 이름(PERSON 태그)** 뿐이었기 때문에 결과적으로 이를 대상으로만 진행하게 되었습니다.

## Development

1. 선정한 데이터를 PLM에 학습 시킵니다.(NER Task)
2. Confusion Matrix와 예측 결과를 기반으로 성능을 확인합니다.
3. 문제접을 파악하고 개선 방안을 찾아 적용하며 성능 향상을 도모합니다.

## Experimental Method

PLM은 다뤄본 경험이 있지만 NER은 첫 시도였고, 논리적인 프로젝트 진행이라는 목표 달성을 위해 실험 과정에 대한 논문을 탐색한 결과, ‘[A Survey on Deep Learning for Named Entity Recognition](https://arxiv.org/abs/1812.09449)’ 논문에 의거해 과정별 방법을 선택했습니다.

1. Distributed representations for Input : Character-level embedding
    
    → 타겟 단어가 모델의 vocabulary에 있을 확률은 적을 것이고, 한글의 각 음절은 모두 포함되었을 가능성이 높기 때문에 OOV를 피할 수 있을 것이라 생각했습니다. 또한, 단어를 학습할 경우 B(Begin)태그만 사용되는데, 음절로 나눌 경우 B태그와 I(Inside)태그가 같이 사용되기 때문에 더 나은 성능을 기대할 수 있다고 판단했습니다.
    
2. Context encoder : KcELECTRA
    
    → Transformer 구조의 인코더로만 구성된 BERT 계열 모델이 NER task에서 더 높은 성능을 보일 것이라 추측했고, BERT 기반 모델 중 ELECTRA가 성능 및 효율이 가장 좋다는 것을 이전 연구 경험을 통해 알고 있었기 때문에 선택했습니다.
    
    → 한국어로 사전 학습된 ELECTRA 모델 중, 사전 학습 데이터로 댓글을 사용해 구어체 문장으로 이루어진 데이터 학습에 더 나은 성능을 보일 것이라고 예상되는 KcELECTRA 최종 선택
    
3. Tag decoder : Softmax
    
    → 모델에 기본적으로 설정된 Softmax를 사용했습니다.
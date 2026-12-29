<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Eunjin Yoon · Natural Language Processing · Dongguk University" src="assets/header.svg" width="100%">
</picture>

## 안녕하세요, 윤은진입니다.

동국대학교 컴퓨터·AI학부에서 공부하고 있습니다.

### Projects

**[한국어 LLM의 안전성 평가](https://github.com/yooneunjin/korean-llm-evaluation)**　·　종합설계 팀 프로젝트

구체성, 유해성, 안전장치 회피성을 기준으로 응답을 분류하고 팀원과 함께 자동 판정 모델을 학습했습니다. 같은 응답 800건에서 판정 기준을 한 점씩 바꾸며 어떤 오류가 늘어나는지 살펴봤습니다.

[평가 코드](https://github.com/yooneunjin/korean-llm-evaluation/blob/main/scripts/compare_thresholds.py)　/　[점수별 집계](https://github.com/yooneunjin/korean-llm-evaluation/blob/main/results/score_counts.csv)

**[DirectMultiStep 논문 재현 · 다단계 역합성 경로 예측](https://github.com/yooneunjin/directmultistep-setup)**　·　동국대학교 개별연구, 2025년 2학기

목표 화합물만 알려 줄 때와 출발물질이나 합성 단계 수까지 알려 줄 때, 모델이 예측하는 경로는 어떻게 달라질까? 이 질문을 바탕으로 Batista Lab의 공개 코드를 활용해 KISTI GPU 클러스터에서 모델을 직접 학습하고 경로 예측 실험을 재현했습니다.

학습한 모델을 추론 코드에서 불러올 수 없어 Lightning 체크포인트에서 가중치를 추출하고 변수명 접두사를 정리했습니다. 이후 Explorer·Flash·Flex의 최상위 예측을 참조 경로와 대조하고, 각 모델이 제시한 대안 경로도 비교했습니다.

[재현 과정과 결과](https://github.com/yooneunjin/directmultistep-setup#readme)　/　[원 논문](https://arxiv.org/abs/2405.13983)

**[한국어 댓글에서 공격 대상 찾기](https://github.com/yooneunjin/kold-qlora)**　·　개인 프로젝트

KOLD 데이터로 Qwen, Gemma, EXAONE을 미세조정했습니다. 표적이 없는 댓글 252건 가운데 105건을 세 모델 모두 집단 공격으로 분류했습니다. 댓글과 함께 넣은 제목을 가리면 이 판단이 달라질지 궁금합니다.

[QLoRA 학습 코드](https://github.com/yooneunjin/kold-qlora/blob/main/scripts/train_generative_qlora.py)　/　[오류 분석](https://github.com/yooneunjin/kold-qlora/blob/main/check_results.py)

**[GPT-2 소네트 생성과 평가](https://github.com/kevin7633/nlp_finalproject_group8)**　·　자연어처리 팀 프로젝트

주어진 세 행에 이어 열한 행을 쓰는 과제에서, 같은 표현을 반복하거나 마지막 행을 끝맺지 못한 후보에 감점을 주는 규칙을 작성했습니다. 생성 결과는 chrF와 참조문의 Perplexity로 평가했습니다.

[후보 선택 코드](https://github.com/kevin7633/nlp_finalproject_group8/commit/5c541fabce8eb902600e6fdb583ba43c9202f4ae)　/　[평가 코드](https://github.com/kevin7633/nlp_finalproject_group8/commit/062758823135cee2960827edef16c2b3e190f72f)

### Software project

**[MomentUP](https://github.com/CSID-DGU/2024-02-CSC4004-2-1-PeopleOfDev)**　·　동국대학교 공개SW프로젝트 02

무작위 알림이 오면 사진으로 활동을 인증하고, 한 달간의 기록을 달력에서 돌아보는 Android 앱입니다. 팀에서 기획과 화면 디자인을 맡고, 그룹 생성과 활동 기록 조회에 필요한 API를 구현했습니다.

[Android 앱](https://github.com/CSID-DGU/2024-02-CSC4004-2-1-PeopleOfDev/tree/main/MomentUp)　/　[캘린더와 알림 관련 작업](https://github.com/CSID-DGU/2024-02-CSC4004-2-1-PeopleOfDev/commit/f9b9284359db2752ba595825bc62e3024e01f059)

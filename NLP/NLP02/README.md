# AIFFEL Campus Online Code Peer Review Templete

### 코더 : 김윤지
### 리뷰어 : 주재윤

# PRT(Peer Review Template)

## 1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요?

영화 시놉시스 71,156문장에서 Okt 명사 추출 → Word2Vec(24,320단어) 학습 및 most_similar() 검증 → TF-IDF 기반 예술/일반 영화 및 21개 장르별 대표 단어 셋(각 15개) 생성 → 21×21 WEAT score 계산 및 한글 폰트 적용 Heatmap 시각화까지 전 과정이 오류 없이 완성되었으며
예술영화 쪽(멜로로맨스·가족·판타지·코미디·공포)과 일반영화 쪽(SF·액션·전쟁·범죄·사극) 편향성을 |score| ≥ 0.7 기준으로 상식 및 레슨 결과와 비교해 상세히 해석을 보았다.

<img width="777" height="420" alt="image" src="https://github.com/user-attachments/assets/73ae93e8-3be2-43d2-8eaf-2c1e9f0bf945" />


## 2. 전체 코드에서 가장 핵심적이거나 가장 복잡하고 이해하기 어려운 부분에 작성된 주석 또는 doc string을 보고 해당 코드가 잘 이해되었나요?

노트북 상단의 목표·루브릭 대응표와 각 STEP별 마크다운 해설(most_similar 확인, 단어 셋 구성 방법, WEAT 결과 해석)을 통해 top_words(), remove_overlap(), cos_sim(), weat_score() 등 핵심 코드의 존재 이유와 작동 원리가 매우 쉽게 보았으며, target에서 장르 이름을 제외하는 필터링 로직에도 주석이 달려 있어 의도가 명확히 드러난점을 확인하였다.

<img width="595" height="307" alt="image" src="https://github.com/user-attachments/assets/7a69d9ab-c779-4930-a0d3-4e3e142456f1" />


## 3. 에러가 난 부분을 디버깅하여 문제를 해결한 기록을 남겼거나 새로운 시도 또는 추가 실험을 수행해봤나요?

문제 해결 과정(시간순) 표에 총 11가지 디버깅 사례(경로 오류, 품사 태그 누락, 한글 폰트 깨짐, cos_sim 행렬 norm 오류 수정 등)를 문제·원인·해결로 매우 꼼꼼하게 기록한 것이 좋았고
특히 중복 제거 방식을 3단계로 점진 개선(① 상위 100개 고유 단어만 유지 → ② 상위 1,000개 후보 중 타 집단 상위 100개 제외·크기 15 통일 → ③ target 셋에서 장르 이름 4개 제외)하고, 개선 전후로 애니메이션·다큐멘터리 행의 왜곡이 완화된 결과까지 검증한 점이 뛰어나았다.

<img width="1133" height="362" alt="image" src="https://github.com/user-attachments/assets/b6a655f5-4c8d-487e-a82b-737735dd3af1" />



## 4. 회고를 잘 작성했나요?

배운 점 / 어려웠던 점 / 문제 해결 과정 / 다음에 해 볼 것(고유명사 제거, 독립영화 target 추가, 다중 학습 평균)이 매우 구체적이고 솔직하게 정리되어 있어,
중간 출력을 직접 확인하는 습관의 중요성, cos_sim 수식 한 줄이 전체 결과에 미친 영향 등 직접 경험한 인사이트가 잘 담겨 있는 내용이 인상적이였다.

<img width="1661" height="335" alt="image" src="https://github.com/user-attachments/assets/e987b270-861f-463d-acd9-e08b5d69463b" />



## 5. 코드가 간결하고 효율적인가요?

read_token(), top_words(), remove_overlap(), cos_sim(), s(), weat_score()로 핵심 로직이 군더더기 없이 간결하게 함수화되어 있었으며,
시간이 오래 걸리는 Okt 명사 추출 결과를 pickle로 저장해 재실행 비용을 줄였고, WEAT 행렬 계산 시 대칭성(matrix[j][i] = -matrix[i][j])을 활용해 연산량을 절반으로 줄이는 등 효율적으로 작성되있는것이 인상적이였다.

<img width="1007" height="884" alt="image" src="https://github.com/user-attachments/assets/3b1561cf-f29f-458b-8a52-c203eaf22b69" />


## 회고(참고 링크 및 코드 개선)
```
단순 구현에 그치지 않고 cos_sim의 벡터별 norm 수정, 전체 데이터 전환, 3단계 중복·장르명 제거까지 결과를 확인하며 집요하게 개선해 나간 과정이 매우 인상적이였고
11가지 문제 해결 과정을 시간순 표로 정리해 두어, 비슷한 이슈를 만났을 때 바로 참고할 수 있는 훌륭한 기록을 보았으며
코드가 이미 매우 간결하지만, top_words()나 remove_overlap() 같은 핵심 함수 내부에도 간단한 docstring을 한 줄씩 더해두면 코드 셀만 볼 때도 가독성이 좋을 것 같음
```

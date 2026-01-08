
임베딩 모델을 AWS 서버에 올려서 임베딩해야할까?

> 방법 1) Embedding Model을 별도의 AWS 서버에 올려서 임베딩 (기존설계) <br>
> 방법 2) Milvus 내장 모델로 임베딩


## 1. Milvus
Milvus 내 라이브러리인 PyMilvus에 임베딩이 가능한 모듈(임베딩 모델)이 있음. <br>
즉, ** Milvus 내에서 자체 임베딩**이 가능

<br>

### 장점
- Embedding Pipeline 기능을 통해 직접 모델 로드/관리 할 필요 없음 <br>
- AWS에 별도의 임베딩용 Lambda나 서버를 올릴 필요가 없어 아키텍처가 단순화 <br>
- 관리 포인트 단순화 <br>

<br>

## 2. 기존 방식이 더 나은 경우

1. 자원 격리: 임베딩 연산이 많아질 경우 Milvus DB 서버의 CPU 점유율이 올라가 DB 본연의 검색 성능이 떨어질 수 있음 <br>
2. 커스텀 로직: 텍스트 임베딩 전 전처리(예: 불용어 제거, 키워드 추출 등)가 복잡하다면, 별도의 FastAPI 서버(AI Orchestrator)에서 처리하는 게 더 유연 
-> 단, 이건 전처리를 내가 FastAPI에서 해서 밀버스로 쏴주면 해결되는 문제임...

<br>

## 3. 인터페이스 아키텍처 변화

### 별도의 Embedding Model
0. 사용자가 게시글 작성 완료 (전부 비동기 처리)
1. Main Backend → AI Orchestrator (FastAPI): 데이터 전송
2. AI Orchestrator → Model 1 (RunPod): 게시글 정보 기반 분석 요청 (GPU 과금 시작 → 종료) => 요약 추출 키워드 (item_summary) 반환.
3. AI Orchestrator: item_summary + 게시글 제목 통합문장 생성
4. AI Orchestrator → Embedding Model (AWS CPU Environment): 임베딩 요청
5. AI Orchestrator → VectorDB (AWS): user_id, group, post_id, post_vector, price, item_summary 저장
6. AI Orchestrator → Main Backend: status 반환 (200)


### Milvus 활용



> AI Orchestrator → Milvus: "이 텍스트(item_summary) 저장해줘" (텍스트 그대로 전달)
> 
> Milvus 내부:
> - all-MiniLM-L6-v2 모델로 텍스트 → 벡터 변환 (Internal)
> - 변환된 벡터를 인덱싱 및 저장
>
> 결과: 임베딩 모델 서버를 직접 관리할 필요가 없어짐.

<br>

## 4. 모듈화 관점

어떤 방식이 모듈화에 더 이점이 있는지를 생각해보기로 했다. <br>


### 1. 별도의 임베딩 모듈 방식
- DB 성능 간섭을 방지 <br>
- 관심사를 명확히 분리(Separation of Concerns) <br>

=> 향후 임베딩 모델 교체/확장 시 DB 수정 없이 유연하게 대응 가능

<br>

### 2. Milvus 내장 방식)
- DB 관리 효율성을 위해 DB 내장형 임베딩 파이프라인을 선택. <br>
- 인프라 구성 요소를 줄이고 (인프라 단순화) 데이터 흐름을 단순화 <br>

=> 관리 포인트 최소화함


## 결정
### Milvus 사용 확정


---
# 임베딩 모델
기존의 고려한 모델보다 CLIP이 더 성능면에서 좋고, 그렇다고 서버에 부담이 생기는게 아니라서
CLIP 으로 결정.

- FastAPI 서버 안에서 라이브러리로 불러와서 함수처럼 쓸 수 있음. <br>
- GPU 필요 없음. CPU로도 충분히 빠름.

---
# 임베딩 모델 위치
> 방법 1) Fast API 내장 임베딩
> 방법 2) Milvus 쪽에서 임베딩까지 처리.

### 1. Fast API 에서 라이브러리로 불러와서 CLIP 사용
라이브러리처럼 불러와서 사용

**사유**
모듈화 개념에 그게 더 적합함.


### 2. Milvus에서 연동할 수 있는 CLIP을 사용
- "임베딩 -> VectorDB 저장" 과정을 모두 Milvus에게 맞김

**사유**
- 임베딩 모델을 바꿀 필요성이 떨어진다고 생각.
- fastapi 서버 내에 임베딩 모델을 적재하거나 AWS로 모델 서버를 따로 띄울 필요가 사라짐.
- 신경 쓸 서버가 하나 줄음 => 관리 포인트를 줄일 수 있다!
- 서비스 아키텍처 단순화


CLIP 사용 시 최종 확인된 인터페이스 시퀀스 (벡터DB 저장 api, v3)

1. Main Backend → AI Orchestrator: 데이터 전송
2. AI Orchestrator → RunPod (VLM): 분석/검증 요청 (동기)
3. AI Orchestrator → Main Backend: 응답 반환 (200 OK)
4. [비동기 시작] 통합 문장 생성
5. AI Orchestrator → CLIP (내부/외부): 벡터 추출
6. AI Orchestrator → Milvus: {vector, post_id, user_id, price, item_summary} Insert 수행

CLIP 어디에 둘지만 정하면 될 듯.
# 뉴스 검색 및 요약 자동화

## 개요

지정한 키워드와 관점에 맞는 뉴스를 네이버에서 수집하고, AI로 분석 및 요약하여 이메일로 전송하는 자동화 스크립트입니다. 중복 기사를 제거하고, 설정된 관점에 따라 기사의 관련성을 평가하여 핵심 정보만 제공하는 것을 목표로 합니다.

## 주요 기능

- **뉴스 검색**: 네이버 뉴스 API를 통해 키워드로 최신 기사를 수집합니다.
- **중복 기사 제거**: `sentence-transformers`를 이용해 기사 제목의 의미적 유사도를 분석하여 중복을 제거합니다.
- **관련성 평가 및 요약**: OpenAI API가 기사 본문을 분석하여 사용자의 관심 관점과의 관련도를 점수로 평가하고, 핵심 내용을 3~4 문장으로 요약합니다.
- **결과 리포트 발송**: 점수가 높은 상위 5개 기사의 요약, 원문 링크, 선정 이유를 HTML 형식의 이메일로 발송합니다.

## 동작 과정

1.  **수집**: 네이버 뉴스 API로 24시간 내의 기사를 수집합니다.
2.  **정제**: 의미적 유사도 분석을 통해 중복 기사를 제거합니다.
3.  **크롤링**: 정제된 기사의 원문 링크에서 본문을 추출합니다.
4.  **분석**: OpenAI API가 본문 내용과 사용자 관점을 비교하여 관련성 점수를 부여하고, 상위 기사를 요약합니다.
5.  **발송**: 분석 결과를 HTML 이메일로 생성하여 지정된 주소로 전송합니다.

## 결과물 예시

스크립트 실행 시 아래와 같은 형태로 뉴스 요약 이메일이 발송됩니다.

<img src="assets/email_example.png" alt="이메일 수신 예시" width="400" height="500">

## 사용 기술

-   **Language**: Python 3.10
-   **APIs**: Naver News API, OpenAI API
-   **Libraries**:
    -   `requests`
    -   `python-dotenv`
    -   `trafilatura`
    -   `sentence-transformers`
    -   `openai`

## 프로젝트 구조

```
.
├── main.py             # 전체 프로세스 실행 및 조율
├── news_api.py         # 네이버 뉴스 API 연동
├── news_crawler.py     # 기사 본문 크롤링 및 중복 제거
├── openai_api.py       # OpenAI API 연동 (평가, 요약)
├── email_sender.py     # 이메일 생성 및 발송
├── requirements.txt    # 의존성 라이브러리 목록
└── .env                # 환경 변수 파일
```

## 핵심 코드 예시

### 1. 유사도 기반 뉴스 중복 제거
`sentence-transformers` 라이브러리를 사용하여 기사 제목과 설명의 의미적 유사도를 측정합니다. 코사인 유사도 점수가 임계값 이상이면 중복으로 판단하여 제거하는 로직입니다.

```python
# from openai_api.py
from sentence_transformers import SentenceTransformer, util

def deduplicate_articles(articles, threshold=0.75):
    if not articles:
        return []

    # 기사 제목 + 요약 리스트 추출
    titles = [
        f"title: {article['title']} description: {article['description']}" for article in articles]

    # Sentence Transformer 모델 로드
    model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')

    # 각 제목에 대해 임베딩 생성
    embeddings = model.encode(titles, convert_to_tensor=True)

    unique_indices = []
    for i in range(len(articles)):
        duplicate = False
        for j in unique_indices:
            similarity = util.cos_sim(embeddings[i], embeddings[j]).item()
            if similarity >= threshold:
                duplicate = True
                break
        if not duplicate:
            unique_indices.append(i)

    unique_articles = [articles[i] for i in unique_indices]
    return unique_articles
```

### 2. 메인 작업 실행 함수
뉴스 크롤링, AI 분석, 이메일 생성 및 발송 등 프로젝트의 모든 단계를 순차적으로 호출하고 조율하는 함수입니다.

```python
# from main.py
def job(subject, perspective, recipient_email, articles, publish_count):

    try:
        articles = json.dumps(articles, ensure_ascii=False)

        response_output_text = all_in_one_v2(subject, perspective, articles)
        response_output_text = response_output_text.replace(
            '```json', '').replace('```', '')
        response_articles = json.loads(response_output_text)['articles']
        
        response_articles = [{'title': article['title'], 'content': article['content'],
                              'reason': article['reason'], 'link': article['link']} for article in response_articles]

        html = create_email_html(response_articles)

        # 한국 표준시 (KST) 타임존 설정
        KST = timezone(timedelta(hours=9))
        now = datetime.now(KST)
        today_date = now.strftime("%Y-%m-%d")

        send_email(f'{today_date} {publish_count}번 뉴스 요약입니다.',
                   html, recipient_email)
    except Exception:
        logging.exception('메일 발송 실패!!')
```

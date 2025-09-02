# 📘 법률 PDF RAG 검색 시스템

한국어 법률 문서(소방시설 설치 및 관리에 관한 법률)를 위한 고도화된 RAG(Retrieval-Augmented Generation) 질의응답 시스템입니다.

## ✨ 주요 특징

- 🚀 **3가지 LLM 환경 지원**: OpenAI API, Ollama 서버, 로컬 LLM
- 🔍 **하이브리드 검색**: HyDE(가설적 문서 임베딩) + BM25 앙상블 검색
- 🇰🇷 **한국어 최적화**: 한국어 법률 문서 특화 프롬프트 및 임베딩
- 🌐 **Streamlit 웹 인터페이스**: 직관적인 PDF 업로드 및 질의응답
- 🔧 **유연한 환경 설정**: `.env` 파일로 간단한 환경 전환

## 🏗️ 시스템 아키텍처

### RAG 파이프라인
```
PDF 업로드 → 문서 청킹 → 벡터화 → 하이브리드 검색 → LLM 답변 생성
```

### 하이브리드 검색 시스템
- **HyDE (Dense Retrieval)**: 가설적 답변 생성 후 의미적 유사도 검색
- **BM25 (Sparse Retrieval)**: 키워드 기반 정확한 매칭
- **앙상블**: 0.5:0.5 가중치로 두 방식 결합

## 📋 요구사항

### Python 버전
- Python 3.9 이상

### 필수 라이브러리
```bash
pip install -r requirements.txt
```

### 환경별 추가 요구사항

**OpenAI 환경:**
- OpenAI API 키 필요

**Ollama 서버 환경:**
- 원격 Ollama 서버 접근 권한

**로컬 LLM 환경:**
- 충분한 GPU/CPU 메모리 (최소 8GB RAM 권장)
- NVIDIA GPU (CUDA 지원) - GPU 가속을 위한 선택사항

**GPU 가속 환경 (선택사항):**
- NVIDIA GPU with CUDA support
- CUDA 11.8 이상
- conda 환경 (FAISS GPU 설치용)

## 🚀 빠른 시작

### 가상환경 활성화
reg\Scripts\activate

### 1. 저장소 클론
```bash
git clone <repository-url>
cd lawRAG
```

### 2. 의존성 설치

**기본 설치 (CPU 버전):**
```bash
pip install -r requirements.txt
```

**GPU 가속 설치 (권장 - 더 빠른 성능):**
```bash
# 1. conda 환경에서 FAISS GPU 설치
conda install -c conda-forge faiss-gpu

# 2. 기본 패키지 설치
pip install -r requirements.txt
```

### 3. 환경 설정
`.env` 파일에서 사용할 LLM 환경을 선택하세요:

```env
# 3가지 중 하나 선택
LLM_MODE="openai"    # OpenAI API
LLM_MODE="server"    # Ollama 서버
LLM_MODE="local"     # 로컬 LLM
```

### 4. 애플리케이션 실행
```bash
streamlit run app.py
```

## ⚙️ 환경 설정 상세

### 🤖 OpenAI API 환경 (권장)
```env
LLM_MODE="openai"
OPENAI_API_KEY="your-openai-api-key"
OPENAI_MODEL="gpt-3.5-turbo"
OPENAI_EMBEDDING_MODEL="text-embedding-ada-002"
```

**장점:**
- 높은 품질의 답변
- 빠른 응답 속도
- 안정적인 서비스

### 🖥️ Ollama 서버 환경
```env
LLM_MODE="server"
OLLAMA_BASE_URL="http://115.93.79.114:11434"
OLLAMA_MODEL="qwen3:235b"
```

**사용 가능한 모델:**
- `gpt-oss:120b` - 대용량 모델 (높은 성능)
- `qwen3:235b` - 균형잡힌 모델 (권장)
- `gemma3:27b-it-fp16` - 중간 크기 모델
- `llama3:latest` - 소형 모델 (빠른 응답)

**장점:**
- API 비용 없음
- 다양한 오픈소스 모델 선택
- 서버 리소스 공유

### 💻 로컬 LLM 환경
```env
LLM_MODE="local"
LOCAL_MODEL_NAME="microsoft/DialoGPT-medium"
LOCAL_EMBEDDING_MODEL="sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2"
```

**장점:**
- 완전한 오프라인 작동
- 데이터 프라이버시 보장
- 커스터마이징 가능
- GPU 가속 지원 (CUDA 환경)

### 🚀 GPU 가속 설정 (고성능)
```env
LLM_MODE="local"
FORCE_GPU="auto"
CUDA_MEMORY_FRACTION="0.8"
EMBEDDING_BATCH_SIZE="64"
INFERENCE_BATCH_SIZE="8"
```

**GPU 환경변수 설명:**
- `FORCE_GPU`: GPU 사용 설정 (auto/true/false)
- `CUDA_MEMORY_FRACTION`: GPU 메모리 사용률 제한 (0.1-1.0)
- `EMBEDDING_BATCH_SIZE`: 임베딩 배치 크기 (GPU 메모리에 따라 조정)
- `INFERENCE_BATCH_SIZE`: LLM 추론 배치 크기

## 📁 프로젝트 구조

```
lawRAG/
├── app.py                 # Streamlit 웹 애플리케이션
├── main.py               # 핵심 RAG 시스템 로직
├── requirements.txt      # 의존성 패키지 목록
├── .env                 # 환경 설정 파일
├── CLAUDE.md            # Claude Code 가이드
├── debug_ollama.py      # Ollama 서버 디버깅 도구
├── test_ollama.py       # Ollama 연결 테스트
└── README.md            # 프로젝트 문서 (현재 파일)
```

## 🔧 주요 기능

### 1. 다중 환경 지원
- 환경변수 기반 자동 LLM 환경 감지
- 런타임 시 필요한 라이브러리만 로드
- 충돌 없는 환경 전환

### 2. 고도화된 검색 시스템
- **HyDE 기법**: 질문→가설적답변→벡터검색으로 검색 품질 향상
- **BM25**: 정확한 키워드 매칭으로 검색 보완
- **앙상블**: 두 방식의 장점 결합

### 3. 한국어 법률 특화
- 소방시설법 전문 프롬프트 설계
- **ko-sroberta-multitask**: 한국어 최고 성능 임베딩 모델
- **bge-m3**: 다국어 지원 최신 임베딩 모델 대안
- 한국어 법률 문서 맞춤형 청킹 (조문 구분, 법률 용어 고려)
- 법률 용어 및 조문 인용 최적화

### 4. 사용자 친화적 인터페이스
- 드래그 앤 드롭 PDF 업로드
- 실시간 질의응답
- 참고 문서 출처 표시

## 🔍 사용법

### 기본 사용
1. Streamlit 웹 인터페이스에 접속
2. PDF 파일 업로드 (법률 문서)
3. 질문 입력
4. AI 답변 및 참고 문서 확인

### 고급 설정
- `.env` 파일에서 모델 및 서버 설정 변경
- `main.py`에서 청킹 크기, 검색 수, 가중치 조정 가능

## 🛠️ 디버깅 및 테스트

### Ollama 서버 상태 확인
```bash
python debug_ollama.py
```

### 연결 테스트
```bash
python test_ollama.py
```

### 로그 확인
애플리케이션 실행 시 콘솔에서 다음 정보 확인:
- 선택된 LLM 환경
- 모델 로딩 상태
- 벡터 DB 구축 진행상황
- 검색 및 답변 생성 과정

## 🎯 성능 최적화

### 한국어 법률 문서 최적화 설정
```env
# 청킹 설정 (한국어 법률 문서 특화)
CHUNK_SIZE="800"           # 더 긴 청크 (법률 조문 완성도)
CHUNK_OVERLAP="100"        # 큰 오버랩 (조문 간 연관성)

# 검색 설정
RETRIEVAL_K="5"            # 검색할 문서 수
HYDE_WEIGHT="0.6"          # HyDE 가중치 (의미적 검색 중시)
BM25_WEIGHT="0.4"          # BM25 가중치 (키워드 검색)
```

### 임베딩 모델 성능 비교 (한국어 법률 문서)
```env
# 최고 성능 (한국어 특화)
LOCAL_EMBEDDING_MODEL="jhgan/ko-sroberta-multitask"

# 다국어 지원 고성능
LOCAL_EMBEDDING_MODEL="BAAI/bge-m3"

# 기본 다국어 모델
LOCAL_EMBEDDING_MODEL="sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2"
```

### 모델 선택 가이드
- **정확성 우선**: `gpt-4` (OpenAI) 또는 `gpt-oss:120b` (Ollama)
- **속도 우선**: `gpt-3.5-turbo` (OpenAI) 또는 `llama3:latest` (Ollama)
- **비용 절약**: Ollama 서버 또는 로컬 LLM 사용

## 🔒 보안 고려사항

- `.env` 파일을 Git에 커밋하지 마세요
- API 키는 환경변수로만 관리
- 업로드된 PDF는 세션 종료 시 자동 삭제
- 로컬 모드에서는 데이터가 외부로 전송되지 않음

## 🤝 기여 방법

1. Fork 프로젝트
2. Feature 브랜치 생성 (`git checkout -b feature/AmazingFeature`)
3. 변경사항 커밋 (`git commit -m 'Add some AmazingFeature'`)
4. 브랜치에 Push (`git push origin feature/AmazingFeature`)
5. Pull Request 생성

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

## 🙋‍♂️ 문의 및 지원

- Issues: GitHub Issues 페이지 이용
- 기술 문의: 프로젝트 관리자에게 연락
- 문서 개선 제안 환영

## 실행방법
1. 가상환경 활성화
python -m venv rag
2. 가상환경 실행
rag\Scripts\activate.bat
3. 애플리케이션 파일 실행
streamlit run app.py
---


**Made with ❤️ for Korean Legal Document Analysis**
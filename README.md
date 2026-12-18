# 정현두 | AI·AX 개발자

**같은 기준으로 비교해 고르고, 서버까지 연결하는 AI·AX 개발자입니다.**

잉크젯 출력 설비 18대를 2년 10개월 동안 운영하며, 출력 전에는 영점을 맞추고 출력 중에도 틀어짐을 수시로 확인해 다시 조정했습니다.
개발에서도 같은 방식으로 일합니다. 채택 기준을 먼저 세우고 같은 조건에서 비교해 기술을 고르고, 만든 기능을 백엔드와 배포까지 연결한 뒤에도 실제로 돌아가는지 확인합니다.

- SK네트웍스 Family AI 캠프 33기 수료 (2026.05 ~ 2026.11)
- Email: gusen8684@gmail.com
- Blog: https://blog.naver.com/dlrudfks72

---

## 프로젝트

### A4B · 자연어 기반 AI 에이전트 업무 자동화 플랫폼 (최종 프로젝트, 2026.09 ~ 11)
[저장소 보기](https://github.com/20260528-skn-family-ai-33/SKN33-Final-5Team)

- **문서 파서 비교와 형식별 라우터:** "품질은 동등 이상, 처리 시간이나 메모리는 20% 이상 개선"이라는 채택 기준을 먼저 정하고, 파서 6종을 18개 형식 63개 문서로 같은 조건에서 비교했습니다. 형식마다 맞는 엔진을 고르는 라우터를 설계했습니다.
- **결과:** 기존 고정 구성과 465회씩 실제 업로드로 비교해 처리 시간 합계 82.3% 단축, 공개 PDF 표 정확도(TEDS) 0.35에서 0.98로 개선
- **실패 대응:** 1차 엔진이 실패하면 대체 엔진으로 넘기고, 확신할 수 없는 추출 결과는 원본을 덮어쓰지 않고 검토 대상으로 분리
- **맡은 일:** TypeScript(Node.js) 백엔드, Cognito 로그인과 사용자별 작업 공간 분리, EC2·ECR 자동 배포, RunPod 연동, 관리자 모니터링

### Paper Scholar · 학술 논문 RAG 챗봇 (3·4차 프로젝트, 2026.08 ~ 09)
[저장소 보기](https://github.com/SKN33-4thProject-Team2/Paper_Scholar)

- **번역 병목 개선:** 로컬 번역 모델이 4천 자 조각 하나에 5분 가까이 걸리고 수식·표 보호 토큰이 깨지는 문제를 같은 입력으로 재현해 원인을 기록했습니다. 공개 논문이라 외부 전송 위험이 낮다고 판단해 번역 단계를 NVIDIA Build API로 옮겨 약 15배 빠르게 만들었습니다. (요청 속도 제한과 운영 시 라이선스 비용은 남은 과제로 기록)
- **실패 대응:** 번역을 조각 단위로 나눠 체크포인트를 남기고, 논문 하나가 실패해도 다른 논문의 결과가 지워지지 않도록 수정
- **맡은 일:** Supervisor 플래너와 채팅 UI, Django REST API로 사용자별 서재 분리, GitHub Actions로 바뀐 영역만 EC2에 배포

### 고객 이탈 예측 · 이커머스 재구매 이탈 예측 대시보드 (2차 프로젝트, 2026.07)
[저장소 보기](https://github.com/muniii-62/skn33-2nd-5team)

- 같은 기준으로 후보 모델을 비교해 XGBoost 선택, 테스트 데이터 Recall 0.86 · F1 0.726
- 오탐·미탐 비용 데이터가 없어 Recall 0.85를 운영 가정으로 정하고, ROI 시뮬레이션으로 기준을 점검
- **맡은 일:** 모델 기준 설정, ROI 시뮬레이션 화면을 팀원과 함께 개발

---

## 기술 스택

| 분야 | 기술 |
|---|---|
| AI · Agent | Python, LangGraph, LangChain, Deep Agents, RAG, ChromaDB |
| 문서 AI | MinerU, Docling, PaddleOCR |
| ML | scikit-learn, XGBoost, LightGBM, Streamlit |
| Backend | Django, DRF, TypeScript(Node.js), MySQL, PostgreSQL |
| DevOps | Docker, nginx, GitHub Actions, AWS EC2·ECR·Cognito, RunPod |

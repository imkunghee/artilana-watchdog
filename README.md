# ARTILANA Lens

IP 데이터 기반 창작물 권리위험·시각품질 진단 서비스.

ARTILANA Lens는 생성형 AI 시대에 이미지·캐릭터·디자인 시안의 권리 위험, 공개 노출 위험, 시각 품질 문제를 사전에 점검하는 창작자/기업용 검수 도구입니다.

현재 목표는 "완전한 도용 탐지"가 아니라, 공개 IP 데이터와 시각 분석을 기반으로 위험 신호를 진단하고 제출 가능한 리포트를 만드는 MVP입니다.

---

## 폴더 구조

```
artilana-watchdog/
├── README.md          ← 이 파일. 프로젝트 정의 원본.
├── demo/              ← HTML 데모 파일
├── docs/              ← 전략·기획 문서 (MD)
└── assets/            ← 이미지·로고
```

## 도구별 역할

| 도구 | 역할 |
|------|------|
| **GitHub** | 원본 책상. 코드, README, 결정 기록 |
| **Google Drive** | 제출본 창고. PDF/PPT/가이드 보관 |
| **Claude Code** | GitHub 안에서 코드 정리·수정 |
| **GitHub Copilot** | VS Code 짧은 코드 자동완성 보조 |
| **Gemini** | 긴 문서·이미지·비교 검토 보조 |

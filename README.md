# 멀티모달 대규모 언어모델의 비주얼 초록 판독 연구: 입력 자료

최해원의 석사학위논문 「멀티모달 대규모 언어모델의 비주얼 초록 이해도에 관한 연구」(영남대학교 대학원)에서 사용한 입력 자료입니다.

## 내용

- 논문 100편 (MDPI 52개 학술지)
- 논문마다 저자 제공 비주얼 초록과 AI 생성 비주얼 초록(ChatGPT)의 원본 이미지, 문자 영역 보존 이미지, 문자 전사 텍스트
- 자료를 만든 절차와 프롬프트는 학위논문 제3장에 있습니다.

## 폴더 구조

```
papers.csv          논문 번호 · 제목 · 학술지 · 연도 · DOI · 라이선스
papers/001/ … papers/100/
```

| 파일 | 내용 |
|---|---|
| `author_original.png` | 저자 제공 비주얼 초록 · 원본 이미지 (출처 식별 정보가 노출된 경우 가림) |
| `author_textonly.png` | 저자 제공 비주얼 초록 · 문자 영역 보존 이미지 |
| `author_transcript.txt` | 저자 제공 비주얼 초록 · 문자 전사 텍스트 |
| `ai_original.png` | AI 생성 비주얼 초록(ChatGPT) · 원본 이미지 |
| `ai_textonly.png` | AI 생성 비주얼 초록 · 문자 영역 보존 이미지 |
| `ai_transcript.txt` | AI 생성 비주얼 초록 · 문자 전사 텍스트 |

## 출처와 라이선스

- 저자 제공 비주얼 초록은 각 논문(`papers.csv`의 DOI)에서 가져왔으며, 원 저작물의 CC BY 4.0 라이선스를 따릅니다.
- AI 생성 비주얼 초록과 변환 자료(문자 영역 보존 이미지, 문자 전사 텍스트)는 연구자가 만들었으며 CC BY 4.0으로 공개합니다.

## 인용

최해원 (2026). *멀티모달 대규모 언어모델의 비주얼 초록 판독 연구: 입력 자료* [Data set]. Zenodo. (DOI 발급 후 기입)

---

**English summary.** Input materials for a master's thesis on how multimodal large language models read visual
(graphical) abstracts. For each of 100 MDPI articles: the author-provided and AI-generated (ChatGPT) visual abstracts,
their text-only versions (non-text elements removed), and text transcripts. Author-provided visual abstracts are
reproduced from the original articles under CC BY 4.0; all other materials are released under CC BY 4.0.

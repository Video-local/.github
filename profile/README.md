# 하이라이트 스튜디오

긴 영상에서 **볼 장면만 골라 주는** 개인 프로젝트입니다. LoL 중계나 드라마 한 편을 올리면 장면을 읽어 추천하고, 사람이 검수한 뒤 숏폼으로 만듭니다.

```mermaid
flowchart LR
  subgraph UI["video-ui · 화면"]
    up["영상 올리기"]
    pick["장면 고르기"]
  end
  subgraph AN["video-analyzer · 분석"]
    seg["장면 나누기<br/>받아쓰기"] --> genre["장르별 판독"] --> rec["추천 장면<br/>LLM + 코드 검사"]
    render["숏폼 렌더"]
  end
  subgraph API["video-api · 저장"]
    review["사람 검수"]
  end
  up --> seg
  rec --> review --> pick --> render
```

장르별 판독은 이렇게 다릅니다.

| 장르 | 장르별 판독 |
| --- | --- |
| LoL 중계 | op.gg 경기 정보, 화면 숫자 OCR, 킬 피드로 죽은 선수 찾기 |
| 드라마 | TMDB 출연진, 얼굴 묶기와 배우 맞추기, 목소리로 말한 사람 붙이기 |

## 레포

| 레포 | 역할 | 기술 |
| --- | --- | --- |
| [video-analyzer](https://github.com/Video-local/video-analyzer) | 영상 분석, 장면 추천, 숏폼 렌더 | FastAPI, ffmpeg, faster-whisper, InsightFace, Gemini |
| [video-api](https://github.com/Video-local/video-api) | 결과 저장, 사람 검수, 장면 검색, 숏폼 요청 | Django REST, PostgreSQL, MinIO |
| [video-ui](https://github.com/Video-local/video-ui) | 화면 | Django 템플릿 |
| [dev-workflow](https://github.com/Video-local/dev-workflow) | 세 레포용 Claude Code 플러그인과 스킬 선택 평가 | Claude Code, Python |

## 하이라이트

- 한타 중 사라지는 KDA 대신 킬 피드 아이콘을 맞춰 죽은 선수 **8 → 26/26**
- 숏폼 요청은 작업만 등록하고 바로 응답(**12ms**), 같은 요청은 렌더 없이 기존 결과(**4.3ms**)
- 사람 검수는 분석 결과와 따로 저장해 다시 분석해도 유지
- 스킬 선택 평가와 자동 개선으로 정답 **106번 중 104번**

원본 영상과 만든 숏폼은 비상업 개인 연구용으로만 쓰고 공개·배포하지 않습니다.

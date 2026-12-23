# 너와나의인계고리

간호사가 교대할 때 누가 넘기고 누가 받았는지 남기는 서비스의 설계입니다. 실제 서비스로 개발하지 않았고, 가상 데이터로 눌러 볼 수 있는 데모까지 만들었습니다.

SKALA AI 웹서비스 설계 미니프로젝트 · 혼자 · 2026.09 · [포트폴리오에서 보기](https://hwangjaewon.vercel.app/work/nurse-handover/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.png">
  <img src="docs/architecture.png" alt="화면 11개, API 24개, 테이블 12개의 설계와 같은 이름과 규칙을 쓰는 가상 데이터 데모">
</picture>

## 설계에서 지킨 것

- **열어 본 것과 받은 것을 나눕니다.** 받은 사람이 핵심을 요약해야 확인이 끝납니다.
- **지난 인계를 지우지 않습니다.** 담당이 바뀌면 '대체됨'으로 남기고 새 인계를 만듭니다.
- **확인하지 못한 규칙은 DB에 넣지 않습니다.** 현직 간호사 한 분께 두 번 확인했습니다.

## 데모

설치 없이 `demo/index.html`을 브라우저로 엽니다.

```bash
node demo/js/_smoke.node.js   # 규칙 점검 50개
```

사용 순서는 [`demo/README.md`](demo/README.md)에 있습니다.

## 산출물

| 파일 | 내용 |
|---|---|
| [개요](deliverables/10반_황재원_너와나의인계고리-개요.PDF) | 문제 정의, 화면 흐름, API, DB |
| [API 명세](deliverables/10반_황재원_너와나의인계고리-API.yml) | OpenAPI 3.0.3 |
| [데이터 구조](deliverables/10반_황재원_너와나의인계고리-DB.dbml) | DBML |
| [발표 자료](deliverables/10반_황재원_너와나의인계고리-발표용.PDF) | PDF |

## 한계

병동 한 곳, 간호사 한 분의 이야기로 만든 설계입니다. 수간호사 화면은 확인받지 못했습니다. 모든 이름과 데이터는 가상입니다.

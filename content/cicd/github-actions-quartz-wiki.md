---
title: "[CI/CD] Quartz 기반 기술 위키 GitHub Actions 자동 배포 파이프라인 구축"
date: 2026-04-17
tags: [cicd, github-actions, quartz, automation, runner]
author: 정은후
---

## 1. 개요 (Overview)
개인 기술 위키(Eunhuit-Wiki)의 문서 업데이트 효율화를 위해 GitHub Actions를 활용한 지속적 통합 및 배포(CI/CD) 파이프라인을 구축하였습니다. Quartz 프레임워크의 정적 사이트 생성을 자동화하여 수동 배포의 번거로움을 제거하였습니다.

## 2. 해결 내용 (Resolution Details)
- **Workflow 설계**: `.github/workflows/deploy.yml`을 작성하여 `main` 브랜치 Push 시 자동으로 Quartz 빌드 및 GitHub Pages 배포가 이루어지도록 설정하였습니다.
- **Self-hosted Runner 최적화**: 전용 Runner에서 발생한 종속성 라이브러리 충돌 문제를 해결하기 위해 독립된 컨테이너 환경에서 빌드가 수행되도록 런타임을 조정하였습니다.
- **인덱스 최적화**: 문서 검색 성능 향상을 위해 빌드 단계에서 검색 인덱스를 자동 생성하고 캐싱 전략을 적용하여 사이트 로딩 속도를 개선하였습니다.

## 3. 기대 효과 (Expected Outcome)
- 문서 작성 후 Push만으로 모든 웹 서비스 업데이트가 완료되므로 지식 관리의 편의성이 향상되었습니다. 배포 프로세스의 표준화로 휴먼 에러를 방지하고 최신 지식의 공유 속도를 높였습니다.

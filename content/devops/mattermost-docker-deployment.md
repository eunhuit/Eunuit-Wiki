---
title: "[DevOps] Docker Compose 기반 Mattermost 협업 툴 구축 및 트러블슈팅"
date: 2026-04-17
tags: [docker, docker-compose, mattermost, nginx, devops]
author: 정은후
---

## 1. 개요 (Overview)
사내 원활한 협업을 위해 오픈소스 메신저 플랫폼인 Mattermost를 Docker Compose 기반으로 구축하였습니다. Nginx Proxy Manager를 전면(Front)에 배치하여 SSL 인증 및 도메인 기반 접근 제어를 구현하였습니다.

## 2. 해결 내용 (Resolution Details)
- **Docker 기반 배포**: `docker-compose.yml`을 활용하여 Application, Database, Proxy 컨테이너를 통합 관리하도록 구성하였습니다.
- **DB 호환성 문제 해결**: 구축 중 발생한 PostgreSQL 버전 호환성 이슈를 해결하기 위해 공식 가이드에 명시된 특정 버전(v13)으로 고정하고, 볼륨 마운트 지점의 권한(Owner UID/GID)을 조정하여 데이터 적재 실패 문제를 해결하였습니다.
- **리버스 프록시 연동**: Nginx Proxy를 통해 Webhook 및 WebSocket 통신이 원활하도록 헤더(Upgrade, Connection) 설정을 튜닝하였습니다.

## 3. 기대 효과 (Expected Outcome)
- 컨테이너 기반 구축을 통해 시스템 종속성을 제거하고 이식성을 확보하였으며, 신속한 업데이트 및 백업 프로세스를 정립하여 협업 환경의 안정성을 강화하였습니다.

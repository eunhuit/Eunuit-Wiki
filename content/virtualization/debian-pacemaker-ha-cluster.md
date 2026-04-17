---
title: "[HA] Debian 12.8 기반 Pacemaker 페일오버 클러스터 구축"
date: 2026-04-17
tags: [debian, pacemaker, high-availability, cluster, failover]
author: 정은후
---

## 1. 개요 (Overview)
Debian 12.8 환경에서 서비스의 무중단 운영을 보장하기 위해 Pacemaker 및 Corosync를 활용한 고가용성(High Availability) 페일오버 클러스터를 구축하였습니다. 노드 장애 시 자동 복구 메커니즘을 구현하여 시스템 신뢰성을 확보하는 것을 목표로 합니다.

## 2. 해결 내용 (Resolution Details)
- **클러스터 스택 구성**: Corosync를 통한 노드 간 멤버십 관리 및 Pacemaker를 활용한 리소스 관리를 최적화하였습니다.
- **리소스 에이전트 설정**: 가상 IP(VIP) 및 서비스 데몬에 대한 리소스 에이전트를 구성하고, 노드 간 우선순위 및 스틱키니스(stickiness) 설정을 통해 예기치 않은 리소스 이동을 방지하였습니다.
- **장애 복구 테스트**: 인위적인 노드 Down 테스트(Stonith/Fencing 포함)를 수행하여 30초 이내에 정상적으로 타 노드로 서비스가 전환됨을 확인하고 데이터 정합성을 검증하였습니다.

## 3. 기대 효과 (Expected Outcome)
- 서비스 중단 시간을 최소화하여 비즈니스 연속성을 확보하였으며, 자동화된 페일오버를 통해 운영자의 개입 없이도 시스템 안정성을 유지할 수 있게 되었습니다.

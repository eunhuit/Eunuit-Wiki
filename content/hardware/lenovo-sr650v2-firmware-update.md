---
title: "[Hardware] Lenovo ThinkSystem SR650 V2 펌웨어 오프라인 업데이트 (BoMC)"
date: 2026-04-17
tags: [lenovo, firmware, bomc, sr650v2, hardware]
author: 정은후
---

## 1. 개요 (Overview)
보안이 강화된 폐쇄망 환경에서 운영 중인 Lenovo ThinkSystem SR650 V2 서버의 안정성 확보 및 버그 수정을 위한 펌웨어 업데이트를 수행하였습니다. 외부 네트워크 연결이 불가능한 환경이므로, BoMC(Bootable Media Creator)를 활용한 오프라인 업데이트 방식을 채택하였습니다.

## 2. 해결 내용 (Resolution Details)
- **업데이트 도구 및 매체 준비**: Lenovo BoMC(Bootable Media Creator)를 사용하여 SR650 V2 전용 펌웨어 패키지가 포함된 부팅 가능한 ISO 이미지를 제작하고 USB 미디어에 마운트하였습니다.
- **LXPM 및 RAID 어댑터 업데이트**: 서버 부팅 시 해당 미디어로 진입하여 UEFI, XCC(XClarity Controller), LXPM(Lenovo XClarity Provisioning Manager) 및 RAID 어댑터 펌웨어를 순차적으로 업데이트하였습니다.
- **오프라인 검증**: 업데이트 완료 후 시스템 리부팅을 통해 각 컴포넌트의 펌웨어 버전이 최신 사양으로 정상 반영되었음을 확인하고 RAID 구성을 재검증하였습니다.

## 3. 기대 효과 (Expected Outcome)
- 폐쇄망 환경에서도 하드웨어 제조사의 최신 보안 패치 및 안정성 패치를 적용하여 시스템 가용성을 향상시켰습니다.
- RAID 어댑터 및 시스템 펌웨어 간의 호환성 문제를 해결하여 잠재적인 하드웨어 장애 요소를 사전에 차단하였습니다.

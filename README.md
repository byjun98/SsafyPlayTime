# SsafyPlayTime

> **공개용 저장소 안내**
>
> 포트폴리오용으로 정리한 저장소. 써드파티 Unity 에셋과 상용 플러그인은 제외했고, `client/Assets/_Project`, `client/Packages`, `client/ProjectSettings` 중심의 코드와 설정만 남겨둠. 시연 영상은 포함.

<p align="center">
  <img src="./client/media/SsafyPlayTimeLogo.png" alt="SsafyPlayTime 로고" width="50%">
</p>

Unity + Photon Fusion 기반 **4인 래그돌 파티 배틀 게임**. 캐릭터를 골라 펀치, 발차기, 그랩, 던지기로 싸우고, 블랙홀 폭탄이나 화염 방사기 같은 아이템을 써서 상대를 밀어내는 액션 파티 게임.

**프로젝트 기간**: 2026.02.24 ~ 2026.04.11 (7주)

---

## 내가 맡은 부분

래그돌 물리, 그랩/운반/던지기, 캐릭터 움직임, 네트워크 프레젠테이션 일부, 호스트 마이그레이션 대응.

### 핵심 작업과 풀었던 문제

**액티브 래그돌 상태 제어**
- 부위별 pin/muscle weight 조정, 스턴/다운/운반/피격 상태 전환, wobble/flinch/anchor overlay
- PuppetMaster 위에 단순 애니메이션 재생하면 물리랑 싸우는 문제가 있어서, 부위별 상태값과 IK/pose overlay를 분리해서 해결

**그랩/운반/던지기**
- 손 단위 그랩 → anchor 선택 → stunned target 운반 → release/throw까지의 파이프라인
- 상태가 쉽게 꼬여서, hand-level 처리/carry rig/action state/release 로직을 분리해서 하나의 전투 파이프라인으로 정리

**캐릭터 움직임과 물리 액션**
- 이동 상태 머신, 카메라 기준 이동, procedural punch/kick/headbutt
- active ragdoll과 애니메이션 연결

**네트워크 동기화**
- owner simulation과 proxy presentation 분리, snapshot interpolation 기반 보간
- AOI(`80m`, `10Hz`), Puppet LOD(`15/20/25m`, `0.5초` 체크), 상태 변화만 `0.1초` 간격 전송으로 불필요한 업데이트 줄임
- migration-aware provider 구현

**캐릭터 셋업 자동화**
- humanoid 캐릭터를 PuppetMaster/IK/네트워크 구조에 올리기 위한 에디터 자동화

### 관련 코드

```
Scripts/Character/  BodyPartPhysicsManager, HandGrabHandler, CharacterGrabController,
                    CarryRig, ProceduralGrabArm, ProceduralPunchArm, ProceduralKickLeg,
                    PartyMonsterAnimationDriver
Scripts/Network/    PuppetStateSync, PlayerAOIUpdater, MigrationAwareNetworkObjectProvider
Scripts/Editor/     PuppetMasterAutoSetup
```

> 전체 경로: `client/Assets/_Project/Scripts/` 하위

---

## 시연 영상

대표 시연:

| 영상 | 포인트 |
| --- | --- |
| [던지기](./client/media/throw.mp4) | 그랩 → 운반 → release 흐름 |
| [들기](./client/media/head.mp4) | stunned target 운반 + 래그돌 표현 |
| [날라차기](./client/media/airkick.mp4) | 물리 기반 공중 공격 |

<details>
<summary>전체 영상 목록</summary>

| 영상 | 설명 |
| --- | --- |
| [이동](./client/media/wasd.mp4) | WASD 이동 |
| [펀치](./client/media/punch.mp4) | 기본 펀치 |
| [박치기](./client/media/headbutt.mp4) | 박치기 |
| [날라차기](./client/media/airkick.mp4) | 공중 킥 |
| [던지기](./client/media/throw.mp4) | 그랩 후 던지기 |
| [들기](./client/media/head.mp4) | 머리 위 들기 |
| [아메리카노](./client/media/americano.mp4) | 슈퍼 아머 |
| [화염 방사기](./client/media/flame.mp4) | 화염 방사기 |
| [블랙홀](./client/media/blackhole.mp4) | 블랙홀 폭탄 |
| [커지기](./client/media/bigitem.mp4) | 크기 증가 |
| [작아지기](./client/media/smallitem.mp4) | 크기 감소 |
| [투명화](./client/media/invisibile.mp4) | 투명화 |
| [위성 폭격](./client/media/settlelight%20beam.mp4) | 위성 폭격 |
| [낙하](./client/media/drop.mp4) | 낙하 & 데스존 |

</details>

---

## 기술 스택

| 분류 | 스택 |
| --- | --- |
| Engine | Unity 2022.3.62f3 (URP 14.0), C# |
| Networking | Photon Fusion 2, Photon Realtime |
| Physics & Animation | PuppetMaster, Active Ragdoll, Cinemachine 2.10.6 |
| Assets | PartyMonster Rumble PBR, Epic Toon FX, Polygon Arsenal |
| Backend | Spring Boot, MySQL 8.0, Redis, JWT |
| Infra | Docker, Docker Compose |
| 협업 | Git/GitLab, Jira, Notion, Mattermost |

---

## 프로젝트 구조

```
SsafyPlayTime/
├── client/
│   ├── Assets/_Project/
│   │   ├── Scripts/
│   │   │   ├── Character/    # 래그돌, 그랩, 카메라, 움직임, 애니메이션
│   │   │   ├── Network/      # 상태 동기화, AOI, 호스트 마이그레이션
│   │   │   ├── Game/         # 아이템, 스폰, 게임 흐름
│   │   │   ├── Combat/       # 피격, 데미지, 스턴
│   │   │   ├── Lobby/        # 로비, 방, 캐릭터 선택
│   │   │   ├── Stage/        # 맵 기믹
│   │   │   ├── Performance/  # Puppet LOD
│   │   │   └── Audio/        # 사운드
│   │   ├── Data/
│   │   ├── Prefabs/
│   │   └── Scenes/
│   ├── Packages/
│   ├── ProjectSettings/
│   └── media/
├── docs/
├── tools/
└── README.md
```

---

## 게임 플레이

### 전투 액션

| 액션 | 입력 | 기절 데미지 | 넉백 |
| --- | --- | --- | --- |
| 펀치 | 좌클릭 (짧게) | 12 | 10 |
| 강펀치 | 달리기 + 좌클릭 | 35 | 10 |
| 어퍼컷 | 우클릭 (정지 중) | 28 | 12 |
| 발차기 | 우클릭 (짧게) | 14 | 12 |
| 날라차기 | 공중 + 우클릭 | 36 | 20 |
| 박치기 | 휠 클릭 | 20 | 6 |
| 그랩 | 좌클릭 (길게) | - | - |
| 던지기 | 그랩 + 우클릭 홀드 후 릴리즈 | 15 | 14 |

기절 시스템: 누적 데미지 → 그로기 → 기절 → 자동 회복. 공중/그로기/회복 중 상태에 따라 타격 배율 다름.

### 아이템

| 아이템 | 타입 | 효과 |
| --- | --- | --- |
| 블랙홀 폭탄 | 소모품 | 범위 9m, 적 흡입 + 기절 |
| 커지기 | 소모품 | 1.4배, 넉백 저항 증가 |
| 작아지기 | 소모품 | 0.65배, 이동속도 증가 |
| 아메리카노 | 소모품 | 슈퍼 아머 7초 |
| 화염 방사기 | 장비 | 지속 데미지, 범위 8m, 과열 있음 |
| 투명화 | 소모품 | 7초 투명 (공격 시 해제) |
| 수박 칼 | 장비 | 강한 근접 타격, 내구도 10 |
| 위성 폭격 | 소모품 | 광역 15m, 3초 경고 후 폭격 |

### 스테이지 기믹

트램폴린, 회전 플랫폼, 토네이도, 해수면 상승, 데스존 등. 탈락 후에도 망자 던지기(GhostThrow)로 참여 가능.

### 로비 & 매칭

- 닉네임 입력 → 로비 → 방 생성/입장 (비밀번호 방 지원)
- 캐릭터 선택 (Ssaty, AlG, Fit, Wise, Random) + 3D 프리뷰
- 4인 준비 완료 시 방장이 게임 시작

---

## 시스템 아키텍처

```
┌─────────────────────────────────────────────────────────┐
│                    Unity Client (C#)                     │
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌────────────────────────┐ │
│  │  Lobby   │  │  Game    │  │    Network Layer       │ │
│  │  System  │  │  Logic   │  │  ┌──────────────────┐  │ │
│  │          │  │          │  │  │  Photon Fusion 2  │  │ │
│  │ • Room   │  │ • Combat │  │  │  (Host/Client)   │  │ │
│  │ • Ready  │  │ • Item   │  │  │                  │  │ │
│  │ • Char   │  │ • Stage  │  │  │ • State Sync     │  │ │
│  │   Select │  │ • Spawn  │  │  │ • Input Auth     │  │ │
│  └──────────┘  │ • Score  │  │  │ • Host Migration │  │ │
│                └──────────┘  │  └──────────────────┘  │ │
│                              └────────────────────────┘ │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐   │
│  │  Audio   │  │ Physics  │  │   Presentation       │   │
│  │  System  │  │  Engine  │  │                      │   │
│  │          │  │          │  │ • PuppetMaster       │   │
│  │ • BGM    │  │ • Ragdoll│  │ • Active Ragdoll     │   │
│  │ • SFX    │  │ • Grab   │  │ • Animated Visual    │   │
│  │ • Volume │  │ • Carry  │  │ • Camera Rig         │   │
│  └──────────┘  └──────────┘  └──────────────────────┘   │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                   Backend Services                       │
│                                                         │
│    MySQL 8.0  ──  Spring Boot  ──  Redis  ──  JWT       │
│    (유저 데이터)    (API 서버)      (세션)    (인증)      │
└─────────────────────────────────────────────────────────┘
```

---

## 팀원

| 이름 | 역할 | 담당 |
| --- | --- | --- |
| **변현준** | 팀장 | 래그돌 물리, 네트워크 동기화 |
| 김태현 | 개발 | 아이템 |
| 박준영 | 개발 | 맵 및 매커니즘 |
| 박혜강 | 개발 | 전투 매커니즘, 아이템 |
| 진윤세 | 개발 | 네트워크 동기화 |
| 한민지 | 개발 | UI, 사운드 |

---

## 실행 방법

### 사전 요구사항

- Unity 2022.3.62f3 (LTS)
- Photon Fusion 2 App ID
- Docker & Docker Compose (백엔드)

### 실행

```bash
cp .env.example .env
# .env에 MySQL, Redis, JWT, Spring 설정 입력
```

1. Unity Hub에서 `client/` 폴더를 프로젝트로 추가
2. Photon Fusion App ID를 `PhotonAppSettings`에 입력
3. `Assets/_Project/Scenes/LauncherScene.unity` 열고 Play

---

## 라이선스

[MIT License](./LICENSE)

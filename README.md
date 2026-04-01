# SsafyPlayTime - 래그돌 멀티플레이어 파티 배틀 게임

> 공개용 코드 저장소 안내
>
> 이 저장소는 포트폴리오/코드 공개용으로 정리된 버전입니다.
> 원본 작업 프로젝트에 포함되어 있던 써드파티 Unity 에셋, 상용 플러그인, 샘플/데모 리소스는 공개본에서 제외했습니다.
> 시연용 미디어는 공개 저장소에 유지했습니다.
> 아래 소개 문서는 원본 프로젝트 기준 설명을 포함하며, 현재 공개 저장소에는 `client/Assets/_Project`, `client/Packages`, `client/ProjectSettings` 중심의 코드와 설정만 남겨두었습니다.

<p align="center">
  <img src="./client/media/SsafyPlayTimeLogo.png" alt="SsafyPlayTime 로고" width="50%">
</p>

<br>

## 한 줄 소개

**SsafyPlayTime**은 Unity + Photon Fusion 기반의 **4인 액티브 레그돌 파티 배틀 게임**입니다.  
제가 특히 깊게 맡은 영역은 **레그돌 물리, 그랩/운반/던지기, 캐릭터 움직임과 물리 연출, 네트워크 프레젠테이션/보간 일부, 호스트 마이그레이션 대응 구조**입니다.

<br>

## 내가 맡은 핵심 영역

- **액티브 레그돌 상태 제어**: 부위별 pin/muscle weight, 스턴/다운/운반/피격 상태 전환, wobble/flinch/anchor overlay까지 세밀하게 조정했습니다.
- **그랩/운반/던지기 파이프라인**: 손 단위 그랩 처리, anchor 선택, stunned target 운반, release/throw 안전 처리까지 하나의 전투 상호작용 흐름으로 설계했습니다.
- **캐릭터 움직임과 물리 기반 액션 연출**: 이동 상태 머신, 카메라 기준 이동감, procedural punch/kick/headbutt, active ragdoll과 애니메이션의 연결을 다듬었습니다.
- **네트워크 프레젠테이션과 동기화 일부**: puppet state sync, proxy interpolation, AOI, migration-aware provider 같은 구조를 구현하고 보강했습니다.
- **캐릭터 모델링/셋업 연계**: humanoid 캐릭터를 PuppetMaster/IK/네트워크 구조에 얹기 위한 셋업 자동화와 리그 연결도 다뤘습니다.

## 관련 코드 경로

- `client/Assets/_Project/Scripts/Character/BodyPartPhysicsManager.cs`
- `client/Assets/_Project/Scripts/Character/HandGrabHandler.cs`
- `client/Assets/_Project/Scripts/Character/CharacterGrabController.cs`
- `client/Assets/_Project/Scripts/Character/CarryRig.cs`
- `client/Assets/_Project/Scripts/Character/ProceduralGrabArm.cs`
- `client/Assets/_Project/Scripts/Character/ProceduralPunchArm.cs`
- `client/Assets/_Project/Scripts/Character/ProceduralKickLeg.cs`
- `client/Assets/_Project/Scripts/Character/PartyMonsterAnimationDriver.cs`
- `client/Assets/_Project/Scripts/Network/PuppetStateSync.cs`
- `client/Assets/_Project/Scripts/Network/PlayerAOIUpdater.cs`
- `client/Assets/_Project/Scripts/Network/MigrationAwareNetworkObjectProvider.cs`
- `client/Assets/_Project/Scripts/Editor/PuppetMasterAutoSetup.cs`

<br>

## 대표 시연 먼저 보기

> GitHub README에서는 저장소 내부 `mp4`가 새 페이지에서 열릴 수 있습니다.  
> 면접관이 빠르게 보기 좋은 순서로 대표 시연만 먼저 배치했습니다.

| 우선순위 | 영상 | 포인트 |
| --- | --- | --- |
| 1 | [던지기](./client/media/throw.mp4) | 그랩, 운반, release 타이밍이 보이는 핵심 전투 상호작용 |
| 2 | [들기](./client/media/head.mp4) | stunned target 운반과 active ragdoll 표현 확인 |
| 3 | [날라차기](./client/media/airkick.mp4) | 물리 기반 공격 연출과 공중 액션 감각 확인 |
| 4 | [펀치](./client/media/punch.mp4) | 기본 근접 전투 템포와 피격 반응 확인 |
| 5 | [이동](./client/media/wasd.mp4) | 카메라 기준 이동, 캐릭터 조작감, locomotion 확인 |

<br>

## 기술적으로 풀어낸 문제

- **물리와 애니메이션이 서로 싸우는 문제**: PuppetMaster 위에 단순 애니메이션 재생이 아니라, 부위별 상태값과 IK/pose overlay를 분리해 active ragdoll이 무너지지 않도록 설계했습니다.
- **그랩/운반/던지기에서 상태가 쉽게 꼬이는 문제**: hand-level 처리, carry rig, action state, release/throw 로직을 분리해서 단순 grab 스크립트가 아니라 하나의 전투 파이프라인으로 정리했습니다.
- **멀티플레이 프록시가 끊겨 보이는 문제**: owner simulation과 proxy presentation을 나누고, latest 추종 대신 snapshot interpolation 기반으로 보간했습니다.
- **물리 기반 멀티플레이에서 업데이트가 과해지는 문제**: AOI, Puppet LOD, pooled provider를 적용해 불필요한 네트워크/물리 업데이트를 줄였습니다.

## 정량적으로 말할 수 있는 근거

- **AOI 갱신 주기**: `80m` 반경을 `0.1초(10Hz)` 주기로 갱신
- **Puppet 상태 동기화**: `0.1초` 간격으로 상태 변화만 전송
- **Ragdoll overlay 업데이트**: `0.05초(20Hz)` 간격으로 wobble/flinch/anchor overlay 반영
- **Puppet LOD 기준**: `15m / 20m / 25m`
- **LOD 체크 주기**: `0.5초`
- **Procedural Punch**: `0.17 / 0.09 / 0.27초`, `180f`
- **Procedural Kick**: `0.09 / 0.08 / 0.24초`, `260f`

> 주의: 이 저장소에는 `성능 00% 향상`처럼 전후 비교 벤치마크가 남아 있지 않아, README에는 측정되지 않은 수치를 쓰지 않았습니다.

<br>

## 프로젝트 소개

**SsafyPlayTime**은 Unity와 Photon Fusion 기반의 **래그돌 물리 엔진**을 활용한 **4인 멀티플레이어 파티 배틀 게임**입니다.

플레이어는 귀여운 SSAFY 캐릭터(Ssaty, AlG, Fit, Wise)를 선택하여 다양한 스테이지에서 펀치, 발차기, 그랩, 던지기 등의 전투 액션과 블랙홀 폭탄, 화염 방사기 등 독특한 아이템을 활용해 상대를 물리치는 액션 파티 게임입니다.

래그돌 물리 기반의 예측 불가능한 움직임과 다양한 스테이지 기믹이 결합되어, 매 라운드마다 새로운 재미를 선사합니다.

<br>

## 프로젝트 기간

2026.02.24 ~ 2026.04.11 (7주)

<br>

## 주요 기능

### 래그돌 물리 전투 시스템

- **다양한 공격 액션**: 펀치, 강펀치, 어퍼컷, 발차기, 날라차기, 박치기, 그랩 & 던지기 등 풍부한 전투 모션
- **기절(스턴) 시스템**: 누적 데미지 → 그로기 → 기절 → 자동 회복의 역동적인 전투 흐름
- **PuppetMaster 기반 액티브 래그돌**: 물리 연산과 애니메이션이 자연스럽게 결합된 캐릭터 제어
- **부위별/상태별 타격 배율**: 공중, 그로기, 회복 중 상태에 따른 차별화된 전투 경험

### 아이템 & 스킬 시스템

- **블랙홀 폭탄**: 주변 적을 빨아들이는 광역 폭발 아이템
- **커지기 / 작아지기**: 캐릭터 크기를 변화시켜 전투에 영향을 주는 버프 아이템
- **아이스 아메리카노**: 슈퍼 아머를 부여하는 방어 아이템
- **화염 방사기**: 지속 데미지를 주는 장비형 아이템
- **투명화**: 은밀한 전략을 가능케 하는 잠입 아이템
- **수박 칼**: 근접 무기로 강력한 타격을 가하는 장비형 아이템
- **위성 폭격**: 광역 범위의 강력한 궁극기 아이템

### 다이나믹 스테이지

- **환경 기믹**: 트램폴린, 회전 플랫폼, 토네이도, 해수면 상승, 데스존 등 다양한 맵 기믹
- **랜덤 박스**: 스테이지 곳곳에 스폰되는 아이템 박스
- **망자 던지기(GhostThrow)**: 탈락 후에도 관전하며 참여할 수 있는 모드

### 멀티플레이어 & 네트워크

- **Photon Fusion 2 기반**: 안정적인 실시간 네트워크 동기화
- **로비 시스템**: 방 생성, 비밀번호 방, 공개/비공개 설정, 닉네임 관리
- **호스트 마이그레이션**: 방장 이탈 시 자동으로 호스트를 이관하여 게임 지속
- **캐릭터 선택 & 레디 시스템**: 4종 캐릭터 + 랜덤 선택, 준비 완료 동기화

### 오디오 시스템

- **3채널 볼륨 관리**: Master / 효과음 / 배경음 독립 제어
- **데이터 기반 사운드 연결**: CSV 테이블로 아이템·이펙트 사운드 체계적 관리
- **씬별 배경음악 자동 전환**: 로비 ↔ 인게임 BGM 자동 교체

<br>

## 기술 스택

### **Game Engine**

<img src="https://img.shields.io/badge/Unity 2022.3.62f3-000000?style=for-the-badge&logo=Unity&logoColor=white"> <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white"> <img src="https://img.shields.io/badge/URP 14.0-000000?style=for-the-badge&logo=Unity&logoColor=white">

### **Networking**

<img src="https://img.shields.io/badge/Photon Fusion 2-004480?style=for-the-badge&logo=photon&logoColor=white"> <img src="https://img.shields.io/badge/Photon Realtime-004480?style=for-the-badge">

### **Physics & Animation**

<img src="https://img.shields.io/badge/PuppetMaster-FF6B6B?style=for-the-badge"> <img src="https://img.shields.io/badge/Active Ragdoll-FF6B6B?style=for-the-badge"> <img src="https://img.shields.io/badge/Cinemachine 2.10.6-000000?style=for-the-badge">

### **Assets & Libraries**

<img src="https://img.shields.io/badge/PartyMonster Rumble PBR-FF69B4?style=for-the-badge"> <img src="https://img.shields.io/badge/Epic Toon FX-FF4500?style=for-the-badge"> <img src="https://img.shields.io/badge/Polygon Arsenal-32CD32?style=for-the-badge">

<img src="https://img.shields.io/badge/TextMesh Pro 3.0.6-000000?style=for-the-badge"> <img src="https://img.shields.io/badge/Input System 1.14.2-000000?style=for-the-badge"> <img src="https://img.shields.io/badge/ProBuilder 5.2.4-000000?style=for-the-badge">

### **Backend (환경 구성)**

<img src="https://img.shields.io/badge/MySQL 8.0-4479A1?style=for-the-badge&logo=MySQL&logoColor=white"> <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=Redis&logoColor=white"> <img src="https://img.shields.io/badge/Spring Boot-6DB33F?style=for-the-badge&logo=SpringBoot&logoColor=white"> <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=JWT&logoColor=white">

### **Infrastructure & DevOps**

<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=Docker&logoColor=white"> <img src="https://img.shields.io/badge/Docker Compose-2496ED?style=for-the-badge&logo=Docker&logoColor=white">

### **Communication & Collaboration**

<img src="https://img.shields.io/badge/Git/GitLab-FCA121?style=for-the-badge&logo=Gitlab&logoColor=white"> <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=Jira&logoColor=white"> <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=Notion&logoColor=white"> <img src="https://img.shields.io/badge/Mattermost-0058CC?style=for-the-badge&logo=Mattermost&logoColor=white">

<br>

## 프로젝트 구조

```
SsafyPlayTime/
├── client/
│   ├── Assets/
│   │   └── _Project/                # 공개 가능한 프로젝트 코어 코드/설정/데이터
│   │       ├── Scripts/
│   │       │   ├── Character/       # 레그돌, 그랩, 카메라, 움직임, 애니메이션
│   │       │   ├── Network/         # NetworkPlayer, 상태 동기화, AOI, 마이그레이션 대응
│   │       │   ├── Game/            # 아이템, 스폰, 규칙, 게임 흐름
│   │       │   ├── Combat/          # 피격, 데미지, 스턴 처리
│   │       │   ├── Lobby/           # 로비/방/캐릭터 선택
│   │       │   ├── Stage/           # 맵 기믹과 환경 상호작용
│   │       │   ├── Performance/     # Puppet LOD 등 성능 관리
│   │       │   └── Audio/           # 사운드와 볼륨 제어
│   │       ├── Data/                # 전투/아이템/오디오 데이터 테이블
│   │       ├── Prefabs/
│   │       └── Scenes/
│   ├── Packages/                    # Unity 패키지 설정
│   ├── ProjectSettings/             # Unity 프로젝트 설정
│   └── media/                       # 로고와 시연 영상
├── docs/
├── tools/
├── .env.example
└── README.md
```

<br>

## 게임 플레이 소개

### 캐릭터 선택

4종의 개성 넘치는 SSAFY 캐릭터 중 선택하거나 랜덤 배정으로 게임에 참여합니다.

| 캐릭터    | 이름             | 특징                 |
| ------ | -------------- | ------------------ |
| Ssaty  | **Ssaty (싸티)** | SSAFY를 대표하는 파란 캐릭터 |
| AlG    | **AlG (알지)**   | 귀여운 핑크 캐릭터         |
| Fit    | **Fit (핏)**    | 안경 쓴 노란 캐릭터        |
| Wise   | **Wise (와이즈)** | 초록 캐릭터             |
| Random | **Random**     | 랜덤 배정              |

### 전투 액션

| 액션   | 입력                | 기절 데미지 | 넉백  |
| ---- | ----------------- | ------ | --- |
| 펀치   | 좌클릭 (짧게)          | 12     | 10  |
| 강펀치  | 달리기 + 좌클릭         | 35     | 10  |
| 어퍼컷  | 우클릭 (정지 중)        | 28     | 12  |
| 발차기  | 우클릭 (짧게)          | 14     | 12  |
| 날라차기 | 공중 + 우클릭          | 36     | 20  |
| 박치기  | 휠 클릭              | 20     | 6   |
| 그랩   | 좌클릭 (길게)          | -      | -   |
| 던지기  | 그랩 + 우클릭 홀드 후 릴리즈 | 15     | 14  |

### 아이템

| 아이템    | 타입  | 효과                            |
| ------ | --- | ----------------------------- |
| 블랙홀 폭탄 | 소모품 | 범위 9m, 주변 적 흡입 + 높은 기절 데미지    |
| 커지기    | 소모품 | 크기 1.4배, 넉백 저항 증가, 이동속도 소폭 감소 |
| 작아지기   | 소모품 | 크기 0.65배, 이동속도 증가, 가벼워짐       |
| 아메리카노  | 소모품 | 슈퍼 아머 부여 (7초)                 |
| 화염 방사기 | 장비  | 지속 데미지 (범위 8m, 과열 시스템)        |
| 투명화    | 소모품 | 7초간 투명 (공격 시 해제)              |
| 수박 칼   | 장비  | 강력한 근접 타격 (내구도 10)            |
| 위성 폭격  | 소모품 | 초광역 궁극기 (범위 15m, 3초 경고)       |

<br>

## 화면 구성

### 닉네임 입력 & 로비

- 닉네임 입력 후 로비 진입
- 방 목록 조회, 공개/비공개 방 생성
- 비밀번호(숫자) 기반 비공개 방 입장

### 방(Room) 대기실

- 4인 슬롯 기반 참가자 표시
- 캐릭터 선택 (Ssaty, AlG, Fit, Wise, Random)
- 3D 캐릭터 프리뷰 & 선택 애니메이션
- 준비(Ready) 시스템
- 방장만 게임 시작 가능 (F5 단축키 지원)

### 인게임

- 래그돌 물리 기반 전투
- 아이템 필드 드롭 & 랜덤 박스
- 스테이지 기믹 (트램폴린, 회전 플랫폼, 토네이도 등)
- HUD (체력, 아이템 슬롯 등)

### 게임 종료 & 결과

- 순위 표시 & 결과 화면
- 같은 방으로 재입장 / 로비 복귀 선택

### 설정

- Master / 효과음 / 배경음 개별 볼륨 조절

<br>

## 시연 영상

| 영상                                             | 설명         |
| ---------------------------------------------- | ---------- |
| [이동](./client/media/wasd.mp4)                  | WASD 이동 조작 |
| [펀치](./client/media/punch.mp4)                 | 기본 펀치 공격   |
| [박치기](./client/media/headbutt.mp4)             | 박치기 공격     |
| [날라차기](./client/media/airkick.mp4)             | 공중 킥 공격    |
| [던지기](./client/media/throw.mp4)                | 그랩 후 던지기   |
| [들기](./client/media/head.mp4)                  | 머리 위 들기    |
| [아메리카노](./client/media/americano.mp4)          | 슈퍼 아머 아이템  |
| [화염 방사기](./client/media/flame.mp4)             | 화염 방사기     |
| [블랙홀](./client/media/blackhole.mp4)            | 블랙홀 폭탄     |
| [커지기](./client/media/bigitem.mp4)              | 크기 증가 아이템  |
| [작아지기](./client/media/smallitem.mp4)           | 크기 감소 아이템  |
| [투명화](./client/media/invisibile.mp4)           | 투명화 아이템    |
| [위성 폭격](./client/media/settlelight%20beam.mp4) | 위성 폭격 궁극기  |
| [낙하](./client/media/drop.mp4)                  | 낙하 & 데스존   |

<br>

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

<br>

## 팀원 소개

| 이름      | 역할  | 담당                               |
| ------- | --- | -------------------------------- |
| **변현준** | 팀장  | Unity 클라이언트 개발, 래그돌 물리, 네트워크 동기화 |
| 김태현     | 개발  | Unity 클라이언트 개발, 아이템              |
| 박준영     | 개발  | Unity 클라이언트 개발, 맵 및 매커니즘         |
| 박혜강     | 개발  | Unity 클라이언트 개발, 전투 매커니즘 및 아이템    |
| 진윤세     | 개발  | Unity 클라이언트 개발, 네트워크 동기화         |
| 한민지     | 개발  | Unity 클라이언트 개발,  UI 및 사운드        |

> 

<br>

## 실행 방법

### 사전 요구사항

- **Unity** 2022.3.62f3 (LTS)
- **Photon Fusion 2** App ID 설정
- **Docker & Docker Compose** (백엔드 서비스 실행 시)

### 환경 변수 설정

```bash
# .env.example을 복사하여 .env 생성
cp .env.example .env

# .env 파일을 열고 실제 값을 입력
# MySQL, Redis, JWT, Spring 설정
```

### Unity 클라이언트 실행

1. Unity Hub에서 `client/` 폴더를 프로젝트로 추가
2. Unity 2022.3.62f3로 프로젝트 열기
3. Photon Fusion App ID를 `PhotonAppSettings`에 입력
4. `Assets/_Project/Scenes/LauncherScene.unity`를 열고 Play

<br>

## 라이선스

이 프로젝트는 [MIT License](./LICENSE) 하에 배포됩니다.

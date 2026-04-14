# CHOSUN - 프로젝트 구조 & 개발 가이드

> Unity 2022.3 LTS 기준

---

## 1. Unity 프로젝트 초기 설정

### 필수 패키지 (Package Manager에서 설치)
```
- Universal Render Pipeline (URP)          ← 그래픽 파이프라인
- Cinemachine                              ← 3인칭 카메라
- Input System (New)                       ← 키보드/패드 입력
- NavMesh Components                       ← AI 병사 길찾기
- TextMeshPro                              ← UI 텍스트
- Unity DOTS / Entities (선택)             ← 병사 대규모 시뮬레이션 (2단계)
```

### 권장 Unity 설정
```
- Project Settings → Physics: Layer 설정 (Player, Enemy, Ally, Terrain)
- Project Settings → Input System: New Input System으로 전환
- Render Pipeline: URP Asset 생성 및 적용
```

---

## 2. 폴더 구조

```
Assets/
├── _Scenes/
│   ├── MainMenu.unity
│   ├── HaengJu.unity              ← 행주대첩 (1단계 목표)
│   ├── HanSando.unity             ← 한산도 대첩
│   └── TestBattle.unity           ← 개발용 테스트 씬
│
├── Scripts/
│   ├── Core/
│   │   ├── GameManager.cs         ← 게임 전체 상태 관리
│   │   ├── MissionManager.cs      ← 미션 목표/결과 처리
│   │   ├── BattleManager.cs       ← 전투 시작/종료/병력 집계
│   │   └── SceneLoader.cs         ← 씬 전환
│   │
│   ├── Player/
│   │   ├── PlayerController.cs    ← 이동, 회피, 입력 처리
│   │   ├── PlayerCombat.cs        ← 근접/원거리 공격
│   │   ├── PlayerStats.cs         ← HP, 스태미나, 레벨
│   │   └── HeroSkill.cs           ← 장수별 특수 스킬 베이스
│   │
│   ├── Heroes/                    ← 장수별 스킬 구현
│   │   ├── YiSunsinSkill.cs       ← 이순신: 학익진
│   │   ├── GwonYulSkill.cs        ← 권율: 행주치마
│   │   └── GwakJaeUSkill.cs       ← 곽재우: 홍의장군
│   │
│   ├── AI/
│   │   ├── SoldierAI.cs           ← 기본 병사 AI (상태머신)
│   │   ├── EnemyCommander.cs      ← 왜군 지휘관 AI
│   │   ├── AllyAI.cs              ← 아군 병사 AI
│   │   └── NavMeshAgent 기반
│   │
│   ├── Combat/
│   │   ├── Health.cs              ← HP, 피격, 사망 처리
│   │   ├── DamageSystem.cs        ← 데미지 계산 (병종 상성 포함)
│   │   ├── WeaponBase.cs          ← 무기 베이스 클래스
│   │   ├── MeleeWeapon.cs         ← 근접 무기
│   │   └── RangedWeapon.cs        ← 활/조총
│   │
│   ├── Army/
│   │   ├── ArmyController.cs      ← 플레이어 지휘 명령 처리
│   │   ├── FormationSystem.cs     ← 진형 (전진/방어/돌격)
│   │   ├── Squad.cs               ← 분대 단위 관리
│   │   └── CommandUI.cs           ← 지휘 명령 UI 연결
│   │
│   ├── Naval/                     ← 해전 전용 (2단계)
│   │   ├── ShipController.cs      ← 거북선 조종
│   │   ├── NavalCannon.cs         ← 함포 시스템
│   │   └── FleetFormation.cs      ← 함대 진형
│   │
│   └── UI/
│       ├── HUDManager.cs          ← 전투 HUD
│       ├── MinimapController.cs   ← 미니맵
│       ├── BattleResult.cs        ← 전투 결과 화면
│       └── CommandWheel.cs        ← 지휘 명령 휠 UI
│
├── Prefabs/
│   ├── Player/
│   │   └── Hero_Base.prefab
│   ├── Units/
│   │   ├── Joseon_Spearman.prefab
│   │   ├── Joseon_Archer.prefab
│   │   ├── Joseon_Cavalry.prefab
│   │   ├── Wae_Musketeer.prefab
│   │   └── Wae_Samurai.prefab
│   ├── Projectiles/
│   │   ├── Arrow.prefab
│   │   ├── Musket_Ball.prefab
│   │   └── Cannonball.prefab
│   └── VFX/
│       ├── BloodSplatter.prefab
│       ├── CannonSmoke.prefab
│       └── FireEffect.prefab
│
├── Data/                          ← ScriptableObject 데이터
│   ├── UnitData/
│   │   ├── SO_Spearman.asset
│   │   ├── SO_Archer.asset
│   │   └── SO_Musketeer.asset
│   ├── HeroData/
│   │   ├── SO_YiSunsin.asset
│   │   └── SO_GwonYul.asset
│   └── MissionData/
│       └── SO_HaengJuBattle.asset
│
├── Art/
│   ├── Models/                    ← 3D 모델 (에셋스토어 구매)
│   ├── Textures/
│   ├── Animations/
│   └── Materials/
│
└── Audio/
    ├── BGM/
    ├── SFX/
    └── Voice/
```

---

## 3. 핵심 클래스 설계

### 3-1. 상태머신 기반 병사 AI

```
SoldierAI 상태:
IDLE → PATROL → CHASE → ATTACK → FLEE(사기 0)
                   ↓
              FORMATION (지휘 명령 수신 시)
```

### 3-2. 데미지 시스템 (병종 상성)

```
조총병 → 기병 (강함)
기병   → 창병 (강함)  
창병   → 조총병 (강함, 근접 시)
화포   → 밀집 보병 (강함)
```

### 3-3. 지휘 명령 흐름

```
플레이어 입력 (단축키/UI)
        ↓
ArmyController.IssueCommand(CommandType)
        ↓
Squad[] 순회 → 각 Squad.ExecuteCommand()
        ↓
SoldierAI.SetState(FormationState)
```

---

## 4. ScriptableObject 데이터 구조

### UnitData.cs
```csharp
[CreateAssetMenu(fileName = "UnitData", menuName = "CHOSUN/Unit Data")]
public class UnitData : ScriptableObject
{
    public string unitName;
    public UnitFaction faction;      // JOSEON, WAE
    public UnitType unitType;        // SPEARMAN, ARCHER, CAVALRY 등
    public float maxHP;
    public float attackDamage;
    public float attackRange;
    public float moveSpeed;
    public float attackSpeed;
    public UnitType strongAgainst;   // 상성 강함
    public UnitType weakAgainst;     // 상성 약함
    public float moraleDrainRate;    // 사기 감소 속도
}
```

### HeroData.cs
```csharp
[CreateAssetMenu(fileName = "HeroData", menuName = "CHOSUN/Hero Data")]
public class HeroData : ScriptableObject
{
    public string heroName;
    public string heroNameKorean;
    public float maxHP;
    public float attackDamage;
    public float moveSpeed;
    public float skillCooldown;
    public float auraRadius;         // 아우라 영향 범위
    public float moraleBonus;        // 아군 사기 보너스
    public Sprite heroPortrait;
    public string heroDescription;
}
```

---

## 5. 개발 로드맵

### Phase 1 - 프로토타입 (1~2개월)
- [ ] Unity 프로젝트 생성 (URP, 패키지 설치)
- [ ] PlayerController.cs - 기본 이동/카메라
- [ ] PlayerCombat.cs - 근접 공격
- [ ] Health.cs - HP 시스템
- [ ] SoldierAI.cs - 기본 AI (추적/공격)
- [ ] 테스트 씬에서 플레이어 vs 적 10명 전투

### Phase 2 - 핵심 시스템 (2~3개월)
- [ ] ArmyController.cs - 지휘 명령
- [ ] FormationSystem.cs - 진형
- [ ] DamageSystem.cs - 병종 상성
- [ ] 조선군 3종 + 왜군 2종 구현
- [ ] 기본 HUD UI

### Phase 3 - 버티컬 슬라이스 (3~4개월)
- [ ] 행주대첩 미션 완성
- [ ] 권율 장수 + 특수 스킬
- [ ] 미션 목표/결과 시스템
- [ ] 기본 사운드/VFX

### Phase 4 - 확장 (지속)
- [ ] 이순신/곽재우 추가
- [ ] 해전 시스템
- [ ] 나머지 챕터

---

## 6. 추천 에셋스토어 목록

### 유료 (구매 추천)
| 에셋 | 용도 | 검색 키워드 |
|------|------|------------|
| 조선/동양 캐릭터 팩 | 병사 모델 | "Korean warrior", "samurai pack" |
| Fantasy Battle Pack | 무기/갑옷 | "medieval armor pack" |
| Terrain Tools | 지형 | "terrain heightmap" |
| Battle SFX | 전투 효과음 | "war sound effects" |

### 무료
| 에셋 | 용도 |
|------|------|
| Unity Terrain Samples | 지형 기본 |
| Starter Assets - Third Person | 3인칭 이동 참고 |
| Kay Kit (무료 로우폴리) | 프로토타입 임시 모델 |

---

## 7. 개발 시작하기 (집에서 클론 후)

```bash
# 1. 클론
git clone https://github.com/Kanghungu/CHOSUN.git

# 2. Unity Hub에서 프로젝트 열기
# Unity 2022.3 LTS 버전으로 열기

# 3. Package Manager에서 패키지 설치
# Window → Package Manager → 위 목록 설치

# 4. TestBattle 씬부터 시작
# Assets/_Scenes/TestBattle.unity 열기
```

### 첫 번째 개발 목표
`TestBattle.unity` 씬에서 플레이어가 이동하며 더미 적을 공격하는 것까지 구현

---

## 8. 협업 규칙 (Claude와 개발 시)

1. **코드 작성**: Claude가 전담 (C# 스크립트 전체 작성)
2. **씬 구성**: 개발자(사용자)가 Unity Editor에서 직접
3. **에셋 배치**: 개발자가 직접 (Claude는 구조/위치 안내)
4. **테스트 피드백**: 개발자가 플레이 후 결과 공유 → Claude가 수정

### 개발 요청 방법
```
"PlayerController.cs 작성해줘"
"SoldierAI에 사기 시스템 추가해줘"
"행주대첩 미션 로직 구현해줘"
```

---

*문서 버전: v0.1 | 최초 작성: 2026-04-14*

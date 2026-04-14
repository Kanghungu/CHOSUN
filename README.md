# CHOSUN (조선)

> 임진왜란을 배경으로 한 3인칭 전장 액션 게임  
> Inspired by 임진록 × Kingmakers

---

## 게임 소개

1592년 임진왜란. 조선을 침략한 왜군에 맞서 장수를 직접 조종하며 수백 명의 병사를 이끄는 3인칭 전장 게임.

플레이어는 이순신, 권율, 곽재우 등 역사 속 장수가 되어 전장을 직접 누비고, 아군 병사에게 명령을 내려 전세를 뒤집는다.

---

## 개발 환경

| 항목 | 버전 |
|------|------|
| Unity | 2022.3 LTS |
| Render Pipeline | URP |
| Input System | New Input System |
| 언어 | C# |

---

## 문서

| 문서 | 설명 |
|------|------|
| [GAME_DESIGN.md](./GAME_DESIGN.md) | 전체 게임 기획 (장수, 병종, 미션, 시스템) |
| [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) | Unity 폴더 구조, 클래스 설계, 개발 로드맵 |

---

## 시작하기

```bash
git clone https://github.com/Kanghungu/CHOSUN.git
```

1. Unity Hub에서 `2022.3 LTS` 버전으로 프로젝트 열기
2. Package Manager에서 필수 패키지 설치 ([PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) 참고)
3. `Assets/_Scenes/TestBattle.unity` 씬부터 시작

---

## 개발 현황

- [x] 게임 기획 문서 완성
- [x] 프로젝트 구조 설계
- [ ] Unity 프로젝트 생성
- [ ] PlayerController 구현
- [ ] 기본 전투 시스템
- [ ] 병사 AI

---

## 개발자

- **기획/테스트**: Kanghungu  
- **코드 개발**: Claude (Anthropic)

---

*개발 시작: 2026-04-14*

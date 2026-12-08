# ADR 0004: VR 이동 프로젝트 방향 — 프레임 유지와 이동 설계로 자유도와 편안함을 함께 얻기

- **상태**: 제안 (방향만 결정, 세부 미정)
- **날짜**: 2026-12-08

## 배경

기존 VR 게임 사례를 조사하면서, 이동 자유도와 멀미 사이에서 게임들이 한쪽을 포기한다는 점을 발견했다.

### 사례 비교

| | Titanfall 2 VR 모드 (팬 모드, 2026) | 크로스파이어: 시에라 스쿼드 (스마일게이트, 2023) |
|---|---|---|
| 기본 방향 | 원작의 빠른 이동을 거의 그대로 유지 | 이동 자유도를 크게 줄임 |
| 이동 요소 | 벽 타기, 이단 점프, 슬라이딩, 갈고리 | 달리기 없음. "VR 건슈팅 아케이드 같다"는 평 |
| 멀미 대응 | 스냅 회전 정도만 확인됨 | 멀미 방지 모드와 일반 모드 분리, 짧은 미션 단위 |
| 대상 | 멀미에 강한 숙련자 | PSVR2의 폭넓은 콘솔 사용자 |
| 평가 | 극찬과 "멀미 주의"가 함께 나옴 | Metacritic 71, OpenCritic 72, 추천 비율 13%. 편하지만 자유가 없다는 지적 |

- **Titanfall**: 멀미를 감수하고 자유도를 택했다. "적응할 만하다"는 평은 멀미를 해결했다는 뜻이 아니다. 리뷰어 대부분이 VR 숙련자이고 반복 노출로 멀미가 줄어드는 적응("VR 다리")이 작용했을 가능성이 크다. 그래도 버틸 만했던 이유는 (내 해석) 이동이 모두 플레이어가 직접 한 것이어서 예측할 수 있었고, 프레임이 안정적이어서 기술적 멀미 없이 이동 멀미만 남았기 때문으로 보인다.
- **시에라 스쿼드**: 자유도를 포기하고 편안함을 택했다. 모두에게 같은 제약을 걸어서 숙련자에게는 단조롭다는 평을 받았다. 이동 방식의 세부(텔레포트, 비네트 여부 등)는 공개 자료로 확인하지 못했다.
- **결론**: 두 사례 모두 "자유도와 편안함을 둘 다" 해결하지 못했다. 이 빈자리를 프로젝트 주제로 삼는다.

### 멀미의 두 종류

처음에는 "프레임 유지를 완벽하게 하면 멀미가 줄어든다"고 생각했지만, 멀미는 원인이 두 가지이고 해결 방법이 다르다.

| 종류 | 원인 | 해결 방법 |
|---|---|---|
| 기술적 멀미 | 프레임 드랍, 지연, 화면 끊김 → 머리를 돌렸는데 화면이 늦게 따라옴 | 성능 최적화 (프레임 유지) |
| 이동 멀미 | 눈은 움직인다고 하는데 전정기관은 가만히 있다고 하는 감각 충돌 | 이동 설계와 편의 장치 |

120fps를 완벽히 유지해도 조이스틱으로 달리고 점프하면 이동 멀미는 그대로 생긴다. 프레임 유지는 **바닥**이고, 그 위에 이동 설계가 필요하다.

### 이동 멀미를 키우는 요인

| 요인 | 이유 |
|---|---|
| 가속도 변화 | 전정기관은 일정한 속도보다 속도 변화를 감지한다. 벽 타기 곡선, 점프, 착지가 대표적 |
| 회전 | 직선 이동보다 훨씬 어지럽다 |
| 수직 이동 | 점프와 낙하는 특히 강하다 |
| 원치 않는 카메라 움직임 | 피격 반동, 강제 연출 |
| 이동 속도 | Meta 가이드는 미끄러지는 이동의 최고 속도로 4~6m/s 정도를 권장 |

## 결정

**"성능으로 기술적 멀미를 없애고, 이동 설계로 이동 멀미를 줄이면서, 이동 자유도(달리기, 점프, 오르기 등)를 높인다"**를 VR 프로젝트의 방향으로 삼는다. 목표는 "자유도는 Titanfall처럼, 편안함은 시에라 스쿼드처럼"이다.

두 축으로 나눠 진행한다.

### 축 1: 프레임 유지 (기술적 멀미 제거)

- 90Hz 기준 프레임 예산 11.1ms
- 기준은 평균 fps가 아니라 **전체 프레임의 99% 이상이 예산 안**. 빠르게 이동할 때와 전투가 몰릴 때도 지켜야 한다
- 후보 기법: Forward 렌더러, Instanced Stereo / Mobile Multiview, MSAA, 포비티드 렌더링, LOD·컬링·드로우콜 감소, 동적 해상도
- 측정 도구: `stat unit`, Unreal Insights, GPU Visualizer (Quest라면 OVR Metrics Tool)

### 축 2: 이동 설계 (이동 멀미 감소)

| 방식 | 내용 | 멀미 | 자유도 | 난이도 |
|---|---|---|---|---|
| A. 자유 이동 + 편의 장치 묶음 | 조이스틱 이동에 동적 비네트, 스냅 회전, 가속 없는 속도 변화, 시야 기준점(콕핏, 헬멧 테두리)을 조합 | 중간 | 높음 | 중간 |
| B. 몸을 쓰는 이동 | 팔 이동(Gorilla Tag식), 벽 오르기, 팔 흔들어 달리기. 실제 몸이 움직여 감각 충돌이 적다 | 낮음 | 높음 | 높음 (물리 손 필요) |
| C. 하이브리드 + 적응형 편의 시스템 | A와 B를 함께 두고, 이동 종류별로 편의 장치 강도를 따로 조정. 입문/보통/숙련 프리셋 제공 | 사용자별 최적화 | 가장 높음 | 가장 높음 |

**추천: C를 목표로 하되 A → B 일부(오르기 등) → C의 프리셋 순서로 단계적으로 쌓는다.** 시에라 스쿼드의 한계(모두에게 같은 제약)를 편의 장치를 시스템화해 사람마다 조절하게 하는 방식으로 보완한다. (최종 선택은 미정)

### 설계 아이디어

- **이동 종류별 대응**: 일정 속도 걷기는 거의 그대로 두고, 가속·점프·낙하·회전 순간에만 편의 장치를 강하게 건다. 모든 이동에 같은 제약을 걸지 않으니 자유도를 덜 희생한다
- **예측 가능한 움직임**: 점프 궤적을 일정하게 하고, 카메라 흔들림과 기울기는 뺀다. 피격 반동은 화면 대신 손과 진동으로 전달한다
- **적응을 돕는 설계**: 튜토리얼과 초반 레벨에서 이동 강도를 점진적으로 올린다. Titanfall이 숙련자만 즐길 수 있었던 한계를 보완한다
- **측정으로 검증**: 표준 멀미 설문 **SSQ**(Simulator Sickness Questionnaire)로 "편의 장치 없음 대 있음"을 비교한다. 기술적 멀미를 먼저 0으로 만들어야 편의 장치의 효과를 제대로 측정할 수 있다

## 미정 사항 (다음에 결정)

1. **대상 플랫폼**: PC VR(성능 여유, 빠른 개발) 대 Quest 단독형(성능 확보가 어렵지만 "프레임 유지" 이야기가 강해짐). 추천은 Quest 3 단독형을 목표로 하고 개발 중에는 PC 연결(Link)로 테스트하는 방식. 보유 기기에 따라 결정한다
2. **이동 방식 범위**: 위 A/B/C 중 어디까지 할지
3. **게임 형태**: 전투를 넣을지, 이동 자체가 핵심인 파쿠르·탐험 형태로 범위를 좁힐지
4. **Application SpaceWarp 허용 여부**: 쓰면 쉬워지지만 "진짜 프레임 유지"라는 이야기는 약해진다

## 학습 트랙과의 연결

- **주력(렌더링)**: 프레임 예산, Instanced Stereo, 포비티드 렌더링, SpaceWarp는 XR 렌더링 단계의 내용을 직접 적용하는 자리다
- **연결·교양(지각, Presence)**: 감각 충돌 이론, 주변시야 지각(비네트가 왜 효과가 있는가)을 실제 설계 판단에 쓰는 자리다
- 구현은 README 원칙대로 별도 저장소에 두고, 이 저장소에는 분석과 결정 기록만 남긴다

## 참고 자료

- [Road to VR - Titanfall 2 VR Mod](https://www.roadtovr.com/titanfall-2-vr-mod-circuitlord/)
- [UploadVR - Titanfall 2 VR mod review](https://www.uploadvr.com/titanfall-2-vr-mod-review-a-flatscreen-classic-trades-power-for-presence/)
- [vr.org - Titanfall 2 VR mod install guide](https://vr.org/articles/titanfall-2-vr-mod-how-to-install-circuitlord-northstar-2026)
- [PSU - Crossfire: Sierra Squad PSVR 2 Review](https://www.psu.com/reviews/crossfire-sierra-squad-review-psvr-2/)
- [Way Too Many Games - Crossfire: Sierra Squad Review](https://waytoomany.games/2023/10/05/review-crossfire-sierra-squad/)
- [OpenCritic - Crossfire: Sierra Squad](https://opencritic.com/game/15449/crossfire-sierra-squad)
- [Metacritic - Crossfire: Sierra Squad (PS5)](https://legacy.prod.metacritic.com/game/playstation-5/crossfire-sierra-squad/critic-reviews)
- [Meta - Locomotion best practices](https://developers.meta.com/horizon/design/locomotion-best-practices/)
- [Meta - Locomotion comfort and usability](https://developers.meta.com/horizon/design/locomotion-comfort-usability/)
- [Meta IWSDK - Slide locomotion](https://developers.meta.com/horizon/documentation/iwsdk/concepts/locomotion/slide/)

출처 대부분은 2023~2026년 언론 보도와 리뷰이고, 일부는 AI(Claude)와의 대화에서 검색으로 정리한 것이다. 인용 전에 원문으로 다시 확인한다.

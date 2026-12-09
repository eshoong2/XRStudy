# ADR 0005: 진로를 2단계로 나누고 학습 우선순위를 조정

- **상태**: 승인 (ADR 0001의 주력 트랙 결정을 일부 대체)
- **날짜**: 2026-12-09

## 배경

2026-12-08, 취업 목표를 **VR 모드를 개발하는 스튜디오 또는 VR 게임 스타트업 입사**로 정했다. 이 목표가 현실적인지 판단하려고 채용 시장을 조사했다 (2026-12-08~09, AI와 웹 검색으로 정리).

### 조사 결과

**VR 채용 시장**
- 국내 VR 게임사 중 확인된 곳은 Unity 5곳(데브즈유나이티드게임즈, 픽셀리티, 스코넥, 스토익 등), Unreal 3곳(스마일게이트 VR, 컴투스로카, 베어앤스컹크)이다. Unreal을 쓰는 곳들은 대부분 VR 신작이 없거나 위축된 상태다
- **지금 바로 지원할 수 있는 국내 신입 VR 프로그래머 공고는 확인되지 않았다.** 과거 공고도 대부분 경력 2~3년 이상이었다
- 해외 VR 포팅 스튜디오(Flat2VR 등)는 원격 근무지만 EU·UK 거주자를 우대하고, 프로그래머는 대부분 시니어다. 한국 거주자가 지원할 수 있는 해외 원격 정규직 근거는 찾지 못했다
- 업계는 침체기다. Meta는 2026년 1월 Reality Labs 약 10%를 감원하고 VR 스튜디오 3곳을 폐쇄했다. nDreams, XR Games 등도 대규모 감원을 했다
- 긍정적 신호: Flat2VR Studios가 VR 모더들을 영입해 공식 VR 포팅을 시작했다. 모드 제작이 VR 포팅 업계로 들어가는 실제 경로다

**렌더링·최적화 포트폴리오의 가치**
- 신입 렌더링 전문 직무는 매우 드물다. 국내 그래픽스·엔진 공고 약 12건 중 신입이 지원할 수 있는 것은 2~3건(크래프톤 공채의 모바일 엔진 직무, Jr. 계약직, 전문연구요원)뿐이었다
- 반면 "모바일 최적화, 프로파일링, 셰이더 기초"는 클라이언트 공고(주로 경력)의 자격·우대사항에 반복해서 나온다. **게임플레이 직군의 플러스알파로는 효과가 크다**
- VRS, 포비티드 렌더링을 언급한 국내 게임사 공고는 없었다. 이 기술은 VR 회사로 옮길 때의 무기다
- 국내 고사양 모바일 게임(MMORPG)은 UE 기반이 주류다

**AI 시대의 포트폴리오**
- "적당히 완성된 게임"의 신호 가치는 AI 때문에 떨어지고 있다. 엔씨·넥슨 공채는 AI 활용 역량 평가를 도입했다
- 차별화 요소는 실기기 측정 결과, 사람 대상 검증, 결정 기록, 드문 조합의 깊이, 실제 공개다

## 비교한 대안

| 대안 | 장점 | 단점 |
|---|---|---|
| A. VR 회사에 신입으로 바로 지원 | 목표에 가장 빠르게 닿는다 | 신입 공고가 거의 없고, 업계가 침체기이며, 국내는 Unity 위주다 |
| B. 렌더링 전문 신입으로 지원 | 관심 분야(모바일 GPU, 포비티드 렌더링)와 일치한다 | 신입 자리가 매우 드물어 지원 가능한 회사가 크게 줄어든다 |
| **C. 2단계 경로: 게임플레이 프로그래머로 취업 → VR로 이동** | 신입 수요가 상대적으로 넓다. VR 공고가 요구하는 경력·출시 경험·모바일 최적화를 1단계에서 채운다 | VR에서 멀어질 위험이 있어 개인 VR 프로젝트를 꾸준히 이어 가야 한다 |

## 결정

**C안**을 택한다.

1. **1단계**: UE5 C++ 게임플레이(클라이언트) 프로그래머로 일반 게임사에 취업해 2~3년 경력과 출시 경험을 쌓는다
2. **2단계**: 그 뒤 VR 스튜디오로 옮긴다. 국내 Unity 기반 VR 회사를 노린다면 그때 Unity를 추가로 익힌다
3. **엔진은 UE5 C++를 유지한다.** 국내 고사양 모바일·PC 게임사 수요와 맞고, 해외 Unreal 계열 VR·포팅 스튜디오로도 이어진다
4. **포지셔닝**: "VR 게임을 만들고 싶어서, 프레임 유지까지 책임지는 게임플레이 프로그래머가 되려 한다." 렌더링·모바일 GPU 최적화는 주력이 아니라 **차별화 무기**로 둔다

### 학습 우선순위

| 순위 | 공부 | 비고 |
|---|---|---|
| 1 | 기본기: C++, 자료구조·알고리즘과 코딩테스트, 게임 수학 | 주력 트랙 0단계(수학 기반)는 그대로 이어 간다 |
| 2 | UE5 게임플레이: 프레임워크, GAS, 애니메이션, AI, UMG, 데이터 중심 설계 | 프로젝트를 만들며 익힌다 |
| 3 | 네트워크: 리플리케이션, RPC, 서버 권한, 클라이언트 예측 | |
| 4 | 성능: Unreal Insights, 모바일 기기 프로파일링, Scalability | 차별화 무기 |
| 5 | VR 감각: VR 게임 플레이와 기록, UE OpenXR 기초 | 가볍게 병행. 적응 전의 첫인상을 기록한다 |
| 보류 | 렌더링 심화: 주력 트랙 1~6단계, `SoftRasterizer` | 첫 취업 뒤로 미루거나 선택 사항으로 둔다 |

### ADR 0001에서 바뀌는 점

- **유지**: 주력 트랙 0단계(수학 기반). 게임플레이에도 그대로 필요하다
- **변경**: 렌더링은 "주력"에서 "차별화 무기"로 비중을 낮춘다. 렌더링 지식은 모바일 최적화 사례 연구에 필요한 만큼만 공부한다
- **보류**: 주력 트랙 1~6단계의 순서대로 깊이 공부하기, `SoftRasterizer` 저장소 생성(ADR 0002)
- [ADR 0004](0004-vr-locomotion-comfort-project.md)(VR 이동 프로젝트)는 2단계 준비용으로 유지한다

## 결과

- 포트폴리오 구현은 새 저장소 **`GameplayPortfolio`**에서 진행한다. 프로젝트 구성에 관한 결정은 그 저장소의 결정 기록에 남긴다 (ADR 0002의 "구현은 별도 저장소" 원칙과 같다)
- 로드맵(`roadmap/00-overview.md`, `roadmap/main-rendering.md`)과 README의 학습 트랙 설명은 이 결정에 맞게 나중에 고친다

## 참고 자료

조사에 쓴 주요 출처다. 대부분 검색으로 정리했으므로 인용 전에 원문을 다시 확인한다.

- 국내 VR: [잡코리아 스코넥 채용](https://m.jobkorea.co.kr/company/45584849/Recruit), [원티드 데브즈유나이티드게임즈](https://www.wanted.co.kr/company/5887), [KOCCA 베어앤스컹크](https://welcon.kocca.kr/en/directory/company/bearskunk--5051)
- 해외 VR: [Android Central - Flat2VR Studios의 모더 영입](https://www.androidcentral.com/gaming/virtual-reality/flat2vr-studios-hires-talented-vr-modders-for-licensed-quest-ports), [UploadVR - Meta 스튜디오 폐쇄](https://uploadvr.com/meta-closes-twisted-pixel-armature-sanzaru-games), [Road to VR - nDreams 폐쇄](https://roadtovr.com/ndreams-studio-closures-layoffs-2026)
- 렌더링 채용: [크래프톤 2025 신입채용 (바이라인)](https://byline.network/2025/03/4-287/), [시프트업 니케 전투 클라 공고](https://www.gamejob.co.kr/Recruit/GI_Read_Comt_Ifrm?gno=284969), [Jeremy Ong - 그래픽스 엔지니어 지망생에게](https://dev.to/jeremyong/recommendations-for-aspiring-graphics-engineers-42m3), [Game Developer - How to become a graphics programmer](https://gamedeveloper.com/programming/how-to-become-a-graphics-programmer-in-the-games-industry)
- 현업 조언: [인프런 현업 강사 답변 (2023)](https://www.inflearn.com/questions/847098), [인프런 현업 강사 답변 (2025)](https://www.inflearn.com/community/questions/1722532/왜-클라-공부하는데-그래픽스가-시너지가-좋은건가요)
- 모바일 엔진 분포: [게임메카](https://www.gamemeca.com/view.php?gid=501425)

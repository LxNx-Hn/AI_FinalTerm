# CODE BLUE 보스전 PPO 강화학습

컴퓨터게임 수업 과제로 직접 만든 2D 격자 액션 게임 CODE BLUE의 보스전에서, 사람과 같은 관측·조작 조건으로 보스를 처치하는 에이전트를 Unity ML-Agents PPO로 학습한 프로젝트입니다.

> - **내 역할**: 단독 수행 (게임 환경 제작, 관측·행동·보상 설계, PPO 학습, 결과 분석과 발표 자료 작성)
> - **대표 결과**: 100만 스텝 학습, 전체 892판 중 199판 클리어(22.3%), 마지막 100판 클리어율 80%
> - **근거**: [`docs/rl_final/PPO_1M_CLEAR_FINAL_REPORT.md`](docs/rl_final/PPO_1M_CLEAR_FINAL_REPORT.md)

## 최종 산출물

- 보고서: `docs/rl_final/PPO_1M_CLEAR_FINAL_REPORT.md`
- 산출물 목록: `docs/rl_final/FINAL_ARTIFACT_MANIFEST.md`
- PPT: `presentations/final/CODE_BLUE_RL_FINAL.pptx`
- PPT 미리보기: `presentations/final/previews`
- PPT 생성 스크립트: `presentations/final/build_code_blue_final_ppt.mjs`
- PPT 이미지 자산: `presentations/final/assets`
- 학습 결과 그래프: `docs/rl_final/figures`

## 발표 영상

YouTube에서 바로 볼 수 있습니다.

- [에이전트 플레이: 학습 단계별 변화](https://youtu.be/Z8J5FgpiIC8) (0:20 100K, 1:03 300K, 2:21 500K, 3:43 1M, 4:33 부록)
- [사람 플레이](https://youtu.be/coZqrOBU-jg)

저장소에 있는 원본 파일:

- 영상 1 초기 정책: `videos/01_initial_policy.mp4`
- 영상 2 중기 규칙 학습: `videos/02_learning_progression.mp4`
- 영상 3 중기 패턴 학습: `videos/03_mid_pattern_learning.mp4`
- 영상 4 후기 2·3페이즈 패턴 대응: `videos/04_late_phase23_patterns.mp4`
- 영상 5 후기 클리어 (보스 패턴의 빈틈을 이용한 공략): `videos/05_late_clever_clear.mp4`

## 기준 결과

- run-id: `BossPPO_TargetGate_MarkATKObs_SweepHistory_1M_c84b1a4_v1`
- algorithm: ML-Agents PPO
- action spec: `[5,2]`
- observation size: `438`
- max steps: `1,000,000`
- boss_dead: `199회`
- 전체 클리어율: `22.3%`
- 최근 100 episode 클리어율: `80%`
- 관측 정보 누출(leak) 검사: `0`건

## 저장소 구성

- 최종 제출 문서: `docs/rl_final`
- 발표 영상: 위 5개 파일
- 중간 작업 문서와 진단 기록은 저장소에 포함하지 않음
- 학습 설정: `ml-agents-config/`, 실행 스크립트: `scripts/`
- 에이전트·보상·관측 코드: `unity_project/Assets/Project/Scripts/RL/`
- 학습된 모델: `unity_project/Assets/Project/RLModels/`
- 학습 단계별 체크포인트(100K·500K·1M): `models/checkpoints/`

게임 본체(아트, 사운드, 보스·스테이지 코드)는 외부 에셋 라이선스 때문에 공개하지 않습니다. 이 저장소만으로는 Unity 학습 환경을 다시 빌드할 수 없습니다.

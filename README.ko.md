# ur-globalplan-3d

[English](README.md) · **한국어**

경사, 뱅크, 다리가 있는 3D 트랙에서 시간 최적 레이스라인을 만든다. 한 바퀴 주행 기록과 벽 점구름으로 매끄러운 3D 트랙을 만들고,
차의 GGV 선도를 계산한 뒤 최소 랩타임 문제를 풀어 `global_waypoints.json`을 낸다. ROS 패키지 이름은 `global_line_3d`
(`global_line/` 폴더).

[ur-racestack-3d](https://github.com/unicorn-racing/ur-racestack-3d)(ICRA 2026 3D 스택, ROS 1 Noetic)가 submodule
`planner/3d_gb_optimizer`로 쓴다. 쓰는 법과 단계는 영어 [README](README.md). 연구실 스택에서 가져옴(`NOTICE.md`).

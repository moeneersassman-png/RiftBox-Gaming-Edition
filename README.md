# RiftBox Gaming Edition

RiftBox is a gaming-first Android virtualization project built around the existing VirtualApp engine.

## Performance philosophy

**Maximum performance** is the project-wide target. We will optimize only after recording a reproducible baseline, and we will keep compatibility and stability checks alongside performance measurements.

## Engine baseline

The initial baseline uses the upstream engine source from:

- Repository: https://github.com/ISEKHON/VirtualApp
- Branch: `main`

The GitHub Actions workflow checks out that source into `engine/`, builds its debug APK, and uploads the APK as an artifact. This keeps the first benchmark/build reproducible without modifying the upstream repository.

## Benchmark plan

1. Build the unmodified engine and record CI build duration and APK size.
2. Install the baseline APK on the target phone and record idle/launch behavior, memory use, CPU use, frame pacing, and thermal behavior during a repeatable game session.
3. Make one optimization at a time and compare against the baseline.
4. Keep a change only when measurements improve without breaking app/game compatibility.

GitHub-hosted runners cannot measure real phone FPS, touch latency, or thermal throttling. Those measurements must be collected on the physical device.

## Target test device

Initial target: Huawei nova 9 SE, Snapdragon 680, 8 GB RAM, EMUI 13.

## Compatibility note

Wild Rift compatibility is not guaranteed. The project will not attempt to bypass Riot security or anti-cheat protections.

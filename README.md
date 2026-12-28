<p align="center">
  <img src="assets/repo-logo.svg" alt="SM-N980F logo" width="100%">
</p>

# SM-N980F

Galaxy Note 20 (SM-N980F), 2020 — Samsung 오픈소스 공개 커널 소스

## 개요

Samsung Galaxy Note 20(**SM-N980F**, 2020)의 공개 Android 커널 소스와 플랫폼 오픈소스 모듈입니다.
[Samsung Open Source Release Center](https://opensource.samsung.com/uploadList)에서 배포하는 원본을 기준으로 하며,
Exynos 9830(`universal9830`) 기반 커널(`exynos9830-c1slte_defconfig`)과 Android 10 플랫폼 모듈을 포함합니다.
빌드 방법의 원문은 `README_Kernel.txt`, `README_Platform.txt` 에 그대로 보관되어 있습니다.

- **주요 언어**: C
- **주제**: `android-kernel`, `galaxy-note20`, `kernel-source`, `samsung`

## 디렉터리 구조

```
sm-n980f/
├── Kernel/                         # Android 커널 소스
│   ├── Makefile, Kconfig, Kbuild
│   ├── arch/arm64/configs/exynos9830-c1slte_defconfig
│   ├── build.config.universal9830, build.config.universal9830_evt0, build.config.common, ...
│   ├── toolchain/                  # 동봉된 툴체인
│   │   ├── gcc-cfp/gcc-cfp-jopp-only/aarch64-linux-android-4.9/
│   │   └── clang/host/linux-x86/clang-r349610-jopp/
│   ├── kunitconfigs/, drivers/, fs/, mm/, ...
│   └── COPYING, LICENSES/, README
├── Platform/                       # Android 빌드 시스템용 오픈소스 모듈
│   ├── art/, libcore/, packages/services/
│   ├── external/                   # e2fsprogs, f2fs-tools, iptables, iproute2, selinux, libexif 등
│   ├── vendor/samsung/
│   └── build_64bit.sh
├── README_Kernel.txt               # 커널 빌드 방법 (Samsung 원문)
├── README_Platform.txt             # 플랫폼 모듈 빌드 방법 (Samsung 원문)
└── test.txt                        # 빈 파일
```

## 커널 빌드

요구 사항: Linux x86_64 호스트, `make`. 툴체인은 `Kernel/toolchain/` 에 동봉되어 있습니다.

1. `Kernel/Makefile` 의 툴체인 경로를 실제 위치로 수정합니다 (`README_Kernel.txt` 참고).
   - `CROSS_COMPILE` → `.../gcc-cfp/gcc-cfp-jopp-only/aarch64-linux-android-4.9/bin/aarch64-linux-android-`
   - `CC` → `.../clang/host/linux-x86/<clang 버전>/bin/clang`
   - `CLANG_TRIPLE` → `.../clang/host/linux-x86/<clang 버전>/bin/aarch64-linux-gnu-`

   `README_Kernel.txt` 예시는 `clang-r349610` 경로를 쓰지만, 동봉된 디렉터리 이름은 `clang-r349610-jopp` 입니다.

2. 빌드:

   ```bash
   cd Kernel
   export ANDROID_MAJOR_VERSION=q
   make ARCH=arm64 exynos9830-c1slte_defconfig
   make ARCH=arm64
   ```

3. 결과물
   - 커널: `Kernel/arch/arm64/boot/Image`
   - 모듈: `Kernel/drivers/*/*.ko`

4. 정리: `make clean`

## 플랫폼 모듈 빌드

`Platform/` 의 모듈은 Android 빌드 시스템이 필요합니다 (`README_Platform.txt` 참고).

1. Android 10.0 오픈소스(AOSP)를 받습니다.
2. 빌드할 모듈을 AOSP 트리에 복사합니다. 같은 모듈이 있으면 덮어쓰지 말고 교체합니다.
3. `build/target/product/core.mk` 의 `PRODUCT_PACKAGES` 에 모듈 이름을 추가합니다
   (예: `e2fsck`, `libext2fs`, `libext2_blkid`, `libext2_e2p`, `resize2fs`, `libexifa.camera.samsung`,
   `libjpega.camera.samsung`, `libknox_keyutils`).
4. `./build_64bit.sh` 를 실행합니다.

Samsung Notes, Camera, SBrowser 등 애플리케이션 소스는 Samsung Open Source 사이트의 "Mobile → Mobile Application" 메뉴에서
별도로 받아야 합니다 (검색어 목록은 `README_Platform.txt`).

## 설정

- 환경 변수: `ANDROID_MAJOR_VERSION`, `ARCH`
- `Kernel/Makefile` 변수: `CROSS_COMPILE`, `CC`, `CLANG_TRIPLE`

## 테스트

별도의 테스트는 없습니다. `Kernel/kunitconfigs/` 와 커널 표준 도구(`Kernel/tools/testing/`)를 참고하세요.

## 라이선스

커널은 GPL-2.0 (`Kernel/COPYING`, `Kernel/LICENSES/`). `Platform/` 의 각 모듈과 동봉된 툴체인은 각 디렉터리의 라이선스 파일을 따릅니다.

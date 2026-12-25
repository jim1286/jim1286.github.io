# Portfolio Site 라이브러리 적용 정책

기준: 2026-09-08. [포트폴리오 공통 정책](https://github.com/jim1286/app-portfolio/blob/main/docs/LIBRARY_POLICY.md)과
[Query 정책](https://github.com/jim1286/app-portfolio/blob/main/docs/libraries/TANSTACK_QUERY_POLICY.md)을 이 저장소에도 적용한다.
라이브러리 선택은 제품의 framework·runtime 경계 안에서 하며, 모듈마다 별도 원칙을 복제하지 않는다.
중앙 변경을 아직 게시하지 않은 로컬 적용에서는 함께 둔 `app-portfolio` checkout의 같은 경로를 원문으로 읽는다. GitHub 링크는 게시 후 소비 경로이며 원격 반영 완료를 뜻하지 않는다.

웹 renderer와 빌드 도구가 주 범위다. TanStack Query runtime은 없다. 소개 콘텐츠를 원격 캐시 라이브러리로 감싸지 않는다. UI 패키지와 도메인 콘텐츠는 분리하며 배포는 RELEASE 문서의 수동 경로를 따른다.

대표 구현의 실제 진입 파일·수정 근거·동작 검사·미검증 범위는 [2026-09-08 구현 경계 조사표](https://github.com/jim1286/app-portfolio/blob/main/docs/audits/2026-09-08/LIBRARY_BOUNDARIES.md)의 이 저장소 행을 따른다. manifest와 lock의 전체 위치·직접 선언은 같은 감사의 `library-inventory.json`이 기록한다.

## 의존성 및 변경 계약

- 실제 버전은 각 manifest와 lockfile이 원문이다. 중앙 [등록부](https://github.com/jim1286/app-portfolio/blob/main/docs/library-policy.json)의 `portfolio-site` 항목은 채택한 라이브러리·허용 버전 계열·Query 소스 소유권을 기록한다.
- 적용 분류: `framework`, `toolchain`, `ui`.
- manifest 추가·이동·삭제는 중앙 `repositories.portfolio-site.manifests`와 실제 패키지 소비 관계를 함께 갱신한다. 빈 manifest도 등록한다.
- 새 라이브러리·다른 major 계열·Git/path source 변경은 사용 목적, 기존 기능 중복, renderer/서버 경계, 제거 방법과 관련 검증을 기록한 뒤 중앙 등록부도 갱신한다.
- HTTP는 runtime별 공용 transport, runtime 입력은 소유 schema, 비밀은 secure adapter, UI 로컬 상태는 화면/도메인 owner를 사용한다. 별도 캐시·HTTP client·schema를 화면에서 임의로 만들지 않는다.
- 버전 숫자를 맞추기 위한 framework 호환성 무시나 불필요한 패키지 추가는 하지 않는다. peer·SDK·빌드 도구는 해당 호환성 계약을 우선한다.

## 검사와 증거

포트폴리오 루트에서 다음을 실행한다. 독립 checkout의 설치·제품 검사는 해당 저장소의 기존 명령을 사용한다.

```bash
npm ci --ignore-scripts --prefix scripts/library-policy-tools
node scripts/check-library-policies.mjs --module portfolio-site
```

중앙 검사는 direct manifest 경로·등록·버전 계열·근거 파일 존재와 등록된 Query key factory/생성 위치를 검사한다. 문서 내용의 정확성이나 모든 간접 호출까지 증명하지 않는다.
API 요청의 모든 입력, 계정 격리, persistence race, 실기기 동작은 해당 행동 테스트와 QA로 확인한다.
이 문서와 정적 검사 통과만으로 전체 library API의 런타임 검증이나 원격 required gate 설치를 주장하지 않는다.

## 공통 계약 도구 연결 — 2026-09-09

`yaml`은 중앙 검사기가 runtime별 pnpm/pub lockfile을 구조적으로 읽기 위한 개발 전용 의존성이다.
본문 문자열 검색으로 다른 importer의 버전을 오인하지 않도록 도입했다. 앱 bundle에서 import하지 않는다.
Flutter 제품의 루트 package.json은 이 검사 도구만 설치하며 실제 앱은 pubspec.yaml 계약을 유지한다.

HJM contracts와 React renderer는 공통 UI 계약 및 foundation 적용을 위해 exact 버전으로 채택한다. 기존 화면의 foundation 이관·시각 evidence는 별도 pending 기준으로 추적하며 설치만으로 디자인 준수를 주장하지 않는다.

## eslint-plugin-react-refresh 0.4 → 0.5 계열 검토 — 2026-09-10

> 2026-10-06: 포트폴리오 lint·format 제거(사용자 결정: CI·로컬 시간 절약)로 ESLint와 `@eslint/js`·`eslint-plugin-react-hooks`·
> `eslint-plugin-react-refresh`·`typescript-eslint`·`globals`, `eslint.config.js`를 삭제했다. 아래는 당시 검토 기록으로만 남긴다.

중앙 등록부의 lane을 `registry:0.4`에서 `registry:0.5`로 옮겼다. 0.x 계열의 minor는
semver 관례상 breaking이므로 상위 계열 진입은 아래 항목을 실제로 확인한 뒤에만 한다.

0.5.0 릴리스 노트가 밝힌 breaking 항목과 이 저장소의 상태:

| 항목 | 이 저장소 |
| --- | --- |
| ESM 전용, legacy config 제거(flat config만) | `eslint.config.js`가 이미 flat config다 |
| ESLint 9 이상 | `eslint@^9.30.1` |
| Node 20 이상 | 포트폴리오 baseline Node 24.20.0 |
| `configs`/`plugin` 하위 export 구조 | 설정이 `reactRefresh.configs.vite`를 그대로 쓴다 |
| `customHOCs` → `extraHOCs` 개명 | 이 저장소는 두 옵션을 모두 쓰지 않는다 |
| HOC 판정이 엄격해져 추가 HOC 선언이 필요할 수 있음 | 아래 실행 결과로 확인 |

로컬 실행 결과(0.5.6 설치 후 `pnpm run check`): `eslint .` 무경고 통과, `tsc -b`·`vite build`
통과. 마지막 항목은 이 실행이 근거이며, 새 HOC를 도입할 때 다시 확인해야 한다.

같은 커밋에서 함께 올린 devDependency는 각각 선언된 lane 안이다 — `globals` 17
(`registry:17`), `typescript-eslint` 8 (`registry:8`). Dependabot PR 3개를 각각
머지하면 lockfile이 서로 충돌하고 게이트가 3회 도는 대신, 한 커밋으로 합쳐 1회만 돌렸다.

이 기록은 정적 정책 검토와 로컬 lint/build 결과의 범위다. 실기기·브라우저 동작 검증은 아니다.

## HJM 1.8.0 adoption (2026-09-29)

The published exact 1.8.0 train and central integrity-verified catalog replace 1.7.0. Stable promotions remove obsolete optional-beta declarations; historical ADRs remain evidence, not current beta requirements. Tooltip remains Web-only. Exact pnpm release-age exemptions permit this verified release without a namespace-wide exception; normal expiry/pruning remains enabled. Consumer build/type/test results are recorded separately from upstream showcase and device evidence.

## HJM 1.9.0 adoption (2026-09-30)

게시된 정확한 1.9.0 train과 중앙 무결성 검증 카탈로그(`0cc5c55a…`)가 1.8.0을 대체한다. 1.9.0은 전수 동작 감사(Web 103·Native 83)에서 나온 결함 수정과 선택형 interaction adapter·Liquid Toast의 stable 승격이다. 이 앱은 새 선택형 subpath를 쓰지 않으므로 의존성 추가는 없다 — 쓰게 되면 해당 adapter의 peer를 이 문서에 따로 등록한다. pnpm 냉각 예외는 1.8.0과 같은 이유로 정확한 버전만 둔다. 소비 앱의 build·type·test 결과는 upstream showcase·기기 증거와 따로 기록한다.

## HJM 1.10.0 adoption (2026-09-30)

게시된 정확한 1.10.0 train과 중앙 카탈로그(`f1cc7dba…`)가 1.9.0을 대체한다. 1.10.0은 Toast 시각 개선(tone badge·pill action, HJM #44)이며 `toastRecipe` 가산 필드뿐이라 이 앱의 코드 변경은 없다. 냉각 예외는 정확한 1.10.0만 둔다.

## HJM 1.11.0 adoption (2026-10-02)

공식 npm의 HJM 1.11.0과 중앙 `docs/profiles/hjm-release.json`의 무결성·카탈로그를 기준으로 exact 버전과 잠금 파일을 갱신했다. [HJM PR #46](https://github.com/jim1286/hjm-design-system/pull/46)은 구형 공개 alias를 제거했으므로 마이너 번호만으로 호환을 추정하지 않는다. 소비 정책 2.0.0과 현재 앱 코드의 타입·테스트·웹/앱 빌드를 각각 확인하며, 기기 동작과 배포는 별도 증거로 판정한다. 이전 1.10.0 냉각 예외를 계속 허용하는 대안은 사용자가 요청한 전수 이관과 맞지 않아 1.11.0만 남겼다.

## HJM 1.12.0 adoption (2026-10-02)

공식 npm의 HJM 1.12.0과 중앙 `docs/profiles/hjm-release.json`의 무결성·카탈로그를 기준으로 exact 버전과 잠금 파일을 갱신했다. [HJM PR #49](https://github.com/jim1286/hjm-design-system/pull/49)는 Native `Progress`의 `max` 기본값을 1에서 100으로 바꿨다. 사용자가 1.11.0과 같은 방식(minor, 관리 소비처 전수 이관)을 지시했으므로 이 앱의 HJM `Progress` 사용처를 확인하고 타입·테스트를 다시 돌렸다. 1.11.0 냉각 예외는 남기지 않고 1.12.0만 허용한다.

## HJM 1.12.1 adoption (2026-10-02)

[HJM PR #50](https://github.com/jim1286/hjm-design-system/pull/50) patch: Native Grid 셀 너비를 기기 픽셀 단위로 내림해 Android에서 마지막 열이 줄바꿈되던 결함을 고친다. 1.12.0 냉각 예외는 남기지 않고 1.12.1만 허용한다.


## HJM 1.13.0 adoption (2026-10-06)

공식 npm의 HJM 1.13.0(태그 v1.13.0)과 중앙 `docs/profiles/hjm-release.json`의 무결성·카탈로그를 기준으로 exact 버전과 잠금 파일을 갱신했다. 공개 API 삭제는 없지만 1.13.0은 Native 시각 style prop을 `@deprecated`로 표시하고 개발 빌드에서 경고한다(다음 major에서 제거). Dialog 액션이 반환한 promise를 기다리고, Web `Sheet`·`SearchField`·`Menu` 간격과 `ClipboardButton` 기본 tone(secondary), `Result` 액션 순서, 비활성 필드 흐림 범위가 바뀌었다. 사용자 지시(2026-10-06 "소비되는 앱웹들에 적용")에 따라 관리 소비처 전수 이관으로 반영했고, 1.12.1 냉각 예외는 남기지 않고 1.13.0만 허용한다. 확인 결과는 `docs/qa/2026-10-06-hjm-1.13-adoption.md`.

## HJM 1.13.1 patch (2026-10-06)

HJM 1.13.1(태그 v1.13.1) patch: SegmentedControl pills 큰 글자 줄바꿈, Native Chip `minHeight`, 고정 크기 Native Sheet 본문 채움, SearchScreen 확정 시 키보드 닫기, 선택 prop `hostGutter`. 이 사이트는 Provider·Link·Container·Stack·Text·Icon만 써서 해당 컴포넌트가 없고, production build를 1.13.0 build와 나란히 띄운 비교에서도 HJM 요소 차이가 0건이었다. 사용자 지시(2026-10-06 릴리스 후 소비 앱웹 적용)로 exact 버전만 맞췄고 1.13.0 냉각 예외는 남기지 않는다. 확인 결과는 `docs/qa/2026-10-06-hjm-1.13-adoption.md` 1.13.1 절.

## HJM 1.14.0 dependency train (2026-10-07)

The user requested all consumers to follow the published HJM train. Exact dependency pins, lockfile and design contract/catalog use the verified npm 1.14.0 release (tag v1.14.0, source 8d6f6651ea71450014f5ca5e484b6b78bea8828b). Local screen preview tarballs are replaced by registry packages where present; the exact cooldown exception is permitted because the release tag and tarball integrity were verified. Flutter products update their semantic adapter contract/catalog without introducing React packages. Consumer checks and remaining limitations are recorded in [the task QA report](qa/2026-10-07-hjm-1-14-upgrade.md). This dependency update does not publish an app binary or authorize a store release.

## HJM 1.15.0 adoption (2026-10-07)

사용자의 릴리스 후 소비 앱 버전 갱신 지시에 따라 공식 npm에 게시된 exact 1.15.0과 중앙 release record를 채택한다. 출처는 `v1.15.0`의 `9aa33e2063dc65d0427697fb5a20b48ab7cba387`이며 카탈로그와 tarball integrity는 중앙 record에서 투사한다. 로컬 미게시 테마 후속 소스를 가져오는 대신 게시된 패키지를 사용해 재현 가능한 설치를 유지한다. 냉각 예외는 무결성을 확인한 exact 버전만 허용하고 자동 만료 정책을 유지한다. 제품의 브랜드 설정을 유지하며 새 선택형 subpath나 peer는 추가하지 않는다. 결과와 검증 한계는 [작업 QA](qa/2026-10-07-hjm-1-15-upgrade.md)에 기록한다.

## HJM 1.20.0 채택 — 2026-10-13

사용자 요청으로 게시 안정판 1.20.0에 맞춘다(커밋된 기존 1.16.0, 다른 세션의 미커밋 1.18.0 채택을 이어받음).
중앙 release record의 `v1.20.0` tag/source `1d09c876cfd17998a157540fb61680a9dcd8e377`과 npm integrity가
lock의 integrity와 일치한다. 계약·카탈로그·manifest·pnpm lock을 함께 갱신하고, 선언된 정확한 HJM 냉각 예외만 1.20.0으로 옮겼다.
1.16→1.20 변경으로 인한 앱 코드 수정은 없었다.

frozen 설치, typecheck, static artifact 관련 테스트, Vite production build 통과(빌드 script의 i18n 1건도 통과). 실제 게시 미실행.

제품 배포 버전 상승·서버 배포는 이 작업의 검증 결과에 포함하지 않는다.

## 2026-10-19 라이브러리 업데이트

사용자의 포트폴리오 의존성 갱신 요청으로 manifest와 lock을 함께 갱신했다. 주요 변경: vite ^8.3.4.

Vitest 5의 Vite 필수 peer를 실제 검사 소비처에 devDependency로 선언한다. Node 타입은 지원 Node 계열에 맞추고 native 라이브러리는 Expo SDK의 조합을 우선한다. TypeScript compiler API 소비와 SDK peer 검토 없이 TypeScript 7을 강제하지 않는다. 기존 앱 버전·배포·스토어 제출 상태는 이 작업에서 올리지 않는다.

검증 결과·설치 가능한 버전 선택 근거·미완료 항목은 [중앙 업데이트 기록](https://github.com/jim1286/app-portfolio/blob/main/docs/design/LIBRARY_UPDATE_2026-10-19.md)에 구분한다. 현재 기록은 로컬 작업이며 해당 중앙 Git URL의 원격 게시를 뜻하지 않는다.

## 2026-12-25 라이브러리 업데이트

사용자의 "앱등 라이브러리도 다 업데이트 해줘" 지시에 따라 같은 메이저 안에서 올렸다. HJM과 사이트 버전은 그대로다.

- vite 8.3.4 → 8.4.5, @vitejs/plugin-react 6.1.2 → 6.4.0, typescript 7.0.2 → 7.1.2, @types/react 19.3.0 → 19.3.4
- vite 8.4.6은 설치 시점에 게시 하루가 지나지 않아 pnpm 출시 대기에 걸렸다. 예외를 넣지 않고 8.4.5를 썼다.
- 확인: frozen lockfile 설치, i18n·정책 snapshot 검사, Vite production build, 미리보기 첫 화면(데스크탑·모바일 폭). 미실행: 타입 검사, 코드 시험, 게시. EV-021의 runtime 증거는 Vite 8.3.4 기준이라 8.4.5를 증명하지 않는다.
- Vite 8.4는 다음 메이저에서 설정을 Node가 직접 읽게 바뀐다고 알린다. `vite.config.ts`가 `./src/i18n/ko`를 확장자 없이 가져오는 것이 대상이며, 지금은 경고뿐이다.

# 릴리즈 노트

---

## v2.8.0 (2026-12-30)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.12.03`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.8.0** |
> | `admixer-admanager` · `admixer-naveradmanager` | **2.2.4** |
> | `admixer-gma-nextgen` · `admixer-pangle` | **2.2.2** |
> | `admixer-interactive` | **1.0.0-beta05** |
> | `admixer-bom` | **2026.12.03** |
> | 그 밖의 어댑터·`admixer-compose`·`admixer-unity-nativeadlayout` | 변경 없음 |
>
> 코드 변경 없이 업데이트할 수 있습니다. 아래 노출 기준 변경은 **코어와 어댑터를 함께 올려야** 적용됩니다. BOM을 쓰면 자동으로 맞춰집니다.

### 추가

- 동의 연령 미만 사용자 값을 넣을 수 있습니다(`AdMixer.setTagForUnderAgeOfConsent`). Naver Ad Manager로 전달됩니다. 값을 넣지 않으면 동작은 이전과 같습니다. [개인정보 / 테스트 설정](privacy.md) 참고.

### 변경

- 배너·네이티브 광고의 노출 기준을 바꿨습니다. Google·Pangle·Naver 광고는 해당 광고 SDK가 노출을 알려 줄 때만 노출로 집계하고 `onAdDisplayed()`를 보냅니다(이전에는 광고가 50% 이상 보이는 것으로도 확정). 그 밖의 네트워크와 전면·리워드·동영상은 변경이 없습니다. 노출 수치와 `onAdDisplayed()` 횟수가 이전과 달라질 수 있습니다.
- Google App ID 누락처럼 광고 SDK에 요청을 보내지 못한 네트워크는 실패 집계에서 뺍니다(GMA NextGen·Pangle).
- 직접 만든 네이티브 어댑터는 노출 시점에 `fireOnNativeAdShown()`을 호출해야 노출과 `onAdDisplayed()`가 나갑니다(`getNativeImpressionSource()`를 재정의하지 않은 경우).

### 수정

- 배너가 교체되는 사이에 이전 배너의 노출 판정이 새 배너의 노출로 집계되던 문제를 수정했습니다.
- Interactive 게임 화면 상단 버튼(뒤로·일시정지·도움말)의 아이콘 위치와 바탕을 다듬었습니다.

---

## v2.7.1 (2026-12-24)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.12.02`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.7.1** |
> | `admixer-gma-nextgen` | **2.2.1** |
> | `admixer-admanager` · `admixer-naveradmanager` | **2.2.3** |
> | `admixer-pangle` · `admixer-teads` | **2.2.1** |
> | `admixer-adfit` · `admixer-applovin` | **2.1.1** |
> | `admixer-unity` | **2.1.2** |
> | `admixer-interactive` | **1.0.0-beta04** |
> | `admixer-bom` | **2026.12.02** |
> | `admixer-compose`·`admixer-unity-nativeadlayout` | 변경 없음 |
>
> 코드 변경 없이 업데이트할 수 있습니다. BOM을 쓰면 자동으로 맞춰집니다.
> Google 광고는 이제 `admixer-gma-nextgen`(GMA NextGen)을 기본 연동으로 안내합니다. 기존 `admixer-admanager`(classic) 연동은 계속 동작하며, 전환은 [GMA NextGen 전환 가이드](migration-gma-nextgen.md)를 참고하세요.

### 변경

- GMA NextGen: 서버 설정에 Google App ID가 없으면 앱 매니페스트의 `com.google.android.gms.ads.APPLICATION_ID` 값으로 초기화합니다. 둘 다 없으면 Google 광고 로드를 바로 실패시키고 다음 네트워크로 넘어갑니다.
- GMA NextGen: 앱이 NextGen SDK를 직접 초기화해 둔 경우 다시 초기화하지 않고 광고를 로드합니다.
- 전면 동영상·리워드 광고를 닫을 때 VAST `closeLinear` 트래커를 보냅니다.

### 수정

- GMA NextGen: `AMMBannerPreloader`로 사전 로드한 배너가 항상 실패하던 문제를 수정했습니다.
- Kotlin 2.0 이하 컴파일러를 쓰는 앱에서 빌드가 실패하던 문제를 수정했습니다. SDK가 `kotlin-stdlib:2.2.10`을 전이 의존으로 포함하지 않습니다. SDK가 가져다주던 `kotlin-stdlib`에 기대던 앱은 앱에 `kotlin-stdlib`를 직접 선언해 주세요.

---

## v2.7.0 (2026-12-16)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.12.01`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.7.0** |
> | `admixer-admanager` · `admixer-naveradmanager` | **2.2.2** |
> | `admixer-bom` | **2026.12.01** |
> | 그 밖의 어댑터·`admixer-interactive`·`admixer-compose`·`admixer-unity-nativeadlayout` | 변경 없음 |
>
> 코드 변경 없이 업데이트할 수 있습니다. `admixer-admanager`를 쓰는 앱은 코어와 함께 2.2.2로 올려 주세요(BOM을 쓰면 자동으로 맞춰집니다).
> v2.5.1 다음 버전이 v2.7.0입니다(v2.6.0은 배포되지 않았습니다).

### 변경

- 클릭을 클릭할 때마다 집계합니다(이전에는 광고당 1회).
- 배너·네이티브 광고의 노출 집계 기준을 개선했습니다. 클릭·노출 수치가 이전과 달라질 수 있습니다.

### 수정

- 광고 갱신 중 이전 광고의 콜백이 섞여 전달되던 문제를 수정했습니다.
- Google AdManager 커스텀 네이티브에서 클릭 콜백이 중복으로 오던 문제를 수정했습니다.
- 동영상 광고 '더보기' 버튼의 표시·클릭 처리를 수정했습니다.
- `AdMixer.setObject(AdMixer.AX_OBJ_MEDIA_KEY, ...)`로 매체 키를 바꿔도 적용되지 않던 문제를 수정했습니다. 이 호출을 사용 중인 앱은 설정한 키 값을 확인해 주세요.

---

## v2.5.1 (2026-11-10)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.11.02`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.5.1** |
> | `admixer-admanager` · `admixer-naveradmanager` | **2.2.1** |
> | `admixer-unity` | **2.1.1** |
> | `admixer-bom` | **2026.11.02** |
> | 그 밖의 어댑터·`admixer-interactive`·`admixer-compose`·`admixer-unity-nativeadlayout` | 변경 없음 |
>
> 모두 버그 수정이며 코드 변경 없이 업데이트할 수 있습니다. BOM을 쓰면 자동으로 맞춰집니다.

### 전면·리워드 로드 수정 (Flutter 등 Application Context로 로드하는 앱은 업데이트 권장)

- **Application Context로 로드하면 바로 실패하던 문제 수정** — Unity Ads 전면·리워드, Naver Ad Manager 전면·리워드, Google AdManager 전면을
  Activity가 아닌 Context(예: `getApplicationContext()`)로 로드하면 광고를 요청하지 않고 바로 실패했습니다. 이제 어떤 Context로든 로드하고
  Activity는 표시(`show(Activity)`)할 때만 필요합니다. Flutter 플러그인처럼 Application Context로 로드하는 앱에 해당하며
  Activity로 로드하던 앱의 동작은 같습니다.

### 그 밖의 수정

- **Naver Ad Manager 네이티브 캐러셀** — 슬롯을 한 번 탭하면 클릭 콜백(`onAdClicked()`)이 2번 오던 문제를 수정했습니다. 서버 클릭 집계는 이전에도 1회였습니다.
- **네이티브 동영상 비율** — 미디어 영역의 가로·세로를 모두 고정했을 때 영역보다 세로로 긴 영상이 가로로 늘어나던 문제를 수정했습니다.
  원본 비율을 유지하고 좌우를 검은 여백으로 표시합니다(iOS와 같음). 높이를 `wrap_content`로 둔 경우는 그대로입니다.

---

## v2.5.0 (2026-11-03)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.11.01`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.5.0** |
> | `admixer-admanager` · `admixer-gma-nextgen` · `admixer-pangle` · `admixer-naveradmanager` · `admixer-teads` | **2.2.0** |
> | `admixer-adfit` · `admixer-applovin` · `admixer-unity` | **2.1.0** |
> | 🧪 `admixer-interactive` | **1.0.0-beta03** |
> | `admixer-bom` | **2026.11.01** |
> | `admixer-unity-nativeadlayout` 2.0.0 · `admixer-compose` 2.0.3 | 변경 없음 |
>
> 코어와 어댑터를 함께 올려 주세요. BOM을 쓰면 자동으로 맞춰집니다.

### ⚠️ 업데이트 전 확인 (앱 재빌드 필요)

- **에러 코드 값 변경** — `AdMixer.AX_ERR_*` 상수의 이름은 그대로이고 값이 iOS·WebBridge와 같은 공통 코드로 바뀌었습니다
  (예: `AX_ERR_NO_ADS` `0x80000008` → `-20`). 상수는 빌드할 때 앱에 값으로 들어가므로 **SDK 업데이트 후 앱을 다시 빌드**해 주세요.
  상수 이름으로 비교하는 코드는 다시 빌드하면 그대로 동작합니다. Flutter 등 래퍼 플러그인도 다시 빌드가 필요합니다.

### 리워드 비디오 수정 (업데이트 권장)

- **재생 중 닫기 버튼이 노출되고 보상이 지급되지 않던 문제 수정**

### 동작 변경 (코드 변경 불요)

- **배너·네이티브 노출** — 배너 `onAdDisplayed()`는 노출 로그를 보내는 시점에 호출됩니다. 노출 신호가 없는 네이티브(AdFit · AdMixer)는
  광고 영역이 50% 이상 보일 때 노출로 처리합니다.
- **아동 대상 지면** — 아동 신호를 전달할 수 없는 Teads · Pangle은 아동 대상 트래픽에서 제외됩니다.
- **새 에러 코드** — 로드 중 `cancelLoad()` 시 `AX_ERR_CANCELLED`, 백그라운드 로드 차단 시 `AX_ERR_BACKGROUND` 실패 콜백을 전달합니다.

---

## v2.4.0 (2026-10-14)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.10.04`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.4.0** |
> | `admixer-bom` | **2026.10.04** |
> | `admixer-admanager` 2.1.6 · `admixer-gma-nextgen` 2.1.5 · `admixer-teads` 2.1.4 · `admixer-naveradmanager` 2.1.4 · `admixer-pangle` 2.1.3 · `admixer-adfit` 2.0.7 · `admixer-applovin` 2.0.7 · `admixer-unity` 2.0.7 · `admixer-unity-nativeadlayout` 2.0.0 · `admixer-compose` 2.0.3 · 🧪 `admixer-interactive` 1.0.0-beta02 | 변경 없음 |
>
> 어댑터는 기존과 같이 사용할 수 있습니다. `admixer-adfit` · `admixer-applovin` · `admixer-unity` · `admixer-pangle`은
> 코어 **2.3.3 이상**, 그 외 어댑터는 코어 **2.3.0 이상**이면 됩니다.

---

## v2.3.3 (2026-10-14)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.10.03`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.3.3** |
> | `admixer-admanager` | **2.1.6** |
> | `admixer-gma-nextgen` | **2.1.5** |
> | `admixer-teads` | **2.1.4** |
> | `admixer-pangle` | **2.1.3** |
> | `admixer-adfit` · `admixer-applovin` · `admixer-unity` | **2.0.7** |
> | `admixer-bom` | **2026.10.03** |
> | `admixer-naveradmanager` 2.1.4 · `admixer-unity-nativeadlayout` 2.0.0 · `admixer-compose` 2.0.3 · 🧪 `admixer-interactive` 1.0.0-beta02 | 변경 없음 |
>
> `admixer-adfit` · `admixer-applovin` · `admixer-unity` · `admixer-pangle`은 코어 **2.3.3 이상**과 함께 사용하세요.
> 구버전 코어와 조합하면 광고 로드 성공 시 `NoSuchMethodError`가 발생합니다. BOM을 쓰면 자동으로 맞춰집니다.
> 그 외 어댑터는 코어 **2.3.0 이상**이면 됩니다.

### 광고 수신 수정 (업데이트 권장)

- **배너가 화면에 붙기 전에 로드하면 NO_FILL로 끝나던 문제 수정** (AdFit · AppLovin · Unity · Pangle) — 배너 뷰를
  레이아웃에 추가하기 전에 `loadAd()`를 호출했거나, 응답 전에 스크롤·탭 전환으로 뷰가 잠시 떨어진 경우 네트워크
  SDK는 광고를 받았는데 앱에는 전달되지 않고 타임아웃 후 NO_FILL로 처리되던 문제입니다. Pangle은 네이티브도 함께 수정했습니다.
- **네이티브 광고가 로드 후 표시되지 않던 문제 수정** (Pangle · Google AdManager · GMA NextGen) — 코어 2.3.1 이후 로드는
  성공하는데 화면에 보이지 않고 `onAdShowFailed`가 오던 문제입니다. 수정 후 이 세 네트워크의 네이티브에서도 impression
  이벤트와 서버 interval 기반 롤링 재로드가 다른 네트워크와 동일하게 동작합니다.

### 안정성 개선 (코드 변경 불요)

- **Teads 노출 중 실패 처리** — 표시된 뒤 발생한 FAILED(재생 오류 등)를 `onAdShowFailed`로 1회 전달하고 뷰를 회수합니다.
  실패로 종료된 광고의 늦은 노출·클릭·완료 이벤트는 더 이상 전달되지 않습니다.

공개 API 변경은 없습니다. 버전만 올리면 됩니다.

---

## v2.3.2 (2026-10-02)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.10.02`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.3.2** |
> | `admixer-admanager` | **2.1.5** |
> | `admixer-naveradmanager` · `admixer-gma-nextgen` | **2.1.4** |
> | `admixer-bom` | **2026.10.02** |
> | `admixer-teads` 2.1.3 · `admixer-pangle` 2.1.2 · `admixer-applovin` 2.0.6 · `admixer-adfit` 2.0.6 · `admixer-unity` 2.0.6 · `admixer-unity-nativeadlayout` 2.0.0 · `admixer-compose` 2.0.3 · 🧪 `admixer-interactive` 1.0.0-beta02 | 변경 없음 |
>
> 어댑터는 코어 **2.3.0 이상**과 함께 사용하세요.

### 크래시 수정 (업데이트 권장)

- **Android 6.0~7.1 기기에서 앱 실행 직후 크래시 수정** (`play-services-ads-identifier` 18.2.0 결함)

---

## v2.3.1 (2026-10-01)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.10.01`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.3.1** |
> | `admixer-admanager` | **2.1.4** |
> | `admixer-gma-nextgen` · `admixer-teads` | **2.1.3** |
> | `admixer-applovin` | **2.0.6** |
> | `admixer-compose` | **2.0.3** |
> | 🧪 `admixer-interactive` | **1.0.0-beta02** |
> | `admixer-bom` | **2026.10.01** |
> | `admixer-naveradmanager` 2.1.3 · `admixer-pangle` 2.1.2 · `admixer-adfit` 2.0.6 · `admixer-unity` 2.0.6 · `admixer-unity-nativeadlayout` 2.0.0 | 변경 없음 |
>
> 어댑터는 코어 **2.3.0 이상**과 함께 사용하세요.

### 동작 변경 (확인 권장)

- **인라인 광고(배너·네이티브·비디오) 노출 실패를 `AdListener`로 전달**
- **AppLovin 리워드 서버 검증 거부 시 보상 미지급**

### 🧪 Interactive (1.0.0-beta02)

- 미니게임 30종 플레이 재설계 ([Interactive 가이드](/android/native/interactive-sdk-guide))

안정성을 개선했습니다.

---

## v2.3.0 (2026-09-21)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.09.03`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.3.0** |
> | `admixer-admanager` · `admixer-naveradmanager` | **2.1.3** |
> | `admixer-gma-nextgen` · `admixer-pangle` · `admixer-teads` | **2.1.2** |
> | `admixer-adfit` · `admixer-unity` | **2.0.6** |
> | `admixer-applovin` | **2.0.5** |
> | `admixer-bom` | **2026.09.03** |
> | `admixer-compose` 2.0.2 · `admixer-unity-nativeadlayout` 2.0.0 · 🧪 `admixer-interactive` 1.0.0-beta01 | 변경 없음 |
>
> 어댑터는 코어 **2.3.0 이상**과 함께 사용하세요.

### 동작 변경 (확인 권장)

- **WebBridge 실패 콜백 `errorCode` 통일** ([WebBridge 가이드](/android/native/webbridge?id=errorcode))
- **NaverAdManager 네이티브 노출 시점 정합**

### 개인정보 보호 개선 (코드 변경 불요)

- **동의 차단 시 저장된 설치 앱 목록 즉시 삭제** ([개인정보 가이드](privacy.md#설치-앱-목록-수집-정책))

### 안정성 개선 (코드 변경 불요)

- 디버그 빌드 network security config 설정 제거
- 캐시된 광고 단위 설정 즉시 로드
- 광고 로딩 진단 로그 추가
- Pangle 직접 사용 시 `pag-sdk` 최소 버전 안내 추가 ([시작하기](getting-started.md#네트워크-sdk-중복-예외-처리))

---

## 어댑터 업데이트 (2026-09-14)

> 코어는 v2.2.2 그대로이며 아래 어댑터만 배포됩니다. 이 릴리스 시점의 BOM은 `admixer-bom:2026.09.02`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-admanager` | **2.1.2** |
> | `admixer-naveradmanager` | **2.1.2** |
> | `admixer-bom` | **2026.09.02** |
> | 그 외 어댑터·모듈 전체 | 변경 없음 (v2.2.2 표 참고) |

### 안정성 개선 (코드 변경 불요)

- **AdManager 배너 요청 크기 정정** — 서버에 등록된 지면 크기(예: 320×100)를 그대로 GAM에 요청합니다.
  이전에는 320×50 anchored adaptive로 바뀌어 요청되던 문제가 있었습니다.
- **NaverAdManager 의존성 정리** — 미사용 `nam-dfp`·`nam-fan`·`appcompat` 등을 제거했습니다.
  GMA NextGen과 함께 사용할 때 별도 exclude가 필요 없습니다.

---

## v2.2.2 (2026-09-10)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.09.01`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.2.2** |
> | `admixer-adfit` · `admixer-unity` | **2.0.5** |
> | `admixer-applovin` | **2.0.4** |
> | `admixer-admanager` · `admixer-gma-nextgen` · `admixer-naveradmanager` · `admixer-pangle` · `admixer-teads` | **2.1.1** |
> | `admixer-bom` | **2026.09.01** |
> | `admixer-compose` 2.0.2 · `admixer-unity-nativeadlayout` 2.0.0 · 🧪 `admixer-interactive` 1.0.0-beta01 | 변경 없음 |

### 동작 변경 (확인 권장)

- **전화 상태 권한 정책 정비 (#167)** — 미사용 `READ_PHONE_NUMBERS` 등 불필요한 권한
  선언을 제거했습니다. 통신 세대 판별은 Android 13+에서 `READ_BASIC_PHONE_STATE`,
  Android 12 이하는 앱이 `READ_PHONE_STATE`를 허용한 경우에만 수행하며 권한이 없으면
  기존처럼 `3G`로 폴백합니다. 병합 매니페스트의 권한 목록이 달라질 수 있으니 확인하세요.
- **어댑터 로드 타임아웃 오류 코드 정정** — 어댑터 자체 타임아웃이 네트워크 오류 대신
  `AX_ERR_TIMEOUT`으로 보고됩니다. 오류 코드로 분기하는 앱은 확인하세요.

### 개인정보 보호 개선 (코드 변경 불요)

- **설치 앱 목록 수집 차단 (#134)** — COPPA 아동 대상 또는 GDPR 명시적 거부 상태에서는
  설치 앱 목록을 수집하지 않으며 로그에서도 마스킹됩니다.
  ([개인정보 가이드](privacy.md#설치-앱-목록-수집-정책))
- **전면 광고 신고 캡처 최소화 (#136)** — 사용자가 신고 아이콘을 누른 경우에만 화면을
  캡처합니다.

### 안정성 개선 (코드 변경 불요)

- Android 8.0/8.1 일부 기기에서 전면 광고 세로 고정으로 발생하던 크래시 수정
- 스크롤 중 광고 뷰가 잠시 분리되어도 로드 콜백이 유실되지 않도록 수정
- WebBridge 리워드 동영상 클릭 시 `onRewardVideoClicked` JS 콜백 추가 (#157)
  ([WebBridge 가이드](webbridge.md))
- 미준비 전면 광고 `show()` 실패가 특정 광고 네트워크 실패로 잘못 보고되던 문제 수정
- 그 외 내부 안정화 (워터폴 reflection 캐시, VAST Wrapper 요청 취소 보강)

---

## v2.2.1 (2026-08-31)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.08.02`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.2.1** |
> | `admixer-unity` | **2.0.4** |
> | `admixer-bom` | **2026.08.02** |
> | 그 외 어댑터·모듈 전체 | 변경 없음 (v2.2.0 표 참고) |

### 안정성 개선 (코드 변경 불요)

- **일부 앱의 R8 빌드에서 발생 가능한 클래스 검증 오류 수정** — 코어 AAR의 중첩 클래스
  바이트코드가 특정 빌드 도구 조합에서 검증 오류(VerifyError)를 일으킬 수 있어 코어를
  Java 8 바이트코드 타깃으로 전환했습니다. 공개 API 변경 없음.
- **광고 로딩·리포트 내부 안정화** — 로더 상태를 격리하고 리포트 수집 경로가 조기에
  해제되지 않도록 했습니다. `admixer-unity 2.0.4`는 동일 안정화의 어댑터 반영분입니다.

---

## v2.2.0 (2026-08-19)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.08.01`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.2.0** |
> | `admixer-admanager` · `admixer-gma-nextgen` · `admixer-naveradmanager` · `admixer-pangle` | **2.1.0** |
> | `admixer-adfit` | **2.0.4** |
> | `admixer-applovin` · `admixer-unity` | **2.0.3** |
> | 🧪 `admixer-interactive` | **1.0.0-beta01** (Maven Central 최초 배포) |
> | `admixer-bom` | **2026.08.01** |
> | `admixer-teads` 2.1.0 · `admixer-compose` 2.0.2 · `admixer-unity-nativeadlayout` 2.0.0 | 변경 없음 |

### 새로운 기능

- **아동 대상(COPPA) 3-상태 지원** — `setTagForChildDirectedTreatment()`에 **미설정**(-1) 추가. ⚠️ Unity Ads는 `TRUE` → 일반 대상 전환 시 `FALSE` 명시 필요. ([개인정보 가이드](privacy.md))
- 🧪 **`admixer-interactive` 1.0.0-beta01 Maven Central 최초 배포** — BOM 멤버 편입. 제한된 매체 테스트 전용. ([연동 가이드](/android/native/interactive-sdk-guide))

### 동작 변경 (확인 권장)

- **전면·리워드 동영상 재생 실패 시 자동 복귀** — 재생 시작 실패·정지 시 화면을 닫고 종료 콜백을 한 번 전달합니다. 노출 콜백 없이 닫힘 콜백이 올 수 있으니 보상 지급은 리워드 콜백 기준인지 확인하세요.
- **Pangle 네이티브 표기 정비** — 광고 로고 탭이 프라이버시 안내를 열고 광고주 뷰는 `"Pangle"` 고정 문구 대신 숨김(GONE) 처리됩니다.
- **네이티브 빈 에셋 뷰 숨김 통일** — admanager·gma-nextgen·Pangle에서 에셋 값이 없으면 해당 뷰를 `GONE` 처리합니다.

### 안정성 개선 (코드 변경 불요)

- **Pangle 네이티브 클릭·아이콘 수정** — CTA 클릭 무반응, 아이콘 로드 실패 시 광고 미노출 문제 수정.
- **GMA NextGen 광고 객체 파기 누락 수정**, **release 로그 식별자 마스킹**.

---

## v2.1.3 (2026-07-28)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.07.06`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.1.3** |
> | `admixer-bom` | **2026.07.06** |
> | 어댑터 전체 | 변경 없음 (v2.1.2 표 참고) |

### 새로운 기능

- **로드 상태 조회 API `isReady()` / `isLoading()`** — 광고 클래스 6종(배너·네이티브·인라인 동영상·전면·리워드·전면 동영상) 공통. `loadAd()`는 준비된 광고 보호·중복 요청 방지를 위해 재요청을 콜백 없이 무시할 수 있는데, 콜백만으로 판정하는 호출자(하이브리드 웹뷰 브릿지 등)가 이를 무응답과 구분하지 못해 재시도 타임아웃이 반복될 수 있었습니다. 요청 전에 상태를 판별하세요 — `isReady()`가 `true`면 재로드 대신 노출, `isLoading()`이 `true`면 진행 중 로드의 콜백 대기. 기존 콜백 계약은 변경 없음. ([API 레퍼런스](api-reference.md) · [WebBridge 가이드](webbridge.md))

### 안정성 개선 (코드 변경 불요)

- **미사용 내부 컴포넌트(`AdMixerFileProvider`) 완전 제거** — 앱 기동 경로에서 SDK 컴포넌트가 제외되어 기동 크래시 표면이 줄어듭니다. 공개 API 변경 없음, 호스트 앱 조치 불필요.

---

## v2.1.2 (2026-07-24)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.07.05`입니다.
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.1.2** |
> | `admixer-admanager` | **2.0.4** |
> | `admixer-gma-nextgen` | **2.0.3** |
> | `admixer-bom` | **2026.07.05** |
> | `admixer-adfit` | 2.0.3 (변경 없음) |
> | `admixer-teads` | 2.1.0 (변경 없음) |
> | `admixer-applovin` · `admixer-compose` · `admixer-naveradmanager` · `admixer-pangle` · `admixer-unity` | 2.0.2 (변경 없음) |
> | `admixer-unity-nativeadlayout` | 2.0.0 (변경 없음) |

### 안정성 개선 (코드 변경 불요)

- **AdManager · GMA NextGen 어댑터의 Activity Context 보유 완화** — 배너·네이티브 로드 경로에서 Activity Context를 필요 이상으로 붙들지 않도록 정리했습니다. 화면 회전·백그라운드 전환이 잦은 지면에서 누수 위험이 줄어듭니다. (앞선 2026-07-23 배포 `admixer-admanager:2.0.3`의 후속으로, `2.0.4`에서 배너 로드 경로까지 확대 적용 — BOM `2026.07.04` → `2026.07.05`)
- **SDK 매니페스트의 미사용 컴포넌트 선언 제거** — 실제로 사용되지 않는 `ContentProvider` 선언이 앱 기동 최우선 경로에 등록되어 있어 설치본이 손상된 일부 단말에서 기동 크래시 리포트에 SDK 컴포넌트명이 나타나는 사례가 있었습니다. 선언을 제거해 기동 경로를 축소했습니다. **공개 API 변경 없음** — 호스트 앱 조치는 필요 없습니다.

---

## v2.1.1 (2026-07-21)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.07.03`입니다. (현재 최신 BOM은 [시작하기 가이드](getting-started.md) 참고)
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.1.1** |
> | `admixer-teads` | **2.1.0** |
> | `admixer-adfit` | **2.0.3** |
> | `admixer-admanager` · `admixer-applovin` · `admixer-compose` · `admixer-gma-nextgen` · `admixer-naveradmanager` · `admixer-pangle` · `admixer-unity` | **2.0.2** |
> | `admixer-unity-nativeadlayout` | 2.0.0 (변경 없음) |
> | `admixer-bom` | **2026.07.03** |

### ⚠️ Breaking — 조치 필요

- **Teads 어댑터 — Maven 저장소 추가 필요** (`admixer-teads 2.1.0`): Teads SDK를 6.2.0으로 올리면서 공식 설치 가이드가 요구하는 **Huawei 저장소**가 추가로 필요합니다. `settings.gradle`에 `https://developer.huawei.com/repo/`를 추가하세요. 누락 시 향후 의존성 해결에 실패할 수 있습니다. ([시작하기 — 네트워크별 추가 Maven 저장소](getting-started.md#_1-3-네트워크별-추가-maven-저장소))
- **로드 실패 표준 콜백을 `onFailedToReceiveAd(int errorCode, String errorMsg)`로 단순화** — 실패 경로의 네트워크 식별자는 항상 내부 합성값(`"SDK"`/`"Mediation"`)이라 전달하지 않습니다. 기존 4-인자 오버로드(`String adapterName` / `AdNetworkType networkType`)는 **둘 다 `@Deprecated`(3.0 제거 예정)** 이며 기본 구현이 표준 콜백으로 위임하므로 **기존 구현의 동작은 변하지 않습니다.** 표준 콜백 하나만 구현하면 내부 No-Ad를 포함한 모든 수신 실패를 받습니다. ([API 레퍼런스](api-reference.md#adlistener-이벤트-콜백))

### 동작 변경 (코드 변경 불요)

- **리워드 지급 채널 상호배타** — `show(activity, onUserEarnedRewardListener)`로 **전용 보상 리스너를 등록하면 `AdListener.onAdRewarded()`는 호출되지 않습니다**(전용 리스너 우선, 지급 통지는 정확히 1회). 두 채널로 각각 지급 처리하던 앱의 중복 지급이 구조적으로 차단됩니다. 전용 리스너를 등록하지 않은 경우에는 종전대로 `onAdRewarded()`로 통지됩니다.
- **show 무응답 가드(5s) 실패의 네트워크 귀속 정확화** — `show()` 후 5초 내 성공/실패 통지가 없어 SDK가 발사하는 `onAdShowFailed` 백스톱이, 합성값 `"Mediation"` 대신 **실제 무응답 네트워크명으로 통지**됩니다(`AdNetworkType` enum 오버로드 우선 전달).
- **하우스(자체) 전면 광고 노출 집계 시작** — 하우스 전면 광고 표시 시 노출 콜백/집계가 누락되던 갭을 수정했습니다. **AdMixer 리포트의 하우스 전면 노출 수치가 증가**할 수 있습니다(실제 노출은 종전과 동일 — 집계만 정상화).
- **하우스 광고의 리워드 지면 채움 중단** — 하우스 엔진은 보상 적립 신호가 없어 리워드 지면에서는 하우스를 채우지 않고 다음 네트워크로 넘어갑니다(지급 불가 노출 차단). 현재 서버가 리워드 지면에 하우스를 내려주지 않아 실동작 변화는 없습니다.
- **리워드 SSV 포스트백에 `transaction_id` 추가 + COPPA 시 `ifa` 미전송** — `callback_url` 포스트백에 지급 1건당 고유 `transaction_id`(UUID)와 `ifa_use`(LAT 신호)가 추가됩니다. 아동 대상(`setTagForChildDirectedTreatment(TRUE)`) 설정 시 `ifa`는 전송되지 않습니다. ([리워드 가이드](rewarded-video.md#s2s-reward-callback-서버-간-리워드-검증))

### 안정성 개선

- **광고 로드 실패가 조용히 사라지던 경로 수정** — 서버 설정(config)을 받지 못했거나 미등록 광고 유닛 ID로 로드한 경우, 기존엔 성공/실패 어느 콜백도 오지 않았습니다. 이제 `onFailedToReceiveAd`로 **결정적 실패가 통지**됩니다(오프라인 첫 실행, 유닛 ID 오타 등).
- **반복 실패 후 재로드가 영구 차단되던 고착 수정** — 연속 실패 상한 도달 후 앱이 재로드하면 광고 요청 없이 즉시 실패하고 이후 로드가 무음 차단되던 문제를 수정했습니다.
- **Teads 어댑터 SDK 6.2.0 전환** (`admixer-teads 2.1.0`) — Teads SDK를 최신 라인으로 올리고 연동 방식을 정비했습니다. 호스트 앱의 코드 변경은 없으나 **Maven 저장소 추가가 필요합니다**(위 Breaking 항목 참고).
- **닫힘 직후 보상 유실 방지** — `onAdDismissedFullScreenContent()` 안에서 `stop()`을 호출해도, 닫힘 직후 도착하는 보상 콜백(일부 네트워크의 순서 특성)이 유실되지 않도록 해제가 안전하게 지연됩니다. 권장 패턴은 [보상 지급 안전 수칙](rewarded-video.md#보상-지급-안전-수칙) 참조.

---

## v2.1.0 (2026-07-16)

> 변경된 모듈만 개별 버전으로 배포됩니다(모듈별 버전 상이). 이 릴리스 시점의 BOM은 `admixer-bom:2026.07.02`입니다. (현재 최신 BOM은 [시작하기 가이드](getting-started.md) 참고)
>
> | 아티팩트 | 버전 |
> |---|---|
> | `admixer-ssp` (코어) | **2.1.0** |
> | `admixer-adfit` | **2.0.2** |
> | `admixer-admanager` · `admixer-gma-nextgen` · `admixer-applovin` · `admixer-unity` · `admixer-naveradmanager` · `admixer-pangle` · `admixer-teads` · `admixer-compose` | **2.0.1** |
> | `admixer-unity-nativeadlayout` | 2.0.0 (변경 없음) |
> | `admixer-bom` | **2026.07.02** |

### ⚠️ Breaking — 조치 필요

- **`NativeAdViewBinder.Builder.setPrivacyViewId(int)` 제거** — 호출 중이면 컴파일 오류입니다. `setAdChoicesPosition(AdChoicesPosition)`으로 교체하세요(4모서리, 기본 우측 상단). 레이아웃의 `nap_mx_privacy_container` 슬롯은 삭제 가능(SDK가 자동 오버레이). ([네이티브 가이드](native-ad.md#광고-정보-고지adchoices-위치-지정))
- **어댑터 식별자 값 변경 — 재컴파일 필수** — `AdMixer.ADAPTER_*` 상수의 **문자열 값**이 바뀌었습니다(`ADAPTER_ADMANAGER` `"AdManager"`→`"GoogleAdManager"`, `ADAPTER_ADFIT` `"KaKao Adfit"`→`"AdFit"`, `ADAPTER_ADMIXER_HOUSE` `"houseAd"`→`"HouseAd"`). 상수 이름은 그대로라 컴파일 오류가 없어 SDK만 올리고 재컴파일하지 않으면 문자열 비교·`setAdapterConfig` 매칭이 **조용히 어긋납니다.** 반드시 재컴파일하세요.

### ⚠️ 화면 변경 주의 (코드 변경 불요)

- **네이티브 메인 미디어 슬롯이 선언한 크기를 그대로 준수** — 자체 광고도 슬롯을 채웁니다(이전엔 소재 비율로 축소). 슬롯 비율 ≠ 소재 비율이면 여백 위치만 달라짐(총량 동일). 여백을 없애려면 슬롯 비율을 소재(대개 1.91:1)에 맞추세요.
- **Pangle 광고 로고 좌측 상단 → 우측 상단** — SDK 기본값을 우측 상단으로 통일. 좌측 상단 유지는 `setAdChoicesPosition(AdChoicesPosition.LEFT_TOP)`.

---

## v2.0.1 (2026-07-02)

> 변경된 모듈만 개별 배포: `admixer-ssp`·`admixer-adfit` **2.0.1**, `admixer-gma-nextgen` **2.0.0**(첫 출시), `admixer-bom` **2026.07.01**(첫 출시). 나머지 어댑터는 2.0.0을 유지하며 코어 2.0.1과 호환됩니다.

### ⚠️ Breaking

- **`AdInfo.Builder.setAdViewBinder(NativeAdViewBinder)` 제거** — 네이티브 바인더는 뷰 경로 `AMMNativeAdView.setViewBinder(...)`로 설정하세요(업계 표준: 바인딩은 뷰의 렌더링 관심사).

---

## v2.0.0 (2026-06-17)

> v1 → v2 메이저 전환. 공개 광고 클래스가 iOS-AdMixer 정합의 `AMM*` 네이밍으로 통일되고
> 풀스크린 광고가 정적 `loadAd()` + `FullScreenContentCallback` 구조로 바뀝니다.
> 자세한 교체 방법은 [v2 마이그레이션 가이드](migration.md)를 참고하세요.

### 새로운 기능

- **NaverAdManager 어댑터 추가** — Naver Ad Manager(NAM) 미디에이션 지원 (`admixer-naveradmanager`)
- **NAM Native Simple(템플릿형) 광고 지원** — NAM 통합형 네이티브 지면에서 Native Simple 응답을 별도 연동 코드 없이 자동 렌더링. 템플릿 렌더링 방식이므로 `NativeAdViewBinder` 자산 매핑은 적용되지 않습니다. ([네이티브 가이드](native-ad.md))
- **Teads 어댑터 추가** — Teads 미디에이션 지원 (`admixer-teads`)
- **Jetpack Compose 지원** — `@Composable AdMixerBanner(...)` 등 제공. 코어에 Compose 의존성을 강제하지 않는 선택 모듈 (`admixer-compose`). [Compose 가이드](compose.md)
- **풀스크린 광고 API (전면/리워드/전면 동영상)** — 정적 `AMMInterstitial.loadAd(...)` / `AMMRewardVideo.loadAd(...)` / `AMMVideoInterstitial.loadAd(...)`가 로드 완료 시 콜백으로 광고 객체를 반환(인스턴스 생성 불필요). 노출 이벤트는 `FullScreenContentCallback`(`onAdShowedFullScreenContent`/`onAdClicked`/`onAdDismissedFullScreenContent`/`onAdFailedToShowFullScreenContent`)로 수신. ([전면](interstitial.md)·[동영상](video.md)·[리워드](rewarded-video.md))
- **통합 개인정보 동의/테스트 API 추가** — 설정값을 워터폴에서 각 네트워크로 전파합니다. 전파 범위는 네트워크 SDK의 지원 여부에 따라 다릅니다. [개인정보/테스트 설정](privacy.md)
- **어댑터 자동 등록** — Gradle 의존성에 포함된 어댑터를 자동 탐지·등록. `registerAdapter()` 수동 호출 불필요
- **`cancelLoad()`** — 표시 중인 광고를 끊지 않고 진행 중 로드만 취소 (전면·리워드·전면 동영상)
- **클라이언트 키 주입 `setAdapterConfig(adapterName, Map)`** — 서버 미제공 시 네트워크 키(예: AppLovin `sdkKey`)를 매체가 주입
- **인라인 광고 addView 시점 자동 노출** — 배너·네이티브·인라인 동영상은 뷰가 화면에 부착(`addView` 또는 XML 배치)되는 시점에 자동 노출됩니다. `showAd()` 직접 호출은 더 이상 필요 없습니다.
- **사용자 API 표준화** — 로드는 `loadAd()`(인라인 인스턴스·풀스크린 정적 공통), 해제는 `stop()`으로 통일했습니다.

### 주요 변경 (Breaking Changes)

> 교체 방법 상세는 [v2 마이그레이션 가이드](migration.md) 참고.

- **공개 광고 클래스 6종 → `AMM*` 네이밍 통일** (메서드 시그니처 동일, 클래스명만 변경):
  `AdView`→`AMMBannerView`, `NativeAdView`→`AMMNativeAdView`, `VideoAdView`→`AMMVideoView`, `InterstitialAd`→`AMMInterstitial`, `RewardInterstitialVideoAd`→`AMMRewardVideo`, `InterstitialVideoAd`→`AMMVideoInterstitial`. 레이아웃 XML의 클래스 경로도 변경해야 합니다.
- **`AdListener` 이벤트 콜백 분리** — 단일 `onEventAd(adView, AdEvent)` → 이름 있는 메서드(`onAdDisplayed`/`onAdClicked`/`onAdClosed`/`onAdCompleted`/`onAdSkipped`/`onAdRewarded` 등). `AdListener`는 `abstract class`로 전환되어 필요한 메서드만 override(필수 구현 없음). `onReceivedAd`/`onFailedToReceiveAd` 시그니처는 동일 — 단, `onFailedToReceiveAd`는 이후 `(errorCode, errorMsg)` 표준 콜백으로 단순화되었습니다(위 [v2.1.1](#v211-2026-07-21) 참고). ([Step 5-B](migration.md))
- **전면 광고 Basic 전용** — 전면은 Basic 타입만 제공합니다. 전면 타입/팝업/카운트다운 관련 `AdInfo.Builder` 옵션(`interstitialAdType`/`setInterstitialAdType`/`popupAdOption`/`setPopupAdOption`)과 관련 상수(`AdMixer.GAUGE`/`TEXT` 등)가 제거되었습니다. ([전면 가이드](interstitial.md))
- **네이티브 View ID prefix** — `tv_title` 등 6개 → `nap_mx_tv_title` 등으로 변경(타 라이브러리 리소스 충돌 방지). 레이아웃 및 `NativeAdViewBinder` 수정 필요. ([v2 마이그레이션 가이드](migration.md))
- **deprecated 별칭 API 제거** — `onDestroy()`/`closeInterstitial()` 등을 동일 동작의 정식 메서드로 교체. **현행 정식 해제 메서드는 `stop()`** 입니다(당시 안내하던 `stopInterstitial()`도 이후 deprecated 되었습니다 — [마이그레이션 가이드](migration.md) 참고). 배경 알파 옵션(`isUseBackgroundAlpha`/`setUseBackgroundAlpha`)은 무효화(전면 배경 디밍은 고정값 자동 적용). ([v2 마이그레이션 가이드](migration.md))
- **배너·네이티브 자동 갱신 옵션 정리** — 클라이언트 `isRetry`/`maxRetryCountInSlot` 제거. 자동 갱신/재로드는 서버 광고단위 `interval`(초) > 0일 때만 동작(무한 루프는 내부 가드 차단).
- **즉시 노출(start*) API 제거** — `startInterstitial()`/`startInterstitialVideoAd()`/`startRewardVideoAd()` 및 `loadAd(Activity, AdInfo)` 제거. 모든 광고는 로드(수신)와 노출(인라인=`addView`, 풀스크린=`show()`)이 분리됩니다.

### 네트워크 버전 업데이트

> 별도 명시한 경우를 제외하고 호스트 앱 API 변경은 없습니다.

- **Pangle `7.7.0.2` → `8.0.0.5`** — GDPR 동의가 퍼블리셔 CMP의 TCF v2 동의문자열로 자동 처리됨(`setGdprConsent` 값은 Pangle로 미전파, CCPA는 유지). 최소 GMA(play-services-ads) `25.1.0`+ 권장.
- **Google AdManager(play-services-ads) `24.8.0` → `25.2.0`** — (`25.3.0`+는 호환 이슈로 미채택)
- **AdManager 표준 배너 → anchored adaptive 전환** — iOS와 동일하게 표준 배너를 디바이스 너비 기반 anchored adaptive 배너로 요청(높이는 SDK가 산출). MREC(300x250)·320x480 고정 슬롯은 종전대로 유지. 호스트 앱 API 변경 없음(렌더 사이즈만 변동).
- **AppLovin `13.5.0` → `13.6.3`**
- **Naver NAM(nam-bom) `8.14.0` → `8.16.0`**

### 버그 수정 및 안정성

- **서버 interval 자동 갱신(롤링)이 동작하지 않던 문제 수정** — 노출 중(SHOWING) 재로드가 내부 가드에 차단되던 문제, 갱신 중 배너 영역이 화면 전체로 팽창하던 문제, 네이티브 갱신이 무음 중단되던 문제를 수정. 배너·네이티브가 서버 `interval`마다 정상 갱신됩니다.
- **전면 동영상이 인라인 경로로 잘못 로드되어 화면에 표시되지 않을 수 있던 문제 수정**.
- **네이티브 광고가 일부 네트워크/소재에서 표시되지 않던 문제 수정** — 일부 에셋이 비어 있거나 누락된 소재의 렌더링 안정성 개선.
- **media-conf 재동기화 시 풀스크린 광고 중복 로드/컨트롤러 중복 생성 문제 수정**.
- **Naver `PUBLISHER_CD`를 SDK가 제공·고정** — 호스트 앱 매니페스트 설정 불필요.
- 풀스크린(전면/리워드/동영상) 표시 안정성 및 리소스 해제 개선, 노출/클릭 로그 정확도 개선.

---

## v1.0.25 (2026-06-04)

- 전면배너 — 미디에이션 전체 성공/실패가 아닌 어댑터 개별 실패 콜백이 전달되던 이슈 수정
- 전면배너·전면 동영상·리워드 — `hasInterstitial`이 초기화되도록 수정

---

## v1.0.24 (2026-05-12)

- 일반 배너 — 특정 소재 노출 이슈 수정
- `network_req_type` 3·4·5·6 추가

---

## v1.0.23 (2026-04-28)

- 전면배너 임프레션(imp) 중복 수정
- maven 배포 시 소스코드 제외하도록 수정

---

## v1.0.22 (2026-04-27)

- 전면배너 load & show 되지 않던 이슈 수정

---

## v1.0.21 (2026-03-12)

- 리워드 전면 BACK 키 비활성화 수정
- 배너 렌더링 클리핑 해제

---

## v1.0.20 (2026-02-19)

- 전략 URL 요청 주기 변경
- 네트워크 로그 파라미터 `uid` → `id` 변경

---

## v1.0.19 (2026-01-16)

- 타 네트워크 SDK 리워드 획득 커스텀 파라미터 추가
- 리워드 획득 내부 로깅 URL 추가
- Google AdManager 버전 업데이트

---

## v1.0.18 (2026-01-07)

- 타 네트워크 SDK 라이브러리 버전 최신 업데이트
- 리워드 획득 이벤트 추가

---

## v1.0.16 (2025-10-30)

- 특정 배너 소재 사이즈 관련 수정

---

## v1.0.15 (2025-10-30)

- Unity Ads 어댑터 배포

---

## v1.0.14 (2025-10-02)

- 미디에이션 처리 로직 수정 (SDK·네트워크 설정·네트워크 ID 매핑), targetSdk 35

---

## v1.0.13 (2025-08-29)

- 전면 옵션 기능 추가 및 고도화

---

## v1.0.11 (2025-08-13)

- 전면 옵션 기능 추가

---

## v1.0.10 (2025-08-13)

- 네트워크 파라미터 추가 및 AdManager·Adfit 클래스명 변경

---

## v1.0.9 (2025-05-22)

- 전면 동영상 메모리 누수 수정
- 요청 불필요 파라미터 제거 및 정리

---

## v1.0.8 (2025-04-14)

- 전면 `onEvent` 누락 수정
- Kakao Adfit 어댑터 추가
- 제휴사 네트워크 재요청 추가

---

## v1.0.5

- 네이티브 노출 추가

---

## v1.0.4

- 노출 네트워크 로그 이슈 수정

---

## v1.0.3

- 백그라운드 광고 요청 기능 추가 (어드민 설정 필수)

---

## v1.0.2

- 노출 네트워크 로그 이슈 수정 (실패한 네트워크를 모두 네트워크 로그 URL에 포함하도록 구현)

---

## v1.0.1

- GA SHA 암호화 방식을 AES로 변경, 패키지 구분자 `,` 처리

---

## v1.0.0 (2024-10-07)

- 최초 릴리스

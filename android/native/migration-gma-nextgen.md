# Google AdManager classic → GMA NextGen 전환 가이드

`admixer-admanager`(classic)로 Google 광고를 연동한 앱을 `admixer-gma-nextgen`으로 전환하는 방법입니다. 새로 연동하는 앱은 [SDK 시작하기](getting-started.md)만 보면 됩니다.

> 🚨 **전환은 앱 수정만으로 끝나지 않습니다.** nap mx 서버의 지면 설정도 NextGen용으로 바뀌어야 Google 광고가 나옵니다. 작업 전에 반드시 [nap_mx@nasmedia.co.kr](mailto:nap_mx@nasmedia.co.kr)로 전환 일정을 협의하세요.

---

## 무엇이 달라지나요

| 항목 | classic | NextGen |
|---|---|---|
| nap mx 모듈 | `admixer-admanager` | `admixer-gma-nextgen` |
| Google SDK | `com.google.android.gms:play-services-ads` | `com.google.android.libraries.ads.mobile.sdk:ads-mobile-sdk` |
| 최소 Android API | 23 | **24** |
| 서버 지면의 Google 네트워크 | `GoogleAdManager` | `GMANextGen` |
| Google App ID 전달 | 매니페스트 meta-data | 서버 설정(`app_id`), 없으면 매니페스트 meta-data — 매니페스트 meta-data는 유지 |

nap mx SDK의 광고 요청 코드(`AMMBanner`, `AMMInterstitial`, `AMMRewardedVideo`, `AMMNativeAd` 등)와 콜백은 **바뀌지 않습니다.**

두 모듈은 한 앱에 함께 사용할 수 없습니다. NextGen으로 전환한 앱은 classic을 사용하지 않습니다.

---

## 전환 전 확인

- [ ] 앱의 `minSdkVersion`이 24 이상인가요? 23 이하라면 24로 올려야 합니다.
- [ ] `compileSdk`가 35 이상인가요? (Google NextGen SDK 요구사항)
- [ ] 앱이 nap mx와 별개로 `play-services-ads`(AdMob·Ad Manager)를 직접 사용하나요? 사용한다면 그 코드도 NextGen API로 옮겨야 합니다([Step 4](#step-4-앱에-남은-classic-코드-정리)).
- [ ] Google 입찰 광고 소스(미디에이션 어댑터)를 추가해 두었나요? 추가했다면 [Step 3](#step-3-classic-sdk가-남아-있는지-확인)의 전역 exclude가 필요합니다.

---

## Step 1. 운영팀에 지면 전환 요청

한 지면에는 Google 네트워크를 **classic 또는 NextGen 중 하나만** 등록할 수 있습니다. 지면이 NextGen으로 바뀌면:

- NextGen으로 전환한 앱 버전에서 Google 광고가 나옵니다.
- 아직 classic을 쓰는 이전 앱 버전은 그 지면에서 Google 광고를 건너뛰고, 나머지 네트워크로 워터폴을 계속 진행합니다.

반대로 지면이 classic인 동안에는 NextGen 앱 버전에서 Google 광고가 나오지 않습니다. 따라서 **전환 시점과 방식은 운영팀과 함께 정해야 합니다.** 요청 시 아래를 알려주세요.

- 매체 키와 전환할 지면(Ad Unit) 목록
- NextGen이 적용된 앱 버전과 배포 예정일

---

## Step 2. Gradle 의존성 교체

```gradle
dependencies {
    implementation platform('io.github.nasmedia-tech:admixer-bom:2026.12.02')
    implementation 'io.github.nasmedia-tech:admixer-ssp'

    // Before
    // implementation 'io.github.nasmedia-tech:admixer-admanager'

    // After
    implementation 'io.github.nasmedia-tech:admixer-gma-nextgen'
}
```

BOM을 쓰지 않는다면 `admixer-gma-nextgen:2.2.1`처럼 버전을 직접 지정합니다. 최신 버전은 [Maven Central](https://central.sonatype.com/namespace/io.github.nasmedia-tech)에서 확인하세요.

`minSdkVersion`이 23 이하였다면 24로 올립니다.

```gradle
android {
    defaultConfig {
        minSdk 24
    }
}
```

---

## Step 3. classic SDK가 남아 있는지 확인

`admixer-admanager`를 제거하면 nap mx SDK가 classic `play-services-ads`를 끌어오는 경로는 없어집니다. 다른 경로로 남아 있는지 확인하세요.

```sh
./gradlew :app:dependencies --configuration releaseRuntimeClasspath | grep play-services-ads
```

| 결과 | 조치 |
|---|---|
| 아무것도 없음, 또는 `play-services-ads-identifier`만 나옴 | 조치 없음 |
| `play-services-ads` 또는 `play-services-ads-lite`가 나옴 | 아래 전역 exclude 추가 |

```gradle
// 앱 모듈 build.gradle
configurations.configureEach {
    exclude group: 'com.google.android.gms', module: 'play-services-ads'
    exclude group: 'com.google.android.gms', module: 'play-services-ads-lite'
}
```

classic SDK가 남는 대표적인 경우는 **Google 미디에이션 어댑터**(`com.google.ads.mediation:*`)입니다. 이 어댑터들은 classic SDK에 의존하지만 NextGen SDK가 필요한 클래스를 포함하므로, exclude를 추가하면 함께 사용할 수 있습니다.

> ⚠️ exclude는 중복 클래스 충돌만 막습니다. 앱 코드가 classic API(`com.google.android.gms.ads.*`)를 직접 호출하고 있다면 컴파일 오류가 나므로, [Step 4](#step-4-앱에-남은-classic-코드-정리)에 따라 해당 코드를 NextGen API로 옮기거나 제거해야 합니다.

---

## Step 4. 앱에 남은 classic 코드 정리

nap mx SDK만으로 Google 광고를 쓰던 앱은 이 단계에서 할 일이 없습니다. 아래에 해당할 때만 수정하세요.

- **`com.google.android.gms.ads.*`를 직접 import하는 코드**: `MobileAds.initialize()`, `MobileAds.setRequestConfiguration()` 같은 호출은 제거하세요. NextGen 초기화와 테스트 기기·아동 대상 설정은 nap mx SDK가 전달합니다([개인정보 및 테스트](privacy.md)).
- **classic 뷰를 참조하는 레이아웃 XML**: `com.google.android.gms.ads.nativead.NativeAdView`, `MediaView`, `AdView`를 쓰는 레이아웃은 제거하거나 NextGen 클래스로 바꾸세요. nap mx 네이티브 광고는 [NativeAdViewBinder](native-ad.md) 레이아웃을 그대로 사용합니다.
- **nap mx와 별개로 운영하는 AdMob·Ad Manager 연동**: [Google 공식 전환 가이드](https://developers.google.com/ad-manager/mobile-ads-sdk/android/next-gen/migration?hl=ko)에 따라 NextGen API로 옮기세요.
- **`AdMixer.ADAPTER_ADMANAGER` 상수**를 `setAdapterConfig` 등에 쓰고 있다면 `AdMixer.ADAPTER_GMA_NEXTGEN`으로 바꾸세요. 어댑터는 자동 등록되므로 `registerAdapter()` 호출은 필요 없습니다.

---

## Step 5. 매니페스트와 ProGuard

- **매니페스트**: `com.google.android.gms.ads.APPLICATION_ID` meta-data는 **지우지 말고 유지**하세요. NextGen 광고 SDK는 서버 설정에 App ID(`app_id`)가 있으면 그 값으로, 없으면 매니페스트 값으로 초기화됩니다. Google UMP SDK(동의 관리)도 매니페스트 값을 요구합니다.
- **ProGuard / R8**: 추가할 규칙이 없습니다. 어댑터의 규칙이 자동 적용됩니다. `com.nasmedia.admanager` 관련 keep 규칙을 직접 넣어 두었다면 삭제해도 됩니다.

---

## Step 6. 확인

로그 레벨을 VERBOSE로 두고 확인합니다(`adb logcat | grep AdMixerSDK`).

- [ ] 빌드 성공. `Duplicate class com.google.android.gms.ads...` 오류가 나면 [Step 3](#step-3-classic-sdk가-남아-있는지-확인)의 exclude를 확인하세요.
- [ ] 초기화 로그에 `Auto-discovered: GMANextGen`이 있고 `GoogleAdManager`는 없음
- [ ] `[CONFLICT] GMA NextGen ... classic GMA 계열` 오류 로그가 없음. `admixer-admanager`를 제거했는데도 이 로그가 보이고 `admixer-naveradmanager`를 함께 쓰고 있다면 무시해도 됩니다.
- [ ] 배너·전면·리워드·네이티브 중 사용하는 포맷에서 Google 광고 수신과 노출 확인
- [ ] `[SKIP] Adapter instantiation failed for: GoogleAdManager` 로그가 보이면 서버 지면이 아직 classic입니다. 운영팀에 전환 여부를 확인하세요.

테스트 기기 등록은 기존과 같이 `setTestDeviceIds`를 사용합니다([개인정보 및 테스트](privacy.md)).

---

## 되돌리기

문제가 있으면 Step 2~4를 되돌려 `admixer-admanager`로 복귀할 수 있습니다. 이때 **서버 지면 설정도 classic으로 되돌려야** Google 광고가 나오므로 운영팀에 함께 요청하세요.

---

## 자주 묻는 질문

**Q. classic과 NextGen을 지면별로 나눠 함께 쓸 수 있나요?**

아니요. 두 Google SDK는 한 앱에 함께 들어갈 수 없습니다. 앱 단위로 하나만 사용합니다.

**Q. 광고 요청 코드나 콜백을 고쳐야 하나요?**

아니요. nap mx SDK의 공개 API는 같습니다.

**Q. 전환 후 이전 앱 버전 사용자는 어떻게 되나요?**

지면이 NextGen으로 바뀐 뒤에는 이전 버전(classic)에서 Google 광고만 건너뛰고 다른 네트워크 광고는 계속 나옵니다. 영향 범위는 [Step 1](#step-1-운영팀에-지면-전환-요청)에서 운영팀과 확인하세요.

# SDK 시작하기

이 페이지에서는 nap mx Android SDK를 프로젝트에 추가하고 초기화하는 방법을 안내합니다.

---

## 📱 실제 연동 서비스 앱 참고

SDK를 연동하기 전에 구글 플레이 스토어에 출시된 아래 앱들을 설치해 SDK를 이용한 실제 광고 소재가 어떻게 송출되고 구동되는지 직접 확인해 보실 수 있습니다.
*(본 앱들은 테스트용으로 제공하는 데모 앱이 아니라 실제 상용 서비스 앱입니다. SDK가 어떻게 적용되어 화면을 구성하는지 보여 주는 연동 사례입니다.)*

<table style="border: none; background: transparent;">
  <tr style="border: none; background: transparent;">
    <td style="border: none; padding-right: 15px; vertical-align: middle;">
      <img src="https://play-lh.googleusercontent.com/yBai-9NRf3BkcYuSS9jU2MeGRXnpNx-Mn9EEKegP-BvdtFtzeCJDgMFMRLrnHTXwCX4AFh9kNbgVLlPNfrQ82dY" alt="Biorhythm Icon" width="64" height="64" style="border-radius: 12px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);"/>
    </td>
    <td style="border: none; vertical-align: middle;">
      <strong>함께하는 바이오리듬 (Biorhythm)</strong><br/>
      <a href="https://play.google.com/store/apps/details?id=kr.co.nasmedia.biorhythm" target="_blank" style="text-decoration: none;">
        <img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Google Play에서 다운로드" width="120" style="margin-top: 4px;"/>
      </a>
    </td>
  </tr>
  <tr style="border: none; background: transparent;">
    <td style="border: none; padding-right: 15px; vertical-align: middle;">
      <img src="https://play-lh.googleusercontent.com/eV597O2Xh-XQq4mZpJCCi59Elk8RwSKtqugX1GXZfIXUABRrUCJ8n2VJjBpbMJZAcaV2Ax8qu_qgdLbfSnccWX0" alt="AdRevenue Lab Icon" width="64" height="64" style="border-radius: 12px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);"/>
    </td>
    <td style="border: none; vertical-align: middle;">
      <strong>AdRevenue Lab: 광고수익 계산기</strong><br/>
      <a href="https://play.google.com/store/apps/details?id=kr.co.nasmedia.napyield" target="_blank" style="text-decoration: none;">
        <img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Google Play에서 다운로드" width="120" style="margin-top: 4px;"/>
      </a>
    </td>
  </tr>
</table>

* 이 앱들에서는 SDK가 제공하는 실제 광고 포맷(Basic 전면, 배너 및 네이티브 등)이 실제 사용자 화면에서 어떻게 송출되는지 레퍼런스로 참고하실 수 있습니다.

---

## Step 1. Gradle 설정

### 1-1. 프로젝트 최상위 `build.gradle`

```gradle
allprojects {
    repositories {
        google()
        mavenCentral()
    }
}
```

### 1-2. 앱 모듈 `build.gradle`

> ⚠️ 라이브러리 버전은 항상 **최신 버전**으로 유지하세요. 구버전 사용 시 광고 수신율이 저하되거나 보안 취약점이 발생할 수 있습니다.

의존성은 아래 두 방식 중 하나를 선택합니다. **BOM(방법 A)을 권장**합니다 — 멤버 버전을 한 곳에서 고정해 버전 불일치·구버전 사용을 방지합니다.

#### 방법 A — BOM 사용 (권장)

`admixer-bom`을 import하면 각 멤버는 **버전을 생략**해도 BOM이 지정한 버전으로 자동 고정됩니다.

```gradle
dependencies {
    // ✅ 필수 — BOM import (한 줄로 모든 admixer 멤버 버전 고정)
    implementation platform('io.github.nasmedia-tech:admixer-bom:2026.12.02')

    // ✅ 필수 — Core SDK (버전 생략 = BOM이 관리)
    implementation 'io.github.nasmedia-tech:admixer-ssp'
    // Google Advertising ID — Core가 API 21 호환 18.0.0을 전이 의존성으로 포함
    // minSdk 23 이상인 앱에서 최신 수정판을 사용할 때만 추가
    // implementation 'com.google.android.gms:play-services-ads-identifier:18.3.0'

    // 선택 — 사용하는 미디에이션 네트워크만 추가 (버전 생략)
    implementation 'io.github.nasmedia-tech:admixer-gma-nextgen'     // Google AdManager (GMA NextGen, minSdk 24)
    implementation 'io.github.nasmedia-tech:admixer-adfit'           // Kakao Adfit
    implementation 'io.github.nasmedia-tech:admixer-pangle'          // Pangle
    implementation 'io.github.nasmedia-tech:admixer-applovin'        // AppLovin
    implementation 'io.github.nasmedia-tech:admixer-unity'           // Unity Ads
    implementation 'io.github.nasmedia-tech:admixer-naveradmanager'  // Naver Ad Manager
    implementation 'io.github.nasmedia-tech:admixer-teads'           // Teads
    implementation 'io.github.nasmedia-tech:admixer-unity-nativeadlayout'  // Unity 네이티브 레이아웃 헬퍼 (선택 — 직접 NativeAdViewBinder 레이아웃을 구성하면 불필요)

    // 기존 연동 유지용 — Google AdManager classic. admixer-gma-nextgen과 함께 사용할 수 없습니다 (아래 참고)
    // implementation 'io.github.nasmedia-tech:admixer-admanager'
}
```

#### 방법 B — 개별 버전 지정

BOM 없이 각 아티팩트 버전을 직접 명시합니다. (아래는 **현재 배포된 최신 버전** 기준 — 이후 [Maven Central](https://central.sonatype.com/namespace/io.github.nasmedia-tech)에서 최신 버전을 확인해 갱신하세요.)

```gradle
dependencies {
    // ✅ 필수 — Core SDK
    implementation 'io.github.nasmedia-tech:admixer-ssp:2.7.1'
    // Google Advertising ID — Core가 API 21 호환 18.0.0을 전이 의존성으로 포함
    // minSdk 23 이상인 앱에서 최신 수정판을 사용할 때만 추가
    // implementation 'com.google.android.gms:play-services-ads-identifier:18.3.0'

    // 선택 — 사용하는 미디에이션 네트워크만 추가하세요
    implementation 'io.github.nasmedia-tech:admixer-gma-nextgen:2.2.1'     // Google AdManager (GMA NextGen, minSdk 24, ads-mobile-sdk:1.2.1 포함)
    implementation 'io.github.nasmedia-tech:admixer-adfit:2.1.1'           // Kakao Adfit (ads-base:3.21.17 포함)
    implementation 'io.github.nasmedia-tech:admixer-pangle:2.2.1'          // Pangle (pag-sdk:8.0.0.5 포함)
    implementation 'io.github.nasmedia-tech:admixer-applovin:2.1.1'        // AppLovin (applovin-sdk:13.6.3 포함)
    implementation 'io.github.nasmedia-tech:admixer-unity:2.1.2'           // Unity Ads (unity-ads:4.18.1 포함)
    implementation 'io.github.nasmedia-tech:admixer-naveradmanager:2.2.3'  // Naver Ad Manager (nam-bom:8.16.0 포함)
    implementation 'io.github.nasmedia-tech:admixer-teads:2.2.1'           // Teads (teads-sdk:6.2.0 포함)
    implementation 'io.github.nasmedia-tech:admixer-unity-nativeadlayout:2.0.0'  // Unity 네이티브 레이아웃 헬퍼 (선택 — admixer-unity와 함께, 직접 NativeAdViewBinder 레이아웃 구성 시 불필요)

    // 기존 연동 유지용 — Google AdManager classic (play-services-ads:25.2.0 포함). admixer-gma-nextgen과 함께 사용할 수 없습니다
    // implementation 'io.github.nasmedia-tech:admixer-admanager:2.2.3'
}
```

---

#### Google 광고 ID 라이브러리 선택

Core 2.7.1은 API 21 호환 `play-services-ads-identifier:18.0.0`을 포함합니다. **`18.2.0`을 직접 추가하지 마세요.** 구형 Android의 `java.time.Duration` 크래시는 Google `18.3.0`에서 수정되었지만, 이 버전의 최소 API는 23입니다([Google 릴리스 노트](https://developers.google.com/android/guides/releases#january_27_2026)).

- API 21~22를 지원하는 Core 단독 앱: Core의 `18.0.0`을 사용합니다.
- API 23 이상 앱: 최신 수정판 `18.3.0`을 추가할 수 있습니다. 최신 AdManager/Naver/GMA NextGen 어댑터는 이 버전을 전이 의존성으로 포함합니다.

다른 SDK가 버전을 끌어올리는지 `./gradlew :app:dependencyInsight --dependency play-services-ads-identifier --configuration releaseRuntimeClasspath`로 확인하세요. `18.2.0`으로 해석되면 해당 의존성을 업데이트하고, 업데이트할 수 없는 API 21~22 앱은 `resolutionStrategy.force 'com.google.android.gms:play-services-ads-identifier:18.0.0'`으로 해당 아티팩트만 고정한 뒤 다시 확인합니다.

### Google AdManager 연동 — GMA NextGen (기본)

Google 광고는 **`admixer-gma-nextgen`**(Google Mobile Ads NextGen SDK)으로 연동합니다. 새로 연동하는 앱은 이 모듈을 사용하세요.

- **minSdk 24** 이상이 필요합니다.
- 광고 단위는 nap mx 서버 설정으로 전달됩니다. Google App ID는 서버 설정(`app_id`)에 있으면 그 값을, 없으면 매니페스트의 `com.google.android.gms.ads.APPLICATION_ID` 값을 씁니다. 앱에서 `MobileAds.initialize()`를 호출할 필요가 없습니다.
- 지면의 Google 네트워크 설정은 nap mx 운영팀이 등록합니다. 연동 전 [nap_mx@nasmedia.co.kr](mailto:nap_mx@nasmedia.co.kr)로 요청하세요.

> 🚨 **`admixer-gma-nextgen`과 `admixer-admanager`(classic)는 한 앱에 함께 사용할 수 없습니다.**
> 두 모듈이 쓰는 Google SDK(`ads-mobile-sdk` / `play-services-ads`)가 서로 충돌합니다. NextGen을 쓰는 앱은 classic을 사용하지 않습니다.

#### classic `play-services-ads`가 남아 있는지 확인

`admixer-admanager`를 넣지 않았다면 nap mx SDK가 classic `play-services-ads`를 끌어오는 경로는 없습니다. 다만 앱이 직접 선언했거나 Google 미디에이션 어댑터(`com.google.ads.mediation:*`) 같은 다른 라이브러리가 끌어올 수 있으므로 한 번 확인하세요.

```sh
./gradlew :app:dependencies --configuration releaseRuntimeClasspath | grep play-services-ads
```

- `play-services-ads-identifier`만 나오면 정상입니다(별개 모듈).
- `play-services-ads` 또는 `play-services-ads-lite`가 나오면 앱 모듈 `build.gradle`에 아래 전역 exclude를 추가하세요.

```gradle
configurations.configureEach {
    exclude group: 'com.google.android.gms', module: 'play-services-ads'
    exclude group: 'com.google.android.gms', module: 'play-services-ads-lite'
}
```

> ⚠️ exclude는 중복 클래스 충돌만 막습니다. 앱 코드가 classic API(`com.google.android.gms.ads.*`)를 직접 호출하고 있다면 컴파일 오류가 나므로, 해당 코드를 NextGen API로 옮기거나 제거해야 합니다.

#### 기존 `admixer-admanager`(classic) 사용 앱

이미 classic으로 연동한 앱은 [Google AdManager classic → GMA NextGen 전환 가이드](migration-gma-nextgen.md)를 따라 전환하세요. 전환은 **앱 수정과 nap mx 서버 지면 설정 변경이 함께** 이루어져야 하므로 먼저 운영팀과 일정을 협의해야 합니다.

### 1-3. 네트워크별 추가 Maven 저장소

일부 네트워크는 별도 Maven 저장소 추가가 필요합니다. `settings.gradle`의 `dependencyResolutionManagement` 블록에 추가하세요.

```gradle
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        // Adfit (Kakao) 사용 시 필수
        maven { url 'https://devrepo.kakao.com/nexus/content/groups/public/' }
        // Pangle 사용 시 필수
        maven { url "https://artifact.bytedance.com/repository/pangle/" }
        // Teads 사용 시 필수
        maven { url "https://sdk.teads.tv/android/repo" }
        maven { url "https://teads.jfrog.io/artifactory/SDKAndroid-maven-prod" }
        maven { url "https://developer.huawei.com/repo/" }  // Teads 공식: Huawei 단말 호환용(필수)
    }
}
```

| 네트워크 | 필요 저장소 |
|---------|------------|
| Google AdManager, AppLovin, Unity, NaverAdManager | `google()` / `mavenCentral()` 만으로 해결 |
| Kakao Adfit | `devrepo.kakao.com` 추가 필요 |
| Pangle | `artifact.bytedance.com` 추가 필요 |
| Teads | `sdk.teads.tv`, `teads.jfrog.io`, `developer.huawei.com` 추가 필요<br>(Huawei 저장소는 Teads 공식 설치 가이드가 Huawei 단말 호환을 위해 필수로 안내) |

### 1-4. 네트워크 SDK 지원 버전 범위

각 어댑터(`admixer-*`)는 아래 **번들(검증) 버전**으로 빌드·검증되었습니다. 어댑터 aar에는 해당 네트워크 SDK가 전이 의존으로 포함되므로 별도로 버전을 지정하지 않아도 번들 버전이 자동 적용됩니다.

> ℹ️ **최소 / 최대**는 각 네트워크 벤더의 릴리스 호환성 기준 권장 범위입니다. 어댑터가 호출하는 SDK 클래스·메서드·인자가 해당 범위에서 존재·동일한지 **소스 레벨로 교차검증**하고 실제 Gradle resolve 결과 및 네이티브 라이브러리 16KB 정렬까지 **전수 재점검**(2026-07-12)했습니다. 다만 운영 적용 전 해당 버전으로 빌드·동작을 한 번 더 확인하는 것을 권장합니다.

| 네트워크 | Maven 라이브러리 | 최소 지원 | 번들(검증) | 최대 호환 | 비고 |
|---|---|---|---|---|---|
| AdMixer (Core) | `io.github.nasmedia-tech:admixer-ssp` | 2.5.0 | **2.7.1** | 2.7.1 | BOM 2026.12.02 기준 |
| Google AdManager (GMA NextGen) | `com.google.android.libraries.ads.mobile.sdk:ads-mobile-sdk` | 1.2.1 | **1.2.1** | 1.2.1 | classic과 함께 사용 불가 |
| Google AdManager classic | `com.google.android.gms:play-services-ads` | 24.0.0 | **25.2.0** | 25.2.0 | 기존 연동 유지용. ⚠️ **25.3.0+ 비호환**(상한 고정) |
| Kakao Adfit | `com.kakao.adfit:ads-base` | 3.17.2 | **3.21.17** | 3.22.2 | 3.x 단일 라인 |
| Pangle | `com.pangle.global:pag-sdk` | 8.0.0.4 | **8.0.0.5** | 8.1.0.3 | 8.x 라인 권장 |
| AppLovin | `com.applovin:applovin-sdk` | 13.2.0 (권장 13.4.0+) | **13.6.3** | 13.6.3 | 12.x 이하 미지원 |
| Unity Ads | `com.unity3d.ads:unity-ads` | 4.16.x (권장 4.18.0) | **4.18.1** | 4.18.1 | 4.x 라인 |
| Naver Ad Manager | `com.naver.gfpsdk:nam-bom` | 8.14.0 | **8.16.0** | 8.17.0 | 8.x(BOM이 모듈 버전 고정) |
| Teads | `tv.teads.sdk.android:sdk` | 6.0.4 (권장 6.2.0) | **6.2.0** | 6.2.0 | 6.x 통합 SDK(5.x는 레거시) |

> ⚠️ **Google AdManager classic (`play-services-ads`)는 25.2.0 상한을 반드시 지키세요.** 25.3.0+는 호환 이슈가 있어 다른 어댑터의 전이 의존이 상위 버전을 끌어오지 못하도록 강제 고정을 권장합니다.
> ```gradle
> configurations.all {
>     resolutionStrategy {
>         force 'com.google.android.gms:play-services-ads:25.2.0'
>     }
> }
> ```

#### 네트워크별 최소 Android API (런타임 요구)

번들된 네트워크 SDK가 요구하는 최소 Android API가 코어 SDK(API 21)보다 높을 수 있습니다. 해당 어댑터를 추가하면 **호스트 앱의 `minSdkVersion`이 아래 값 이상**이어야 합니다.

| 네트워크 | 최소 Android API |
|---|---|
| AdMixer (Core), Kakao Adfit, Pangle, Unity Ads, Teads | API 21 (Android 5.0) |
| Google AdManager classic(`admixer-admanager`), Naver Ad Manager | API 23 (Android 6.0) |
| AppLovin | API 24 (Android 7.0) — `applovin-sdk:13.6.3` 기준 |
| Google AdManager (GMA NextGen) | API 24 (Android 7.0) — NextGen SDK 요구 |

> **AdFit + Android 6(API 23)**: 광고 로드 중 `NoClassDefFoundError`가 발생하면
> 앱 모듈에 코어 라이브러리 디슈가링을 적용하세요.
> [오류 예시 및 Gradle 설정](faq.md#android-6에서-adfit-noclassdeffounderror-발생)을 참고하세요.

### 1-5. Kotlin 툴체인 요구사항

`admixer-ssp` 2.7.1부터 코어와 Kotlin 코드가 없는 어댑터는 `kotlin-stdlib`를 전이 의존으로 포함하지 않습니다(코어 2.3.0~2.7.0은 `kotlin-stdlib:2.2.10`을 포함해, Kotlin 2.0 이하 컴파일러를 쓰는 앱에서 빌드가 실패할 수 있었습니다). 앱에 적용되는 stdlib 버전은 앱의 Kotlin 플러그인과 각 네트워크 SDK가 요구하는 버전으로 정해집니다. SDK가 가져다주던 `kotlin-stdlib`에 기대던 앱(Kotlin 플러그인 없이 Java 코드에서 `kotlin.*`를 직접 쓰는 앱, `kotlin.stdlib.default.dependency=false`를 켠 앱)은 업데이트 뒤 앱에 `kotlin-stdlib`를 직접 선언하세요. Flutter 플러그인에서는 코어 2.7.0 기준 **AGP 8.10.1 / Java 17 / Kotlin 2.1.0 및 2.2.10** 조합으로 debug/release 빌드(R8 포함)를 검증했습니다.

| 사용 구성 | Kotlin 확인 기준 | 근거 |
|---|---|---|
| **코어(`admixer-ssp:2.7.1`)만** | Kotlin 2.1.0·2.2.10 빌드 검증(Flutter 호스트, 코어 2.7.0 기준) | 2.7.1부터 `kotlin-stdlib` 전이 의존 없음. Kotlin 1.8 호환은 검증에 포함되지 않음 |
| + Google AdManager (GMA NextGen) | **Kotlin 2.1+** | GMA 계열이 최소 Kotlin 2.1.0 요구 |
| + Google AdManager classic | **Kotlin 2.1+** | GMA가 최소 Kotlin 2.1.0 요구 |
| + Kakao Adfit | AdFit 요구사항 확인 | AdFit SDK가 stdlib 2.0.x + coroutines 요구 |
| + Naver Ad Manager | **Kotlin 2.1+** | GFP SDK(Kotlin 기반) |
| + Pangle / AppLovin / Unity / Teads | 각 벤더 요구사항 확인 | 어댑터는 `kotlin-stdlib`를 직접 선언하지 않으며, 벤더 SDK가 요구하는 stdlib는 그대로 적용 |

> ℹ️ 위 Flutter 빌드 검증을 네이티브 Java-only 앱이나 모든 AGP·Java 버전의 호환 보장으로 해석하지 마세요. 네이티브 호스트 및 선택 어댑터 조합은 해당 SDK 요구사항에 맞춰 별도 검증해야 합니다. Flutter 플러그인의 설정과 검증 범위는 [Flutter 설치 가이드](/flutter/getting-started?id=_4-android-설정)를 참고하세요.

### 1-6. Android 15 · 16KB 페이지 크기

Google Play는 Android 15 이상 타깃 앱에 대해 64비트 네이티브 라이브러리의 **16KB 페이지 정렬**을 요구합니다. 네이티브 라이브러리를 포함하는 **Pangle·AppLovin**의 `.so`가 모두 16KB 정렬로 출하됨을 실측 확인했으며(그 외 네트워크는 네이티브 라이브러리 미포함), **전 네트워크가 16KB 요건을 충족**합니다. 매체 측 추가 조치는 필요하지 않습니다.

---

## Step 2. AndroidManifest.xml 설정

특정 네트워크를 사용할 경우 `AndroidManifest.xml`에 추가 설정이 필요합니다.

### 이동통신 세대 판별 권한 (선택)

코어 SDK는 Android 13(API 33) 이상에서 전화번호·기기 식별 정보에 접근하지 않는 일반 권한
`android.permission.READ_BASIC_PHONE_STATE`를 자동 병합합니다. 별도 런타임 요청은 필요하지 않습니다.

Android 12(API 32) 이하에서 2G/3G/4G/5G를 정확히 구분해야 하는 매체만 아래 위험 권한을
앱 매니페스트에 직접 선언하고 Android 6 이상에서 런타임 동의를 받으세요. 선언하지 않아도 광고
요청·노출에는 영향이 없으며 셀룰러 세대 값만 보수적으로 `3G`가 사용됩니다.

```xml
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
```

전화번호 접근용 `android.permission.READ_PHONE_NUMBERS`는 SDK가 사용하지 않습니다.

### Google AdManager 사용 시 (필수)

```xml
<application>
    <meta-data
        android:name="com.google.android.gms.ads.APPLICATION_ID"
        android:value="nap mx 운영팀으로부터 발급받은 Google App ID" />
</application>
```

- **GMA NextGen(`admixer-gma-nextgen`)**: 서버 설정에 App ID(`app_id`)가 있으면 그 값으로, 없으면 이 meta-data 값으로 광고 SDK를 초기화합니다. 둘 다 없으면 Google 광고 로드가 실패합니다. Google UMP SDK(동의 관리)도 매니페스트의 App ID를 요구하므로 위 meta-data를 그대로 설정하세요.
- **classic(`admixer-admanager`)**: 이 meta-data가 없으면 앱 시작 시 크래시가 발생합니다.

### Naver Ad Manager 사용 시

별도 설정이 필요 없습니다. Naver Ad Manager의 `com.naver.gfpsdk.PUBLISHER_CD`는 nap mx가 SDK(`admixer-naveradmanager` aar)에서 제공·관리하므로 **호스트 앱 매니페스트에 설정하지 마세요.** (SDK 동기화 시 자동 포함)

> ℹ️ Google App ID는 **[nap_mx@nasmedia.co.kr](mailto:nap_mx@nasmedia.co.kr)**로 문의해 발급받으세요. (Naver `PUBLISHER_CD`는 SDK가 제공하므로 매체 설정 불필요)

### 네트워크 보안 설정(networkSecurityConfig)을 직접 선언하는 경우

코어 SDK는 광고 네트워크(매체사/DSP) 호환을 위해 `<application>`에 `android:networkSecurityConfig`를 선언합니다. **매체 앱이 자체 `networkSecurityConfig`를 선언하면** 매니페스트 병합 충돌이 발생하므로 앱 매니페스트 `<application>`에 `tools:replace`를 지정해 매체 설정이 우선하도록 하세요. (매체가 자체 NSC를 선언하지 않으면 별도 조치 불필요)

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">
    <application
        android:networkSecurityConfig="@xml/your_network_security_config"
        tools:replace="android:networkSecurityConfig">
        ...
    </application>
</manifest>
```

---

## Step 3. SDK 초기화

> 🚨 SDK 초기화는 광고 호출 전 앱에서 **반드시 1회** 호출해야 합니다. `Application.onCreate()`에서 호출하는 것을 권장합니다.

#### Java
```java
// MyApplication.java
public class MyApplication extends android.app.Application {

    // 파트너 사이트에서 발급받은 키값으로 교체하세요
    public static final String MEDIA_KEY = "발급받은 미디어 키 **앱당 1개의 미디어키만 적용 가능**";
    public static final String ADUNIT_ID_BANNER = "배너 애드유닛 ID";
    public static final String ADUNIT_ID_INTERSTITIAL = "전면 배너 애드유닛 ID";
    public static final String ADUNIT_ID_NATIVE = "네이티브 애드유닛 ID";
    public static final String ADUNIT_ID_REWARD_VIDEO = "리워드 동영상 애드유닛 ID";
    public static final String ADUNIT_ID_VIDEO = "인라인 동영상 애드유닛 ID";

    @Override
    public void onCreate() {
        super.onCreate();

        // 1. 로그 레벨 설정 (개발 중 VERBOSE, 배포 시 ERROR 권장)
        AdMixerLog.setLogLevel(AdMixerLog.LogLevel.VERBOSE);

        // 2. 사용할 모든 adunit id를 목록으로 등록
        ArrayList<String> adUnits = new ArrayList<>(Arrays.asList(
            ADUNIT_ID_BANNER,
            ADUNIT_ID_INTERSTITIAL,
            ADUNIT_ID_NATIVE,
            ADUNIT_ID_REWARD_VIDEO,
            ADUNIT_ID_VIDEO
        ));

        // 3. SDK 초기화 — build.gradle에 추가된 어댑터는 자동으로 등록됩니다
        AdMixer.getInstance().initialize(this, MEDIA_KEY, adUnits);

        // ※ Pangle 등 네트워크 SDK는 워터폴에서 어댑터가 자동(lazy) 초기화하므로
        //   Application에서 PAGSdk.init() 등 별도 초기화가 필요하지 않습니다.
        //   Pangle app_id는 media-conf 서버 또는 AdInfo.setAdapterConfig로 전달됩니다.
    }
}
```

#### Kotlin
```kotlin
// MyApplication.kt
class MyApplication : Application() {

    companion object {
        const val MEDIA_KEY = "발급받은 미디어 키"
        const val ADUNIT_ID_BANNER = "배너 애드유닛 ID"
        const val ADUNIT_ID_INTERSTITIAL = "전면 배너 애드유닛 ID"
        const val ADUNIT_ID_NATIVE = "네이티브 애드유닛 ID"
        const val ADUNIT_ID_REWARD_VIDEO = "리워드 동영상 애드유닛 ID"
        const val ADUNIT_ID_VIDEO = "인라인 동영상 애드유닛 ID"
    }

    override fun onCreate() {
        super.onCreate()

        // 1. 로그 레벨 설정
        AdMixerLog.setLogLevel(AdMixerLog.LogLevel.VERBOSE)

        // 2. 사용할 adunit id 목록
        val adUnits = arrayListOf(
            ADUNIT_ID_BANNER,
            ADUNIT_ID_INTERSTITIAL,
            ADUNIT_ID_NATIVE,
            ADUNIT_ID_REWARD_VIDEO,
            ADUNIT_ID_VIDEO
        )

        // 3. SDK 초기화 — build.gradle에 추가된 어댑터는 자동으로 등록됩니다
        AdMixer.getInstance().initialize(this, MEDIA_KEY, adUnits)

        // ※ Pangle 등 네트워크 SDK는 워터폴에서 어댑터가 자동(lazy) 초기화하므로
        //   Application에서 PAGSdk.init() 등 별도 초기화가 필요하지 않습니다.
        //   Pangle app_id는 media-conf 서버 또는 AdInfo.setAdapterConfig로 전달됩니다.
    }
}
```

### 선택 초기화 옵션 (개인정보 동의 / 테스트)

```java
// 아동 대상 앱 여부 — 아동 대상이라면 필수 (Google Play Families 정책)
AdMixer.setTagForChildDirectedTreatment(AdMixer.AX_TAG_FOR_CHILD_DIRECTED_TREATMENT_TRUE);  // 아동 대상
AdMixer.setTagForChildDirectedTreatment(AdMixer.AX_TAG_FOR_CHILD_DIRECTED_TREATMENT_FALSE); // 일반 대상

// 테스트 모드 / 테스트 디바이스 (QA·심사용)
AdMixer.setTestMode(true);
AdMixer.setTestDeviceIds(Arrays.asList("AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE"));
```

> ℹ️ 네트워크별 전파 매핑은 [개인정보 / 테스트 설정](privacy.md)을 참고하세요.

---

## Step 4. ProGuard 설정

**별도 작업이 필요하지 않습니다.** Core SDK(`admixer-ssp`)와 각 어댑터 모듈은 AAR에 `consumer-rules.pro`를 내장하고 있어 Gradle이 의존성을 해석할 때 해당 규칙이 호스트 앱의 릴리즈 빌드(R8/ProGuard)에 자동으로 병합됩니다. 앱의 `proguard-rules.pro`에 규칙을 직접 추가하지 않아도 됩니다.

각 네트워크 SDK도 자체 규칙을 `consumerProguardFiles`로 제공하므로 동일하게 자동 적용됩니다.

> ℹ️ 자세한 내용(자동 적용 대상 모듈, 직접 keep이 필요한 예외 상황, 확인 방법)은 [ProGuard 설정](proguard.md)을 참고하세요.

---

## 네트워크 SDK 중복 예외 처리

이미 자체/타사 솔루션으로 동일한 네트워크 SDK를 운영 중인 경우, `exclude`로 중복을 방지하세요.

```gradle
dependencies {
    // 이미 GMA NextGen SDK(ads-mobile-sdk)를 직접 사용 중인 경우
    implementation("io.github.nasmedia-tech:admixer-gma-nextgen:2.2.1") {
        exclude group: "com.google.android.libraries.ads.mobile.sdk", module: "ads-mobile-sdk"
    }

    // 이미 Kakao Adfit SDK를 직접 사용 중인 경우
    implementation("io.github.nasmedia-tech:admixer-adfit:2.1.1") {
        exclude group: "com.kakao.adfit", module: "ads-base"
    }

    // 이미 Pangle SDK를 직접 사용 중인 경우
    implementation("io.github.nasmedia-tech:admixer-pangle:2.2.1") {
        exclude group: "com.pangle.global", module: "pag-sdk"
    }
}
```

> ⚠️ exclude 적용 후 반드시 아래를 확인하세요.
> 1. Gradle 의존성 트리에서 동일 네트워크 SDK가 1개만 포함되어 있는지 확인
> 2. 빌드 정상 여부 확인
> 3. nap mx 광고 및 기존 광고 모두 정상 동작 여부 확인
> 4. **Pangle**을 직접 사용하는 경우 `pag-sdk`는 **7.2.0.2 이상**이어야 합니다. 그 미만 버전에서는
>    `admixer-pangle`의 동작을 보장하지 않으며, `resolutionStrategy.force`로 낮추지 마세요.

---

## Google SDK 입찰 광고 소스 설정

Google AdManager를 미디에이션으로 사용하는 경우, 아래 광고 소스 라이브러리를 모두 추가해야 수익을 최대로 낼 수 있습니다.

* [Google 공식 가이드 — 네트워크 선택](https://developers.google.com/ad-manager/mobile-ads-sdk/android/choose-networks?hl=ko)

**추가해야 할 광고 소스 (모두 추가 권장)**

| 광고 소스 |
|-----------|
| Pangle |
| DT Exchange |
| InMobi |
| Liftoff Monetize |
| Moloco |
| Mintegral |

> ⚠️ 광고 소스 어댑터 **의존성**은 앱 수준 `build.gradle`에, 어댑터가 요구하는 **Maven 저장소**(Pangle·Mintegral 등)는 `settings.gradle`의 `dependencyResolutionManagement`(또는 프로젝트 수준 `build.gradle`의 `repositories`)에 추가해야 합니다. 네트워크별 아티팩트·버전·저장소 주소는 위 [Google 공식 가이드](https://developers.google.com/ad-manager/mobile-ads-sdk/android/choose-networks?hl=ko)에서 확인하세요.

> ⚠️ **GMA NextGen 사용 시**: Google 미디에이션 어댑터는 classic `play-services-ads`에 의존합니다. NextGen SDK가 어댑터에 필요한 클래스를 포함하므로, 광고 소스 어댑터를 추가했다면 [전역 exclude](#classic-play-services-ads가-남아-있는지-확인)를 반드시 함께 설정하세요. 자세한 내용은 [Google 공식 전환 가이드](https://developers.google.com/ad-manager/mobile-ads-sdk/android/next-gen/migration?hl=ko)를 참고하세요.

### Google SDK 입찰 어댑터 작동 여부 확인

광고 소스 라이브러리 적용 후, Google Mobile Ads SDK의 Debug Menu로 **입찰 어댑터의 정상 작동 여부를 확인**할 수 있습니다.

아래 가이드를 참고해 주세요.
[Google 공식 가이드 — aOS 광고 소재 미리보기 및 게재 도구](https://developers.google.com/ad-manager/mobile-ads-sdk/android/debug?hl=ko)

> `AD_UNIT_ID`는 **운영팀에 문의하여 전달받은 광고 단위 ID를 적용해 주세요.**

#### 확인 방법

1. 테스트 앱에서 `MobileAds.openDebugMenu(this, "AD_UNIT_ID")`를 호출할 수 있도록 적용합니다.
2. 적용 완료 후 **디버그 옵션이 적용된 테스트 앱(APK)을 운영팀에 전달해 주세요.**
3. 운영팀에서 테스트 앱을 실행하고 Debug Options Menu를 호출합니다.
4. 테스트 기기를 연결한 후 광고를 요청해 입찰 광고 소스 및 어댑터의 동작 상태를 확인합니다.

> `MobileAds.openDebugMenu()`는 **Google Mobile Ads SDK 초기화 이후 호출**해 주세요.

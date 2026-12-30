# SDK 시작하기

iOS 앱에 연동하기 위한 가이드 문서이며 nap mx Mediation을 지원합니다.

> 최신 버전의 Admixer SDK와 최신 버전의 Xcode 사용을 권장합니다.  
> Admixer iOS SDK는 **iOS 13.0 이상**, **Xcode 16 이상**(Teads 어댑터 사용 시 Xcode 26 이상)에서 동작하며 SPM으로 설치합니다.  
> 연동 및 이용 방법 문의: [nap_mx@nasmedia.co.kr](mailto:nap_mx@nasmedia.co.kr)

---

## 📱 실제 연동 서비스 앱 참고

SDK를 연동하기 전에 앱 스토어에 출시된 아래 앱들을 설치해 SDK를 이용한 실제 광고 소재가 어떻게 송출되고 구동되는지 직접 확인해 보실 수 있습니다.
*(본 앱들은 테스트용으로 제공하는 데모 앱이 아니라 실제 상용 서비스 앱입니다. SDK가 어떻게 적용되어 화면을 구성하는지 보여 주는 연동 사례입니다.)*

<table style="border: none; background: transparent;">
  <tr style="border: none; background: transparent;">
    <td style="border: none; padding-right: 15px; vertical-align: middle;">
      <img src="https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/67/e1/0e/67e10ee0-ab99-7141-6439-33d257acd62b/AppIcon-0-0-1x_U007emarketing-0-7-0-85-220.png/120x120bb.jpg" alt="Biorhythm Icon" width="64" height="64" style="border-radius: 12px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);"/>
    </td>
    <td style="border: none; vertical-align: middle;">
      <strong>함께하는 바이오리듬 (Biorhythm)</strong><br/>
      <a href="https://apps.apple.com/kr/app/%ED%95%A8%EA%BB%98%ED%95%98%EB%8A%94-%EB%B0%94%EC%9D%B4%EC%98%A4%EB%A6%AC%EB%93%AC-biorhythm/id6781490818" target="_blank" style="text-decoration: none;">
        <img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/ko-kr" alt="App Store에서 다운로드" width="120" style="margin-top: 4px;"/>
      </a>
    </td>
  </tr>
  <tr style="border: none; background: transparent;">
    <td style="border: none; padding-right: 15px; vertical-align: middle;">
      <img src="https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/94/ce/3a/94ce3a40-9b4d-c70f-8e23-7b2667b5ce51/AppIcon-0-0-1x_U007epad-0-1-85-220.png/100x100bb.jpg" alt="AdRevenue Lab Icon" width="64" height="64" style="border-radius: 12px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);"/>
    </td>
    <td style="border: none; vertical-align: middle;">
      <strong>AdRevenue Lab: 광고수익 계산기</strong><br/>
      <a href="https://apps.apple.com/kr/app/id6808604544" target="_blank" style="text-decoration: none;">
        <img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/ko-kr" alt="App Store에서 다운로드" width="120" style="margin-top: 4px;"/>
      </a>
    </td>
  </tr>
</table>

* 이 앱들에서는 SDK가 제공하는 실제 광고 포맷(Basic 전면, 배너 및 네이티브 등)이 실제 사용자 화면에서 어떻게 송출되는지 레퍼런스로 참고하실 수 있습니다.

---

## 사전 준비

[파트너 사이트](https://publisher.admixer.co.kr/)에 가입 후 미디어 등록 및 애드유닛 생성을 완료하면 연동에 필요한 **Media Key**와 **Adunit ID**를 확인할 수 있습니다.
**앱 당 1개의 Media key만 사용 가능합니다 **

> 하기 네트워크는 연동을 위해 별도 key 값이 필요합니다. 발급은 [nap_mx@nasmedia.co.kr](mailto:nap_mx@nasmedia.co.kr)로 문의해주세요.
> - Google App ID / Pangle App ID / Unity Ads App ID

---

## Step 1. SDK 설치

### 최신 필수 SDK 버전

2026-12-30 배포 저장소 확인 기준입니다. Mediation 2.8.0은 Core **1.5.1 이상**이 필요합니다. **Mediation 2.7.0부터 SPM으로만 제공하며**, CocoaPods는 아래 버전이 마지막입니다.

| 구성 | SPM 태그 | CocoaPods (마지막 버전) |
|---|---|---|
| Mediation | `iOS-SSP-Mediation-SPM` 2.8.0 | `AdMixerMediation` 2.6.1 |
| Core | `iOS-SSP-SPM` v1.6.1 | `AdMixer` 1.6.0 |

### 1-1. SPM을 통한 설치

nap mx Mediation과 미디에이션에 추가할 네트워크 SDK를 각각 추가합니다.

**Project > Package Dependencies 탭** 이동 후 아래 패키지를 추가합니다.

| 패키지 | 설명 | Repository URL |
|--------|------|----------------|
| nap mx Mediation (`AdMixerMediation`) | 필수 | `https://github.com/Nasmedia-Tech/iOS-SSP-Mediation-SPM.git` |
| nap mx Core (`AdMixer`) | 자동 설치 — Mediation 패키지 추가 시 함께 설치되므로 별도 추가 불필요 (Mediation 2.8.0 → Core 1.5.1 이상) | `https://github.com/Nasmedia-Tech/iOS-SSP-SPM.git` |
| Google AdManager | 선택 | `https://github.com/Nasmedia-Tech/iOS-SSP-GAM-SPM.git` |
| Kakao AdFit | 선택 — 2.0.x는 iOS 15 이상, 버전 규칙으로 추가(브랜치 지정 금지) | `https://github.com/Nasmedia-Tech/iOS-SSP-AdFit-SPM.git` |
| Pangle | 선택 | `https://github.com/Nasmedia-Tech/iOS-SSP-Pangle-SPM.git` |
| Unity Ads | 선택 | `https://github.com/Nasmedia-Tech/iOS-SSP-UnityAds-SPM.git` |
| AppLovin | 선택 | `https://github.com/Nasmedia-Tech/iOS-SSP-AppLovin-SPM.git` |
| Naver AdManager | 선택 | `https://github.com/Nasmedia-Tech/iOS-SSP-NAM-SPM` |
| Teads | 선택 | `https://github.com/Nasmedia-Tech/iOS-SSP-Teads-SPM.git` |

> `iOS-SSP-Mediation-SPM` 패키지는 nap mx Core(`iOS-SSP-SPM`)를 의존성으로 포함하므로 Mediation 패키지만 추가하면 Core(`AdMixer`)도 자동으로 설치됩니다. Mediation 2.6.0부터 적용되며 2.5.x 이하를 사용하는 경우에는 Core 패키지를 직접 추가해야 합니다.

> Unity Ads를 nap mx Mediation과 함께 사용하는 경우, Google SDK 입찰 광고 소스에서 Unity Ads를 중복으로 추가할 수 없습니다.

### 1-2. 기존 CocoaPods 사용 앱

이미 배포된 버전은 계속 설치할 수 있지만 새 버전은 등록되지 않습니다. 신규 연동은 SPM을 사용하고, 기존 앱도 SPM으로 전환하는 것을 권장합니다.

**SPM으로 전환하기**

1. `Podfile`에서 `AdMixer`로 시작하는 pod과 `GoogleMobileAdsMediation`으로 시작하는 pod을 모두 지우고 `pod install`을 실행합니다.
2. 1-1의 패키지를 추가합니다. Google SDK 입찰 광고 소스를 쓰는 경우 1-3의 SPM 패키지도 추가합니다.
3. 네트워크 SDK 버전을 직접 고정한 경우 1-4의 SPM 허용 범위에 맞춥니다. Naver AdManager는 NAMSDK `8.20.0` 이상이 필요합니다.

> 같은 네트워크 SDK를 CocoaPods와 SPM으로 동시에 추가하지 마세요. SDK가 중복으로 포함될 수 있습니다.

**CocoaPods를 유지하는 경우**

```ruby
target 'MyApp' do
  use_frameworks!

  pod 'AdMixerMediation'
  pod 'AdMixerMediationGAM'      # Google AdManager
  pod 'AdMixerMediationAdFit', '~> 1.1.5'   # Kakao AdFit — CocoaPods 는 1.1.x 가 마지막, 2.0.x 는 SPM 전용
  pod 'AdMixerMediationPangle'   # Pangle
  pod 'AdMixerMediationAppLovin' # AppLovin
  pod 'AdMixerMediationUnityAds' # UnityAds
  pod 'AdMixerMediationNAM'      # Naver AdManager
  pod 'AdMixerMediationTeads'    # Teads
end
```

pod를 업데이트합니다.

```bash
pod install --repo-update
```

### 1-3. Google 네트워크 - SDK 입찰 광고 소스 설정

Google AdManager를 미디에이션으로 사용하는 경우, 아래 광고 소스 라이브러리를 모두 추가해야 수익을 최대로 낼 수 있습니다.

* [Google 공식 가이드 — 네트워크 선택](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/choose-networks?hl=ko&_gl=1*1mk7mlq*_up*MQ..*_ga*NDk3NjA1MDI0LjE3ODcxODk2MzQ.*_ga_SM8HXJ53K2*czE3ODcxODk2MzMkbzEkZzAkdDE3ODcxODk2MzMkajYwJGwwJGgw)
**추가해야 할 광고 소스 (모두 추가 권장)**

**CocoaPods** — 기존 CocoaPods 사용 앱만 해당

| Pod | 네트워크 |
|-----|---------|
| `GoogleMobileAdsMediationPangle` | Pangle |
| `GoogleMobileAdsMediationVungle` | Liftoff Monetize |
| `GoogleMobileAdsMediationMintegral` | Mintegral |
| `GoogleMobileAdsMediationFyber` | DT Exchange |
| `GoogleMobileAdsMediationInMobi` | InMobi |
| `GoogleMobileAdsMediationMoloco` | Moloco |

**SPM** — 각 광고 소스 의 어댑터를 개별 package dependency로 추가

<p>1단계: Xcode에서 <strong>File &gt; Add Package Dependencies</strong>로 이동합니다.</p>

<p>2단계: 연동하고자 하는 광고 네트워크의 GitHub Repository URL을 입력합니다.</p>

<p>3단계: 중요 업데이트 및 버그 수정을 지속적으로 수신할 수 있도록 Dependency Rule을 <strong>Up to Next Major Version</strong>(권장)으로 설정합니다.</p>

<p>4단계: 앱 타겟(App target)에 추가합니다.</p>

| GitHub Repository URL | 네트워크 | 비고 |
|-----------------------|----------|------|
| `https://github.com/googleads/googleads-mobile-ios-mediation-pangle` | Pangle | nap mx 미디에이션으로 Pangle 사용하는 경우, v7.9.600 버전 고정|
| `https://github.com/googleads/googleads-mobile-ios-mediation-meta` | Meta | |
| `https://github.com/googleads/googleads-mobile-ios-mediation-applovin` | AppLovin | nap mx 미디에이션으로 AppLovin 사용하는 경우, v13.5.100 버전 고정 |
| `https://github.com/googleads/googleads-mobile-ios-mediation-liftoffmonetize` | Liftoff Monetize | |
| `https://github.com/googleads/googleads-mobile-ios-mediation-mintegral` | Mintegral | |
| `https://github.com/googleads/googleads-mobile-ios-mediation-dtexchange` | DT Exchange | |
| `https://github.com/googleads/googleads-mobile-ios-mediation-inmobi` | InMobi | |
| `https://github.com/googleads/googleads-mobile-ios-mediation-moloco` | Moloco | |

### Google SDK 입찰 어댑터 작동 여부 확인

광고 소스 라이브러리 적용 후, Google Mobile Ads SDK의 Debug Options Menu로 **입찰 어댑터의 정상 작동 여부를 확인**할 수 있습니다.
테스트 앱에서 `DebugOptionsViewController`를 호출할 수 있도록 적용합니다.

아래 가이드를 참고해 주세요.
[Google 공식 가이드 — iOS 광고 소재 미리보기 및 게재 도구](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/debug?hl=ko)

> `AD_UNIT_ID`는 **운영팀에 문의하여 전달받은 광고 단위 ID를 적용해 주세요.**

#### 확인 방법

1. 테스트 앱에서 `DebugOptionsViewController`를 호출할 수 있도록 적용합니다.
2. 적용 완료 후 **디버그 옵션이 적용된 테스트 앱을 운영팀에 전달해 주세요.**
3. 운영팀에서 테스트 앱을 실행하고 Debug Options Menu를 호출합니다.
4. 테스트 기기를 연결한 후 광고를 요청해 입찰 광고 소스 및 어댑터의 동작 상태를 확인합니다.

---

### 1-4. 타 네트워크 SDK 버전 정보

2026-12-30 CocoaPods 명세와 공식 SPM 태그 확인 기준입니다. 어댑터 버전과 아래 네트워크 SDK 허용 범위를 함께 적용하세요.

| Adapter SDK | 어댑터 버전 (Pods / SPM) | 네트워크 SDK | 네트워크 SDK 허용 범위 (Pods) | 최소 Mediation | 비고 |
|---|---|---|---|---|---|
| `AdMixerMediationGAM` | 1.2.9 / 1.2.10 | Google-Mobile-Ads-SDK | `12.7.0` 이상 &#126; `13.10` 미만 | 2.6.0 | SPM 1.2.10은 `12.7.0` 이상 &#126; `13.13` 미만(iPhone Duo 지원 13.11.0 포함). 1.2.10 이후는 SPM으로만 제공 |
| `AdMixerMediationAdFit` | 1.1.5 / 2.1.0 | AdFitSDK | `3.14.7` 이상 &#126; `3.18.6` 미만 | 2.4.5 (SPM 2.1.0은 2.8.0) | Pods 최소 iOS 14. SPM 2.1.0은 최소 iOS 15, AdFitSDK `3.18.6` 이상 &#126; `3.23` 미만. CocoaPods는 1.1.x가 마지막 |
| `AdMixerMediationPangle` | 1.2.7 / 1.2.9 | Ads-Global | `7.4.0.8` 이상 &#126; `8.2.2` 미만 | 2.6.0 | SPM 1.2.9는 `7.4.1` 이상 &#126; `8.5.1` 미만(8.5.0.5 포함, iOS 27 크래시 수정판 8.4.0.7 포함). 1.2.8 이후는 SPM으로만 제공 |
| `AdMixerMediationUnityAds` | 1.1.3 / 1.2.0 | UnityAds | `4.15.1` 이상 &#126; `4.16.6` 미만 | 2.4.2 | SPM 1.2.0은 `4.16.5` 이상 &#126; `4.23` 미만. 1.2.0 이후는 SPM으로만 제공 |
| `AdMixerMediationAppLovin` | 1.1.5 / 1.1.5 | AppLovinSDK | `13.3.1` 이상 &#126; `13.5.2` 미만 | 2.4.5 | 기본 WithCore 구성 |
| `AdMixerMediationNAM` | 1.3.5 / 1.3.6 | NAMSDK | `8.0` 이상 &#126; `8.23` 미만 | 2.5.0 (SPM 1.3.6은 2.6.0) | 1.3.6 이후는 SPM으로만 제공 |
| `AdMixerMediationTeads` | 1.1.2 / 1.1.3 | TeadsSDK | `6.2` 이상 &#126; `7.0` 미만 | 2.4.5 (SPM 1.1.3은 2.7.0) | 최소 iOS 14, Xcode 26+. 1.1.3 이후는 SPM으로만 제공 |

SPM은 벤더 패키지의 태그 체계를 사용하므로 일부 범위가 CocoaPods와 다릅니다. Pangle은 `7.4.1-release.1` 이상 `8.5.1-release.0` 미만, NAM은 `8.20.0` 이상 `8.23.0` 미만입니다. UnityAds SPM 1.2.0은 Unity 공식 패키지(`Unity-Ads-Swift-Package`)를 `4.16.5` 이상 `4.23.0` 미만으로 받습니다(1.1.3까지는 `4.16.4` 바이너리 고정).

> 호스트 앱과 모든 의존성의 버전 제약을 동시에 만족하는 조합을 선택합니다. 항상 더 낮은 버전이 선택되는 것은 아닙니다. 허용 범위가 겹치지 않으면 의존성 해결에 실패합니다. 기존 `Podfile.lock`이나 `Package.resolved`가 있으면 잠긴 버전을 유지할 수 있으므로 업데이트 후 실제 해석 버전을 확인하세요.

<div class="callout info">
  <strong>중복 사용 가능 네트워크</strong>
  <ul>
    <li><strong>Google</strong> — 기존 운영 중인 지면과 다른 지면의 경우 사용 가능합니다.</li>
    <li><strong>Pangle</strong> — 기존 운영 중인 지면과 다른 지면의 경우 사용 가능합니다.</li>
    <li><strong>Adfit</strong> — 네트워크사의 앱 심사 진행 후 사용 가능합니다.</li>
  </ul>
</div>

---

## Step 2. SDK 설정

### 추적 권한 요청 (ATT)

`Info.plist`의 `Privacy - Tracking Usage Description`에 사용자에게 보여줄 문구를 입력합니다.

```xml
<key>NSUserTrackingUsageDescription</key>
<string>맞춤형 광고 제공을 위해 광고 추적 권한이 필요합니다.</string>
```

ATT 요청은 SDK가 아니라 앱이 직접 수행하며 응답을 받은 뒤 광고를 요청합니다. 요청 시점은 앱이 활성 상태가 된 직후로 구성합니다.

```swift
// SceneDelegate.swift
import AppTrackingTransparency

class SceneDelegate: UIResponder, UIWindowSceneDelegate {

    func sceneDidBecomeActive(_ scene: UIScene) {
        Task { @MainActor in
            // ATT 프롬프트로 추적 동의 확보 (이미 결정된 상태면 즉시 반환)
            _ = await ATTrackingManager.requestTrackingAuthorization()
            // 이 시점 이후에 광고를 요청합니다.
        }
    }
}
```

### Info.plist 추가 설정

파트너 네트워크의 가이드를 참고하여 SKAdNetwork ID와 연동 전 체크사항들을 확인해주세요.

Google AdManager 사용 시:

```xml
<!-- Ad Manager 앱 ID (형식: ca-app-pub-################~##########) -->
<key>GADApplicationIdentifier</key>
<string>발급받은_GAD_APP_ID</string>
```

> Google App ID 발급은 nap mx 운영팀([nap_mx@nasmedia.co.kr](mailto:nap_mx@nasmedia.co.kr))으로 문의해주세요.

---

## Step 3. SDK 초기화

광고를 호출하기 전에 앱에서 초기화를 반드시 1회 호출해주세요.

### 개인정보/규제 신호 설정 (GDPR · CCPA · COPPA)

규제 대상 사용자라면 **네트워크 SDK를 초기화하기 전에** 동의 상태를 전달합니다. 각 값은 3-상태이며 `.unspecified`(기본)는 해당 벤더 호출을 건너뛰고 벤더 기본값 또는 CMP 자동판독에 위임합니다. IAB TCF/USP/GPP 문자열은 이 API가 아니라 퍼블리셔 CMP의 책임 영역입니다.

```swift
let consent = AMMConsent()
consent.gdprConsent = .granted       // GDPR: 개인화 광고 동의 여부 (denied = 거부)
consent.usSaleConsent = .denied      // CCPA/US: denied = 판매·공유 옵트아웃(do-not-sell)
consent.childDirected = .denied      // COPPA: granted = 아동 대상 서비스
consent.underAgeOfConsent = .denied  // GDPR 동의연령 미만 여부 (granted = 미만)
AMMediation.shared.setConsent(consent)
```

**호출 순서 (중요)**

1. **네트워크 SDK 초기화보다 먼저** 호출합니다. AppLovin·UnityAds·Pangle은 SDK 초기화 시점에 동의 값을 읽으므로 아래 초기화 코드의 `MobileAds.shared.start()`·`ALSdk.shared().initialize`·`PAGSdk.start`·`UnityAds.initialize`보다 앞에 두세요. GAM의 아동 대상 설정도 `MobileAds.shared.start()` 이전이 권장됩니다.
2. **Naver AdManager**: `GFPAdManager.setup`이 설정 객체를 교체할 수 있지만 Mediation 2.6.0부터는 광고 로드마다 동의 값을 다시 적용하므로 setup 이후 재호출이 필요 없습니다. **2.5.1 이하**에서는 setup 완료 후 `setConsent`를 한 번 더 호출하세요 (같은 값 재호출은 무해합니다).
3. 초기화 시점에만 값을 읽는 벤더(AppLovin 등)는 초기화 이후의 재호출이 다음 앱 실행부터 반영될 수 있습니다.
4. `setConsent`는 전달한 값을 복사해 저장합니다. 호출 뒤 같은 `AMMConsent` 객체를 수정해도 반영되지 않으니 변경은 `setConsent`를 다시 호출해 전달하세요.

**한 번 설정한 동의는 미설정으로 되돌릴 수 없습니다** — `.granted`/`.denied`로 전달한 뒤 `.unspecified`로 바꿔 다시 호출해도 벤더 SDK에 이미 전달된 값은 남습니다(AppLovin은 앱을 재실행해도 유지). 사용자가 동의를 철회하면 `.unspecified`가 아니라 `.denied`로 전달하세요.

**COPPA(`childDirected = .granted`) 시 동작**

- nap mx 서버 요청에서 광고 식별자(IDFA)를 보내지 않고 `coppa=1`을 전송합니다.
- AppLovin은 아동 대상 앱에서 SDK 사용 자체를 허용하지 않아(13.0.0+ API 제거) 해당 네트워크 요청을 건너뜁니다.
- AdFit·Pangle·Teads는 아동 신호를 전달할 API가 없어 해당 네트워크 요청을 건너뜁니다 (AdFit 1.1.5·2.0.0, Pangle 1.2.7·Teads 1.1.2 이상). 아동 대상 지면은 GAM·Naver AdManager·UnityAds·nap mx 광고로만 채워지므로 fill이 줄 수 있습니다.

**신호별 벤더 반영 범위** — 벤더가 코드 설정 API를 제공하는 조합에만 실제 호출이 발생합니다. "자동판독"은 CMP가 UserDefaults에 기록한 IAB 문자열을 벤더 SDK가 직접 읽는 경로로, 이 API와 무관하게 동작합니다.

| 네트워크 | gdprConsent | usSaleConsent | childDirected | underAgeOfConsent |
|---|---|---|---|---|
| AppLovin | ✅ | ✅ | 요청 차단 | — |
| UnityAds | ✅ | ✅ | ✅ | — |
| Pangle | ✅ | ✅ | 요청 차단 | — |
| Google AdManager | 자동판독 | 자동판독 | ✅ | — |
| Naver AdManager | 자동판독 | 자동판독 | ✅ | ✅ |
| Teads | 자동판독 | ✅ (US Privacy 문자열) | 요청 차단 | — |
| AdFit | — | — | 요청 차단 | — |

> Teads의 `usSaleConsent`는 벤더 SDK의 custom US Privacy 설정이므로 CMP를 함께 쓰면서 `usSaleConsent`를 `.granted`/`.denied`로 설정하면 CMP가 기록한 값 대신 이 값이 Teads에 적용될 수 있습니다. CMP 값을 그대로 쓰려면 `usSaleConsent`를 설정하지 마세요.

### 초기화 코드

```swift
import UIKit
import AdMixerMediation
import GoogleMobileAds
import PAGAdSDK
import AppLovinSDK
import UnityAds
import GFPSDK

class AppDelegate: NSObject, UIApplicationDelegate {

    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil) -> Bool {

        // 규제 대상 사용자라면 네트워크 SDK 초기화 전에 동의 상태를 먼저 전달 (위 '개인정보/규제 신호 설정' 참조)
        // AMMediation.shared.setConsent(consent)

        // AdMixer 초기화 (필수)
        AMMediation.shared.initialize(
            mediaKey: MEDIA_KEY,
            adunitID: [ADUNIT_ID_BANNER, ADUNIT_ID_INTERSTITIAL_BANNER, ADUNIT_ID_NATIVE]
        )

        // Google AdManager 초기화 (해당 네트워크 사용 시)
        MobileAds.shared.start()

        // Pangle 초기화 (해당 네트워크 사용 시)
        let pangleConfig = PAGConfig.share()
        pangleConfig.appID = "앱ID"
        PAGSdk.start(with: pangleConfig) { isSuccess, error in }

        // AppLovin 초기화 (해당 네트워크 사용 시, key 값 적용 필수)
        let appLovinKey = "nObIkviLd_FQIkP6yMGsTI7vKdDheVRJfwRkxzH7ie0T2o2slTnPIBcbTRelfXPuwGQcPf2bVGKTtaxtTrR0c9"
        let config = ALSdkInitializationConfiguration(sdkKey: appLovinKey)
        ALSdk.shared().initialize(with: config) { _ in }

        // UnityAds 초기화 (해당 네트워크 사용 시)
        UnityAds.initialize("앱ID")

        // Naver AdManager 초기화 (해당 네트워크 사용 시, key 값 적용 필수)
        let namKey = "N248971943"
        GFPAdManager.setup(withPublisherCd: namKey, target: nil) { (error: GFPError?) in
            if let error {
                print("NAM init Error: \(error.description)")
            } else {
                print("NAM init success, isSdkInitialized: \(GFPAdManager.isSdkInitialized())")
                // NAM 은 setup 이후 setConsent 재호출 필요 (동의 설정을 사용하는 경우)
                // AMMediation.shared.setConsent(consent)
            }
        }

        return true
    }
}
```

---

## Step 4. 에러 코드

광고 수신에 실패한 경우, delegate 메서드를 통해 nap mx Error 객체를 전달받을 수 있습니다.
에러별 설명은 아래 표를 참고해 주세요.

에러는 `NSError`로 전달되며 `domain`은 에러가 발생한 광고 뷰 클래스명(예: `AMMBannerView`), `code`는 아래 표의 값입니다.
네트워크 SDK가 넘긴 원인 에러가 있으면 `userInfo[NSUnderlyingErrorKey]`에 담깁니다.

| code | 메시지(`localizedDescription`) | 설명 |
|------|-------------------------------|------|
| -1 | `Ad load failed` / `House Ad load failed` | 광고 로드 실패. 워터폴의 모든 네트워크가 실패했거나 하우스 광고 로드에 실패한 경우 |
| -2 | `Invalid Ad Unit or required info missing` | adUnitId 또는 필수 정보가 누락된 경우 |
| -3 | `Adapter not found` | 서버 설정에 배정된 네트워크의 어댑터가 앱에 설치되어 있지 않은 경우 |
| -4 | `Invalid network` | 요청 가능한 네트워크가 없는 경우. 서버 설정(adunit)을 확인하세요 |
| -5 | `Ad show failed` | 광고 표시(show) 시점에 실패한 경우 |
| -6 | `Invalid Ad Unit Size` | 배너 사이즈가 유효하지 않은 경우 |
| -7 | `Ad load cancelled` | 로드 중 `stop()` 호출로 취소된 경우 |
| -8 | `Ad load timed out` | 로드 전체 제한 시간을 초과한 경우. 잠시 후 다시 요청해 주세요 |

---

## 다음 단계

- [배너 광고 연동하기](/ios/native/banner)
- [네이티브 광고 연동하기](/ios/native/native-ad)
- [리워드 동영상 연동하기](/ios/native/rewarded-video)
- [동영상 광고 연동하기](/ios/native/video)

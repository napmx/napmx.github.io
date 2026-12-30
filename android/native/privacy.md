# 개인정보 / 테스트 설정

이 페이지에서는 **아동 대상(child-directed) 설정**, **동의 연령 미만 사용자 설정**, **테스트 모드/테스트 디바이스** 설정을 안내합니다.

> ℹ️ 이 설정들은 모두 `AdMixer`에 **전역으로 1회** 설정하면 워터폴에서 각 광고가 로드될 때 SDK가 각 네트워크로 전파합니다.

---

## 아동 대상 앱 설정 (Child-Directed)

> 🚨 **아동 대상 앱이라면 반드시 설정하세요.** Google Play의 **Families 정책**은 아동 대상 앱이 광고 SDK에 child-directed 플래그를 전달하도록 요구하며 이는 **국가와 무관하게** 적용됩니다. 누락 시 정책 위반 및 Google Ad Manager 계정 조치 대상이 될 수 있습니다.

`Application.onCreate()`에서 설정하세요.

#### Java
```java
AdMixer.setTagForChildDirectedTreatment(AdMixer.AX_TAG_FOR_CHILD_DIRECTED_TREATMENT_TRUE);  // 아동 대상
AdMixer.setTagForChildDirectedTreatment(AdMixer.AX_TAG_FOR_CHILD_DIRECTED_TREATMENT_FALSE); // 일반 대상
```

#### Kotlin
```kotlin
AdMixer.setTagForChildDirectedTreatment(AdMixer.AX_TAG_FOR_CHILD_DIRECTED_TREATMENT_TRUE)
```

> ℹ️ `TRUE`(아동 대상) / `FALSE`(일반 대상) / **미설정**은 서로 다른 상태입니다. 처음부터 값을 설정하지 않으면
> SDK는 새 아동 대상 신호를 강제하지 않고 각 네트워크의 기존 설정·기본 정책을 따릅니다. AdMixer가 Google
> 전역값을 덮어쓴 뒤 미설정으로 전환하면 덮어쓰기 직전 값을 복원하며 매체가 그 사이 직접 변경한 값은 보존합니다.
> **Unity MetaData에는 clear API가 없으므로 `TRUE`를 설정한 뒤 일반 대상으로 전환할 때는 반드시 `FALSE`를
> 명시하세요.** 처음부터 미설정이면 Unity 대시보드 기본 정책이 적용되어 미지정 트래픽이 아동 트래픽으로 취급될 수도 있습니다.
> `TRUE`/`FALSE` 이외의 값을 넣으면 미설정으로 처리됩니다.

### 네트워크별 전파

SDK에 설정한 값은 각 네트워크 SDK가 제공하는 API로 전달됩니다. **네트워크마다 받아들이는 항목이 다릅니다.**

| 네트워크 | 아동 대상(COPPA) | GDPR 동의 | CCPA(판매 거부) |
|---|---|---|---|
| **Google AdManager** · **GMA NextGen** | ✅ `tagForChildDirectedTreatment` | — | — |
| **Naver Ad Manager** | ✅ `childDirectedTreatment` | — | — |
| **Kakao Adfit** | ✅ `setRestrictedAge` | ✅ | — |
| **Unity Ads** | ✅ `user.nonbehavioral` (＋대시보드 설정 필요) | ✅ | ✅ |
| **AppLovin** | 🚫 아동 대상 시 **이 네트워크를 사용하지 않음** | ✅ | ✅ |
| **Pangle** | ⚠️ 비개인화 광고로 강등(COPPA 전용 API 없음) | — | ✅ |
| **Teads** | — | — | ✅ (US Privacy 문자열) |
| **MobWith** | — | — | — |

- **✅** 는 해당 네트워크 SDK의 대응 API로 값이 그대로 전달됩니다(아동 대상 열은 표에 적은 전용 API).
- **🚫 AppLovin** — AppLovin 공식 정책은 아동 사용자에게 *"SDK를 초기화하거나 어떤 형태로도 사용하지 말 것"*을
  요구하며 아동 대상 플래그를 받는 API 자체가 없습니다. 따라서 아동 대상으로 설정하면 SDK가 **AppLovin을
  워터폴에서 건너뛰고** 다음 네트워크로 넘어갑니다(해당 지면의 AppLovin 수익은 발생하지 않습니다).
  이 보장은 **첫 광고 요청 전에 COPPA를 설정한 경우**에 한합니다. 성인 트래픽으로 AppLovin을 이미 초기화한 뒤
  같은 프로세스에서 COPPA를 켜면 요청은 스킵되지만 SDK 자체를 되돌려 초기화 해제할 API는 없습니다.
- **⚠️ Pangle** — Pangle SDK는 COPPA 설정 API를 제거했습니다(v7.1.0.4). 아동 대상으로 설정하면 SDK가
  **개인화 광고 비동의**로 전달해 행동기반 타겟팅을 끄지만 이는 완화책이며 **COPPA 준수를 보증하지 않습니다.**
  아동 대상 지면에서 Pangle 사용 여부는 담당자와 협의해 주세요.
- **⚠️ Unity Ads** — SDK 전달 외에 **Unity Monetization 대시보드**에서 앱 단위 연령 설정
  (*"This app is directed to children"* / *Mixed Audience*)이 함께 되어 있어야 합니다.
- **—** 는 해당 네트워크 SDK에 대응 설정 API가 없어 값을 설정해도 반영되지 않는 항목입니다.
- 설정하지 않은 항목은 새 값을 강제하지 않습니다. 단, 앞선 AdMixer 명시값으로 덮어쓴 Google 전역값은
  미설정 전환 시 안전하게 복원합니다. Unity의 `TRUE → 미설정`은 clear할 수 없으므로 위 안내대로 `FALSE`를 사용하세요.

### 커스텀 어댑터 마이그레이션

`applyPrivacy(Context, PrivacyConsent)`는 네트워크 SDK의 첫 요청부터 신호를 적용하기 위해
`initAdapter(...)` **이전에** 호출됩니다. 외부 커스텀 어댑터는 `initAdapter`가 채우는 필드에 의존하지 말고
필요한 Context는 `applyPrivacy` 인자로 받은 값을 사용하세요. 적용 중 예외는 SDK error 로그에 기록되지만
해당 네트워크의 개인정보 신호가 적용되지 않을 수 있으므로 어댑터 업데이트 시 반드시 전파 테스트를 수행하세요.

> ⚠️ 위 매핑은 **각 네트워크 SDK 버전에 따라 변경될 수 있습니다.** 규제 준수가 필요한 서비스라면 각 네트워크 공식 문서에서 최신 요구사항을 확인하고 아래 안내대로 문의해 주세요.

> ℹ️ **IAB TCF 규격 CMP를 연동한 경우** — Google·Pangle·Teads·Naver 등 일부 네트워크 SDK는 CMP가 저장한 동의 문자열을 직접 읽어갑니다. 이 경로는 nap mx 설정과 무관하게 동작합니다.

---

## 동의 연령 미만 사용자 설정 (Under Age of Consent)

> `admixer-ssp` **2.8.0**부터 지원합니다.

사용자가 GDPR 등에서 정한 **동의 가능 연령에 못 미치는지**를 알릴 때 씁니다. 아동 대상 **서비스** 여부를 알리는 위
설정과는 다른 신호이며, 서로 영향을 주지 않습니다. 유럽 등 해당 규제의 적용을 받는 사용자가 있는 앱에서만 필요합니다.

#### Java
```java
AdMixer.setTagForUnderAgeOfConsent(AdMixer.AX_TAG_FOR_UNDER_AGE_OF_CONSENT_TRUE);  // 동의 연령 미만
AdMixer.setTagForUnderAgeOfConsent(AdMixer.AX_TAG_FOR_UNDER_AGE_OF_CONSENT_FALSE); // 해당 없음
```

#### Kotlin
```kotlin
AdMixer.setTagForUnderAgeOfConsent(AdMixer.AX_TAG_FOR_UNDER_AGE_OF_CONSENT_TRUE)
```

- 기본값은 **미설정**이며, 미설정이면 어떤 네트워크에도 이 값을 전달하지 않습니다. `TRUE`/`FALSE` 이외의 값은 미설정으로 처리됩니다.
- 위 표의 네트워크 중 이 값을 전달하는 것은 **Naver Ad Manager**(`underAgeOfConsent`)뿐입니다. 표의 다른 네트워크에는 전달하지 않습니다.
  Google AdManager · GMA NextGen은 Google SDK에 앱이 직접 넣은 값을 그대로 보존합니다.
- 연령 확인은 매체 책임이며, SDK는 확인된 값의 전달만 담당합니다. 네트워크 SDK에 이미 전달된 값은 미설정으로 되돌려도
  지워지지 않을 수 있으므로, 해당하지 않는 사용자임이 확실하면 `FALSE`를 명시하세요.
- 코어와 어댑터를 함께 올려야 적용됩니다(`admixer-naveradmanager` 2.2.4 이상). BOM `2026.12.03` 이상을 쓰면 자동으로 맞춰집니다.

---

## GDPR / CCPA 동의 전파

적용 법규와 필요한 동의는 서비스 지역, 사용자, 데이터 처리 방식에 따라 달라집니다.
매체는 법률 검토와 CMP를 포함한 동의 수집을 책임지고 광고 요청 전에 그 결과를 SDK에
전달해야 합니다. nap mx는 동의를 대신 수집하지 않습니다. 네트워크 조합별 기술 지원은
**[nap_mx@nasmedia.co.kr](mailto:nap_mx@nasmedia.co.kr)** 로 문의하세요.

> ℹ️ Google·Pangle·Teads·Naver는 매체가 **IAB TCF 규격 CMP**를 연동하면 각 네트워크 SDK가 동의 문자열을 자동으로 읽어갑니다. 이 경로는 SDK 설정 없이 동작합니다.

### 설치 앱 목록 수집 정책

서버가 앱 목록 수집 주기를 설정한 경우에도 아래 개인정보 설정을 우선 적용합니다.

| 설정 | 설치 앱 목록 조회·저장·전송 |
|---|---|
| COPPA `TRUE` | 차단 |
| GDPR 동의 `false` | 차단 |
| CCPA Do-Not-Sell `true` | 차단 |
| US Privacy 문자열의 opt-out(3번째 문자) `Y` (예 `1YYN`) | 차단 |
| 위 차단 조건에 해당하지 않음 (예: GDPR 동의 `true` 또는 미설정) | 기존 동작 유지 |

관련 신호를 지정하지 않으면 기존 동작이 유지됩니다. 실행 중 개인정보 설정이 차단 상태로 바뀌면 이미 조회가 끝난
목록도 서버로 전송하지 않으며 패키지 목록은 SDK URL 로그에서 마스킹됩니다.

- **US Privacy 문자열**은 IAB US Privacy String(v1) 표준(4자: 버전 `1` + 고지·opt-out·LSPA 각각 `Y`/`N`/`-`)으로만
  해석합니다. 3번째 문자가 `Y`일 때만 차단하며 `1---`(해당 없음)·`1YNN` 등은 차단하지 않습니다. 표준 형식이 아닌
  값(길이·버전·문자 불일치)은 신호로 보지 않습니다.
- **신호가 충돌하면 더 엄격한 쪽**을 따릅니다. 예를 들어 `setCcpaDoNotSell(false)`여도 `setUsPrivacy("1YYN")`이면 차단합니다.
- **차단 상태가 되는 즉시**(setter 호출 시점, 서버 수집 주기와 무관) 이미 저장된 설치 앱 목록을 백그라운드에서 삭제합니다.
  `initialize()` 이전에 설정한 값은 초기화 시점에 처리합니다. 허용 방향 변경은 아무것도 삭제하지 않습니다.
- SDK는 동의를 수집하지 않습니다. 호스트 앱이 전달한 값을 네트워크에 전파하고 위 표의 수집 게이트에만 사용합니다.

---

## 테스트 모드 / 테스트 디바이스

QA·심사 단계에서 테스트 광고를 받으려면 테스트 모드와 테스트 디바이스 광고 ID를 설정하세요.

#### Java
```java
// 전역 테스트 모드
AdMixer.setTestMode(true);

// 테스트 디바이스 광고 ID(GAID) 목록
AdMixer.setTestDeviceIds(Arrays.asList("AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE"));
```

#### Kotlin
```kotlin
AdMixer.setTestMode(true)
AdMixer.setTestDeviceIds(listOf("AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE"))
```

### 네트워크별 테스트 적용

| 네트워크 | 테스트 적용 |
|---|---|
| **Google AdManager** · **GMA NextGen** | `RequestConfiguration.setTestDeviceIds(testDeviceIds)` |
| **AppLovin** | 초기화 시 `setTestDeviceAdvertisingIds(testDeviceIds)` |
| **Unity Ads** | `UnityAds.initialize(..., testMode)` 인자에 반영 |
| **Pangle** | `PAGConfig.debugLog(testMode)` (테스트 디바이스는 Pangle 대시보드에서 GAID 등록) |
| **Naver Ad Manager** · **Kakao Adfit** · **Teads** | SDK 차원의 테스트 모드 연동이 없습니다. 각 네트워크 대시보드에서 테스트 지면을 설정하세요 |

> ⚠️ 테스트 모드 지원 방식은 네트워크 SDK 버전에 따라 변경될 수 있습니다. 테스트 디바이스 등록 절차는 각 네트워크 공식 문서를 참고하세요.

> ⚠️ 테스트 디바이스 광고 ID는 민감한 식별자입니다. 운영 로그, 이슈, 메일 또는 지원
> 자료에 원문을 남기지 말고 각 네트워크의 공식 테스트 기기 등록 절차를 따르세요.

---

## 네트워크별 키 주입 (setAdapterConfig)

서버 설정(media-conf)에 특정 네트워크 키가 내려오지 않는 경우, 매체가 `AdInfo.Builder.setAdapterConfig()`로 직접 주입할 수 있습니다. 서버 값이 우선이며 **서버에 없는 키만** 클라이언트 값으로 채워집니다(Server-Precedence).

```java
// 예: AppLovin SDK Key를 직접 주입
Map<String, String> applovinConfig = new HashMap<>();
applovinConfig.put("sdkKey", "YOUR_APPLOVIN_SDK_KEY");

AdInfo adInfo = new AdInfo.Builder(ADUNIT_ID)
    .setAdapterConfig(AdMixer.ADAPTER_APPLOVIN, applovinConfig)
    .build();
```

| 네트워크 | adapterName 상수 | 키 예시 |
|---|---|---|
| Pangle | `AdMixer.ADAPTER_PANGLE` (`"Pangle"`) | `app_id`, `placement_id` |
| AppLovin | `AdMixer.ADAPTER_APPLOVIN` (`"AppLovin"`) | `zone_id`, `sdkKey` |

> ℹ️ 일반적으로 네트워크 키는 nap mx 서버(media-conf)가 공급합니다. `setAdapterConfig`는 서버 미제공 상황의 보완 수단입니다.

---

## 문의

개인정보/테스트 설정 관련 문의는 **[nap_mx@nasmedia.co.kr](mailto:nap_mx@nasmedia.co.kr)**로 연락해 주세요.

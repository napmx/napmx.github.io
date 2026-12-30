# 릴리즈 노트


## v2.8.0 (2026-12-30)

- 배너·네이티브 광고의 노출 기준 변경
   - 네트워크 SDK 가 노출을 알려 주는 광고는 **그 SDK 가 노출을 알려 줄 때만** 노출로 집계하고 `onSuccessShowBanner`·`onSuccessShowNative` 를 전달합니다 (이전에는 광고 영역이 50% 이상 보이는 것으로도 확정)
   - 대상: 배너 — Google·Pangle·Naver·Moloco·AdFit, 네이티브 — Google·Pangle·Naver·nap mx·AdFit. AdFit 은 AdFitSDK 3.22.2 이상일 때 적용됩니다
   - 그 밖의 네트워크와 전면·리워드·동영상은 변경이 없습니다. 노출 수치와 콜백 횟수가 이전과 달라질 수 있습니다
   - 배너 자동갱신 주기는 이전과 같습니다
- 코드 변경 없이 업데이트할 수 있습니다
- 어댑터 버전 업데이트
   - AdMixerMediationAdFit v2.1.0 — AdFitSDK 3.22.2 이상에서 AdFit 의 노출 콜백으로 노출을 집계 (**Mediation v2.8.0 이상**)
   - AdMixerMediationUnityAds v1.2.0 — Unity 공식 Swift 패키지(`Unity-Ads-Swift-Package`)를 사용하며 UnityAds 허용 범위를 **`4.16.5` 이상 `4.23` 미만**으로 넓혔습니다 (기존 `4.16.4` 고정, Mediation v2.4.2 이상)
      - 앱에서 `AdMixerMediation` 과 `UnityAds` 를 한 파일에 함께 import 하고 `BannerAd`·`InterstitialAd` 를 모듈 이름 없이 쓰면 UnityAds 4.17.0 ~ 4.18.1 에서 컴파일되지 않습니다. `AdMixerMediation.BannerAd` 처럼 모듈 이름을 붙이거나 UnityAds 4.19.0 이상을 사용하세요

---

## v2.7.0 (2026-12-15)

- **SPM 으로만 제공합니다.** CocoaPods 는 v2.6.1 이 마지막입니다
- Teads 인라인 동영상 콜백 변경
   - `onSuccessShowVideo` 를 광고가 실제로 노출될 때 전달합니다. 광고 영역이 화면에 보이지 않으면 오지 않습니다
   - 로드 후 광고가 실패하면 `onFailShowVideo(error:)` 를 전달합니다
- 클릭 로그를 클릭할 때마다 집계합니다 (앱의 클릭 콜백은 변경 없음)
- 광고 로드 중 `load()` 중복 호출 처리 등 안정성 개선
- 어댑터 버전 업데이트
   - AdMixerMediationNAM v1.3.6 — 배너 노출 집계 개선, 전면 광고 표시 실패 콜백 전달 (**Mediation v2.6.0 이상**)
   - AdMixerMediationTeads v1.1.3 — 노출 시점 변경 (**Mediation v2.7.0 이상**)
   - AdMixerMediationAdFit v2.0.2 — 전면 광고 바깥 영역을 눌러도 클릭으로 처리하지 않음 (Mediation v2.6.1 이상)

---

## AdMixerMediationPangle v1.2.9 (2026-12-09)

- Pangle SDK(Ads-Global) 허용 범위의 상한을 **`8.5.1` 미만**으로 넓혔습니다 (기존 `8.4.1` 미만, 하한은 그대로) — Pangle SDK 8.5.0.5 를 사용할 수 있습니다. SPM 으로는 `AdsGlobalPackage` `8.5.0-release.5` 입니다
- 필요한 Mediation 버전은 v1.2.8 과 같은 **v2.6.0 이상**입니다
- **SPM 으로만 제공합니다.** Pangle SDK 8.4.1 이상은 CocoaPods 에 등록되지 않았고, CocoaPods Trunk 도 2026-12-02 부터 새 버전을 받지 않습니다

---

## AdMixerMediationPangle v1.2.8 (2026-11-04)

- Pangle SDK(Ads-Global) 허용 범위의 상한을 **`8.4.1` 미만**으로 넓혔습니다 (기존 `8.2.2` 미만, 하한은 그대로) — iOS 27 환경 크래시가 수정된 Pangle SDK 8.4.0.7 을 사용할 수 있습니다. SPM 으로는 `AdsGlobalPackage` `8.4.0-release.7` 입니다
- 필요한 Mediation 버전은 v1.2.7 과 같은 **v2.6.0 이상**입니다
- **SPM 으로 먼저 제공합니다.** CocoaPods 는 등록되면 이 페이지에 반영합니다

---

## AdMixerMediationGAM v1.2.10 (2026-11-03)

- Google Mobile Ads SDK 허용 범위를 **`12.7.0` 이상 `13.13` 미만**으로 넓혔습니다 (기존 `13.10` 미만) — 13.11.0·13.12.0 을 사용할 수 있습니다. 13.11.0 부터 Google 이 iPhone Duo 를 공식 지원합니다
- 필요한 Mediation 버전은 v1.2.9 와 같은 **v2.6.0 이상**입니다. Mediation 2.5.x 이하에서 올리면 Mediation·Core 도 함께 올라갑니다
- **SPM 으로 먼저 제공합니다.** CocoaPods 는 등록되면 이 페이지에 반영합니다

---

## v2.6.1 (2026-11-02)

- **필수 Core 버전 변경 — `AdMixer` 1.5.1 이상이 필요합니다.** SPM 은 Mediation 2.6.1 패키지가 Core 의존성을 포함해 자동으로 해석합니다
- 어댑터 버전 업데이트
   - AdMixerMediationAdFit v2.0.1 — **SPM 전용, iOS 15.0 이상, Mediation v2.6.1 이상, AdFitSDK 3.18.6 이상 3.23 미만**
      - AdFit 이 CocoaPods 배포를 중단해 v2.0.0 부터 SPM 으로만 제공합니다. CocoaPods 로 연동 중이면 v1.1.x 를 계속 사용하거나 SPM 으로 전환하세요
      - iOS 14 를 지원하는 앱은 v1.1.x 를 사용하세요. Xcode 기본 규칙(Up to Next Major)으로 추가한 1.x 는 v2.0.x 로 자동 업데이트되지 않습니다

---

## v2.6.0 (2026-10-29)

- **필수 Core 버전 변경 — `AdMixer` 1.4.1 이상이 필요합니다.** SPM 은 Mediation 2.6.0 패키지가 Core 의존성(1.4.1 이상)을 포함해 자동으로 해석합니다
- 배너·네이티브 노출 성공 콜백(`onSuccessShowBanner`·`onSuccessShowNative`) 시점 변경
   - **연동 주의**: 광고 영역(또는 상위 뷰)이 숨겨져 있거나(`isHidden`·alpha 0) 화면 밖이면 콜백이 오지 않습니다
- 인라인 동영상(`AMMVideoView`) nap mx 광고 — `onSuccessShowVideo` 를 실제 재생이 시작될 때 전달하고, 재생 준비 실패·재생 중단을 `onFailShowVideo(error:)` 로 전달합니다
- 자동갱신 중 다른 네트워크의 응답 지연(타임아웃)으로 표시 중인 nap mx 광고의 클릭 콜백이 끊기던 문제 수정
- 개인정보 동의 처리 개선
   - `setConsent` 값을 복사해 저장하고, 광고를 로드할 때마다 해당 네트워크에 다시 적용합니다
   - 아동 대상(`childDirected = .granted`) 설정 시 아동 신호를 전달할 수 없는 네트워크(AdFit·Pangle·Teads)에는 광고를 요청하지 않습니다
   - Teads 에 `usSaleConsent` 를 US Privacy 문자열로 전달합니다
- WebBridge 실패 콜백이 Core 로드 실패의 원본 오류 코드를 전달하도록 개선
- 어댑터 버전 업데이트 — **GAM·Pangle 은 Mediation(`AdMixerMediation`) v2.6.0 이상이 필요합니다**
   - AdMixerMediationGAM v1.2.9 — 배너 노출 신호 연동
   - AdMixerMediationPangle v1.2.7 — 배너 노출 신호 연동, 아동 대상 트래픽 제외
   - AdMixerMediationAdFit v1.1.5 — 아동 대상 트래픽 제외
   - AdMixerMediationTeads v1.1.2 — 아동 대상 트래픽 제외, US Privacy 문자열 전달

---

## v2.5.1 (2026-10-01)

- 네이티브 광고 노출(imp) 집계 기준 개선 — 자체 노출 판정이 없는 네트워크(AdFit)는 광고 영역이 화면에 50% 이상 보일 때 노출로 집계합니다
- 노출 가시 판정 정확도 개선 — 스크롤 중에도 판정하며, 상위 뷰에 가려 잘린 영역은 보이는 영역으로 세지 않습니다
- 배너 자동갱신 개선 — 다음 갱신을 광고 노출 시점부터 예약하며, 갱신 실패 시 재시도합니다 (노출 없이 5회 연속 실패하면 중단)
- 클릭 집계 개선 — 같은 광고를 여러 번 클릭해도 클릭 로그는 1회만 집계합니다 (앱의 클릭 콜백은 매번 전달)

---

## v2.5.0 (2026-09-21)

- 노출(imp) 집계 시점을 Android 와 동일하게 정렬
- WebBridge 실패 콜백 `errorCode` 를 iOS/Android 공통 코드로 통일
- 어댑터 버전 업데이트 — **아래 3종은 Mediation(`AdMixerMediation`) v2.5.0 이상이 필요합니다** (이전 Mediation과 조합 시 링크 실패)
   - AdMixerMediationGAM v1.2.8
   - AdMixerMediationPangle v1.2.6
   - AdMixerMediationNAM v1.3.5

---

## v2.4.6 (2026-09-10)

- 개인정보 매니페스트(`PrivacyInfo.xcprivacy`) 복구 — v2.4.5 배포본에 누락됐던 매니페스트를 다시 포함합니다. **v2.4.5 를 사용 중이면 업데이트를 권장합니다** (Xcode 프라이버시 리포트·심사 대응)
- 아동 대상 서비스(COPPA, `setConsent` 의 `childDirected = .granted`) 설정 시 nap mx 서버 요청·매체 콜백에 광고 식별자(IDFA)를 전송하지 않습니다 (getting-started 의 "개인정보/규제 신호 설정" 참고)
- 가중치 라운드로빈 네트워크 선택 안정성 개선 — 네트워크 비율 합이 100 이 아닌 설정에서 일정 횟수 후 광고 요청이 중단되던 문제 수정
- 광고 뷰 안정성 개선 — `stop()` 직후 로드 재개 방지, 자동갱신 중 진행 중 로드와의 충돌 방지, 클릭 집계를 표시 중인 광고 네트워크에 귀속
- 어댑터 버전 업데이트
   - AdMixerMediationAppLovin v1.1.5 — 배너 광고 메모리 누수 수정
   - AdMixerMediationPangle v1.2.5 — Ads-Global 허용 범위 확대 (`7.4.0.8` 이상 ~ `8.2.2` 미만, 8.2.1.0 검증)
   - AdMixerMediationGAM v1.2.7 — Google-Mobile-Ads-SDK 허용 범위 확대 (`12.7.0` 이상 ~ `13.10` 미만, 13.9.0 검증)

---

## v2.4.5 (2026-09-02)

- 하이브리드 앱(WebView) 연동 WebBridge 추가 — JavaScript 에서 전면·리워드·전면 동영상 광고 호출 (WebBridge 가이드 참고)
- 앱 추적 투명성(ATT) 상태 처리 정합성 개선
- 어댑터 버전 업데이트
   - AdMixerMediationGAM v1.2.6
   - AdMixerMediationAdFit v1.1.4
   - AdMixerMediationAppLovin v1.1.4
   - AdMixerMediationPangle v1.2.4
   - AdMixerMediationNAM v1.3.4

---

## v2.4.4 (2026-08-12)

- 네이티브 광고 클릭 동작 개선
- 전면 광고 노출 실패 통지 보강
- 개인정보 동의값 네트워크 전파
- 미디에이션 네트워크 선택 안정성 개선
- 라이센스 Apache-2.0 전환
- 어댑터 버전 업데이트
   - AdMixerMediationGAM v1.2.5
   - AdMixerMediationNAM v1.3.3
   - AdMixerMediationAdFit v1.1.3
   - AdMixerMediationAppLovin v1.1.3
   - AdMixerMediationPangle v1.2.3
   - AdMixerMediationUnityAds v1.1.3

---

## v2.4.3 (2026-07-29)

- 리워드 지급 트랜잭션 ID 추가 — 신규 콜백 `onRewardVideoEarned(rewardInfo:)` 로 지급 건별 고유 ID 수신, 지급 서버 로그·매체 콜백 URL 에 `transaction_id` 부착
   - 기존 `onRewardVideoEarned()` 는 deprecated (하위 호환 유지, 신규 콜백 구현 시 기존 콜백 미호출)
- 리워드 매체 콜백 재시도 추가 (전송 실패 시 최대 3회)
- 리워드 안정성 개선 (닫힘 직후 보상 이벤트 유실 방어 · 노출 실패 통지 보강)
- 네이티브 자동갱신 안정성 개선
- 어댑터 버전 업데이트
   - AdMixerMediationGAM v1.2.2
   - AdMixerMediationAdFit v1.1.2
   - AdMixerMediationAppLovin v1.1.2
   - AdMixerMediationPangle v1.2.2
   - AdMixerMediationUnityAds v1.1.2
   - AdMixerMediationNAM v1.3.2
   - AdMixerMediationGAM v1.2.3 (2026-08-07) — Google-Mobile-Ads-SDK 허용 범위 확대 (`12.7.0` 이상 ~ `13.8` 미만)
   - AdMixerMediationGAM v1.2.4 (2026-08-07) — 네이티브 미디어 뷰 이미지 비율 개선(매체 레이아웃 제약 충돌 해소), 전면 노출 실패 통지 보강, 개인정보 동의값 네트워크 전파

---

## v2.4.2 (2026-07-20)

- 안정성 개선 (메모리 누수 · 스레드 안전성 · 콜백 정합성)
- Teads — deprecated API 마이그레이션, TeadsSDK `6.2` 이상 요구
- 어댑터 버전 업데이트
   - AdMixerMediationGAM v1.2.1
   - AdMixerMediationAdFit v1.1.1
   - AdMixerMediationAppLovin v1.1.1
   - AdMixerMediationPangle v1.2.1
   - AdMixerMediationUnityAds v1.1.1
   - AdMixerMediationNAM v1.3.1
   - AdMixerMediationTeads v1.1.0 (TeadsSDK 6.2 이상)

---

## v2.4.1 (2026-07-15)

- 시뮬레이터에서 앱이 실행되지 않는 문제 수정 (v2.4.0)
- 어댑터 버전 업데이트
   - AdMixerMediationPangle v1.2.0 — 네이티브 광고 정보 아이콘이 미디어 영역이 아닌 광고 뷰 기준으로 표시

---

## v2.4.0 (2026-07-14)

- 광고 로드 API 개선 (`loadAd`)
- 안정성 개선
- 어댑터 버전 업데이트
   - AdMixerMediationGAM v1.2.0
   - AdMixerMediationNAM v1.3.0

---

## v2.3.7 (2026-06-22)

- 뷰형 광고(배너/네이티브/비디오) load API 추가
- AdFit 비즈보드 타입 지원
- 전면배너 표시 옵션(popup/countDown) 제거
- 버그 픽스
- 어댑터 버전 업데이트
   - AdMixerMediationGAM v1.1.0
   - AdMixerMediationAdFit v1.1.0
   - AdMixerMediationNAM v1.1.0
   - AdMixerMediationPangle v1.1.0
   - AdMixerMediationAppLovin v1.1.0
   - AdMixerMediationUnityAds v1.1.0
   - AdMixerMediationTeads v1.0.0 (신규)
   - AdMixerMediationNAM v1.1.1 (2026-07-02)
   - AdMixerMediationNAM v1.2.0 (2026-07-10)
- 코어 버전 업데이트
   - AdMixer v1.2.1 (2026-07-08)

---

## v2.3.6 (2026-06-02)

- 버그 픽스

---

## v2.3.5 (2026-05-22)

- 어댑터 버전 전송 기능 추가

---

## v2.3.4 (2026-05-15)

- 미디에이션 최적화 기능 추가
- 메모리 누수 코드 개선

---

## v2.3.3 (2026-04-30)

- Privacy Manifest 추가

---

## v2.3.2 (2026-04-20)

- 버그 픽스

---

## v2.3.1 (2026-04-16)

- 전면비디오 — load&show 기능 추가

---

## v2.3.0 (2026-04-14)

- interstitial, reward — load&show 기능 추가

---

## v2.2.1 (2026-03-23)

- native 지면 `loadAD()` 시 `removeView` 추가

---

## v2.2.0 (2026-03-17)

- 버그 픽스

---

## v2.1.9 (2026-03-11)

- 버그 픽스

---

## v2.1.8 (2026-02-20)

- 미디에이션 기능 업데이트

---

## v2.1.7 (2026-01-20)

- 배너 320x100 — 네트워크 추가

---

## v2.1.6 (2026-01-16)

- 매체 커스텀 파람 수정

---

## v2.1.5 (2026-01-16)

- 리워드 비디오 콜백 로직 수정

---

## v2.1.4 (2026-01-09)

- 네트워크 버전 업데이트
- 리워드 이벤트 추가 (`onRewardVideoEarned`)

---

## v2.1.3 (2025-12-22)

- 하우스애드 수정

---

## v2.1.2 (2025-12-09)

- `AMMBannerView` — adapter 전역으로 수정

---

## v2.1.1 (2025-12-04)

- objc 추가

---

## v2.1.0 (2025-09-09)

- `AMMBannerView` isLoading flag 추가
- `failProcess()`에서 `loadNetwork` async로 수정

---

## v2.0.9 (2025-08-27)

- 버그 픽스

---

## v2.0.8 (2025-08-27)

- 버그 픽스

---

## v2.0.7 (2025-08-26)

- Applovin 추가

---

## v2.0.7 (2025-08-22)

- `AMMVideoView` init 시 `rootViewController` 주입하도록 수정

---

## v2.0.6 (2025-08-22)

- 버그 픽스, 미디에이션 로직 개선

---

## v2.0.5 (2025-08-04)

- 전면 배너 닫기버튼 기능 추가
- 클릭 이벤트 Delegate 메서드 추가

---

## v2.0.4 (2025-07-25)

- Pangle 추가

---

## v2.0.4 (2025-07-08)

- Mobwith 추가, 버그 픽스

---

## v2.0.3 (2025-04-25)

- 이벤트 추가

---

## v2.0.2 (2025-04-14)

- Adfit 추가, 버그 픽스

---

## v2.0.1 (2025-03-24)

- 버그 픽스

---

## v2.0.0 (2025-02-28)

- 버그 픽스

---

## v1.0.1 (2024-12-27)

- 네이티브 에셋 옵션 변경

---

## v1.0.0 (2024-10-29)

- 최초 릴리즈

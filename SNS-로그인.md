
# Apple Login 구현

### 1. Xcode Setting

<img width="798" alt="스크린샷 2023-10-08 오후 12 22 16" src="https://github.com/BostonGosari/Baseline/assets/105622985/202a1f7d-9a72-4a0d-88bb-7db4c59d2e88">

1. Project Navigator -> 프로젝트 Target -> Signing & Capabilities로 이동
2. +Capability 클릭
3. Sign in with Apple 검색 후 클릭 후 아래와 같이 나오면 완료
<img width="1060" alt="스크린샷 2023-10-08 오후 12 23 33" src="https://github.com/BostonGosari/Baseline/assets/105622985/a2cad437-efbf-439f-a4ee-8993ef91db50">

    

### 2. Apple Developer Program 등록

1. Apple Developer Program의 Certificates, Identifiers & Profiles로 이동한다.
[Certificates, Identifiers & Profiles](https://idmsa.apple.com/IDMSWebAuth/signin?appIdKey=891bd3417a7776362562d2197f89480a8547b108fd934911bcbea0110d07f757&path=/account/resources/identifiers/list&rv=1)
    
3. +Identifier에서 프로젝트 등록(기존에 등록되어있었다면 생략)
<img width="168" alt="스크린샷 2023-10-08 오후 12 26 07" src="https://github.com/BostonGosari/Baseline/assets/105622985/f6c38a4e-faea-4cc4-bfc3-1f05487acc9d">
    
4. 하단의 Capability에서 Sign In with Apple 추가 후 register
<img width="777" alt="스크린샷 2023-10-08 오후 12 26 31" src="https://github.com/BostonGosari/Baseline/assets/105622985/4a5acb43-fa2b-4521-8c38-f071c67962c1">

    
### 3. 코드 구현

1. `import AuthenticationServices` 를 통해 이미 구현된 SignInWithAppleButton을 가져올 수 있다. 
2. 아래와 같이 SignIntWithAppleButton을 가져와서 사용한다. 
    
    ```swift
    import AuthenticationServices
    
    struct AppleSigninButton : View{
        var body: some View{
            SignInWithAppleButton(
                onRequest: { request in
                    request.requestedScopes = [.fullName, .email]
                },
                onCompletion: { result in
                    switch result {
                    case .success(let authResults):
                        print("Apple Login Successful")
                        switch authResults.credential{
                            case let appleIDCredential as ASAuthorizationAppleIDCredential:
                       		// 계정 정보 가져오기
                                let UserIdentifier = appleIDCredential.user
                                let fullName = appleIDCredential.fullName
                                let name =  (fullName?.familyName ?? "") + (fullName?.givenName ?? "")
                                let email = appleIDCredential.email
                                let IdentityToken = String(data: appleIDCredential.identityToken!, encoding: .utf8)
                                let AuthorizationCode = String(data: appleIDCredential.authorizationCode!, encoding: .utf8)
                        default:
                            break
                        }
                    case .failure(let error):
                        print(error.localizedDescription)
                        print("error")
                    }
                }
            )
            .frame(width : UIScreen.main.bounds.width * 0.9, height:50)
            .cornerRadius(5)
        }
    }
    ```

<br/>

# Kako Login 구현

### 1. Kako developers에 앱 등록 및 세팅

1. [kakao developers](https://developers.kakao.com/)에 들어가서 어플리에케이션을 등록한다. 
    
<img width="738" alt="스크린샷 2023-10-08 오후 12 38 04" src="https://github.com/BostonGosari/Baseline/assets/105622985/77ebe198-56b2-417c-8c61-72d94159bf28">

    
2. 등록한 어플리케이션으로 들어가서 플랫폼-iOS에서 Xcode에 있는 Bundle ID를 입력해준다. 
Bundle ID 확인: Project Navigator - target - general - Identity
    
<img width="941" alt="스크린샷 2023-10-08 오후 12 38 42" src="https://github.com/BostonGosari/Baseline/assets/105622985/5fa3e89a-ee65-477b-ae53-f6dae0a95b6b">

    
3. 우측 패널에 있는 카카오로그인을 클릭해서 상태를 활성화해준다. 
    1. 추가로 하단의 동의 항목은 선택한 동의항목에 대해 로그인 시 선택 or 필수로 유저에게 요청할 수 있다. 
    
<img width="783" alt="스크린샷 2023-10-08 오후 12 42 07" src="https://github.com/BostonGosari/Baseline/assets/105622985/bb46ec05-d46f-424f-b0f5-86300c2b7a31">


### 2. 모듈 설치

> 모듈 설치는 cocoapods를 통한 방법과 SPM(Swift Package Manager)를 통한 방법 두가지가 있다. 여기서는 [SPM](https://developers.kakao.com/docs/latest/ko/ios/getting-started#apply-sdk)을 통한 방법으로 진행하였다.
> 
1. Xcode에서 Project Navigator - Target - Package Dependencies - Package에서 + 버튼을 클린한다.
2. https://github.com/kakao/kakao-ios-sdk 를 우측 상단에서 검색하면 아래와 같이 dependency가 나온다. 
3. 이 때 Dependency Rule은 Branch로, 브랜치 이름은 master로 입력한 뒤 Add Packages를 클릭한다. 
    
<img width="1071" alt="스크린샷 2023-10-08 오후 12 48 06" src="https://github.com/BostonGosari/Baseline/assets/105622985/a4d21170-d4a8-40ab-bba7-8854a72d93e7">

    
4. 아래와 같이 나오면 성공!
    
<img width="1035" alt="스크린샷 2023-10-08 오후 12 49 32" src="https://github.com/BostonGosari/Baseline/assets/105622985/d8ec4a08-480a-48cf-8cf1-fdb16cfe05c4">


    

### 3. SecretKey 설정

<aside>
📑 SecretKey의 경우 github에 노출 될 경우 도용의 위험이 있기 때문에 따로 Key를 저장해주어야 한다.

</aside>

1. Xcode 에서 new file을 통해 Configuration Setting File을 추가한다.
    
<img width="482" alt="스크린샷 2023-10-08 오후 1 51 23" src="https://github.com/BostonGosari/Baseline/assets/105622985/bc3b7f76-5b7e-421d-9f07-8b4b5e61d551">

    
2. KAKAO_APP_KEY를 추가한다(이름에 규칙은 없다)
    
<img width="810" alt="스크린샷 2023-10-08 오후 1 52 44" src="https://github.com/BostonGosari/Baseline/assets/105622985/731b56e7-bc90-43d9-9b1e-f38e09bdb876">

    
3. .gitignore에 Config.xcconfig를 추가해서 .xcconfig 값이 git에 올라가지 않게 한다. 
4. Project Navigator - Target - info에서 key를 설정해준다. 
    1. key는 API 아래 초기화를 위해 사용할 이름이고 value는 위에 .xcconfig 파일에서 추가한 이름을 넣어준다. 
        
<img width="814" alt="스크린샷 2023-10-08 오후 1 54 21" src="https://github.com/BostonGosari/Baseline/assets/105622985/585c7089-38e0-498a-8eff-060b44ec2517">

        
5. `Bundle.main.object(forInfoDictionaryKey: "KAKAO_APP_KEY")`와 같이 info에 있는 key에 접근해서 값을 가져올 수 있다.

### 4. 초기화

AppName.swift에 들어가서 다음과 같이 초기화를 해준다.

```swift
import KakaoSDKCommon
...
init() {
  // Kakao SDK 초기화
  guard let apiKey = Bundle.main.object(forInfoDictionaryKey: "KAKAO_APP_KEY") as? String else {
      return
  }
  KakaoSDK.initSDK(appKey: apiKey)
}
...
```

### 5. 로그인 기능 구현

1. 설치한 모듈에서 아래 세개를 가져온다
    
    ```swift
    import KakaoSDKCommon
    import KakaoSDKAuth
    import KakaoSDKUser
    ```
    
2. 로그인 버튼을 구현한다
    1. `UserApi.isKakaoTalkLoginAvailable`는 로그인이 가능한지 여부를 판단해준다.
    2. `UserApi.shared.loginWithKakaoTalk`를 통해 카카오톡으로 로그인 요청을 보내고 escaping closure로 전달한 클로더를 통해 로그인 결과를 받을 수 있다. 
    
    ```swift
    Button{
          if (UserApi.isKakaoTalkLoginAvailable()) {
              UserApi.shared.loginWithKakaoTalk {(oauthToken, error) in
                  if let error = error {
                      print(error)
                  }
                  else {
                      print("loginWithKakaoTalk() success.")
    
                      //do something
                      _ = oauthToken
                  }
              }
          } else {
              print("login enabled")
          }
      } label: {
    			Text("kakao login")
      }
    ```
    
<br>
<br>

### references

[Kakao Developers](https://developers.kakao.com/docs/latest/ko/kakaologin/ios)
[Kakao Developers](https://developers.kakao.com/docs/latest/ko/kakaologin/design-guide)
[Swift Package Manager 적용기](https://tech.kakao.com/2022/06/02/swift-package-manager/)
[iOS 카카오 로그인 구현하기](https://velog.io/@mandos1995/iOS-카카오-로그인-구현하기)

<br>

## 📸 Screenshot
<!-- img src "이부분에 gif파일 넣어주세요" -->
|기능|스크린샷|
|:--:|:--:|
|애플 로그인|<img src = "https://github.com/BostonGosari/Baseline/assets/105622985/7779f828-e68f-4707-8413-11f3a4a94789" width ="250">|
|카카오 로그인|<img src = "https://github.com/BostonGosari/Baseline/assets/105622985/203af227-29fa-45ef-9b35-e92e6c0b18e5" width ="250">|
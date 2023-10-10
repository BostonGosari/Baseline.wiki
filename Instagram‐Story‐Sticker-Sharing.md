## instagram 스토리 Sticker 공유 순서

1. 현재 앱에서 공유할 이미지를 **페이스트보드에 복사**한다.
2. **URL Scheme**을 이용해서 **인스타그램 앱을 실행**한다.
3. 인스타그램이 **페이스트보드의 이미지를 스토리 작성기에 읽어 들인다.**

### `URL Scheme`

> URL scheme은 인터넷에서 자원의 위치를 식별하거나 액세스 방법을 지정하는 데 사용되는 문자열 패턴이다
> 

```swift
scheme:[//[user:password@]host[:port]][/]path[?query][#fragment]
```

- **scheme** : 자원에 접근하기 위해 사용되는 프로토콜을 지정합니다. 예를 들어, http, https, ftp, mailto, file 등이 있습니다.
- **user:password@** : 선택적으로 사용되며, 일부 프로토콜에서 자원에 접근하기 위해 필요한 인증 정보를 제공합니다.
- **host** : 접근할 자원이 있는 서버의 주소입니다.
- **port** : 서버에서 자원에 접근하는데 사용되는 포트번호입니다.
- **path** : 서버 내에서 자원의 위치를 나타냅니다.
- **query** : URL에 추가 정보를 제공하는데 사용되며, 키-값 쌍으로 구성됩니다.
- **fragment** : 웹 페이지 내의 특정 부분을 가리키는데 사용됩니다.

1. 위에 URL Scheme을 기반으로 `instagram-story`를 host로 가지는 앱 url을 설정한다.
    - 문제: 여기서 기존 레퍼런스에서는 `?`뒤에 오는 `query`에 대한 설정이 나와있지 않아서 계속 인스타그램에서 스토리에 대한 권한이 없다는 에러가 발생하였다.
    - 해결: 페이스북에서 제공해준 가이드라인에 아래와 같이 `share` 뒤에 `query`가 붙는 것을 보고 설마 `BundleID`를 넣으면 될지 확인했는데 맞았다. `source_application` 에 BundleID를 넣어주어야 정상적으로 요청이 보내진다.
    
    ```swift
    NSURL *urlScheme = [NSURL URLWithString:[NSString stringWithFormat:@"instagram-stories://share?source_application=%@", appID]];
    ```
    
    ```swift
    guard let url = URL(string: "instagram-stories://share**?source_application=ada.austin.austintest.test**") { return }
    ```
    
2. 아래 UIPasteboard 세팅을 한 다음 UIApplication을 통해 instagram을 연다
    1. `UIApplication.shared.canOpenURL(url)`: 실행 가능한 `URL`인지 확인한다.
    2. `UIApplication.shared.open(url)`: url로 instagram 앱을 실행시킨다. 
    
    ```swift
    if UIApplication.shared.canOpenURL(url) {
         UIApplication.shared.open(url)
     } else {
         print("인스타그램이 설치되어 있지 않습니다.")
     }
    ```
    

---

### `UIPasteboard`

> UIPasteboard는 사용자가 앱 내의 한 위치에서 다른 위치로 데이터를 공유하는 것을 돕는 객체로 instagram에 데이터를 공유하기 위해 사용된다.
> 
1. Pasteboard에 넣을 데이터를 세팅한다. 현재는 Story에 스티커만 사용하지만 아래와 같이 다양하게 세팅할 수 있다.
    
    ```swift
    let pasteboardItems: [String: Any] = ["com.instagram.sharedSticker.stickerImage": imageData]
    ```
    
    - **스티커** 레이어에 사용될 **이미지** - "com.instagram.sharedSticker.**stickerImage**" - NSData
    - **배경** 레이어에 사용될 **이미지** - "com.instagram.sharedSticker.**backgroundImage**" - NSData
    - **배경** 레이어에 사용될 **동영상** - "com.instagram.sharedSticker.**backgroundVideo**" - NSData
    - **배경** 레이어를 채울 **상단 색상** - "com.instagram.sharedSticker.**backgroundTopColor**" - NSString
    - **배경** 레이어를 채울 **하단 색상** - "com.instagram.sharedSticker.**backgroundBottomColor**" - NSString
2. Pasteboard에 복사될 수 있는 시간을 pasteOption으로 설정할 수 있다. 
    
    ```swift
    let pasteboardOptions = [UIPasteboard.OptionsKey.expirationDate: Date().addingTimeInterval(300)]
    ```
    
3. 설정한 items와 option을 UIPasteboard.general에 설정해준다.
    
    ```swift
    UIPasteboard.general.setItems([pasteboardItems], options: pasteboardOptions)
    ```
    

### 전체 코드

```swift
//
//  InstagramSticker.swift
//  test
//
//  Created by Seungui Moon on 10/10/23.
//

import SwiftUI

struct InstagramSticker: View {
    private let image = UIImage(named: "duck_run")
    var body: some View {
        VStack {
            if let image = image {
                Image(uiImage: image)
            }
            Button {
                onClick()
            } label: {
                Text("share")
            }
        }
    }
    private func onClick(){
        guard let url = URL(string: "instagram-stories://share?source_application=ada.austin.austintest.test"),
                 let image = image,
                 let imageData = image.pngData() else { return }

       let pasteboardItems: [String: Any] = ["com.instagram.sharedSticker.stickerImage": imageData]
       let pasteboardOptions = [UIPasteboard.OptionsKey.expirationDate: Date().addingTimeInterval(300)]

       UIPasteboard.general.setItems([pasteboardItems], options: pasteboardOptions)
        

       if UIApplication.shared.canOpenURL(url) {
           UIApplication.shared.open(url)
       } else {
           print("인스타그램이 설치되어 있지 않습니다.")
       }
    }
}

#Preview {
    InstagramSticker()
}
```

### 구현
![duck_run](https://github.com/BostonGosari/Baseline/assets/105622985/f2fbe133-13c0-4ab7-9d01-9571f58ad6d9)



### references

[앱 연동 관점에서 URL SCHEME이란?](https://change-words.tistory.com/entry/application-URL-SCHEME)

[iOS) 클립보드(UIPasteboard)에 복사하기](https://gyuios.tistory.com/111)

[[iOS] 이미지 인스타그램 스토리로 공유 기능 구현하기](https://please-amend.tistory.com/m/entry/iOS-이미지-인스타그램-스토리에-공유-기능-구현하기)

[[Sharing to Stories - Instagram Platform - Documentation - Meta for Developers](https://developers.facebook.com/docs/instagram/sharing-to-stories)](https://developers.facebook.com/docs/instagram/sharing-to-stories)
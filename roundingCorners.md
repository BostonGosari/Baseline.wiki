### `RoundCorner`
<img width="268" alt="스크린샷 2023-10-08 오후 1 48 35" src="https://github.com/BostonGosari/Baseline/assets/120548537/8477ef98-46d4-42d4-8680-84429d5593d3">

#### RoundCorner Shape 생성
- `UIBezierPath` 를 사용하여 `path` 생성
```swift
struct RoundCorner : Shape {
    var radius : CGFloat
    var corners : UIRectCorner
    
    func path(in rect: CGRect) -> Path {
        let path = UIBezierPath(roundedRect: rect, byRoundingCorners: corners, cornerRadii: CGSize(width: radius, height: radius))
        return Path(path.cgPath)
    }
}
```

#### View Extension 으로 함수 생성
- `corners` : `UIRectCorner`는 `iOS`에서 뷰의 모서리를 나타내는 열거형`(enum)`
- 사각형의 모서리를 `[.topLeft, .topRight, .bottomLeft, .bottomRight]` 중 중복 선택할 수 있음

```swift
extension View {
    func roundedCorner(radius : CGFloat, corners : UIRectCorner) -> some View {
        clipShape(RoundCorner(radius: radius, corners: corners))
    }
}
```

#### 적용 예시

```swift
            Rectangle()
                .frame(width: 150, height: 150)
                .foregroundStyle(.green)
                .roundedCorner(radius: 40, corners: [.topRight, .bottomLeft, .bottomRight])
```

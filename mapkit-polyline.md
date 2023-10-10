# 지도위에 경로 표시 (Polyline)

## 목차

[1. `coordinates` 변수 생성](#coordinates-변수-생성)  
[2. Polyline Overlay 추가](#Polyline-Overlay-추가)  
[3. 생성한 Polyline 커스텀](#생성한-Polyline-커스텀)

## `coordinates` 변수 생성
- `CLLocationCoordinate2D` 타입으로 모인 좌표의 배열을 생성합니다.
```swift
    @State private var coordinates = [
        CLLocationCoordinate2D(latitude: 37.53958, longitude: 127.07435),
        CLLocationCoordinate2D(latitude: 37.54132, longitude: 127.07575),
        CLLocationCoordinate2D(latitude: 37.54233, longitude:  127.07631),
        CLLocationCoordinate2D(latitude: 37.54215, longitude: 127.07750),
        CLLocationCoordinate2D(latitude: 37.53936, longitude: 127.07687),
        CLLocationCoordinate2D(latitude: 37.53958, longitude: 127.07435)
    ]
```

## Polyline Overlay 추가
- 만든 `coordinates` 변수를 사용하여 Polyline 을 만듭니다.
```swift
        let polyline = MKPolyline(coordinates: coordinates, count: coordinates.count)
        mapView.addOverlay(polyline)
```

## 생성한 Polyline 커스텀
```swift
        func mapView(_ mapView: MKMapView, rendererFor overlay: MKOverlay) -> MKOverlayRenderer {
            if let routePolyline = overlay as? MKPolyline {
                let renderer = MKPolylineRenderer(polyline: routePolyline)
                renderer.strokeColor = UIColor.orange
                renderer.lineWidth = 3
                renderer.alpha = 0.5
                return renderer
            }
            return MKOverlayRenderer()
        }
```
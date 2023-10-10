 Apple Watch용 사이클링 앱
 HealthKit은 Apple Watch와 iPhone 간의 활동 운동 세션을 제어하고 미러링할 새로운 Workout API를 도입
 Apple Watch에서 실행 중인 운동을 페어링된 iPhone과 동기화하는 방법을 시연-> 코드를 몇 줄 추가해 새로운 사이클링 지표를 수집하고 기기 간에 동기화하는 방법을 시연-> iPad에서 운동을 표시할 때 필요한 인증 세부 정보
 
Apple Watch에서 운동을 실행
운동 세션을 중앙화된 객체로 사용해 세션의 생명 주기, 시작, 중지 중단 등을 관리 iPhone에서 운동을 제어
이 운동 세션을 Apple Watch에서 iPhone으로 가져와야 -> HealthKit의 새로운 미러링 세션 API를 사용
Apple Watch에서 미러링된 세션이 시작되면 iPhone 앱이 실행 중이 아닐 때도 백그라운드에서 세션이 구동되어 운동 세션을 전달
세션을 수신하려면 iPhone 앱이 준비되어 있어야
# Mirror workout on iPhone
## 1.  watch는 primary session 준비, iPhone은 핸들러 수신할 준비
1. HealthStore를 사용해 iPhone 앱 런칭 시퀀스에서 핸들러를 설정
```swift
 healthStore.workoutSessionMirroringStartHandler = { mirroredSession in
```


포그라운드나 백그라운드에서 iPhone 앱이 구동될 때마다 미러링 시작 핸들러를 구현해 Apple Watch에서 전달된 활성 운동 세션을 수신


2. 운동 구성(configuration)의 활성 유형을 사이클링으로 생성
```swift
  let configuration = HKWorkoutConfiguration()
  configuration.activityType = .cycling
```


3. 기존의 Start Watch App API를 iPhone 앱에서 호출해 패어링된 Apple Watch에서 앱을 구동하고 운동 구성을 전달
```swift:WorkoutManager+iOS.swift
   try await healthStore.startWatchApp(toHandle: configuration)
```

4. iPhone에서 구성을 수신하면 Apple Watch 앱에서 운동 세션을 생성
```swift
 session = try HKWorkoutSession(healthStore: healthStore, configuration: workoutConfiguration)
```

Apple Watch의 운동 세션: 초기 세션 (primary session)
iPhone의 운동 세션: 미러링 세션(mirroring session)


![[스크린샷 2023-10-10 오후 7.15.30.png]]

이 API가 정말 편리한 이유는 **primary session과 mirroring session의 상태를 HealthKit이 계속 동기화**하기 때문. (세션 상태, 운동데이터, 활동 시작 및 종료 이벤트 모두 동기화) 

## 2. Apple Watch에서 미러링: startMirroringTo CompanionDevice를 호출하고 primary session을 시작
![[스크린샷 2023-10-10 오후 7.23.04.png]]

Apple Watch에서 startMirroring을 호출 -> Healthkit이 iPhone 컴패니언 앱을 백그라운드에서 구동 ->  앱이 실시간 활동을 준비 -> 미러링을 시작할 핸들러를 호출할 시간을 10초 줌

```swift
 try await session?.startMirroringToCompanionDevice()
 session?.startActivity(with: startDate)
```

## 3. 기기 간에 세션 상태 교환
![[스크린샷 2023-10-10 오후 7.28.58.png]]
예시 앱에서 사용자에게 운동 세션의 실행, 중지 등의 상태를 보려면? 

1. Apple Watch와 iPhone에서 세션 상태와 생성된 이벤트를 모니터링할 Session Delegate를 설정
~~~swift
// Apple Watch App
primarySession.delegate = self

// iPhone App
healthStore.workoutSessionMirroringStartHandler = { mirroredSession in
	// Retrieved mirrored session from Apple Watch
	mirroredSession.delegate = self
｝
~~~											

* iPhone 앱에서 검색해 회수한 mirroring session의 참조를 유지하는 것이 중요!! 

## 4. iPhone으로 활성 운동 세션을 가져오고 세션의 변경점을 모니터링

![[스크린샷 2023-10-10 오후 7.40.12.png]]

~~~swift
// Start activity on Apple Watch App
primarySession.startActivity(with: startDate)

func workoutSession(_workoutSession: HKWorkoutSession, 
					didChangeTo toState: HKWorkoutSessionState,
					from fromState: HKWorkoutSessionState,
					date: Date)

{
	// Read updated state
}
~~~

 Apple Watch에서 startActivity를 호출하면 primary session을 시작하고 실행 중인 세션 상태를 변경(iPhone) ->  Primary Session의 Session Delegate로 설정된 Apple Watch 앱에 전달 -> iPhone의 앱 역시 Mirroring Session Delegate를 통해 상태가 업데이트
  
## 5. 중지 및 재개 등 이벤트 제어 
![[스크린샷 2023-10-10 오후 7.46.40.png]]
Apple Watch에서 운동 세션을 중지-> Apple Watch 앱과 iPhone의 mirroring session은 Session Delegate를 통해 중지 이벤트를 알림으로 받는다.

```swift
// Pause workout on Apple Watch App
primarySession.pause()

func workoutSession(_ workoutSession: HKWorkoutSession, didGenerate event: HKWorkoutEvent) {
	// Read generated event
｝
```

![[스크린샷 2023-10-10 오후 7.47.28.png]]

 Apple Watch에서 운동 세션을 중지하면 두 기기 모두 재개(Resume) 버튼 활성화
 
![[스크린샷 2023-10-11 오전 12.06.53.png]]
```swift
// Resume workout on iPhone App
mirroredSession.resume()
func workoutSession(_ workoutSession: HKWorkoutSession,
					didChangeTo toState: HKWorkoutSessionState, 
					from fromState: HKWorkoutSessionState,
					date: Date)
｛
	// Read updated state
}
```

1. iPhone에서mirroring session을 재개 (resume event) 
2. Apple Watch의 Primary Session Delegate가 상태 변경을 알림으로 수신 (Did Change State)
3. 미러링 Session Delegate는 재개 이벤트를 얻음(Did Generate Event)

# Collect new cycling metrics 
## 1. Send Data

~~~swift
// Send cycling metrics on Apple Watch App
primarySession.sendData(toRemoteWorkoutSession: data) { (success, error) in
｝

func workoutSession(_ workoutSession: HKWorkoutSession,
					didReceiveDataFromRemoteDevice data: Data)
{
	// Read data on iPhone
}
~~~

운동 시 Apple Watch에 기록하는 데이터를 iPhone에 전송해 표시되도록 앱을 확장하고자 할때 
1. 우선 권장 빌더 API인 beginCollection을 사용해 사이클링 지표를 수집
2. 데이터를 전송하기 위해 sendData(toRemoteWorkoutSession) API를 사용
3. 사이클링 지표를 전송하도록 Apple Watch의 Bluetooth 감지기가 전송한 속도, 케이던스 파워 데이터를 패키징
4. Primary Session에서 sendData(toRemote WorkoutSession)를 호출
5. iPhone의 미러링 Session Delegate는 didReceiveDataFromRemoteDevice 호출과 함께 iPhone에서 언팩해 표시할 수 있는 패키지 데이터를 수신

![[스크린샷 2023-10-11 오전 12.21.34.png]]
![[스크린샷 2023-10-11 오전 12.22.32.png]]

sendData (toRemoteWorkoutSession)로 반대 방향인 iPhone에서 Apple Watch로 데이터를 전송할 수도 있다 

## 2. Stop Mirroring
![[스크린샷 2023-10-11 오전 12.40.29.png]]
~~~swift
// Stop mirroring on Apple Watch
try await primarySession.stopMirroringToCompanionDevice()
func workoutSession(_ workoutSession: HKWorkoutSession,
					didDisconnectFromRemoteDeviceWithError error: Error?)
{
	// Session disconnected on iPhone
}
~~~
![[스크린샷 2023-10-11 오전 12.40.54.png]]

stopMirroringToCompanionDevice API를 호출해 운동 중에 언제든지 세션의 미러링을 중단할 수 있다.
이 메서드를 호출하면 컴패니언 기기로 데이터를 전송하는 것을 중단하며 mirroring session의 didDisconnect FromRemoteDeviceWithError Delegate 메서드가 호출된다. 
사이클링을 끝내면 빌더를 끝내는 것으로 Primary Session 을 종료하고 Apple Watch에 저장할 수 있다. 

# Display workouts on iPad
~~~swift
// SwiftUI App
import HealthKitUI
let typesToRead: Set = [
	HKQuantityType(.heartRate),
	HKQuantityType(.activeEnergyBurned),
	HKQuantityType(.distanceWalkingRunning),
	HKQuantityType(.cyclingSpeed),
	HKQuantityType(.cyclingPower),
	HKQuantityType(.cyclingCadence),
	HKQuantityType(.distanceCycling),
	HKQuantityType(.dietaryWater),
	HKQuantityType.workoutType(),
]

var body: some View {
	StartView()
	.healthDataAccessRequest(store: workoutManager.healthStore,
							shareTypes: workoutManager.typesToShare, 
							readTypes: workoutManager.typesToRead, 
							trigger: triggerAuthorization, 
							completion: { result in
	}
｝
~~~

iPad에서 실행 중인 앱에서 운동 후 요약 정보를 제시(= 아이폰) 
1. 우선 사용자 인증을 받아야, 앱이 인증을 요청하면 필요한 인증 시트가 나타난다.
2. HealthKitUI 프레임워크를 가져와서 읽고자 하는 데이터 유형을 지정(구체적으로는 활동 에너지 사이클링 속도, 파워, 케이던스 심박수, 운동 샘플)
3. HealthKitUI 프레임워크의 새로운 healthDataAccessRequest 뷰 수정자를 사용해 공유하고 읽을 데이터 유형과 트리거를 전달
	트리거를 참으로 설정하면 앱에서 인증 시트가 제시된다.
	
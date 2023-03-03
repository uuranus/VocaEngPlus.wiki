# 보카잉플러스 (VocaEng+) - 만들고 공유하는 나만의 단어장

## 와이어 프레임

[와이어 프레임](https://www.figma.com/file/tIRQA2oUu2fnvy14f2ouii/VocaEng%2B?node-id=0%3A1&t=ZaJXk9CnO41wum3L-0)

## 개발 중 난관들
### 스플래시 화면 Android 12 이상에 맞춰 Migrate하기
https://developer.android.com/develop/ui/views/launch/splash-screen
- Android 12 이상부터는 SplashScreen API를 통해 스플래시 화면을 제공한다
  - 앱의 아이콘이 가운데 있고 테마의 windowBackground 속성 값을 배경색으로 한(단색인 경우만) 형태로 보여지고 처음 보여질 Activity가 onResume()이 되면 사라진다.
- Android 12 이전에는 windowBackground 속성을 사용해서 window만 보이는 상황을 스플래시처럼 사용하거나 스플래시 Activity를 만들어서 사용했다.
  - 이를 그대로 놔두면 windowBackground 속성을 사용한 경우는 SplashScreen API가 자기 속성으로 대체해서 다른 결과가 나올 수 있고
  - 액티비티의 경우 SplashScreen이 나오고 그 다음에 스플래시 액티비티가 나오게 되어서 스플래시가 두 번 중복으로 나오게 된다.
- 그럼 Android 12 이상으로 migrate할까
https://developer.android.com/develop/ui/views/launch/splash-screen/migrate
  - build.gradle(app) 에서 implementation 'androix.core:core' 이 부분을 implementation 'androidx.core:core-splashscreen:$version'으로 splashscreen을 포함한 버전으로 변경해준다.
  - 그리고 Theme.SplashScreen을 상속한 스플래시용 스타일을 만들어서 필요한 값들을 오버라이드 해준다.
  - 매니페스트에서 애플리케이션 또는 메인으로 사용할 액티비티의 테마를 Theme.SplashScreen을 상속한 테마로 해준다.
  - 그리고 메인이 된 액티비티에서 super.onCreate() 전에 installSplashScreen()을 해서 스플래시 화면을 만들어준다. (Android12 이상은 이 코드 없어도 알아서 만들어진다)
 
- 그럼 이전에 만들어놓은 스플래시 액티비티는 어떻게 하나요
  - 남겨두지만 화면에는 보이지 않는다.
     - 스플래시 액티비티가 단순히 보여지는 것 외에 routing 하는 기능(로그인이 안 되어있으면 로그인 화면으로 가고 아니면 메인 화면으로 가는 것 같은)이 있었다면 남겨두어라.
     - SplashScreen에 setKeppOnScreenCondition 메서드를 통해 routing을 하는 중까지도 스플래시 화면을 남겨둘 수 있다
  - 브랜딩을 위해 남겨둠
     - 시스템이 만드는 SplashScreen 에서 브랜딩을 위해 남겨둔 스플래시 액티비티로 이동하도록 하여서 하나의 스플래시인 것 마냥 보여주는 방법
     - 웬만하면 그냥 SplashScreen으로 브랜드를 다 표현할 수 있게 하기를 권장
  - 스플래시 액티비티 삭제
     - 스플래시 중복을 위해 삭제하기를 권장
     - 대신 다른 방식으로 아직 메인 화면이 준비중이라는? 걸 알리자
       - components, module, libray 같은데 늦게 로드가 되는 경우
         - 로드가 될 때까지 기다리거나 백그라운드 스레드에서 돌린다.
       - placeholder
         - shimmering 효과같은 걸 미리 보여주자
       - cache
         - 로드가 되기 전까지는 최근에 보여준 데이터를 보여주자

- 나의 경우는 스플래시 액티비티가 routing의 기능을 하기 때문에 첫번째 방식을 사용해서 migrate를 하였다.

## 기술적 도전
### Firebase

#### Firebase RealtimeDatabase vs FireStore

#### FirebaseAuth 

#### Firebase 이전 데이터베이스 구조를 새로운 데이터베이스 구조로 옮기기
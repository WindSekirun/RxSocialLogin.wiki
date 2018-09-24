## Steps to add module
add this dependency in `app/build.gradle`

```
implementation 'com.naver.nid:naveridlogin-android-sdk:4.2.0'
```

## Config Objects
```
val naverConfig = NaverConfig.Builder()
                .setAuthClientId(getString(R.string.naver_api_id))
                .setAuthClientSecret(getString(R.string.naver_api_secret))
                .setClientName(getString(R.string.app_name))
                .build()

RxSocialLogin.addType(PlatformType.NAVER, naverConfig)
```
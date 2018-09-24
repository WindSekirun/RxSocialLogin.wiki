## Steps to add module
add this dependency in `app/build.gradle`

```
implementation 'com.naver.nid:naveridlogin-android-sdk:4.2.0'
```

## Config Objects
```
NaverConfig naverConfig = new NaverConfig.Builder()
                .setAuthClientId("YOUR-API-KEY")
                .setAuthClientSecret("YOUR-API-KEY")
                .setClientName(getString(R.string.app_name))
                .build();


RxSocialLogin.addType(SocialType.NAVER, naverConfig);
```
## Steps to add module
add this dependency in `app/build.gradle`

```
implementation 'com.naver.nid:naveridlogin-android-sdk:4.2.0'
```

## Config Objects
```
naver(getString(R.string.naver_api_id),
                    getString(R.string.naver_api_secret),
                    getString(R.string.app_name))
```
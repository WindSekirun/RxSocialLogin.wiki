## Steps to add module
add this dependency in `app/build.gradle`

```
implementation 'com.google.android.gms:play-services-auth:15.0.0'
implementation 'com.google.firebase:firebase-auth:15.0.0'
```

## Config Objects
```Java
val githubConfig = GithubConfig.Builder()
                .setClientId(getString(R.string.github_api_key))
                .setClientSecret(getString(R.string.github_api_secret))
                .build()

RxSocialLogin.addType(PlatformType.GITHUB, githubConfig)
```

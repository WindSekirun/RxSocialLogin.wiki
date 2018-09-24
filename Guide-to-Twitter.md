## Steps to add module
add this dependency in `app/build.gradle`

```
implementation 'com.twitter.sdk.android:twitter:3.3.0'
```

## Config Objects
```
val twitterConfig = TwitterConfig.Builder()
                .setConsumerKey(getString(R.string.twitter_api_id))
                .setConsumerSecret(getString(R.string.twitter_api_secret))
                .build()

RxSocialLogin.addType(PlatformType.TWITTER, twitterConfig)
```

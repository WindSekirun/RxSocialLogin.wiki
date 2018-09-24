## Steps to add module
add this dependency in `app/build.gradle`

```
implementation 'com.twitter.sdk.android:twitter:3.3.0'
```

## Config Objects
```Java
TwitterConfig twitterConfig = new TwitterConfig.Builder()
                .setConsumerKey("<YOUR-API-KEY>")
                .setConsumerSecret("<YOUR-API-KEY>")
                .build();


RxSocialLogin.addType(SocialType.TWITTER, twitterConfig);
```

## Config Objects
```
val twitchConfig = TwitchConfig.Builder()
                .setClientId(getString(R.string.twitch_api_key))
                .setClientSecret(getString(R.string.twitch_api_secret))
                .setRedirectUri("http://example.com/oauth/callback")
                .setRequireEmail()
                .build()

RxSocialLogin.addType(PlatformType.TWITCH, twitchConfig)
```
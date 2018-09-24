## Config Objects
```
val yahooConfig = YahooConfig.Builder()
                .setClientId(getString(R.string.yahoo_api_key))
                .setClientSecret(getString(R.string.yahoo_api_secret))
                .setRedirectUri("http://example.com")
                .build()

RxSocialLogin.addType(PlatformType.YAHOO, yahooConfig)
```
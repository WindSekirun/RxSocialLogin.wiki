## Config Objects
```
val disqusConfig = DisqusConfig.Builder()
                .setClientId(getString(R.string.disqus_api_key))
                .setClientSecret(getString(R.string.disqus_api_secret))
                .setRedirectUri("http://www.example.com/oauth_redirect")
                .build()

RxSocialLogin.addType(PlatformType.DISQUS, disqusConfig)
```
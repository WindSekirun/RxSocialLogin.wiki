## Config Objects
```
val wordpressConfig = WordpressConfig.Builder()
                .setClientId(getString(R.string.wordpress_api_key))
                .setClientSecret(getString(R.string.wordpress_api_secret))
                .setRedirectUri("http://example.com/oauth/callback")
                .build()

RxSocialLogin.addType(PlatformType.WORDPRESS, wordpressConfig)
```
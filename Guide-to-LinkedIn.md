## Config Objects
```
val linkedinConfig = LinkedinConfig.Builder()
                .setRedirectUri("http://example.com/oauth/callback")
                .setRequireEmail()
                .setClientId(getString(R.string.linkedin_api_key))
                .setClientSecret(getString(R.string.linkedin_api_secret))
                .build()

RxSocialLogin.addType(PlatformType.LINKEDIN, linkedinConfig)
```
## Config Objects
```
LinkedinConfig linkedinConfig = new LinkedinConfig.Builder()
                .setClientId("<YOUR CLIENT ID>")
                .setClientSecret("<YOUR CLIENT SECRET>")
                .setRequireEmail()
                .setRedirectUri("http://example.com/oauth/callback")
                .build();

RxSocialLogin.addType(SocialType.LINKEDIN, linkedinConfig);
```
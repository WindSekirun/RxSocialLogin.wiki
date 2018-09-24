## Config Objects
```
YahooConfig yahooConfig = new YahooConfig.Builder()
                .setClientId("<YOUR CLIENT ID>")
                .setClientSecret("<YOUR CLIENT SECRET>")
                .setClearCookies(true)
                .setRedirectUri("http://example.com/oauth/callback")
                .build();

RxSocialLogin.addType(SocialType.YAHOO, yahooConfig);
```
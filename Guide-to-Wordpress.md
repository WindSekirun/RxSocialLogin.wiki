## Config Objects
```
WordpressConfig wordpressConfig = new WordpressConfig.Builder()
                .setClientId("<YOUR CLIENT ID>")
                .setClientSecret("<YOUR CLIENT SECRET>")
                .setClearCookies(true)
                .setRedirectUri("http://example.com/oauth/callback")
                .build();

SocialLogin.addType(SocialType.WORDPRESS, wordpressConfig);
```
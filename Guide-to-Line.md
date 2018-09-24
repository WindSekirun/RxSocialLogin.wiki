## Config Objects
```Java
val lineConfig = LineConfig.Builder()
                .setChannelId(getString(R.string.line_api_channel))
                .build()

RxSocialLogin.addType(PlatformType.LINE, lineConfig)
```
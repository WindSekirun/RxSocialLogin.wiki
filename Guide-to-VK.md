## Steps to add module
add this dependency in `app/build.gradle`

```
implementation 'com.vk:androidsdk:1.6.9'
```

## Config Objects
```kotlin
val vkConfig = VKConfig.Builder()
                .setRequireEmail()
                .build()

RxSocialLogin.addType(PlatformType.VK, vkConfig)
```

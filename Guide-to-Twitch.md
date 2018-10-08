## Config Objects
```
twitch(getString(R.string.twitch_api_key),
                    getString(R.string.twitch_api_secret),
                    getString(R.string.twitch_redirect_uri)) {
                requireEmail = true
                activityTitle = "Login to Twitch"
            }
```
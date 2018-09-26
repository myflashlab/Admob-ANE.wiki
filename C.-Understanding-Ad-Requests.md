When using Admob, you can decide what genre Ads should have based on your preferences. Everytime you want to load an ad in your app, you are creating an [AdRequest](https://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/admob/AdRequest.html) object in which you can optionally set many different parameters so Admob can know what type of ad content you are more interested to show in your app.

We will see how ad requests are sent in [**Managing Banner Ads**](https://github.com/myflashlab/Admob-ANE/wiki/D.-Managing-Banner-Ads) and [**Managing Interstitial Ads**](https://github.com/myflashlab/Admob-ANE/wiki/E.-Managing-Interstitial-Ads) or [**Managing RewardedVideo Ads**](https://github.com/myflashlab/Admob-ANE/wiki/G.-Managing-RewardedVideo-Ads) but this page is to inform you about the power of ```AdRequest``` object in customizing ads.

For more details about what parameters you have access to when sending an ad request, please read the [documentation here](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/admob/AdRequest.html). Following is a list of most important properties.

* gender (*deprecated*)
* isDesignedForFamilies *(works on Android only)*
* keywords
* location
* requestAgent
* tagForChildDirectedTreatment
* userBirthday (*deprecated*)
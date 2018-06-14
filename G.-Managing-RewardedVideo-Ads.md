To load a [RewardedVideo Ad](https://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/admob/ApiRewardedVideo.html), you must have [initialized the Admob ANE](https://github.com/myflashlab/Admob-ANE/wiki/B.-Initialization-and-Listeners). The main reason for using this type of Ad is to allow your users to watch an advertising video clip for a few seconds in trade for a game coin or as called officially, *rewards*. RewardedVideo Ad API will dispatch a [AdMobEvents.AD_DELIVER_REWARD](https://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/admob/AdMobEvents.html#AD_DELIVER_REWARD) event when the user has watched the video clip fully.

**NOTE:** Requesting an ad can be customized. To learn more about the possible properties, [read here](https://github.com/myflashlab/Admob-ANE/wiki/C.-Understanding-Ad-Requests).

```actionscript
// don't forget to initialize the Admob first
// https://github.com/myflashlab/Admob-ANE/wiki/B.-Initialization-and-Listeners

AdMob.api.rewardedVideo.addEventListener(AdMobEvents.AD_DELIVER_REWARD, onDeliverReward);

var adRequest:AdRequest = new AdRequest();

AdMob.api.rewardedVideo.loadAd(adRequest, "ca-app-pub-9202401623205742/3427670519");

// now, you must wait for the banner to load before you can show it.
// of course you can show the video in other times! The only thing you
// should be careful with, is to pre-load the Ad so when you want to
//show it, it will be quickly available.

private function onAdLoaded(e:AdMobEvents):void
{
	if (e.adType == AdMob.AD_TYPE_REWARDED_VIDEO)
	{
		// Your Ad is ready to be shown. show it whenever you like!
		if(AdMob.api.rewardedVideo.isReady)
		{
			AdMob.api.rewardedVideo.show();
		}
	}
}

private function onDeliverReward(e:AdMobEvents):void
{
	trace("onDeliverReward Type: " + e.rewardType + " amount: " + e.rewardAmount);
}
```
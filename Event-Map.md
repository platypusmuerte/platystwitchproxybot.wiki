# Event Map

This screen is where you map Twitch events to Mix It Up commands.

Use the parameters that are passed along with the command, to make further determination if you want to trigger the command or not.

## Events

The following events and corresponding data sets are observed:

- onPrivmsg (**note: this is chat message**)
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, message
- onFollow
	- action, user
- onHosted (**note: this is when you are hosted**)
	- action, channel, byChannel, auto, viewers
- onChannelPoints
	- action, user, cost, imgURL, title
- onSub
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, subInfo.isPrime, subInfo.months, subInfo.planName, subInfo.stream, subInfo.message
- onResub
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, subInfo.isPrime, subInfo.message, subInfo.months, subInfo.plan, subInfo.planName, subInfo.streak
- onRaid
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, raidInfo.count
- onAction
	- action, channel, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, message
- onBan
	- action, user
- onBitsBadgeUpgrade
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, upgradeInfo.threshold
- onChatClear
	- none sent
- onCommunityPayForward
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, forwardInfo.originalGifterDisplayName
- onCommunitySub
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, subInfo.gifter, subInfo.count, subInfo.plan
- onEmoteOnly
	- action, enabled
- onFollowersOnly
	- action, enabled, delay
- onGiftPaidUpgrade
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, subInfo.gifter, subInfo.plan
- onHost (**note: assume this is when you host someone**)
	- action, channel, target, viewers
- onHostsRemaining
	- action, channel, numberOfHosts
- onJoin (**note: when a user connects to the channel**)
	- action, user
- onPart (**note: when a user disconnects from the channel**)
	- action, user
- onPrimeCommunityGift
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, subInfo.gifter, subInfo.name
- onPrimePaidUpgrade
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, subInfo.plan
- onR9k (**note: wtf is r9k? anyone?**)
	- action, enabled
- onRaidCancel
	- action, broadcaster, ismod, issub, isvip, isfounder, ispremium
- onRitual (**note: would love to know wth this is... we sacrifice ppl on Twitch or something?**)
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, ritualInfo.ritualName, ritualInfo.message
- onSlow
	- action, enabled, delay
- onStandardPayForward
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, forwardInfo.displayName, forwardInfo.originalGifterDisplayName, forwardInfo.recipientDisplayName
- onSubExtend
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, subInfo.plan, subInfo.months
- onSubGift
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, subInfo.gifter, subInfo.gifterGiftCount, subInfo.isPrime, subInfo.months, subInfo.planName, subInfo.streak, subInfo.message
- onSubsOnly
	- action, enabled
- onTimeout
	- action, user, duration
- onUnhost
	- action, none sent
- onWhisper
	- action, user, broadcaster, ismod, issub, isvip, isfounder, ispremium, message
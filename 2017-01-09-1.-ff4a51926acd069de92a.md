# 9 January 2017 - ff4a51926acd069de92a

**Keep in mind that this page is a work in progress, changes are being made constantly.**

## Build Version Changed (obviously ;)!)
* `17088` -> `17139`

## New Strings
* `BUNDLE_READY_TITLE: "Augment Complete"`
* `BUNDLE_READY_BODY: "Restart Discord for some improvements!"`
* `BUNDLE_READY_RESTART: "Restart"`
* `BUNDLE_READY_LATER: "Not now"`
* `SELF_XSS_HEADER: "Hold Up!"`
* `SELF_XSS_LINE_1: "If someone told you to copy/paste something here you have an 11/10 chance you're being scammed."`
* `SELF_XSS_LINE_2: "Pasting anything in here could give attackers access to your Discord account."`
* `SELF_XSS_LINE_3: "Unless you understand exactly what you are doing, close this window and stay safe."`

## Updated Strings
|4aad9ccfe5a10e5f2a1b|ff4a51926acd069de92a|
|---------------------------|------------------------------|
|`ADD_FRIEND_SUCCESS: "Success! Your friend request to **{discordTag}** is being escorted by the most elite Discord samurai."`|`ADD_FRIEND_SUCCESS: "Success! Your friend request to **!!{discordTag}!!** is being escorted by the most elite Discord samurai."`|
|`ADD_FRIEND_ERROR_INVALID_DISCORD_TAG: "**{discordTag}** has hired a samurai to slay all friend requests. You'll have to ask them to add you."`|`ADD_FRIEND_ERROR_INVALID_DISCORD_TAG: "**!!{discordTag}!!** has hired a samurai to slay all friend requests. You'll have to ask them to add you."`|

## Console (ctrl + shift + i) Changes
* `localStorage` can no longer be used in the console.
* New popups telling you not to randomly run code in the console.

## Screenshots of Changes
* Console Changes. First image depicts the `localStorage` variable no longer working. Second image is the popups about randomly running code.

![LOCALSTORAGE](http://i.imgur.com/DrgyPTg.png)
![POPUPS](http://i.imgur.com/QIxGOuv.png)
# 24 December 2016 - cbcc4d7f0d032c8af057

**Keep in mind that this page is a work in progress, changes are being made constantly.**

## Build Version Changed (obviously ;)!)
* `16808` -> `16815`

## New `isEmojiFiltered` function
* This function does the following checks:
* 1. Check if there's a guildid (AKA if we're in a server)
* 2. Check if it's a text channel
* 3. Check to see if the function's guild id is equal to the current guild id of the Discord window
* 4. See if the `USE_EXTERNAL_EMOJIS` permission is enabled.
```javascript
isEmojiFiltered: function(e, t) {
    var n = o["default"].getCurrentUser();
    if (!e.guildId) return !1;
    if (t.type !== l.ChannelTypes.GUILD_TEXT) return !1;
    var a = e.guildId === t.getGuildId(),
        i = E["default"].can(l.Permissions.USE_EXTERNAL_EMOJIS, n, t);
    return !a && !i
},
```

## Small changes to the usage of `onBlur`
* Honestly too minor to mention, as it's mostly just re-structuring. Can be found here: https://github.com/DJScias/Discord-Datamining/commit/6754980c59ef7e9386c5322b9d19dd0245f13ca3#diff-9f382d7d806e59665f26f3de0ffcfb41R127606
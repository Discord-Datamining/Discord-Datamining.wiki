# 6 January 2017 - 4aad9ccfe5a10e5f2a1b

**Keep in mind that this page is a work in progress, changes are being made constantly.**

## Build Version Changed (obviously ;)!)
* `17003` -> `17088`

## New Variables
* `NOTIFICATION_CREATE: "NOTIFICATION_CREATE"`
* `GET_SELECTED_VOICE_CHANNEL: null`
* `VOICE_CHANNEL_SELECT: null`
* `NOTIFICATION_CREATE: null`

## New Functions
* Still unsure what the below code block entirely does
```javascript
}, t.prototype.onVoiceChannelSelect = function(e) {
    var t = e.guildId,
        n = e.channelId;
    return this.dispatchToSubscriptions(V.RPCEvents.VOICE_CHANNEL_SELECT, {}, {
        channel_id: n,
        guild_id: t
    }), !1
}, t.prototype.onNotificationCreate = function(e) {
    var t = e.channelId,
        n = e.message,
        a = e.icon,
        i = e.title,
        r = e.body;
    return this.dispatchToSubscriptions(V.RPCEvents.NOTIFICATION_CREATE, {}, {
        channel_id: t,
        message: (0, W.transformInternalTextMessage)(n),
        icon: (0, W.getRemoteIconURL)(a),
        title: i,
        body: r
    }), !1
},
```
```javascript
VOICE_CHANNEL_SELECT: function(e) {
    return ie.onVoiceChannelSelect(e)
},
NOTIFICATION_CREATE: function(e) {
    return ie.onNotificationCreate(e)
}
```
```javascript
}, s[Z.RPCCommands.GET_SELECTED_VOICE_CHANNEL] = {
    scope: Z.OAuth2Scopes.RPC,
    handler: function() {
        var e = j["default"].getVoiceChannelId();
        return null != e ? A["default"].getChannel(e) : null
    }
},
```

## Change to Desktop Notifications (assumed)
* I'm assuming (not confirmed) that below is a change in handling of Desktop Notifications. Below is before and after.
```javascript
if (!ne || e.id !== F["default"].getChannelId()) {
    if (e.isManaged() && (t.type === J.MessageTypes.RECIPIENT_ADD || t.type === J.MessageTypes.RECIPIENT_REMOVE)) return;
    te.disabledSounds.indexOf($) === -1 && g.playSound($, ee);
    var a = X["default"].getName(e.guild_id, e.id, n);
    switch (e.type) {
        case J.ChannelTypes.GUILD_TEXT:
            a = a + " (#" + e + ")";
            break;
        case J.ChannelTypes.GROUP_DM:
            var i = e.isManaged() && n.bot && a == e;
            i || (a = a + " (" + e + ")")
    }
    var r = t.content;
    if (t.type !== J.MessageTypes.DEFAULT && (r = y["default"].stringify(t), null == r)) return console.warn("SystemMessageUtils.stringify(...) could not convert", t), !1;
    var o = v["default"].unparse(r, e.id);
    if (!o.length && t.attachments.length) {
        var s = t.attachments[0].filename;
        o = Q["default"].Messages.NOTIFICATION_BODY_ATTACHMENT.format({
            filename: s
        })
    }
    if (!o.length && t.embeds.length) {
        var E = t.embeds[0];
        if (null != E.description) o = null != E.title ? E.title + ": " + E.description : E.description;
        else if (null != E.title) o = E.title;
        else if (null != E.fields) {
            var l = E.fields[0];
            o = l.name + ": " + l.value
        }
    }
    R["default"].showNotification(n.getAvatarURL(), a, o, {
        tag: e.id,
        onClick: function() {
            window.focus(), h["default"].transitionTo(J.Routes.CHANNEL(e.isPrivate() ? J.ME : e.guild_id, e.id))
        }
    })
}
return !1
```
```javascript
if (ne && e.id === F["default"].getChannelId()) return !1;
if (e.isManaged() && (t.type === J.MessageTypes.RECIPIENT_ADD || t.type === J.MessageTypes.RECIPIENT_REMOVE)) return !1;
var a = X["default"].getName(e.guild_id, e.id, n);
switch (e.type) {
    case J.ChannelTypes.GUILD_TEXT:
        a = a + " (#" + e + ")";
        break;
    case J.ChannelTypes.GROUP_DM:
        var i = e.isManaged() && n.bot && a == e;
        i || (a = a + " (" + e + ")")
}
var r = t.content;
if (t.type !== J.MessageTypes.DEFAULT && (r = y["default"].stringify(t), null == r)) return console.warn("SystemMessageUtils.stringify(...) could not convert", t), !1;
var o = v["default"].unparse(r, e.id);
if (!o.length && t.attachments.length) {
    var s = t.attachments[0].filename;
    o = Q["default"].Messages.NOTIFICATION_BODY_ATTACHMENT.format({
        filename: s
    })
}
if (!o.length && t.embeds.length) {
    var E = t.embeds[0];
    if (null != E.description) o = null != E.title ? E.title + ": " + E.description : E.description;
    else if (null != E.title) o = E.title;
    else if (null != E.fields) {
        var l = E.fields[0];
        o = l.name + ": " + l.value
    }
}
var _ = n.getAvatarURL();
return A["default"].dirtyDispatch({
    type: J.ActionTypes.NOTIFICATION_CREATE,
    channelId: e.id,
    message: t,
    icon: _,
    title: a,
    body: o
}), te.desktopType !== J.DesktopNotificationTypes.NEVER && (te.disabledSounds.indexOf($) === -1 && g.playSound($, ee), void R["default"].showNotification(_, a, o, {
    tag: e.id,
    onClick: function() {
        window.focus(), h["default"].transitionTo(J.Routes.CHANNEL(e.isPrivate() ? J.ME : e.guild_id, e.id))
    }
}))
```
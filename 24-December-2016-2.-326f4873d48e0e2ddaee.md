# 24 December 2016 - 326f4873d48e0e2ddaee

**Keep in mind that this page is a work in progress, changes are being made constantly.**

## Build Version Changed (obviously ;)!)
* `16815` -> `16840`

## `generatePermissionSpec` moved to seperate function
* Not **entirely** sure what this does, but I assume it has something to do with generating the permissions for the current server.
** It was moved to its own function `getInitialState`.
```javascript
getInitialState: function() {
    return {
        permissionSpec: U["default"].generatePermissionSpec()
    }
},
```

## ChannelSettingsModalPermissions's `componentWillMount` function refactored to `getInitialState`
* The below was changed from `componentWillMount` to a new function called `getInitialState`
```javascript
componentWillMount: function() {
   K = F["default"].generateChannelGeneralPermissionSpec(), W = F["default"].generateChannelTextPermissionSpec(), z = F["default"].generateChannelVoicePermissionSpec()
```
* This is the new function:
```javascript
getInitialState: function() {
    return {
        generalPermissionSpec: F["default"].generateChannelGeneralPermissionSpec(),
        textPermissionSpec: F["default"].generateChannelTextPermissionSpec(),
        voicePermissionSpec: F["default"].generateChannelVoicePermissionSpec()
    }
},
```

## Three permission-related variables changed
* Three, previously, unknown permission-related variables were changed to have more of a 'understandable' variable name (keep in mind that K, W and z are variables that change every build, so even if you've seen them in the code before they probably don't have the same usage in this build anymore).
```javascript
r = [K, e.type === w.ChannelTypes.GUILD_TEXT ? W : z],
```
* This become the following:
```javascript
r = [this.state.generalPermissionSpec, e.type === w.ChannelTypes.GUILD_TEXT ? this.state.textPermissionSpec : this.state.voicePermissionSpec],
```
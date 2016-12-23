# 22 December 2016 - 2467ea7beed931194b02

**Keep in mind that this page is a work in progress, changes are being made constantly.**

## Desktop: CDN now saves JPG as WEBP (REMOVED!)
* The code handling serving JPG as WEBP on desktops has been removed as of this build.
```javascript
function r(e, t, n, a, i) {
    var r = arguments.length > 5 && void 0 !== arguments[5] ? arguments[5] : "jpg";
    if (null != a) {
        var o = void 0,
            s = "cdn.discordapp.com";
        return o = s ? location.protocol + "//" + s + "/" + t + "/" + n + "/" + a + "." + r : location.protocol + "//canary.discordapp.com/api" + e(n, a), null != i && (o = o + "?size=" + i), o
    }
}
```
* The return used to be the following:
```javascript
return s ? ("jpg" === r && T["default"].isDesktop() ? r = "webp" : "jpg" === r && (r = "png"), o = location.protocol + "//" + s + "/" + t + "/" + n + "/" + a + "." + r) : o = location.protocol + "//canary.discordapp.com/api" + e(n, a), null != i && (o = o + "?size=" + i), o`
```

## Avatar Code 2x Avatar Size Parameter Removed
* The endpoint code for avatars has changed the parameter `2 * N.AVATAR_SIZE` to `null` as seen below:
```javascript
r(N.Endpoints.AVATAR, "avatars", t, n, 2 * N.AVATAR_SIZE, o)
```
```javascript
r(N.Endpoints.AVATAR, "avatars", t, n, null, o)
```
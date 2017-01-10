# 29 December 2016 - 17b49a9d05ecb2de92db

**Keep in mind that this page is a work in progress, changes are being made constantly.**

## Build Version Changed (obviously ;)!)
* `16840` -> `16858`

## Additions to permission array
* Both the `MANAGE_EMOJIS` and `ADD_REACTIONS` permissions were added to the permission array. 
```javascript
{
	title: h["default"].Messages.MANAGE_EMOJIS,
	flag: b.Permissions.MANAGE_EMOJIS
},
```
```javascript
{
	title: h["default"].Messages.ADD_REACTIONS,
	flag: b.Permissions.ADD_REACTIONS
},
```
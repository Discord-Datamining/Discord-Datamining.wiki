# 4 January 2017 - b3d1bdfb87d503975d1b

**Keep in mind that this page is a work in progress, changes are being made constantly.**

## Build Version Changed (obviously ;)!)
* `16948` -> `17003`

## Nitro Since Date Added
* When hovering over users their nitro badge, it will now display the starting date of their Nitro subscription.
* A lot of mentions in the code about `premium` have been changed to `premiumSince`.
* **Note: Keep in mind these dates are timezone dependent. Depending on where you live the subscription date of users may be on a day before or after yours.**

|1f568b5801ebc8f5adcc|b3d1bdfb87d503975d1b|
|---------------------------|------------------------------|
|`PREMIUM_BADGE_TOOLTIP: "Discord Nitro Subscriber"`|`PREMIUM_BADGE_TOOLTIP: "Discord Nitro Subscriber since {date, date, medium}"`|

## Screenshots of Changes
### Nitro Since Date Added + Timezone differences
UTC+1 (CET)             |  UTC+11 (AEDT)
:-------------------------:|:-------------------------:
![TIMEZONE2](http://i.scias.net/586dc346738ea.png)  |  ![TIMEZONE1](https://cdn.discordapp.com/attachments/217764019661045761/266413833122217985/unknown.png)
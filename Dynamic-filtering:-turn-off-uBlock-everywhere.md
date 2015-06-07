[Back to "Dynamic-filtering"](https://github.com/chrisaljoudi/uBlock/wiki/Dynamic-filtering)

***

The ability to turned off uBlock everywhere has been requested many times: [#40](https://github.com/chrisaljoudi/uBlock/issues/40), [#403](https://github.com/chrisaljoudi/uBlock/issues/403).

I wasn't really planning to provide this functionality as I fail to see why it should be implemented in uBlock when the browsers themselves offer this ability through the disabling of extensions.

In any case, the ability to "disable" uBlock everywhere is now available, as a side effect of the ability to create a global `allow` rule for all network requests:

![Allow everything everwhere](https://cloud.githubusercontent.com/assets/585534/6097114/04368716-af7e-11e4-8ca8-49ffdaa49fa6.png)

Though it's more "allow everything from everywhere", it's as good as "globally turn off uBlock". You can revert it by clicking on the eraser button.

_**Important Addendum:**_ The above is no longer correct. According to gorhill: "This is a suggested workaround which may and may not work depending on whether there are current dynamic rules in use, and since now there is strict blocking (wiki was written before strict blocking), strict blocking has precedence over dynamic filtering for doc request."
<br>source: https://github.com/gorhill/uBlock/issues/255#issuecomment-106779773

In other words, all sites that are filtered to block the entire domain will still not work even with this workaround when strict blocking is enabled (which is recommended).
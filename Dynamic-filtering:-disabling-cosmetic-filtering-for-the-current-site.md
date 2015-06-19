[Back to "Dynamic-filtering"](https://github.com/chrisaljoudi/uBlock/wiki/Dynamic-filtering)

***

It is possible to disable cosmetic filtering for the current site without completely disabling uBlock.  This can be accomplished using dynamic filtering.  Specifically, just add a simple `allow` rule (green) for the current site:

![Toggling on/off cosmetic filtering](https://raw.githubusercontent.com/chrisaljoudi/uBlock/master/doc/img/df-turn-off-cosmetic.gif)<br>
<sup>Only `twitter.com` is whitelisted, `google-analytics.com` is still blocked.</sup>

Using an `allow` rule for the current site will disable network **and** cosmetic filtering for the 1st-party domain.

**_Advanced Mode_** can be enabled from the _Settings_ tab in uBlock's dashboard by checking the _"I am an advanced user"_ item.

**Enable at your own risk.**

## Please Read the [Wiki](https://github.com/chrisaljoudi/uBlock/wiki)
<table><tr><td width="130" align="center">
<img src="http://i.imgur.com/3kJFgHX.jpg" float="right" width="96" height="96">
</td><td>
<p><b>Before enabling <i>Advanced Mode</i>, please read all the documentation. This is important.</b></p>

<p>If you use advanced features without fully understanding them, uBlock <i>probably <b>will</b></i>
behave in ways unexpected to you.
</tr></table>

If you think the wiki needs more work, you are more than welcome to contribute. Look for the gray <kbd>Edit</kbd> button on any wiki page — here is what it looks like: ![Edit button](http://i.imgur.com/RElN8kr.png)

If you do not see this button, you can [suggest your edit in the issue tracker](https://github.com/chrisaljoudi/uBlock/issues) instead.

## Differences

### Dynamic filtering

Dynamic filtering ([quick guide](https://github.com/chrisaljoudi/uBlock/wiki/Dynamic-filtering:-quick-guide)) is available only in _Advanced Mode_.

Novice users could easily mess up uBlock's filtering with dynamic filtering, so it is not available by default.

On the other hand, if you are familiar with [RequestPolicy](https://requestpolicycontinued.github.io/), then you should have no problem dealing with dynamic filtering.

**Important note:** The dynamic filtering engine is completely turned off when you uncheck the setting _"I am an advanced user"_. Your dynamic filtering rules are kept intact, in case you re-enable _Advanced Mode_ at a later time.

### Ability to filter behind-the-scene network requests

See ["Behind-the-scene network requests"](https://github.com/chrisaljoudi/uBlock/wiki/Behind-the-scene-network-requests).
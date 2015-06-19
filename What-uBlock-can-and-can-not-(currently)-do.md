#### "uBlock is just a stripped-down version of HTTP Switchboard".
uBlock started off by extracting the pattern-filtering engines (net and cosmetic filters) from [HTTP Switchboard](https://github.com/gorhill/httpswitchboard#http-switchboard-for-chromium) ("HTTPSB").  These engines needed more work to bring them to maturity.  Most of that work won't be ported back to HTTPSB.  See ["The road ahead for HTTPSB"](https://github.com/gorhill/httpswitchboard/issues/378) for details.

#### "The memory usage is not actually ABP's fault, _EasyList_ has 40,000+ lines of rules that all have to be parsed by ABP".

uBlock also parses _EasyList_, _EasyPrivacy_, _Malware domains_ lists, 
and _Peter Lowes's Ad server_ list out of the box, yet uses less than half the 
memory of [Adblock Plus](https://adblockplus.org/) ("ABP"), which is itself much more efficient than 
[AdBlock](https://getadblock.com/) (this is what gorhill stated he measured on Chromium-based browsers).

#### "uBlock has all the features ABP has!"

uBlock is its own thing, it doesn't try to be Adblock Plus or any other extension.

The `$document` filter option is not supported, see [issue #405](https://github.com/chrisaljoudi/uBlock/issues/405).  When this was last checked, there were 13 `$document` filters in _EasyList_.

**Note:** Not supporting the `$document` filter option has **nothing** to do with uBlock being more efficient than ABP.  It was a principle thing: the purpose of the `$document` filter option was seen as a way to disable a blocker on a specific site.  Need supporting documentation if this is the only use the `$document` filter option.

#### "ABP has all the features uBlock has!"
uBlock currently offers you more:

- [Extends the filter syntax](https://github.com/chrisaljoudi/uBlock/wiki/Filter-syntax-extensions).
- [Local mirroring](https://github.com/chrisaljoudi/uBlock/wiki/Experimental-features#privacy-exposure-reduction-local-mirroring), a currently experimental but promising feature.
- [Dynamic filtering](https://github.com/chrisaljoudi/uBlock/wiki/Dynamic-filtering), the ability to point-and-click to filter on/off `script` and `iframe` tags, on a 1st- or 3rd-party basis.  This is a [key feature](https://github.com/chrisaljoudi/uBlock/wiki/Dynamic-filtering---examples) of uBlock.
- Element picker is more modern.
- Let you select most common filter lists out of the box, without the need to import them first.
- Supports hosts files (hostnames are translated into the equivalent of `||www.example.com^`).
- Ability to whitelist a single web page, or a whole section of a web site.
- Ability to not load cosmetic filters (saves lot of memory), but this currently is applied to custom filters as well, which may not be ideal.
- Ability to quickly determine how many hosts are connected and how many are blocked.  These are very important features.

#### "uBlock has a smaller memory footprint than Ghostery or Disconnect."

Last time anyone checked, uBlock had a **_larger_** memory footprint than both 
[Ghostery](https://www.ghostery.com) and [Disconnect](/disconnectme/disconnect).  That was for each extesion's own memory footprint.  No one looked into the contributions to the memory footprint added to each web page.

#### "uBlock has a smaller CPU footprint than Ghostery or Disconnect."

No one has reported any benchmark results regarding CPU footprint.

Keep in mind that uBlock, like Adblock Plus, Adblock Edge, Adguard, and some others, allows users to enter their own filters, something not possible with Ghostery or Disconnect.

[uBlock](https://addons.mozilla.org/firefox/addon/ublock/), [Disconnect](https://addons.mozilla.org/firefox/addon/disconnect/), and [Adblock Plus](https://adblockplus.org/) are licensed under [GPL](http://www.gnu.org/licenses/gpl-3.0.html).  [Adblock Edge](https://addons.mozilla.org/firefox/addon/adblock-edge/) is licensed under [MPL](https://www.mozilla.org/MPL/2.0/).  [Ghostery](https://addons.mozilla.org/firefox/addon/ghostery/) is licensed under a [custom license](https://addons.mozilla.org/firefox/addon/ghostery/license/).
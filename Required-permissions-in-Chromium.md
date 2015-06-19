### "Access your data on all web sites"

This is necessary to:
- Inspect all net requests so that they can be canceled if needed.
    - Only on http and https URL addresses.

See code:

- [chrome.webRequest](https://github.com/chrisaljoudi/uBlock/search?q=%22chrome.webRequest%22&type=Code)

### "Access your tabs and browsing activity"

This is necessary to:

- Create new tabs (when you click on a filter list, to see its content)
- Detect when a tab is added or removed:
- Update badge
- Flush from memory internal data structures
- Find out which tab is currently active (to fill popup menu with associated stats/settings)
- Inject the element picker script
- Implement the popup-blocker

See code:

- [chrome.tabs](https://github.com/chrisaljoudi/uBlock/search?q=%22chrome.tabs%22&type=Code)
- [chrome.webNavigation](https://github.com/chrisaljoudi/uBlock/search?q=%22chrome.webNavigation%22&type=Code)

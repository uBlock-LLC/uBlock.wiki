### Access your data on all web sites

This is required to:
- Inspect all net requests so they can be canceled if needed.
    - Only on http and https URL addresses.

See code:

- [chrome.webRequest](https://github.com/chrisaljoudi/uBlock/search?q=%22chrome.webRequest%22&type=Code)

### Access your tabs and browsing activity

This is required to:

- Create new tabs (when clicking on a filter list, to see its content)
- Detect when a tab is added or removed
- Update the toolbar icon badge
- Flush internal data structures from memory
- Determine which tab is currently active (to fill popup menu with associated stats/settings)
- Inject the element picker script
- Implement the popup-blocker

See code:

- [chrome.tabs](https://github.com/chrisaljoudi/uBlock/search?q=%22chrome.tabs%22&type=Code)
- [chrome.webNavigation](https://github.com/chrisaljoudi/uBlock/search?q=%22chrome.webNavigation%22&type=Code)

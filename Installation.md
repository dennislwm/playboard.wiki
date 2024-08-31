# Add a Save to Pinboard Bookmarklet on the iPhone device

This runbook should be performed by the Mobile User.

1. On your iPhone device, open the Safari browser and navigate to [Pinboard.in](https://pinboard.in/howto/#saving).

2. Click the Share menu > Add Bookmark.
  - For the Title, type `Save to Pinboard`.

3. Click Save > Click the Bookmark menu > Click Edit > Select the bookmark `Save to Pinboard`.
  - For the Address, copy and paste the Javascript code below.

```js
javascript:if(document.getSelection){s=document.getSelection();}else{s='';};document.location='https://pinboard.in/add?next=same&url='+encodeURIComponent(location.href)+'&description='+encodeURIComponent(s)+'&title='+encodeURIComponent(document.title)
```

4. Click Done > Click Done > Click Done.

# Add a Save to Pinboard Bookmarklet on the Mac workstation

This runbook should be performed by the Mac User.

1. On your workstation, open the Chrome browser, download and install the [Pinboard Tools Chrome extension](https://chrome.google.com/webstore/detail/pinboard-tools/dpaohcncbmkojcpcjaojcehdlnjfbjkl).

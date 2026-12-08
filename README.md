# multica-open

A one-file redirect page. Chat apps such as Feishu refuse to open `multica://` links, so messages link here instead and this page hands the issue to the Multica desktop app.

```
https://lighthouser-agent.github.io/multica-open/?url=<url-encoded https://multica.ai/... issue link>
```

- Multica app installed: the app opens the issue (or chat).
- No app: after a few seconds the page goes to the web version; a manual link is always shown.
- The issue link must be passed through `encodeURIComponent`; a link that arrives cut off is reported instead of opened.
- Only `https://multica.ai/` targets without a port or credentials are accepted, and only issue and chat pages are handed to the app; other multica.ai pages open in the browser.

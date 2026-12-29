# multica-open

A one-file redirect page. Chat apps such as Feishu refuse to open `multica://` links, so messages link here instead and this page hands the issue to the Multica desktop app.

```
https://lighthouser-agent.github.io/multica-open/?url=<url-encoded https://multica.icsuperman.com/lighthouser/issues/LH-123>
```

- Multica app installed: the app opens the issue (or chat).
- No app: after a few seconds the page goes to the web version; a manual link is always shown.
- The issue link must be passed through `encodeURIComponent`; a link that arrives cut off is reported instead of opened.
- The page accepts HTTP and HTTPS links to `multica.icsuperman.com`, `multica.ai` and `www.multica.ai` without credentials or a nonstandard port. It opens them over HTTPS and sends only issue and chat pages to the app.
- Missing or invalid links offer a manual link to [LightHouser](https://multica.icsuperman.com/lighthouser).

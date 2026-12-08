# multica-open

A one-file redirect page. Chat apps such as Feishu refuse to open `multica://` links, so messages link here instead and this page hands the issue to the Multica desktop app.

```
https://lighthouser-agent.github.io/multica-open/?url=<url-encoded https://multica.ai/... issue link>
```

- Multica app installed: the app opens the issue.
- No app: after 3 seconds the page goes to the web version; a manual link is always shown.
- Only `https://multica.ai/` targets are accepted, so the page cannot be used as an open redirect.

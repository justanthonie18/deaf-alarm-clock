# Visual & vibration alarm clock

A browser-based alarm for people who do not rely on sound: full-screen flashing, optional device vibration, and optional browser notifications.

Open `index.html` in a modern browser, set a time, and arm the alarm. Keep the tab open until it fires.

## Publish to GitHub (one-time setup)

From this folder, after [installing `gh`](https://cli.github.com/) and logging in:

```bash
gh auth login
gh repo create deaf-alarm-clock --public --source=. --remote=origin --push
```

Use another repo name if `deaf-alarm-clock` is already taken on your account.

## Privacy

Runs entirely in your browser; no server or tracking.

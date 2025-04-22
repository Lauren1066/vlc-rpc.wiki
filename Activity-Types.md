In `config.js`, where it says `defaultActivityType`, you can change the default activity type from:

```js
ActivityType.Playing
```

to one of the following:

- `ActivityType.Listening`
- `ActivityType.Watching`
- `ActivityType.Competing`

This allows your Discord Rich Presence to show a different context for the media you're interacting with (e.g., **"Listening to..."** instead of **"Playing..."**).

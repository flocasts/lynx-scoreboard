# lynx-scoreboard

Create a Scoreboard Interface to listen to updates from FinishLynx

## Publish new version
1. Update the version in package.json and merge to master.
2. Push a tag named `v` plus that version, for example `git fetch origin && git tag v0.0.11 origin/master && git push origin v0.0.11`.

The tag runs `.github/workflows/publish.yml`, which builds the package and publishes it to GitHub Packages with the workflow's own `GITHUB_TOKEN`. No npm token or repo secret is involved. The job fails without publishing if the tag doesn't match the version in package.json.

## Usage Example
Use "npm run build" to create dist version of example.js
Open terminal and cd to "lynx-scoreboard\dist"
Run command "node example.js"

```javascript
const scoreboard = await LynxScoreboard.listen({
  port: 8080,
  ip: "127.0.0.1",
});

if (scoreboard.isListening) {
  console.log("I am listening!");
}

scoreboard.subscribe("error", (err) => {
  console.log(`Uh oh! There was an error: ${err}`);
});

scoreboard.subscribe("results", (data) => {
  console.log(
    `Received ${data.results.length} results from ${data.event.eventName}`
  );
});

scoreboard.subscribe("directive", (data) => {
  console.log(`Received directive: ${data.title}`);
});

scoreboard.subscribe("stoppedListening", () => {
  console.log(`I stopped listening!`);
});

// Stop listening after 10 seconds
setTimeout(() => scoreboard.stopListening(), 10000);
```

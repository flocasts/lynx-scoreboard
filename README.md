# lynx-scoreboard

Create a Scoreboard Interface to listen to updates from FinishLynx

## Publish new version
If the token stops working, add a new version of the Secret Manager secret flo-npm-token in the build's project. Other repos' builds read the same secret, so the new version changes their token too: use a personal access token (classic) from the deploy machine user with the same scopes (repo, write:packages). GitHub Packages rejects fine-grained tokens. Those builds read `versions/latest`, so they switch as soon as you add the version, and some only build on a release tag. Before adding it, find them with `gh search code --owner flocasts flo-npm-token` and check that the new token can read each `@flocasts` package they install (`curl -fsS -o /dev/null -H "Authorization: Bearer $TOKEN" https://npm.pkg.github.com/@flocasts%2F<package>`). If a build fails after the add, roll back by adding the old value again as a new version. Disabling the new version breaks every build, because `latest` keeps pointing at it. Keep the old version enabled until the new one has run in each of those builds.

Update version in package.json
Merge changes to master branch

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

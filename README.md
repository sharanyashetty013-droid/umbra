# Umbra

![Umbra](docs/thumbnail.jpg)

A daily 3D shadow puzzle on Reddit. Turn the blocks until their shadow fills the outline on the wall, then build your own for the community.

**[Play it on r/PlayUmbra](https://www.reddit.com/r/PlayUmbra/)** · **[Watch the 30s demo](https://www.youtube.com/watch?v=SVIVhCdJkmU)** · **[App page](https://developers.reddit.com/apps/cast-umbra)**

Built for Reddit's Game of the Day Hackathon with Devvit Web, TypeScript and three.js.

## How it plays

| Turn the pieces | Check your result | Build your own |
|---|---|---|
| ![Gameplay](docs/play.jpg) | ![Result](docs/result.jpg) | ![Shape Builder](docs/builder.jpg) |

- A new puzzle every day (UTC), the same for everyone. Monday is gentle, Sunday is tough
- Every puzzle is checked to be solvable, with a computed par
- Streaks earn the Shadowcaster flair. Results show how everyone did, plus a small leaderboard
- "Post my result" adds your score to the comments
- Shape Builder: build 1-3 block pieces, pose the shadow, test it and publish it as a new post
- Each week the most upvoted player shadow becomes the Sunday puzzle, credited to its maker
- A short guided tutorial on first play

## How it works

- The shadow is real: a directional light and shadow map in three.js, not a drawing
- Puzzles come from the date through a seeded generator, and a solver finds the par
- Redis stores streaks, results and leaderboards
- The server replays every move list before saving a score, so scores can't be faked
- A scheduled job posts the new puzzle every day at 00:05 UTC

## Run it

```bash
npm install
npm run login      # log in to Reddit once
npm run dev        # playtest on your test subreddit
```

To try only the game in a browser: `npm run build`, serve `dist/client`, and open `game.html` (it saves to local storage when there's no Reddit server).

**Controls:** swipe or arrow keys to turn, Q/E to twist, tap a piece or press 1-3 to select it, Z to undo.

## Code map

- `src/shared/puzzle.ts`: puzzle generator, rotations, shadow maths, par solver
- `src/client/stage.ts`: three.js scene (light, wall, shadows, animations)
- `src/client/game.ts`: game flow, controls, intro and result screens
- `src/client/builder.ts`: Shape Builder
- `src/client/splash.ts`: the card shown in the feed
- `src/server/routes/api.ts`: init, verified submit, streaks, stats, comments, publishing
- `src/server/routes/scheduler.ts`: daily post and Community Sunday

## License

BSD-3-Clause. Started from Reddit's Devvit three.js template.

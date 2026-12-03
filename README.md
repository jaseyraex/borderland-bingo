# Borderland Bingo Multiplayer V6

## Kick-player fix
- Host KICK actions are validated server-side.
- Removed player sessions are disconnected and removed from room state.
- Host receives success/failure feedback instead of silent failure.
- KICK buttons stop click propagation.

## Deploy
Deploy the frontend and Worker backend from this same package/repository version together. If only the frontend is deployed, the kick action may not be handled by the currently deployed Worker.

Build verification was not completed in this environment because `npm install` timed out.

## Carnival Pop theme update

This update applies the Carnival Pop visual system across the homepage, host/player setup, waiting room, live game board, caller panel, winner announcement, leave-game confirmation, remove-player confirmation, game-ended notice, and app notices/confirmation dialogs.

- Light palette: warm ivory, navy, coral, butter yellow, and teal.
- Dark palette: midnight navy, lighter navy panels, coral, butter yellow, and teal.
- Typography: Fredoka for headings/game elements and Nunito for supporting text.
- The existing `public/borderland-bingo-logo.png` asset is retained unchanged.
- The homepage tagline is now: “Bring your luck. Bring your friends. Let’s BINGO!”
- Browser alert/confirm prompts used by the app have been replaced with theme-aware in-app dialogs.

Deploy by replacing the project files in your repository with this project, then run `npm install` and `npm run build` before deploying the existing Worker configuration. Multiplayer logic and Durable Object architecture are retained.

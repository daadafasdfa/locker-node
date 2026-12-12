# Node liveness — Smart locker access

A small Node liveness project (JavaScript) for this. Opens a parcel locker for the person who placed the order.

The collector looks at the locker camera, the match runs, and the right door pops open.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Build and run

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Gotchas

There is no auth on this endpoint. Put it behind something before you expose it.

## See also

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

Small PRs welcome. Nothing here is set in stone.

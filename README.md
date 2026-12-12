# Proxy voting check (Node liveness, JavaScript)

Verifies a proxy before they cast a vote on someone's behalf. Built for Node liveness in JavaScript.

The proxy records a short selfie that is matched to their registered photo before the vote opens.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Running it

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Worth knowing

There is no auth on this endpoint. Put it behind something before you expose it.

## See also

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Happy to take fixes — open an issue if something looks off.

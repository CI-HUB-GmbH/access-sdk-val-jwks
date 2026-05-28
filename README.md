# access-sdk-val-jwks

Public JWKS for the CI HUB Access SDK demo partner used in VAL-1 (blind documentation validation).

This repo serves a single public key set so the CI HUB stage backend can verify partner JWTs minted by the demo integration in `access-sdk-example-app`. Only public key material lives here.

Pages URL: `https://ci-hub-gmbh.github.io/access-sdk-val-jwks/jwks.json`

Key ID rotation: replace `jwks.json` with the new set; old `kid` can stay listed during the rollover window.

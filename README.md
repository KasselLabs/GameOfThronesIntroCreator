# Game of Thrones Intro Creator

[![Build Status](https://travis-ci.com/KasselLabs/GameOfThronesIntroCreator.svg?branch=develop)](https://travis-ci.com/KasselLabs/GameOfThronesIntroCreator)

**Create your own Game of Thrones opening.**

[Access it here!](https://GameOfThronesIntroCreator.KasselLabs.io/#/)

<p align="center">
  <a target="_blank" href="https://GameOfThronesIntroCreator.KasselLabs.io">
    <img src="./src/assets/img/preview.png"/>
  </a>
</p>

> The things I do for love.

## Development and verification

Use the Node version in `.nvmrc` and run `npm ci`.
Copy `.env.dist` to `.env` for local settings. Use test services for development.
Keep local configuration outside Git. The editor uses Parcel 2 and starts
with `npm start`. Set `APPLICATION_MODE=default` for the hosted editor and configure
the queue and checkout origins. Set `INTROS_API_URL` for the opening store.
Use HTTPS for the checkout.

Run `npm run lint:fix` and `npm test` before release. Use `npm run build` for the
public editor or `npm run build-renderer` for renderer mode. Both commands replace
the contents of `dist` and exclude source maps. Keep the outputs separate.

The editor sends only the page type to analytics. Error reports omit opening
text, email addresses, private links and request data. Payment events must
come from the configured checkout frame.

## Contact

[gameofthrones@kassellabs.io](mailto:gameofthrones@kassellabs.io)

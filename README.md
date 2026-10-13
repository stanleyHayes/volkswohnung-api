# volkswohnung-api

volkswohnung api is an application containing JavaScript. The checked-in dependency manifests use Express, MongoDB via Mongoose. Source modules cover `authentication`, `apartment-review`, `apartment`, `hostel-review`, `hostel-room-occupation`, `hostel-room`, `hostel`, `hotel-review`, `hotel-room-occupation`, `hotel-room`.

## Repository layout

- `src/` — 16 tracked file(s); source examples: `src/controllers/authentication.js`, `src/dao/user.js`.

## Local setup

Run each package setup block from the repository root. For workspace repositories, install dependencies at the root before running application-specific scripts.

Clone this repository and enter its directory:

```sh
git clone https://github.com/stanleyHayes/volkswohnung-api.git
cd volkswohnung-api
```

### Node package: `package.json`

Use Node.js and npm.

```sh
npm install
```

- `npm run dev` — runs the declared `dev` script (`nodemon src/index.js`).
- `npm run start` — runs the declared `start` script (`node src/index.js`).
- The package test script is a placeholder and exits with an error; it does not run an automated test suite.

## Configuration

The application declares `dotenv`. Review environment-variable references in the source and supply your own local values before starting it. Keep credentials out of Git; do not reuse committed credentials.

## Source entry points

- [src/controllers/authentication.js](src/controllers/authentication.js)
- [src/dao/user.js](src/dao/user.js)
- [src/index.js](src/index.js)
- [src/middleware/authentication.js](src/middleware/authentication.js)
- [src/models/apartment-review.js](src/models/apartment-review.js)
- [src/models/apartment.js](src/models/apartment.js)
- [src/models/hostel-review.js](src/models/hostel-review.js)
- [src/models/hostel-room-occupation.js](src/models/hostel-room-occupation.js)

## Development notes

Commands above come from the tracked manifests and source layout. External services and runtime configuration may be required. Documentation updates do not establish that the application is deployed or that its tests pass.

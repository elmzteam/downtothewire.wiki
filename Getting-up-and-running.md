## Requirements:
- `git`
- `node 6.x.x`
- `npm`
- `mongodb`

To install requirements: `brew install git node mongodb` (recommended)

Or download [git](https://git-scm.com/downloads), [node](https://nodejs.org/en/download/current/), and [mongo](https://www.mongodb.com/download-center) manually.

## Setup

1. Clone to your local machine `git clone https://github.com/elmzteam/downtothewire.git`
2. Open directory in terminal
3. Install node packages: `npm install`
4. For admin panel support, export API key: `export AUTH_SECRET=[insert key here]`

## Starting the server

1. Start mongo: `mongod` (background if necessary)
2. Build assets: `gulp build` (optionally `gulp watch`)
3. Run script: `npm start`
4. Visit the homepage at [http://localhost:3000](http://localhost:3000)!

## Troubleshooting

**Before trying the following solutions, try rebuilding node_modules!**

To rebuild, run `rm -rf node_modules && npm install` on the repository's root directory.

Also ensure `node --version` is greater than 6. If it's not, install the latest version of `node 6.x.x`.

### Common errors

> Error: Could not locate the bindings file. Tried:

...Or something similar means you didn't attempt the above. Can be caused by modules being compiled for an older version of node that broke with a node update.

> Error: connect ECONNREFUSED 127.0.0.1:27017

Start mongodb (`mongod`) before running `npm start`

> Styling/images/js aren't showing up

Run `gulp build` to build these assets (no need for server restart)

> Missing authentication variable. Authentication will be unavailable.

Export API key in order to use admin functionality: `export AUTH_SECRET=[insert key here]`

> TypeError: Cannot read property 'count' of undefined

"That shouldn't happen" but you can initialize the posts collection as follows: (have `mongod` running)
```sh
mongo bydesign
> db.createCollection("posts")
```

> My error isn't listed here

If rebuilding `node_modules` and nuking the database don't help, submit an issue and update this page with the fix!
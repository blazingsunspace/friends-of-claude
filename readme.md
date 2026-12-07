# Friends of Claude

An earlier snapshot of the Friends of Claude back end: a TypeScript / Express REST API with sign-up and admin approval, email activation, sign-in, password reset, invitations and admin role management, backed by MongoDB, PostgreSQL (Prisma), Redis and Bull queues.

This repository stops at June 2023. Later work, including the Jest tests, continued in [friends-of-claude-backend](https://github.com/blazingsunspace/friends-of-claude-backend); see its readme for the full feature list, environment variables and API routes.

## Getting started

You need Node.js, MongoDB, Redis and PostgreSQL running, and a `.env` file as described in the back-end repository.

```bash
npm install
npx prisma migrate dev
npm run dev        # nodemon + ts-node
# or
npm run build && npm start
```

## Notes

A local patch that was needed in `node_modules/http-deceiver/lib/deceiver.js` on newer Node.js versions, where `process.binding('http_parser')` is deprecated:

```js

notes:
upodated node module because deprcation
/* var HTTPParser;

var methods; */

var { methods, HTTPParser } = require("_http_common");
D:\friends-of-claude\friends-of-claude-backend\node_modules\http-deceiver\lib\deceiver.js

 /*  HTTPParser = process.binding('http_parser').HTTPParser;
  methods = HTTPParser.methods; */
```

## License

PolyForm Noncommercial 1.0.0 — see [LICENSE](LICENSE).

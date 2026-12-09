# nsdub-sdk

Call nsdub's tools from JavaScript (Node 20 or later, or a browser), with a token from nsdub's sign-in.

```sh
npm install nsdub-sdk
```

```js
import { createClient } from "nsdub-sdk";

const client = createClient({ token: process.env.TOKEN });
console.log(await client.listTools());
```

## Links

- [nsdub](https://www.nsdub.company)
- [Developer guide](https://www.nsdub.company/developers)
- [llms.txt](https://www.nsdub.company/llms.txt)
- [Sign in by code (auth.md)](https://www.nsdub.company/auth.md)
- [Source](https://github.com/alifarooq9/nsdub-agents)

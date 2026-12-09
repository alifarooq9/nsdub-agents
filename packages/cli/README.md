# nsdub-cli

The `nsdub` command: sign in to nsdub by code, list and call its tools, read its pages. It prints JSON; exit codes: 0 ok, 1 the app refused, 2 usage, 3 not signed in.

```sh
npx -y nsdub-cli login --email you@example.com
npx -y nsdub-cli tools
npx -y nsdub-cli call <tool> key=value
npx -y nsdub-cli read /
npx -y nsdub-cli --help
```

## Links

- [nsdub](https://www.nsdub.company)
- [Developer guide](https://www.nsdub.company/developers)
- [llms.txt](https://www.nsdub.company/llms.txt)
- [Sign in by code (auth.md)](https://www.nsdub.company/auth.md)
- [Source](https://github.com/alifarooq9/nsdub-agents)

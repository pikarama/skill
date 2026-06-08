# Pikarama skill

Hermes/agent skill for operating the official Pikarama CLI.

Pikarama is a karma-weighted group decision app. The runtime CLI lives in [`@pikarama/cli`](https://www.npmjs.com/package/@pikarama/cli); this repository packages the agent instructions in [`SKILL.md`](./SKILL.md).

## Install the runtime CLI

```bash
npm install -g @pikarama/cli
pikarama --help
```

## Install the agent skill

```bash
npx --yes skills add pikarama/skill
```

Then load/use the `pikarama` skill in your agent.

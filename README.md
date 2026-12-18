# computer-science

Umbrella repository for my computer-science projects.

Every top-level folder is an independent Git repository, included here as a submodule. Those repositories use submodules for their own nested projects and dependencies as well, so a recursive clone retrieves the complete tree.

## Clone everything

```bash
git clone --recurse-submodules git@github.com:kuzminklk/computer-science.git
cd computer-science
```

HTTPS alternative:

```bash
git clone --recurse-submodules https://github.com/kuzminklk/computer-science.git
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

To pull the latest commit from each submodule's tracked branch, review the changes, and merge them into the pinned commits:

```bash
git submodule update --remote --merge --recursive
```

Submodule commits are pinned by this repository, so a normal recursive clone always reproduces the recorded state. Uncommitted changes inside a child repository are not included.

## Repositories

| Path | GitHub repository |
| --- | --- |
| `alchemy` | [kuzminklk/alchemy](https://github.com/kuzminklk/alchemy) |
| `artificial-intelligence` | [kuzminklk/artificial-intelligence](https://github.com/kuzminklk/artificial-intelligence) |
| `chainlink` | [kuzminklk/chainlink](https://github.com/kuzminklk/chainlink) |
| `codepen` | [kuzminklk/codepen](https://github.com/kuzminklk/codepen) |
| `cyfrin-updraft` | [kuzminklk/cyfrin-updraft](https://github.com/kuzminklk/cyfrin-updraft) |
| `dave-gray` | [kuzminklk/dave-gray](https://github.com/kuzminklk/dave-gray) |
| `doka` | [kuzminklk/doka](https://github.com/kuzminklk/doka) |
| `eth-build` | [kuzminklk/eth-build](https://github.com/kuzminklk/eth-build) |
| `flask` | [kuzminklk/flask](https://github.com/kuzminklk/flask) |
| `foundry` | [kuzminklk/foundry](https://github.com/kuzminklk/foundry) |
| `git` | [kuzminklk/git](https://github.com/kuzminklk/git) |
| `hardhat` | [kuzminklk/hardhat](https://github.com/kuzminklk/hardhat) |
| `harvard` | [kuzminklk/harvard](https://github.com/kuzminklk/harvard) |
| `james-q` | [kuzminklk/james-q](https://github.com/kuzminklk/james-q) |
| `jest` | [kuzminklk/jest](https://github.com/kuzminklk/jest) |
| `mdn` | [kuzminklk/mdn](https://github.com/kuzminklk/mdn) |
| `metanit` | [kuzminklk/metanit](https://github.com/kuzminklk/metanit) |
| `mosh` | [kuzminklk/mosh](https://github.com/kuzminklk/mosh) |
| `next-js` | [kuzminklk/next-js](https://github.com/kuzminklk/next-js) |
| `node-js` | [kuzminklk/node-js](https://github.com/kuzminklk/node-js) |
| `openzeppelin` | [kuzminklk/openzeppelin](https://github.com/kuzminklk/openzeppelin) |
| `own` | [kuzminklk/own](https://github.com/kuzminklk/own) |
| `react` | [kuzminklk/react](https://github.com/kuzminklk/react) |
| `roadmap` | [kuzminklk/roadmap](https://github.com/kuzminklk/roadmap) |
| `sass` | [kuzminklk/sass](https://github.com/kuzminklk/sass) |
| `solidity` | [kuzminklk/solidity](https://github.com/kuzminklk/solidity) |
| `typescript` | [kuzminklk/typescript](https://github.com/kuzminklk/typescript) |
| `vite` | [kuzminklk/vite](https://github.com/kuzminklk/vite) |
| `w3schools` | [kuzminklk/w3school](https://github.com/kuzminklk/w3school) |

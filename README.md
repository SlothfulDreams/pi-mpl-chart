# pi-mpl-chart

Pi extension that adds `mpl_render`, a codemode tool for drawing matplotlib-style charts with [mpl](https://github.com/ivarvong/mpl), a TypeScript port of matplotlib. A script passes a JSON call list; the tool writes PNG/SVG files under `~/.pi/agent/work/charts/<date>/` and returns the PNG for `image()`.

## Install

```sh
pi install git:github.com/SlothfulDreams/pi-mpl-chart
```

Pi installs the dependencies, including building `mpl` from its pinned commit. Update with `pi update --extensions`.

## Develop

```sh
npm install
npm run check
```

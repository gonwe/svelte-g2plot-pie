# svelte-g2plot-pie

[![npm version](https://img.shields.io/npm/v/svelte-g2plot-pie)](https://www.npmjs.com/package/svelte-g2plot-pie)
[![license](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)
[![svelte](https://img.shields.io/badge/svelte-%5E3.55-ff3e00)](https://svelte.dev)
[![npm bundle size](https://img.shields.io/bundlephobia/min/svelte-g2plot-pie)](https://bundlephobia.com/package/svelte-g2plot-pie)

A Svelte pie chart component powered by [AntV/G2Plot](https://g2plot.antv.vision/).

## Quick Start

Install via your package manager:

```bash
pnpm add svelte-g2plot-pie
# or
yarn add svelte-g2plot-pie
# or
npm i svelte-g2plot-pie
```

## Usage

```svelte
<script>
  import SveltePie from 'svelte-g2plot-pie';

  const data = [
    { type: 'Apple',  value: 30 },
    { type: 'Banana', value: 50 },
    { type: 'Orange', value: 20 },
  ];
</script>

<SveltePie {data} />
```

### With Custom Options

Pass G2Plot [Pie chart options](https://g2plot.antv.vision/en/docs/api/plots/pie) via the `options` prop:

```svelte
<SveltePie
  {data}
  options={{ angleField: 'name', colorField: 'category', radius: 0.8 }}
/>
```

## Props

| Prop      | Type     | Required | Default                                                                 | Description                                                                               |
| --------- | -------- | -------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `data`    | `array`  | Yes      | --                                                                      | Array of `{ type: string \| number, value: number }`                                      |
| `options` | `object` | No       | `{ angleField: 'value', colorField: 'type', radius: 1, ... }`           | G2Plot [Pie configuration](https://g2plot.antv.vision/en/docs/api/plots/pie). Merged with defaults. |

## Events

| Event           | Description                                                      |
| --------------- | ---------------------------------------------------------------- |
| `element:click` | Fires when a pie slice is clicked. `event.detail` contains the data item. |

## Links

- [AntV/G2Plot Pie documentation](https://g2plot.antv.vision/en/docs/api/plots/pie)
- [npm package](https://www.npmjs.com/package/svelte-g2plot-pie)

## License

[MIT](./LICENSE)

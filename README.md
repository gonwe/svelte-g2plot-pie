# svelte-g2plot-pie

> **Legacy component:** Retained for existing consumers and historical reference. No new features are planned; verify compatibility before use. Published package versions are not removed.
>
> **历史组件：** 保留给已有使用者及历史参考，不再计划新增功能；使用前请核对兼容性，保留已发布的软件包。

[English](#svelte-g2plot-pie) | [简体中文](#简体中文)

Maintainer: [gonwe](https://github.com/gonwe) · [Project standards](https://github.com/gonwe/gonwe/blob/main/PROJECT_STANDARDS.md)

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

## 简体中文

基于 AntV/G2Plot 的 Svelte 饼图组件。

安装：`npm install svelte-g2plot-pie`，也可使用 pnpm 或 yarn。将数据传入 `data`（包含 type 和 value 的对象数组），通过可选的 `options` 自定义 G2Plot 饼图配置。点击扇区时触发 `element:click`，数据项位于 `event.detail`。

完整示例和参数说明见上方英文文档。许可证：MIT。

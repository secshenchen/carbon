<div align="center">
  <a href="https://www.carbondesignsystem.com">
    <img
      alt="Carbon 设计系统"
      src="https://user-images.githubusercontent.com/3901764/57545698-ce5f2380-7320-11e9-8682-903df232d7b0.png"
      width="720"
    />
  </a>

  <h1>Carbon 设计系统</h1>

  <p>
    <a href="https://www.carbondesignsystem.com">官网</a> ·
    <a href="https://carbondesignsystem.com/designing/get-started/">设计</a> ·
    <a href="https://carbondesignsystem.com/developing/get-started/">开发</a> ·
    <a href="https://carbondesignsystem.com/contributing/get-started/overview/">参与贡献</a> ·
    <a href="https://carbondesignsystem.com/migrating/guide/overview/">迁移指南</a>
  </p>

  <p>
    <a href="https://github.com/carbon-design-system/carbon/actions/workflows/ci.yml">
      <img alt="持续集成（CI）" src="https://github.com/carbon-design-system/carbon/actions/workflows/ci.yml/badge.svg" />
    </a>
    <a href="https://bestpractices.coreinfrastructure.org/projects/7034">
      <img alt="OpenSSF 最佳实践" src="https://bestpractices.coreinfrastructure.org/projects/7034/badge" />
    </a>
    <a href="./LICENSE">
      <img alt="GitHub 许可证" src="https://img.shields.io/github/license/carbon-design-system/carbon" />
    </a>
    <a href="https://discord.gg/J7JEUEkTRX">
      <img alt="Discord" src="https://img.shields.io/discord/689212587170201628?label=chat&amp;logo=discord&amp;logoColor=white&amp;color=5865F2" />
    </a>
  </p>
</div>

Carbon 是 IBM 面向产品与用户体验的开源设计系统。这个单一代码仓库（monorepo）包含使用 Carbon 进行开发所需的 React 组件库、Web Components 组件库、Sass 样式、设计令牌、图标、象形图和开发工具。

## 软件包

| 软件包 | 版本 | 下载量 | 说明 | 链接 |
| --- | --- | --- | --- | --- |
| [`@carbon/react`][react-source] | [![npm](https://img.shields.io/npm/v/%40carbon%2Freact)](https://www.npmjs.com/package/@carbon/react) | ![npm 下载量](https://img.shields.io/npm/dw/%40carbon%2Freact) | React 组件与样式。 | [文档][react-docs] · [Storybook][react-storybook] · [源码][react-source] |
| [`@carbon/web-components`][wc-source] | [![npm](https://img.shields.io/npm/v/%40carbon%2Fweb-components)](https://www.npmjs.com/package/@carbon/web-components) | ![npm 下载量](https://img.shields.io/npm/dw/%40carbon%2Fweb-components) | 基于 Web 标准的组件。 | [文档][wc-docs] · [Storybook][wc-storybook] · [源码][wc-source] |
| [`@carbon/colors`][colors-source] | [![npm](https://img.shields.io/npm/v/%40carbon%2Fcolors)](https://www.npmjs.com/package/@carbon/colors) | ![npm 下载量](https://img.shields.io/npm/dw/%40carbon%2Fcolors) | 色阶与颜色令牌工具。 | [源码][colors-source] |
| [`@carbon/elements`][elements-source] | [![npm](https://img.shields.io/npm/v/%40carbon%2Felements)](https://www.npmjs.com/package/@carbon/elements) | ![npm 下载量](https://img.shields.io/npm/dw/%40carbon%2Felements) | IBM 设计语言的基础内容，包括设计令牌和资源。 | [源码][elements-source] |
| [`@carbon/grid`][grid-source] | [![npm](https://img.shields.io/npm/v/%40carbon%2Fgrid)](https://www.npmjs.com/package/@carbon/grid) | ![npm 下载量](https://img.shields.io/npm/dw/%40carbon%2Fgrid) | 基于 Carbon 网格系统的布局。 | [源码][grid-source] |
| [`@carbon/icons`][icons-source] | [![npm](https://img.shields.io/npm/v/%40carbon%2Ficons)](https://www.npmjs.com/package/@carbon/icons) | ![npm 下载量](https://img.shields.io/npm/dw/%40carbon%2Ficons) | 图标资源及面向不同框架的包。 | [React][icons-react-source] · [Vue][icons-vue-source] · [源码][icons-source] |
| [`@carbon/layout`][layout-source] | [![npm](https://img.shields.io/npm/v/%40carbon%2Flayout)](https://www.npmjs.com/package/@carbon/layout) | ![npm 下载量](https://img.shields.io/npm/dw/%40carbon%2Flayout) | 布局单位与间距尺度令牌。 | [源码][layout-source] |
| [`@carbon/motion`][motion-source] | [![npm](https://img.shields.io/npm/v/%40carbon%2Fmotion)](https://www.npmjs.com/package/@carbon/motion) | ![npm 下载量](https://img.shields.io/npm/dw/%40carbon%2Fmotion) | 用于效率型和表现型动效的缓动曲线。 | [源码][motion-source] |
| [`@carbon/pictograms`][pictograms-source] | [![npm](https://img.shields.io/npm/v/%40carbon%2Fpictograms)](https://www.npmjs.com/package/@carbon/pictograms) | ![npm 下载量](https://img.shields.io/npm/dw/%40carbon%2Fpictograms) | 象形图资源。 | [React][pictograms-react-source] · [源码][pictograms-source] |
| [`@carbon/styles`][styles-source] | [![npm](https://img.shields.io/npm/v/%40carbon%2Fstyles)](https://www.npmjs.com/package/@carbon/styles) | ![npm 下载量](https://img.shields.io/npm/dw/%40carbon%2Fstyles) | Carbon 组件的 Sass 样式。 | [源码][styles-source] |
| [`@carbon/themes`][themes-source] | [![npm](https://img.shields.io/npm/v/%40carbon%2Fthemes)](https://www.npmjs.com/package/@carbon/themes) | ![npm 下载量](https://img.shields.io/npm/dw/%40carbon%2Fthemes) | Carbon 色彩系统的主题令牌。 | [源码][themes-source] |
| [`@carbon/type`][type-source] | [![npm](https://img.shields.io/npm/v/%40carbon%2Ftype)](https://www.npmjs.com/package/@carbon/type) | ![npm 下载量](https://img.shields.io/npm/dw/%40carbon%2Ftype) | 与 IBM Plex 字体搭配使用的排版令牌。 | [源码][type-source] |

[colors-source]: ./packages/colors
[elements-source]: ./packages/elements
[grid-source]: ./packages/grid
[icons-react-source]: ./packages/icons-react
[icons-source]: ./packages/icons
[icons-vue-source]: ./packages/icons-vue
[layout-source]: ./packages/layout
[motion-source]: ./packages/motion
[pictograms-react-source]: ./packages/pictograms-react
[pictograms-source]: ./packages/pictograms
[react-docs]: https://carbondesignsystem.com/developing/frameworks/react/
[react-source]: ./packages/react
[react-storybook]: https://react.carbondesignsystem.com/
[styles-source]: ./packages/styles
[themes-source]: ./packages/themes
[type-source]: ./packages/type
[wc-docs]: https://carbondesignsystem.com/developing/frameworks/web-components/
[wc-source]: ./packages/web-components
[wc-storybook]: https://web-components.carbondesignsystem.com

社区也维护了适用于 [Angular](https://github.com/IBM/carbon-components-angular)、[Svelte](https://github.com/IBM/carbon-components-svelte) 和 [Vue](https://github.com/carbon-design-system/carbon-components-vue) 的软件包。

## 参与贡献

欢迎参与贡献。贡献指南和本仓库的相关要求请参阅 [CONTRIBUTING.md](./.github/CONTRIBUTING.md)。

## 社区

你可以在 [GitHub Discussions](https://github.com/carbon-design-system/carbon/discussions) 提问、分享想法，或与其他贡献者交流。

如果想和社区成员聊天，可以加入 [Carbon Discord 服务器](https://discord.gg/J7JEUEkTRX)。

[行为准则](./.github/CODE_OF_CONDUCT.md)适用于 Carbon 社区的所有交流渠道。

## 许可证

本项目采用 [Apache 2.0 许可证](./LICENSE)。

## 贡献者

[![贡献者](https://contrib.rocks/image?repo=carbon-design-system/carbon&columns=20&max=240)](https://github.com/carbon-design-system/carbon/graphs/contributors)
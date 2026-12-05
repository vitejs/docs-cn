---
title: Vite 8.4 is out!
author:
  name: The Vite Team
date: 2026-11-26
sidebar: false
head:
  - - meta
    - property: og:type
      content: website
  - - meta
    - property: og:title
      content: Vite 8.4 发布公告
  - - meta
    - property: og:image
      content: https://vite.dev/og-image-announcing-vite8-4.webp
  - - meta
    - property: og:url
      content: https://vite.dev/blog/announcing-vite8-4
  - - meta
    - property: og:description
      content: Vite 8.4 Release Announcement

  - - meta
    - name: twitter:card
      content: summary_large_image
---

# Vite 8.4 发布了！{#vite-8-4-is-out}

_2026年11月26日_

![Vite 8.4 发布公告封面图](/og-image-announcing-vite8-4.webp)

快速链接：

- [英文文档](https://vite.dev/)
- 翻译版本：[简体中文](/)、[日本語](https://ja.vite.dev/)、[Español](https://es.vite.dev/)、[한국어](https://ko.vite.dev/)、[Deutsch](https://de.vite.dev/)
- [GitHub 更新日志](https://github.com/vitejs/vite/blob/main/packages/vite/CHANGELOG.md)

可通过 [vite.new](https://vite.new) 在线体验 Vite 8.4，或运行 `pnpm create vite`，使用你喜欢的框架在本地搭建 Vite 应用。更多信息请参阅 [入门指南](/guide/)。

我们诚邀你帮助我们改进 Vite（加入超过 [1.3K 位 Vite Core 贡献者](https://github.com/vitejs/vite/graphs/contributors)）、我们的依赖项、插件以及生态系统中的项目。更多信息请参阅 [贡献指南](https://github.com/vitejs/vite/blob/main/CONTRIBUTING.md)。你可以从 [整理 issue](https://github.com/vitejs/vite/issues)、[审阅 PR](https://github.com/vitejs/vite/pulls)、针对未解决的 issue 提交测试 PR，以及在 [Discussions](https://github.com/vitejs/vite/discussions) 或 Vite Land 的 [帮助论坛](https://discord.com/channels/804011606160703521/1019670660856942652) 中帮助他人开始参与。如有疑问，欢迎加入我们的 [Discord 社区](https://chat.vite.dev)，并在 [#contributing 频道](https://discord.com/channels/804011606160703521/804439875226173480) 与我们交流。

欢迎在 [Bluesky](https://bsky.app/profile/vite.dev) 或 [X](https://twitter.com/vite_js) 上关注我们，及时了解最新动态，并与其他基于 Vite 构建项目的开发者保持联系。

## 功能 {#features}

### 基于白名单的文件服务检查 {#allow-list-based-file-serve-check}

[`server.fs`](/config/server-options#server-fs-strict) 文件服务检查是一项安全特性，用于在开发服务器可被攻击者访问时，禁止提供某些文件。它在 Vite 2.7 中首次引入，并在此后多年间不断改进。这项检查过去采用基于黑名单的方案，需要由你和 Vite 列出敏感文件。这在最初是合理的，因为 Vite 的特性之一就是拥有隐式入口。

由于黑名单方案本身的性质，我们不得不修复那些利用文件系统和 HTTP 解析的怪异特性进行的绕过。为了尽量减少对生态系统的破坏，我们此前一直在修补黑名单方案，但考虑到攻击数量正在增加，Vite 8.4 引入了更严格的基于白名单的检查。新增的 `server.fs.strict: 'extended'` 还会对插件加载的模块应用检查，并且 Vite 现在不仅通过 `import`，还会通过 CSS 中的 `url()` 等其他方式将被引用的模块注册到白名单中。

将 `server.fs.strict: 'extended'` 与 `server.fs.allow: []` 结合使用，即可选择启用基于白名单的方案。这样将只允许访问从入口引用的文件，包括传递引用的文件。我们计划在下一个主要版本中默认切换到此方案。

如果插件生成的模块通过 `import` 之外的方式引用资源，可以调用 [`this.environment.addSafeModule`](/guide/api-environment-plugins#registering-safe-modules)，这样用户就无需将被引用的模块添加到 `server.fs.allow` 中。

### 重新获取动态导入 {#refetching-dynamic-imports}

今年 7 月，[HTML 规范进行了更新](https://github.com/whatwg/html/pull/10327)，允许浏览器重试动态导入中失败的模块获取。Chrome 156+、Firefox 155+ 和 Safari Technology Preview 252 已实现这一新行为。Vite 8.4 改进了动态导入的预加载辅助函数，当动态导入重新执行时，会重新获取该动态代码块对应的 CSS。

```js
export const onClick = async () => {
  // 之前：一旦获取失败，即使再次点击，
  //       这个导入也仍会抛出错误
  //
  // 之后：即使第一次获取失败，只要第二次点击时
  //       获取成功，导入就会成功
  //       （需要浏览器支持）
  const SuccessComponent = await import('./Success.ts')
  render(SuccessComponent)
}
```

### CSS `url()` 中的子路径导入 {#subpath-imports-in-css-url}

虽然 Vite 早就支持 [子路径导入](https://nodejs.org/docs/latest-v26.x/api/packages.html#subpath-imports)，但此前并不支持在 CSS `url()` 中使用。这是因为子路径导入与哈希 URL 存在冲突。

现在，Vite 会先尝试将其解析为子路径导入，解析失败时再回退为原始的哈希 URL。

我们现在推荐使用子路径导入，而不是 [`resolve.alias`](/config/shared-options#resolve-alias) 或 [tsconfig `paths`](/config/shared-options#resolve-tsconfigpaths)，因为它同时受到 Node.js 和 TypeScript 的支持。

### 重复 CLI 进程检测 {#duplicate-cli-process-detection}

现在，Vite 可以检测重复的 CLI 进程。如果你在某个开发服务器运行期间，又以相似的选项为同一项目启动另一个开发服务器，Vite 会输出错误信息并退出，从而避免重复运行同一项目：

```
Found another Vite dev process for this project at http://localhost:5173/ (PID 12345).
Pass --bypass-lock to bypass this check.
```

### Wasm 源阶段导入 {#wasm-source-phase-import}

Vite 现已支持 Wasm 的 [源阶段导入](https://github.com/tc39/proposal-source-phase-imports)。现在可以使用源阶段导入来导入 wasm 文件，并获取 `WebAssembly.Module` 值：

```ts
import source mod from './mod.wasm'

const instance = await WebAssembly.instantiate(mod, {
  './imports.js': { someFunc: () => {} },
})
```

TypeScript 7.1（目前处于 [beta 阶段](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-beta/)）将支持这一特性。待 TypeScript 7.1 发布稳定版后，我们会推荐使用它来替代 [Vite 特有的 `.wasm?init` 特性](/guide/features#manual-initialization)。

更多详情请参阅 [指南](/guide/features#esm-integration)。

### 高度实验性的 SSR 打包开发模式 {#highly-experimental-bundled-dev-mode-for-ssr}

现在提供了高度实验性的 SSR 打包开发模式支持。这是面向元框架的打包开发模式支持的基础。我们会继续推进这项工作。

## 其他变更 {#other-changes}

其他功能与问题修复请参阅 [更新日志](https://github.com/vitejs/vite/blob/v8.4.0/packages/vite/CHANGELOG.md)。

## 致谢 {#acknowledgments}

Vite 8.4 的发布离不开社区贡献者、生态系统维护者和 [Vite 团队](/team) 的共同努力。Vite 由 [VoidZero](https://voidzero.dev) 联合 [Bolt](https://bolt.new/) 与 [Nuxt Labs](https://nuxtlabs.com/) 为你带来。我们还要感谢通过 [Vite GitHub Sponsors](https://github.com/sponsors/vitejs) 和 [Vite Open Collective](https://opencollective.com/vite) 支持我们的赞助者。

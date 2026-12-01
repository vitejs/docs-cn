# 使用 `Environment` 实例 {#using-environment-instances}

:::info 发布候选版本
环境 API 目前处于发布候选阶段。我们将在主要版本发布之间保持 API 的稳定性，以便生态系统能够进行实验并在此基础上进行开发。然而，请注意，[某些特定的 API](/changes/#considering) 仍被视为实验性 API。

我们计划在未来主要版本发布时，待下游项目有足够时间对新功能进行实验并验证后，对这些新 API（可能包含兼容性变更）进行稳定化处理。

资料：

- [反馈讨论](https://github.com/vitejs/vite/discussions/16358) 我们在此处收集新 API 的反馈。
- [环境 API PR](https://github.com/vitejs/vite/pull/16471) 新 API 在此处被实现并进行了审查。

请与我们分享你的反馈。
:::

## 访问环境 {#accessing-the-environments}
在开发阶段，可以使用 `server.environments` 来访问开发服务器中的可用环境：

```js
// 创建服务器，或通过 configureServer 钩子来获取
const server = await createServer(/* 选项 */)

const clientEnvironment = server.environments.client
clientEnvironment.transformRequest(url)
console.log(server.environments.ssr.moduleGraph)
```

你也可以从插件中访问当前环境。更多详情请参见 [针对插件的环境 API](./api-environment-plugins.md#accessing-the-current-environment-in-hooks)。

## `DevEnvironment` 类 {#devenvironment-class}

在开发阶段，每个环境都是 `DevEnvironment` 类的一个实例：

```ts
class DevEnvironment {
  /**
   * 环境在 Vite 服务器中的唯一标识符。
   * 默认情况下，Vite 暴露 'client' 和 'ssr' 环境。
   */
  name: string
  /**
   * 用于在目标运行时的关联模块运行器中
   * 发送和接收消息的通信通道。
   */
  hot: NormalizedHotChannel
  /**
   * 模块节点的图，包含处理过的模块之间的
   * 导入关系和处理代码的缓存结果。
   */
  moduleGraph: EnvironmentModuleGraph
  /**
   * 为此环境解析的插件，包括使用环境的
   * `create` 钩子创建的插件。
   */
  plugins: Plugin[]
  /**
   * 允许通过环境插件管道解析、加载
   * 和转换代码。
   */
  pluginContainer: EnvironmentPluginContainer
  /**
   * 为此环境解析的配置选项。服务器全局范围内的选项
   * 作为所有环境的默认值，并可以被覆盖（解析条件、
   * 外部依赖、优化的依赖）。
   */
  config: ResolvedConfig & ResolvedDevEnvironmentOptions

  constructor(
    name: string,
    config: ResolvedConfig,
    context: DevEnvironmentContext,
  )

  /**
   * 解析 URL 到一个 id，加载它，并使用插件管道
   * 处理代码。模块图也会被更新。
   */
  async transformRequest(url: string): Promise<TransformResult | null>

  /**
   * 注册一个低优先级处理的请求。这对于避免瀑布效应
   * 非常有用。Vite 服务器有关于其他请求导入模块的
   * 信息，因此它可以预热模块图，使得当模块被请求时
   * 已经处理完毕。
   */
  async warmupRequest(url: string): Promise<void>

  /**
<<<<<<< HEAD
   * 注册一个已解析的模块 ID，使其可在此环境中安全加载，
   * 即使位于 server.fs.allow 之外。server.fs.deny 仍然生效。
   * 在插件的 transform 钩子添加对该模块的引用时调用此方法。
=======
   * Register a resolved module ID as safe to load in this environment, even
   * outside server.fs.allow. server.fs.deny still applies.
   * Call from the plugin's transform hook when it adds a reference to the module.
>>>>>>> 8e5907c0b3d71ee814eec87be258cfe60588ccee
   */
  addSafeModule(id: string): void

  /**
<<<<<<< HEAD
   * 由模块运行器调用，以获取指定模块的信息。
   * 内部会调用 `transformRequest`，并将结果封装为
   * 模块运行器能够理解的格式。
   * 此方法不应被手动调用。
=======
   * Called by the module runner to retrieve information about the specified
   * module. Internally calls `transformRequest` and wraps the result in the
   * format that the module runner understands.
   * This method is not meant to be called manually.
>>>>>>> 8e5907c0b3d71ee814eec87be258cfe60588ccee
   */
  async fetchModule(
    id: string,
    importer?: string,
    options?: FetchFunctionOptions,
  ): Promise<FetchResult>
}
```

其中 `DevEnvironmentContext` 是：

```ts
interface DevEnvironmentContext {
  hot: boolean
  transport?: HotChannel | WebSocketServer
  options?: EnvironmentOptions
  remoteRunner?: {
    inlineSourceMap?: boolean
  }
  depsOptimizer?: DepsOptimizer
}
```

`TransformResult` 是：

```ts
interface TransformResult {
  code: string
  map: SourceMap | { mappings: '' } | null
  etag?: string
  deps?: string[]
  dynamicDeps?: string[]
}
```

Vite 服务器中的环境实例允许你使用 `environment.transformRequest(url)` 方法处理一个 URL。这个函数将使用插件管道将 `url` 解析为模块 `id`，加载它（从文件系统读取文件或通过实现虚拟模块的插件），然后转换代码。在转换模块时，将通过创建或更新相应的模块节点，在环境模块图中记录导入和其他元数据。处理完成后，转换结果也存储在模块中。

:::info transformRequest 命名
在这个提议的当前版本中，我们使用 `transformRequest(url)` 和 `warmupRequest(url)`，这样对于习惯于 Vite 当前 API 的用户来说，会更容易讨论和理解。在发布之前，我们也可以借此机会审查这些命名。例如，可以命名为 `environment.processModule(url)` 或 `environment.loadModule(url)`，借鉴于 Rollup 的插件钩子中的 `context.load(id)`。目前，我们认为保留当前的名称并推迟这个讨论是更好的选择。
:::

## 独立的模块图 {#separate-module-graphs}

每个环境都有一个独立的模块图。所有模块图都有相同的签名，因此可以实现通用算法来爬取或查询图，而无需依赖环境。`hotUpdate` 是一个很好的例子。当一个文件被修改时，将使用每个环境的模块图来发现受影响的模块，并为每个环境独立执行 HMR。

::: info
Vite v5 有一个混合的客户端和 SSR 模块图。给定一个未处理的或无效的节点，无法知道它对应的是客户端、SSR 还是两者都有的环境。模块节点有一些带有前缀的属性，如 `clientImportedModules` 和 `ssrImportedModules`（以及 `importedModules`，返回两者的并集）。`importers` 包含了每个模块节点的客户端和 SSR 环境的所有导入者。模块节点还有 `transformResult` 和 `ssrTransformResult`。存在一个向后兼容层允许生态系统从已弃用的 `server.moduleGraph` 迁移过来。
:::

每个模块都由一个 `EnvironmentModuleNode` 实例表示。模块可能在图中被注册，但尚未被处理（在这种情况下，`transformResult` 将为 `null`）。在模块处理后，`importers` 和 `importedModules` 也会被更新。

```ts
class EnvironmentModuleNode {
  environment: string

  url: string
  id: string | null = null
  file: string | null = null

  type: 'js' | 'css'

  importers = new Set<EnvironmentModuleNode>()
  importedModules = new Set<EnvironmentModuleNode>()
  importedBindings: Map<string, Set<string>> | null = null

  info?: ModuleInfo
  meta?: Record<string, any>
  transformResult: TransformResult | null = null

  acceptedHmrDeps = new Set<EnvironmentModuleNode>()
  acceptedHmrExports: Set<string> | null = null
  isSelfAccepting?: boolean
  lastHMRTimestamp = 0
  lastInvalidationTimestamp = 0
}
```

`environment.moduleGraph` 是 `EnvironmentModuleGraph` 的一个实例：

```ts
export class EnvironmentModuleGraph {
  environment: string

  urlToModuleMap = new Map<string, EnvironmentModuleNode>()
  idToModuleMap = new Map<string, EnvironmentModuleNode>()
  etagToModuleMap = new Map<string, EnvironmentModuleNode>()
  fileToModulesMap = new Map<string, Set<EnvironmentModuleNode>>()

  constructor(
    environment: string,
    resolveId: (url: string) => Promise<PartialResolvedId | null>,
  )

  async getModuleByUrl(
    rawUrl: string,
  ): Promise<EnvironmentModuleNode | undefined>

  getModuleById(id: string): EnvironmentModuleNode | undefined

  getModulesByFile(file: string): Set<EnvironmentModuleNode> | undefined

  onFileChange(file: string): void

  onFileDelete(file: string): void

  invalidateModule(
    mod: EnvironmentModuleNode,
    seen: Set<EnvironmentModuleNode> = new Set(),
    timestamp: number = monotonicDateNow(),
    isHmr: boolean = false,
  ): void

  invalidateAll(): void

  async ensureEntryFromUrl(
    rawUrl: string,
    setIsSelfAccepting = true,
  ): Promise<EnvironmentModuleNode>

  createFileOnlyEntry(file: string): EnvironmentModuleNode

  async resolveUrl(url: string): Promise<ResolvedUrl>

  updateModuleTransformResult(
    mod: EnvironmentModuleNode,
    result: TransformResult | null,
  ): void

  getModuleByEtag(etag: string): EnvironmentModuleNode | undefined
}
```

## `FetchResult`

`environment.fetchModule` 方法会返回一个供模块运行器使用的 `FetchResult`。`FetchResult` 是 `CachedFetchResult`、`ExternalFetchResult` 和 `ViteFetchResult` 的联合类型。

`CachedFetchResult` 类似于 HTTP 状态码 `304`（Not Modified，未修改）。

```ts
export interface CachedFetchResult {
  /**
   * 如果模块已缓存在运行器中，则表示它在服务器端未失效。
   */
  cache: true
}
```

`ExternalFetchResult` 会指示模块运行器通过 [`ModuleEvaluator`](/guide/api-environment-runtimes#moduleevaluator) 上的 `runExternalModule` 方法导入该模块。在这种情况下，默认的模块求值器会使用运行时原生的 `import`，而不是通过 Vite 处理该文件。

```ts
export interface ExternalFetchResult {
  /**
   * 以 file:// 开头的外部化模块路径。
   * 默认情况下，该模块会通过动态 "import" 导入，
   * 而不是由 Vite 转换后再由 Vite 运行器加载。
   */
  externalize: string
  /**
   * 模块类型。用于确定导入语句是否正确。
   * 例如，当某个变量实际上未导出时，Vite 需要据此抛出错误。
   */
  type: 'module' | 'commonjs' | 'builtin' | 'network'
}
```

`ViteFetchResult` 会返回当前模块的信息，包括要执行的 `code`，以及模块的 `id`、`file` 和 `url`。

`invalidate` 字段会指示模块运行器在再次执行该模块之前先使其失效，而不是直接从缓存中提供该模块。通常在触发 HMR 更新时，这个值会是 `true`。

```ts
export interface ViteFetchResult {
  /**
   * 将由 Vite 运行器求值的代码。
   * 默认情况下，代码会被包装在一个异步函数中。
   */
  code: string
  /**
   * 模块在磁盘上的文件路径。
   * 该路径会被解析为 import.meta.url/filename。
   * 对于虚拟模块，该值为 `null`。
   */
  file: string | null
  /**
   * 模块在服务器模块图中的 ID。
   */
  id: string
  /**
   * 导入时使用的模块 URL。
   */
  url: string
  /**
   * 使客户端上的模块失效。
   */
  invalidate: boolean
}
```

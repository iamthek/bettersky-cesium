# BetterSky SDK 维护与发布流程

本文说明如何准备、验证和发布一个 npm 版本。日常使用见[使用指南](BetterSky.README.zh-CN.md)，代码分工见[架构说明](SDK_ARCHITECTURE.md)。

本文以 `1.1.5` 为例。发布状态以 npm registry 为准。已发布版本不能覆盖修改。

## 发布的是什么

源码仓库是 [iamthek/bettersky-cesium](https://github.com/iamthek/bettersky-cesium)，默认分支为 `main`。Demo 位于 [GitHub Pages](https://iamthek.github.io/bettersky-cesium/)。源码与 Demo 发布相互独立，npm 只发布 SDK 的运行文件。

`1.1.5` 采用 Apache License 2.0。构建保留 JavaScript 和 GLSL 压缩，移除代码混淆，不生成 sourcemap 或 declaration map。源码、已有素材和 Git 历史留在仓库，不需要为了精简 npm 包而删除。

仓库根 `package.json` 保持 `private: true`，用于防止误发整个工程。`build:sdk` 会生成独立的 `.sdk-package/` 及精简元数据；发布脚本上传经过验证的准确 `.tgz`，不直接发布仓库根目录。

npm 和 pnpm 使用同一份 npm registry 包，不需要分开上传。

## 固定命令

| 命令 | 负责什么 |
| --- | --- |
| `pnpm run build:sdk` | 构建 SDK、压缩 JS/GLSL、生成带注释的公开类型、收集资源与许可，组装并检查 `.sdk-package/`。 |
| `pnpm run pack:sdk --output-dir "<交付目录>"` | 检查已经组装的文件，执行打包预审和真实打包，输出包、文件清单和 SHA-256；不重新构建。 |
| `pnpm run verify:sdk --tarball "<包路径>" --report-dir "<交付目录>" --serve` | 在仓库外建立 npm/pnpm 接入项目，验证依赖、类型、资源复制和构建，并启动供浏览器核查的页面。 |
| `pnpm run publish:sdk --tarball "<包路径>" --report "<报告路径>"` | 核对包与验收报告、认证和版本状态后，向官方 npm registry 上传该包；不重新构建或打包。 |
| `pnpm run build:demo` / `pnpm run build:pages` | 构建 Demo 至 `dist-demo/`，不会覆盖 SDK 的 `dist/`。 |

`verify:sdk` 支持用 `--work-dir` 指定仓库外的测试目录。`publish:sdk` 支持 `--dry-run` 预审和 `--verify-only` 核实发布结果。

### 复验新版 Cesium

仓库的 `pnpm test` 使用锁定的 Cesium 1.142.0。用 `--cesium` 指定精确版本，在仓库外测试新版 Cesium 的安装、类型、构建、Texture3D 和 WebGL 渲染。

```bash
pnpm run verify:sdk --tarball "<交付目录>/bettersky-cesium-1.1.5.tgz" --cesium 1.148.0 --serve
```

专项结果写入以 `-cesium-<版本>.json` 结尾的文件。正式发布使用下方的完整验收命令。

### 复验新版 three.js

运行以下命令，在仓库外用 npm 和 pnpm 分别安装同一份 SDK 压缩包。专项验收固定使用仓库的 Cesium 基线，测试 three 的最低版本与运行当日的 npm 最新稳定版。将 `latest` 换为精确版本即可复验历史组合。

```bash
pnpm run verify:sdk --tarball "<交付目录>/bettersky-cesium-1.1.5.tgz" --three latest --serve
```

打开命令输出的所有 `BROWSER` 地址，等待每个页面显示 `PASSED`，再在终端输入 `finish`。报告的 `versions` 和 `automatic.matrix` 记录实际版本和安装结果，`browser.results` 记录每个页面的 WebGL 检查。两部分都通过后更新中英文使用指南的实测端点。

固定 Cesium 组件组合时，脚本先生成接入项目的锁文件并记录 SHA-256，再使用 `npm ci` 或 `pnpm install --frozen-lockfile --trust-lockfile` 安装。pnpm 复用本次生成的锁文件，安装后再次核对哈希和实际依赖版本。

### TypeScript 平台编译器

TypeScript 7 的本机编译器由平台包提供，包管理器可能把该可选依赖下载失败当作成功安装。`verify:sdk` 必须从已安装的 TypeScript 元数据推导当前平台的精确包，例如 Windows x64 的 `@typescript/typescript-win32-x64`，并把它作为每个冒烟项目的显式开发依赖。

每个 fixture 在类型检查前都要核对平台包名称、版本，并实际执行 `tsc --version`。平台包缺失、版本不符或无法执行都必须使自动验收失败。由瞬时下载问题造成的缺失应重新创建 fixture 并安装，不能依赖包管理器的退出码或继续使用缓存中的旧 fixture。

## 每次发版怎么做

**先定稿文档，再构建、打包和发布。** npm 展示随版本发布的英文 README。构建前审阅双语 README、指南和更新记录，确认安装示例面向当前稳定版。打包后用 `tar -xOf <包路径> package/README.md` 检查安装命令，并逐字节比对包内 README 与仓库定稿。若文档需要修改，从构建步骤重新开始，重新打包、验收并记录新哈希。

正式版发布预审应显示 `tag latest`。发布后核对 registry 标签、在线包内 README 及 npm 介绍页的安装命令。

正式版只让 `latest` 指向当前稳定版。如果 npm 仍保留旧版本的 `next` 标签，发布成功后删除它，避免预发布入口继续指向过期版本：

```bash
npm dist-tag rm bettersky-cesium next
npm dist-tag ls bettersky-cesium
```

1. 在根 `package.json` 更新版本，同步更新双语 README、指南与 CHANGELOG。CHANGELOG 在打包前写入最终的 npm 版本链接，发布后不再依赖额外修改。核对默认参数、公开类型、截图和文档链接。
2. 用仓库规定的 Node.js 和 pnpm 安装锁定依赖，运行与改动有关的测试，再构建和打包。
3. 对同一份 `.tgz` 完成自动检查和浏览器检查。记录实际依赖版本与结果，不沿用旧版本的验收结论。
4. 将浏览器证据合并进验收报告。确认没有必需项失败或待确认后，提交全部版本文件，在同一个提交上创建附注标签，并确认工作区干净。发布前必须满足 `HEAD`、标签目标提交和源码状态一致。
5. 对已提交的版本运行 `publish:sdk --dry-run`，再用正式命令上传报告绑定的同一个 `.tgz`。不能在提交或打标签后重新构建、重新打包，也不能修改源码、README、CHANGELOG 或压缩包。
6. 发布成功后从 registry 核对版本、压缩包 SHA-256，完成 npm/pnpm registry 安装冒烟，再推送 `main` 和标签。GitHub Pages 应使用该版本标签指向的同一提交。

使用仓库外的交付目录保存包和报告，按脚本输出替换下面的占位路径：

```bash
pnpm install --frozen-lockfile
pnpm test
pnpm run build:sdk
pnpm run pack:sdk --output-dir "<交付目录>"
pnpm run verify:sdk --tarball "<交付目录>/bettersky-cesium-1.1.5.tgz" --report-dir "<交付目录>" --serve
```

使用 `@browser` 检查验收页面，保存浏览器核查记录；需要登录时由维护者手动处理。完成后，在验收终端输入 `finish`，等待测试服务停止和临时目录清理，再汇总证据：

```bash
pnpm run verify:sdk --finalize --report "<验收报告路径>" --evidence "<浏览器核查记录路径>"
git add <版本文件>
git commit -m "chore(release): publish BetterSky 1.1.5"
git tag -a v1.1.5 -m "BetterSky for Cesium 1.1.5"
git status --short
pnpm run publish:sdk --tarball "<交付目录>/bettersky-cesium-1.1.5.tgz" --report "<验收报告路径>" --dry-run
pnpm run publish:sdk --tarball "<交付目录>/bettersky-cesium-1.1.5.tgz" --report "<验收报告路径>"
```

认证和一次性验证由有权限的维护者完成，不把凭据写入脚本、文档、报告或包。预审成功不代表真实上传权限或 2FA 已经满足。

正式上传前，如果标签不存在、指向其他提交、工作区不干净，或压缩包 SHA-256 与验收报告不同，必须停止发布。上传后发现问题时不得移动标签并覆盖同一 npm 版本；应保留失败记录并发布新的补丁版本。

npm 可能已经接收上传，但版本暂时还查不到。脚本会保存处理中回执；此时用同一包和报告核查，避免重复上传：

```bash
pnpm run publish:sdk --tarball "<交付目录>/bettersky-cesium-1.1.5.tgz" --report "<验收报告路径>" --verify-only
```

发布报告绑定准确包哈希。重新构建或重新打包后，应重新验证；不能把旧报告用于新包。

## npm 包应包含哪些文件

```text
package/
  package.json
  README.md
  LICENSE
  NOTICE
  THIRD_PARTY_NOTICES.md
  dist/
    index.js
    index.d.ts
    assets/
      snowCoverMask.png
      GeospatialAssets/
        local_weather.png
        turbulence.png
        shape.bin
        shape_detail.bin
        stbn.bin
        irradiance.exr
        scattering.exr
        transmittance.exr
```

包内只保留英文 README，中文链接回 GitHub。效果截图、详细文档、Demo、原始实现文件、开发依赖和其他素材不进入包；英文 README 使用公开 URL 显示仓库截图。构建和打包脚本按白名单逐项检查。

九个运行资源与 JS 同版本发布。接入项目将 `dist/assets/` 内容复制到宿主 `CESIUM_BASE_URL` 下的 `BetterSkyAssets/`，不嵌套额外的 `assets/`。升级时一并替换并刷新缓存。完整 Vite 配置见[资源与部署](BetterSky.README.zh-CN.md#资源与部署)。

## 哪些结果需要确认

- **接口与类型**：仅具名导出、参数注释、默认值、单位、完整配置快照、构造期字段限制及销毁后行为与实现一致。
- **资源与包内容**：真实 `.tgz` 符合白名单，九项资源路径和字节正确，无映射文件、内联映射、凭据或开发目录，许可通知完整。
- **接入与依赖**：npm/pnpm 分别安装真实包，类型检查、生产构建和资源复制通过；按报告记录 Cesium、engine/widgets 和 three 的实际版本。
- **浏览器画面**：初始化、参数更新、开关、窗口缩放、销毁重建正常；根路径、子路径及自定义资源根均能加载真实文件，控制台无新增错误。
- **生命周期**：第二活动实例被拒绝；加载期间销毁和重复销毁安全；不支持的场景被拒绝，切换到 2D / Columbus View 前先销毁效果。

完整验收覆盖最低支持版本 Cesium 1.142.0 和 npm registry 的最新版本。已知依赖组合及安装要求见[兼容性与部署](BetterSky.README.zh-CN.md#兼容性与部署)。

`loadAssets()` 等待调用时配置所需的天空资源，以及已开启的 SMAA、雪纹理；任一目标失败以 `AggregateError` 拒绝，等待期间销毁以 `AbortError` 拒绝。`getAssetState()` 无副作用，`subscribeAssets()` 发送同一只读状态快照。`retryAssets()` 启动当前范围中尚未请求的任务、重试失败项，并复用成功项。`stage.ready` 仍单独表示 Cesium 阶段就绪。

## 验收文件如何收尾

测试项目、依赖、资源副本、缓存和服务都放在本次专用的仓库外目录。完成或失败后先保存必要结果，停止本次服务，再清理本次测试目录；正式交付的包、清单、哈希和报告继续保留。

清理前检查解析后的绝对路径，确保只处理本次测试目录。最后查看仓库状态，确认没有留下测试文件或意外改动。GitHub Pages 的配置和部署方法见 [Demo 说明](demo/README.md)。

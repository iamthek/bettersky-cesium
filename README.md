# BetterSky for Cesium

**English** | [简体中文](https://github.com/iamthek/bettersky-cesium/blob/main/README.zh-CN.md)

Add rich, layered sky effects to Cesium, including volumetric clouds, volumetric lighting, lens flare and sunbeams from the Tyndall effect. BetterSky plugs into an existing, official CesiumJS Viewer and brings atmosphere, lighting and image effects together in one SDK.

**v1.1.4 (pre-release)** smooths cloud shadow transitions. The installation examples below use the stable v1.1.3 release. See the [changelog](https://github.com/iamthek/bettersky-cesium/blob/main/CHANGELOG.md).

**BetterSky 1.1.3 now supports CesiumJS 1.147.**

[Live demo](https://iamthek.github.io/bettersky-cesium/) · [User guide & API](https://github.com/iamthek/bettersky-cesium/blob/main/BetterSky.README.md) · [npm](https://www.npmjs.com/package/bettersky-cesium)

![BetterSky clouds, atmosphere and lighting in the Cesium demo](https://raw.githubusercontent.com/iamthek/bettersky-cesium/main/docs/images/demo.png)

## Highlights

- **Build your sky** — Three cloud layers with adjustable cloud types, height, thickness, density and weather motion.
- **Add depth and light** — Atmospheric perspective, day/night skies, moving cloud shadows and volumetric sunlight.
- **Polish the image** — Bloom, lens flare, tone mapping, HBAO ambient occlusion and SMAA antialiasing.
- **Keep rendering practical** — Low-resolution cloud sampling, temporal reconstruction, distance-based detail and high-altitude fading reduce rendering work.
- **Fit your application** — Attach to an existing Viewer, start with the built-in preset, then change options or toggle effects at runtime. TypeScript declarations include parameter help.

## Quick start

Use a browser application with Cesium `>=1.142.0`, WebGL 2, the required floating-point texture support, `Float16Array` and `structuredClone`. BetterSky supports a 3D globe with a perspective camera and one active instance per page. See the [guide](https://github.com/iamthek/bettersky-cesium/blob/main/BetterSky.README.md#requirements) for the full requirements.

### 1. Install

Use Node.js `>=22.17.0` when installing with CesiumJS `1.147.0`.

```bash
npm install bettersky-cesium@1.1.3 cesium@1.147.0
```

```bash
pnpm add bettersky-cesium@1.1.3 cesium@1.147.0
```

If your application already uses a compatible Cesium version, install `bettersky-cesium@1.1.3` and keep your verified lockfile. BetterSky shares your application's Cesium dependency and installs three (`>=0.160.1`) automatically. See the [compatibility notes](https://github.com/iamthek/bettersky-cesium/blob/main/BetterSky.README.md#compatibility-and-deployment).

The current source build passed npm and pnpm integration tests with three `0.160.1` and `0.187.0` on 2026-12-01. The declared dependency range is `>=0.160.1`. Repeat the endpoint checks for future releases with the [three.js verification command](https://github.com/iamthek/bettersky-cesium/blob/main/SDK_PUBLISH_PLAN.md#复验-threejs).

Upgrading from 0.2.0? Use the named `BetterSky` export, replace the configuration shortcuts with `betterSkyInstance.update()`, and migrate asset waits to `betterSkyInstance.loadAssets()`. The [1.0 migration table](https://github.com/iamthek/bettersky-cesium/blob/main/BetterSky.README.md#migration-from-020) lists every breaking change.

### 2. Prepare assets

BetterSky uses your application's `CESIUM_BASE_URL`. If that URL is `/cesium/`, prepare these files in a Vite application's `public/` directory:

| Source | Destination |
| --- | --- |
| `node_modules/cesium/Build/Cesium/{Workers,Assets,ThirdParty,Widgets}` | `public/cesium/` — keep all four directories |
| Contents of `node_modules/bettersky-cesium/dist/assets/` | `public/cesium/BetterSkyAssets/` — keep the nested directories |

If Cesium assets are already configured, add only `BetterSkyAssets/` under the same root. The guide includes [automatic copying and subpath deployment](https://github.com/iamthek/bettersky-cesium/blob/main/BetterSky.README.md#assets-and-deployment).

### 3. Attach to your Viewer

Set the asset URL before creating your Viewer, then attach BetterSky:

```js
import 'cesium/Build/Cesium/Widgets/widgets.css'
import { BetterSky } from 'bettersky-cesium'

window.CESIUM_BASE_URL = '/cesium/'

// Create your application's Cesium Viewer here.
const betterSkyInstance = new BetterSky(viewer, { time: null })

// Change only the options you need.
betterSkyInstance.update({ coverage: 0.5 })

// When leaving the scene, dispose of BetterSky before destroying the Viewer.
// betterSkyInstance.dispose()
```

`time: null` keeps your application's clock. Keep the Viewer rendering continuously for animated clouds. Continue with the [user guide](https://github.com/iamthek/bettersky-cesium/blob/main/BetterSky.README.md) for options, asset loading, retries and cleanup, or browse the [changelog](https://github.com/iamthek/bettersky-cesium/blob/main/CHANGELOG.md).

## License

Version `1.1.3` uses the [Apache License 2.0](https://github.com/iamthek/bettersky-cesium/blob/main/LICENSE), allowing personal and commercial use, modification and redistribution under its terms. Preserve the license, [NOTICE](https://github.com/iamthek/bettersky-cesium/blob/main/NOTICE) and applicable [third-party notices](https://github.com/iamthek/bettersky-cesium/blob/main/THIRD_PARTY_NOTICES.md) when distributing the SDK. Third-party materials retain their own licenses.

Contact email: [iamthek@qq.com](mailto:iamthek@qq.com).

## Support the Project

The project is maintained in my spare time. If it has helped you, you can buy me a coffee 🙏☕ — your support keeps the project maintained and improving.

<p align="center">
  <img src="https://iamthek.github.io/buy_me_a_coffee_alipay.jpg" alt="Alipay" height="267">
  <img src="https://iamthek.github.io/buy_me_a_coffee_wechat.jpg" alt="WeChat Pay" height="267">
</p>

*This payment channel currently only supports users in mainland China, with overseas users coming soon.*

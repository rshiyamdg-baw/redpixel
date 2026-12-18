# ReddPixel | Motion study

A JavaScript exploration of how camera movement, scene transitions and an HTML interface can share one timeline in a React Three Fiber portfolio.

## Read the code

- [App.jsx](src/app/App.jsx) gates the scene and layout behind the loading view.
- [Experience.jsx](src/app/Experience.jsx) and [Layout.jsx](src/app/Layout.jsx) separate the 3D view from the interface.
- [TimelineBridge.jsx](src/core/timeline/TimelineBridge.jsx) connects the scene to the timeline. Compare the [traversal keyframes](src/core/timeline/traversalKeyframes.js) with the [easing definitions](src/core/timeline/traversalEasing.js) to see where movement and timing are defined.

For a separate TypeScript implementation with hardware-aware rendering, see [ReddPixel](https://github.com/Rshiya/reddpixel).

## Run locally

From the repository root with Node.js and npm installed, run

```sh
npm install
npm run dev
```

Open the URL Vite prints. Run `npm run build` for the production bundle.

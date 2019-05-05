```
const defaultWebpackOptions = {
  context: '.',
  paths: defaultPathOptions,

  postcssOptions: null,
  babelOptions: null,
  tsLoaderOptions: null,
  cssLoaderName: 'css-loader',
  scssLoaderName: 'sass-loader',
  tsLoaderName: 'ts-loader',

  assetsManifestOptions: null,
  liveReloadOptions: null,
  runtimePublicPath: null,
  copyOptions: null,
  commonChunks: null,
  statsOptions: null,
  middleware: null,
  processWebpack: null,

  afterBuilt: null,
  afterWatched: null,
}
```
# Making a plugin for Cutroom

Plugins > Create a plugin makes a working starter and opens its folder. Change the files, then press "Load again" in the panel menu. Plugins > Pack makes one `.cutplugin` file to share; a friend opens it with Plugins > Install.

A plugin is a folder with `plugin.json`:

```json
{
  "id": "my-plugin",
  "name": "My plugin",
  "version": "1.0.0",
  "author": "You",
  "description": "What it does, in one sentence",
  "icon": "zap",
  "panel": "index.html",
  "main": "main.js",
  "dev": true,
  "effects": [{ "id": "tint", "name": "Tint", "does": "Colours the clip", "params": { "amount": 0.5, "color": "#ff8800" }, "file": "tint.glsl" }]
}
```

Every part is optional except `id` (small letters, numbers, dashes) and `name`. A plugin needs at least one of `panel`, `main`, `effects`.

## Panel
A normal web page. It is a panel like all others: dock it, stack it, float it, resize it. Load `<script src="/plugin.js"></script>` first; then `window.cutroom` is there and the page has Cutroom's colours as CSS variables: `--bg --sf --alt --ink --mu --ln --ac --on`.

## main.js
Runs once when Cutroom starts: `export default (cutroom) => { cutroom.command('Name in the Plugins menu', () => { }, { icon: 'zap', key: 'Alt+1' }); }`

## window.cutroom
- Read: `project`, `comp`, `selection` (full layers), `time`, `theme`
- `edit(ops, label)`: any editing operations, one undo step. Same operations as Claude uses (reference topics "operations" and "layers"), for example `{ op: 'add', layers: [{ type: 'text', text: 'Hi', start: 0, duration: 3 }] }`
- `seek(t)`, `play()`, `select(ids)`, `addEffect(type, params)`, `import(paths)`, `analyze(options)`
- `pick({ types: ['png'], multi: true })` opens the Windows file window
- `get(key)`, `set(key, value)` keep settings; `saveFile(name, blobOrText)` returns a path you can `import`; `fileUrl(path)`
- `on('select' | 'change' | 'time' | 'theme', fn)` returns a function that stops it
- `toast(text, isError)`, `ask(question, value, button)`, `confirm(question, button, detail)`, `menu(x, y, items)`, `open()`

## Effects
GLSL that runs on the graphics card, in the preview and in the export. Write one function: `vec4 fx(vec2 p)`, with p from 0 to 1. `src(p)` reads the picture (premultiplied alpha). Parameters become uniforms with the same name: a number is `float`, `[x, y]` is `vec2`, a `#rrggbb` colour is `vec4`. Also there: `uRes` (size), `uTime` (seconds), `uS` (preview scale: multiply pixel sizes by it), `uSeed`, `luma(rgb)`, `un(c)`, `pre(c)`, `rgb2hsv`, `hsv2rgb`, `toLin`, `toGam`.

```glsl
vec4 fx(vec2 p) { vec4 c = src(p); return vec4(mix(c.rgb, color.rgb * c.a, amount), c.a); }
```

In a project the effect is called `my-plugin.tint`. Its sliders and keyframes are made for you.

A plugin can change projects and read files the person opens, so install only plugins from people you trust.

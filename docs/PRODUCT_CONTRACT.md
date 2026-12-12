# Rabbita Product Contract

[README](../README.md) | [中文文档](../README_CN.md)

## Component Class and Maturity

- **Repository**: `rba` (MoonBit modules `moonbit-community/rabbita` v0.12.10 and `moonbit-community/warren` v0.2.1, plus `@rabbita/vite`)
- **Component class**: Declarative functional web UI framework and companion development toolchain for MoonBit
- **Target platforms**: `js` (preferred for `rabbita`) and `native` (supported for `rabbita` SSR/layout APIs and preferred for `warren`)
- **Maturity**: Active production use (`mooncakes.io`, `moonbitlang.com`, and the Rabbita playground), pre-1.0 API surface

## Owned Responsibilities

Rabbita owns the functional UI runtime and browser integration primitives in MoonBit:

- **TEA runtime and Cell architecture**: Manages `App` mounting (`App::mount`), initialization commands (`App::with_init`), opaque `Cell` composition (`simple_cell`, `cell`, `cell_with_emit`, `static_cell`), dirty-cell VDOM diffing, and string rendering (`render_to_string`).
- **Typed view and DOM layers**: Exposes strongly typed constructors and bindings in `rabbita/html`, `rabbita/svg`, `rabbita/dom`, and `rabbita/js`.
- **Explicit side effects and subscriptions**: Encapsulates asynchronous commands (`Cmd`, `Emit`, `batch`, `delay`, `effect`, `perform`, `attempt`, `none`) in `rabbita/cmd` and event subscriptions in `rabbita/sub`.
- **Browser capabilities**: Supplies typed modules for HTTP requests (`rabbita/http`), WebSockets (`rabbita/websocket`), navigation and URL parsing (`rabbita/nav`, `rabbita/url`), clipboard access (`rabbita/clipboard`), and dialogs (`rabbita/dialog`).
- **MoonSuite workspace layout helpers**: Exposes `RabbitaMoonSuiteProductHome` and workspace-relative path resolvers (`moonsuite_product_*`) in `rabbita/moonsuite_layout.mbt`.
- **Developer tooling**: Ships `warren` (`warren new`, `warren dev`, `warren build`) for live-reload previews and static builds, along with `@rabbita/vite` for Vite integration.

## Excluded Responsibilities

- **Backend application servers and databases**: Rabbita provides `render_to_string` for HTML output, but it does not ship an HTTP server framework, ORM, or persistence layer.
- **CSS frameworks and design systems**: Layout styles, component themes, and design tokens belong to host applications or dedicated UI kits.
- **General-purpose JavaScript bundling**: `warren build` delegates optional minification to `terser`, and Vite projects handle asset graphs through `@rabbita/vite` and Vite itself.
- **Cross-repository workspace orchestration**: Outside the `moonsuite_layout.mbt` path helpers, Rabbita does not manage processes or state for other MoonSuite tools.

## Current Capability Matrix

| Area | Package / Tool | Status | Notes |
| --- | --- | --- | --- |
| Core TEA runtime & Cells | `rabbita` | Available | `App`, `Cell`, dirty-cell diffing, `render_to_string` |
| HTML & SVG views | `rabbita/html`, `rabbita/svg` | Available | Typed elements, attributes, and event handlers |
| Browser DOM & JS interop | `rabbita/dom`, `rabbita/js` | Available | Typed DOM bindings and JS value wrappers |
| Commands & subscriptions | `rabbita/cmd`, `rabbita/sub` | Available | `batch`, `delay`, `effect`, `perform`, `attempt` |
| Networking & navigation | `rabbita/http`, `rabbita/websocket`, `rabbita/nav`, `rabbita/url` | Available | Typed HTTP, WebSocket, and URL routing primitives |
| Browser utilities | `rabbita/clipboard`, `rabbita/dialog` | Available | Clipboard and dialog wrappers |
| MoonSuite layout paths | `rabbita/moonsuite_layout.mbt` | Available | `product_id = "rabbita"` home path helpers |
| Local dev & static build CLI | `warren` | Available | Native CLI with live reload and optional `terser` minification |
| Vite integration | `vite-plugin` (`@rabbita/vite`) | Available | Wraps `moon build --target js` for Vite dev and build |
| Runnable docs & examples | `doc/`, `examples/` | Available | Verified guide modules and 9 example applications |

## Quick Start and Verification Commands

Install `warren` and create an app:

```sh
moon install moonbit-community/warren
warren new my-project
cd my-project
warren dev
```

Verify the core `rabbita` module from this repository:

```sh
moon -C rabbita check
moon -C rabbita test
```

Verify `warren` (native target):

```sh
moon -C warren check
moon -C warren test
```

## Boundaries and Limitations

- **Pre-1.0 API evolution**: Deprecated compatibility APIs (`cell_with_dispatch`, `simple_cell_with_dispatch`, `App::with_route`, `Dispatch`) remain present while newer `Emit`-based APIs supersede them.
- **Explicit Cell lifecycle**: A `Cell` stays inactive when its view is absent from the DOM, and messages sent to an unmounted cell are ignored.
- **Vite plugin path boundary**: `@rabbita/vite` requires `mainPkgDir` and MoonBit sources to stay inside the directory containing `vite.config.*`.
- **Optional minification dependency**: `warren build` falls back to uncompressed release JavaScript when `terser` is not installed on `PATH`.
- **Target constraints**: Browser DOM, HTTP, WebSocket, and navigation bindings target `js`, while `warren` targets `native`.

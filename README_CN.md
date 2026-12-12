# Rabbita

[English](README.md) | [Product Contract](docs/PRODUCT_CONTRACT.md)

面向 MoonBit 的声明式、函数式 Web UI 框架，架构灵感源自 The Elm Architecture。

本项目原名 `Rabbit-TEA`，现已更名为 `rabbita`。

## 核心特性

* 可预测的数据流

  状态更新沿着单一、清晰的路径流转，副作用由命令机制显式管理。

* 严格的类型系统

  全程静态类型约束，杜绝 `Any` 泛滥，拒绝基于字符串拼接的弱类型 API。

* 克制的产物体积

  压缩并开启 gzip 后约 15 KB，已包含流式 VDOM diff 与 MoonBit 标准库（由 `moonc` 自动裁剪无用代码）。

* 模块化组合

  通过 `Cell` 拆分业务逻辑并复用有状态视图。未发生变更的 Cell 会跳过 diff 与 DOM 修补。

## 快速开始

你可以直接在[在线 Playground](https://moonbit-community.github.io/rabbita/playground/) 中体验，也可以在终端创建本地项目。

请先确认已安装 [`moon`](https://www.moonbitlang.com/download/) 工具链：

```sh
moon install moonbit-community/warren
warren new my-project
cd my-project
warren dev
```

更多脚手架与开发服务器用法见 [Warren 文档](./warren/README.md)。若需接入 Vite，请查看 [rabbita-vite-plugin](./vite-plugin/README.md)。

## 示例

### 计数器

```mbt nocheck
using @html {div, h1, button}
enum Msg {
  Inc
  Dec
}

fn main {
  let app = simple_cell(
    model=0,
    update=(msg, model) => match msg {
      Inc => model + 1
      Dec => model - 1
    },
    view=(emit, model) => div <| [
      h1("\{model}"),
      button(on_click=emit(Inc), "+"),
      button(on_click=emit(Dec), "-"),
    ],
  )
  new(app).mount("app")
}
```

### 多 Cell 组合

每个 Cell 独立维护自身的状态模型、视图渲染与更新逻辑。更新发生时，框架仅对脏 Cell 执行 VDOM diff 与修补。

```moonbit nocheck
using @html {fragment, input, nothing, ul, li, p}
using @list {type List, empty}

struct Model {
  value : String
  items : Map[String, Bool]
}

enum Msg {
  Add
  Change(String)
  Done(String)
}

/// 待办计划
fn plan(name : String) -> Cell {
  @rabbita.simple_cell(
    model={ value: "", items: {} },
    update=(msg, model) => {
      let { value, items } = model
      match msg {
        Add => { value: "", items: items..set(value, false) }
        Done(key) => { ..model, items: items..set(key, true) }
        Change(value) => { ..model, value, }
      }
    },
    view=(emit, model) => {
      let { value, items } = model
      let items = items.map((todo, done) => {
        let text_style = if done { "text-decoration: line-through" } else { "" }
        li(style=[text_style], [
          p(todo),
          button(on_click=emit(Done(todo)), "done"),
        ])
      })
      div(style=["border: 1px solid black", "padding: 1em"], [
        h1(name),
        ul(items),
        input(input_type=Text, value~, on_change=s => emit(Change(s))),
        button(on_click=emit(Add), "add"),
      ])
    },
  )
}

/// 主应用
test {
  struct Model {
    plans : List[Cell]
  }
  enum Msg {
    NewPlan
  }
  let app = @rabbita.simple_cell(
    model={ plans: empty() },
    update=(msg, model) => {
      let id = model.plans.length()
      match msg {
        NewPlan => { plans: model.plans.add(plan("plan \{id}")) }
      }
    },
    view=(emit, model) => {
      fragment([
        div(model.plans.map(x => x.view())),
        button(on_click=emit(NewPlan), "new plan"),
      ])
    },
  )
  @rabbita.new(app).mount("app")
}
```

`Cell` 是一种不透明模型，由外层模型持有，内部细节对外隐藏。`Cell::view()` 是纯函数，负责将当前状态映射为 HTML 节点。

与常见的 hooks 风格不同，Cell 的生命周期完全显式：只要视图未挂载到真实 DOM，Cell 即处于非活跃状态，发往它的消息会被忽略。当外层模型移除该 Cell 后，垃圾回收器会直接回收它。

## 仓库结构

* `rabbita/`：核心 UI 框架（`html`、`svg`、`dom`、`cmd`、`sub`、`http`、`websocket`、`nav`、`url`、`clipboard`、`dialog`、`js`）及服务器端渲染支持（`render_to_string`）
* `warren/`：原生 CLI 工具，负责新建项目、热重载开发预览与静态发布构建
* `vite-plugin/`：`@rabbita/vite` 插件，用于将 MoonBit JS 构建接入 Vite 工作流
* `doc/`：带可验证代码的官方教程模块
* `examples/`：计数器、待办事项、推箱子、SSR、WebSocket、动画、订阅等示例应用
* `utils/shiki/`：Shiki 语法高亮封装
* `website/`：官网首页与在线 Playground 源码

## 采用项目

- [mooncakes.io](https://mooncakes.io)
- [moonbitlang.com](https://moonbitlang.com)
- [moonbit-community.github.io/rabbita](https://moonbit-community.github.io/rabbita)
- [bingque](https://www.bingque.com)
- [caimeo.space](http://caimeox.github.io/symweb)

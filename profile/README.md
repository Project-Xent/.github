# Project Xent

![0BSD](https://img.shields.io/badge/license-0BSD-3b82f6?style=flat-square)
![Release](https://img.shields.io/badge/release-0.4.0-22c55e?style=flat-square)

Native cross-platform UI. Your program keeps a model, handles messages, and
returns a view tree; the platform host reconciles that tree against real
controls, text shaping, scrolling, and accessibility on the target OS.

## Hosts

`xent-core` and `xent-kit` carry no platform headers. Application code is
written against their control protocol; each OS provides a host underneath.

| Host | Target | Status |
|---|---|---|
| Shared | [`xent-core`](https://github.com/Project-Xent/xent-core) layout, [`xent-kit`](https://github.com/Project-Xent/xent-kit) control protocol | 0.4.0 |
| [`fluxent`](https://github.com/Project-Xent/fluxent) | Windows 10 1903+ (x64, arm64) — Direct2D, DirectWrite, DirectComposition | 0.4.0, ships with the language bindings |
| NeXent | macOS — Metal, CoreAnimation, CoreText | Planned |
| LuXent | OpenBSD, FreeBSD, and Linux — [Arcan](https://arcan-fe.com) (`SHMIF`) display, [9P](https://9p.cat-v.org) UI resources | Planned |

## One program, five languages

Every language entry point is generated from the same control catalog and runs
the same model / update / view loop. The view never touches Win32 or AppKit;
today it runs on the Fluxent host on Windows.

<details open>
<summary><b>C</b> — <code>fluxent</code> + <code>xent-kit</code></summary>

```c
#include <fluxent/fluxent.h>
#include <math.h>

enum { MSG_INC = 1, MSG_DEC, MSG_RESET };

typedef struct Counter { int n; } Counter;

static void update(void *model, XtkMsg msg) {
    Counter *m = model;
    if (msg.tag == MSG_INC) m->n += 1;
    else if (msg.tag == MSG_DEC) m->n -= 1;
    else if (msg.tag == MSG_RESET) m->n = 0;
}

static XtkEl *view(XtkUi *ui, void *model) {
    Counter *m = model;
    XtkEl *buttons = xtk_row(ui, (XtkStackDesc){ .gap = 8, .align = XENT_FLEX_ALIGN_CENTER }, xtk_kids(
        xtk_sized(xtk_button(ui, "−", (XtkButtonDesc){ .click = xtk_msg(MSG_DEC) }), 48, NAN),
        xtk_sized(xtk_button(ui, "+", (XtkButtonDesc){ .style = XTK_BUTTON_ACCENT, .click = xtk_msg(MSG_INC) }), 48, NAN),
        xtk_button(ui, "Reset", (XtkButtonDesc){ .style = XTK_BUTTON_SUBTLE, .click = xtk_msg(MSG_RESET) })
    ));
    return xtk_grow(
        xtk_column(ui, (XtkStackDesc){ .gap = 16, .padding = { 32, 32, 32, 32 }, .align = XENT_FLEX_ALIGN_START }, xtk_kids(
            xtk_text(ui, "Counter", (XtkTextDesc){ .size = 28, .weight = XTK_FONT_SEMI_BOLD }),
            xtk_text(ui, xtk_fmt(ui, "Value: %d", m->n), (XtkTextDesc){ .size = 20 }),
            buttons
        )),
        1.0f
    );
}

int main(void) {
    flux_controls_all();
    Counter model = { 0 };
    FluxAppCfg cfg = { .title = L"Counter", .width = 960, .height = 640 };
    return flux_run(&cfg, &model, update, view);
}
```

</details>

<details>
<summary><b>Rust</b> — <code>oxent</code></summary>

```rust
use oxent::{App, ButtonStyle, El, FlexAlign, FontWeight, StackDirection, Ui, Window};

#[derive(Clone)]
enum Msg {
    Inc,
    Dec,
    Reset,
}

struct Counter {
    n: i32,
}

impl App for Counter {
    type Msg = Msg;

    fn update(&mut self, msg: Msg) {
        match msg {
            Msg::Inc => self.n += 1,
            Msg::Dec => self.n -= 1,
            Msg::Reset => self.n = 0,
        }
    }

    fn view<'ui>(&'ui self, ui: &'ui Ui<'ui, Self>) -> El<'ui, Self> {
        let buttons = ui
            .container()
            .dir(StackDirection::Row)
            .gap(8.0)
            .items(FlexAlign::Center)
            .child(ui.button().text("−").w(48.0).on_invoke(Msg::Dec))
            .child(ui.button().text("+").w(48.0).style(ButtonStyle::Accent).on_invoke(Msg::Inc))
            .child(ui.button().text("Reset").style(ButtonStyle::Subtle).on_invoke(Msg::Reset));
        ui.container()
            .dir(StackDirection::Column)
            .grow(1.0)
            .gap(16.0)
            .pl(32.0)
            .pt(32.0)
            .pr(32.0)
            .pb(32.0)
            .items(FlexAlign::Start)
            .child(ui.text().text("Counter").fontsize(28.0).fontweight(FontWeight::SemiBold))
            .child(ui.text().text(&format!("Value: {}", self.n)).fontsize(20.0))
            .child(buttons)
            .into()
    }
}

fn main() {
    std::process::exit(oxent::run(Window { title: "oxent counter", ..Default::default() }, Counter { n: 0 }));
}
```

</details>

<details>
<summary><b>Zig</b> — <code>zxent</code></summary>

```zig
const zx = @import("zxent");

const Counter = struct {
    n: i32 = 0,

    pub const Msg = union(enum) { inc, dec, reset };

    pub fn update(self: *Counter, msg: Msg) void {
        switch (msg) {
            .inc => self.n += 1,
            .dec => self.n -= 1,
            .reset => self.n = 0,
        }
    }

    pub fn view(self: *const Counter, ui: *zx.Ui(Counter)) zx.El(Counter) {
        const buttons = zx.container(ui).dir(.row).gap(8).items(.center)
            .child(zx.button(ui).text("−").w(48).onInvoke(.dec))
            .child(zx.button(ui).text("+").w(48).style(.accent).onInvoke(.inc))
            .child(zx.button(ui).text("Reset").style(.subtle).onInvoke(.reset));
        return zx.container(ui).dir(.column).grow(1).gap(16).pl(32).pt(32).pr(32).pb(32).items(.start)
            .child(zx.text(ui).text("Counter").fontsize(28).fontweight(.semi_bold))
            .child(zx.text(ui).text(ui.fmt("Value: {d}", .{self.n})).fontsize(20))
            .child(buttons).el;
    }
};

pub fn main() u8 {
    return zx.run(Counter, .{ .title = "zxent counter" }, .{});
}
```

</details>

<details>
<summary><b>Python</b> — <code>xenthon</code></summary>

```python
from dataclasses import dataclass, replace
from enum import Enum, auto

import xenthon as xtk


class Msg(Enum):
    INC = auto()
    DEC = auto()
    RESET = auto()


@dataclass(frozen=True)
class Model:
    n: int = 0


def update(model: Model, msg: Msg) -> Model:
    match msg:
        case Msg.INC:
            return replace(model, n=model.n + 1)
        case Msg.DEC:
            return replace(model, n=model.n - 1)
        case Msg.RESET:
            return replace(model, n=0)


def view(model: Model) -> xtk.El:
    return xtk.container(
        xtk.text(text="Counter", fontsize=28, fontweight=xtk.FontWeight.SEMI_BOLD),
        xtk.text(text=f"Value: {model.n}", fontsize=20),
        xtk.container(
            xtk.button(text="−", w=48, on_invoke=Msg.DEC),
            xtk.button(text="+", w=48, style=xtk.ButtonStyle.ACCENT, on_invoke=Msg.INC),
            xtk.button(text="Reset", style=xtk.ButtonStyle.SUBTLE, on_invoke=Msg.RESET),
            dir=xtk.StackDirection.ROW, gap=8, items=xtk.FlexAlign.CENTER,
        ),
        dir=xtk.StackDirection.COLUMN, grow=1, gap=16, pl=32, pt=32, pr=32, pb=32, items=xtk.FlexAlign.START,
    )


if __name__ == "__main__":
    raise SystemExit(xtk.run(Model(), update, view, title="xenthon counter"))
```

</details>

<details>
<summary><b>Haskell</b> — <code>hsxent</code></summary>

```haskell
import qualified Data.Text as T
import qualified Xent as X
import qualified Xent.Attr as A

data Msg = Inc | Dec | Reset

newtype Model = Model {count :: Int}

update :: Msg -> Model -> Model
update Inc m = m {count = count m + 1}
update Dec m = m {count = count m - 1}
update Reset _ = Model 0

view :: Model -> X.El Msg
view m =
  X.container
    [A.dir X.StackDirectionColumn, A.grow 1, A.gap 16, A.pl 32, A.pt 32, A.pr 32, A.pb 32, A.items X.FlexAlignStart]
    [ X.text [A.text (T.pack "Counter"), A.fontsize 28, A.fontweight X.FontWeightSemiBold] []
    , X.text [A.text (T.pack ("Value: " ++ show (count m))), A.fontsize 20] []
    , X.container
        [A.dir X.StackDirectionRow, A.gap 8, A.items X.FlexAlignCenter]
        [ X.button [A.text (T.pack "−"), A.w 48, A.onInvoke Dec] []
        , X.button [A.text (T.pack "+"), A.w 48, A.style X.ButtonStyleAccent, A.onInvoke Inc] []
        , X.button [A.text (T.pack "Reset"), A.style X.ButtonStyleSubtle, A.onInvoke Reset] []
        ]
    ]

main :: IO ()
main = X.run X.defaultWindow {X.title = "hsxent counter"} (Model 0) update view
```

</details>

## Pick a language

All five entry points are at **0.4.0** and run on the Windows host today.
Each binding repository includes `counter` and a 100,000-row `virtual_list`
example (`virtual-list` in Haskell).

| Language | Repository | Setup |
|---|---|---|
| C | [`fluxent`](https://github.com/Project-Xent/fluxent) | C23 with [xmake](https://xmake.io). Pull `fluxent 0.4.0` from [`xent-repo`](https://github.com/Project-Xent/xent-repo) and enter via `flux_run`. |
| Rust | [`oxent`](https://github.com/Project-Xent/oxent) | Rust 1.92, edition 2024, `*-pc-windows-gnullvm`. `oxent-sys` bundles `libxent.a`. |
| Zig | [`zxent`](https://github.com/Project-Xent/zxent) | Zig 0.17.1. Pass `-Dxent-bundle=<path>` for a release bundle, or point `-Dxent=` at a source checkout. |
| Python | [`xenthon`](https://github.com/Project-Xent/xenthon) | Python 3.12+. Prebuilt `cp312-abi3` wheels for `win_amd64` and `win_arm64` include the native runtime. |
| Haskell | [`hsxent`](https://github.com/Project-Xent/hsxent) | GHC 9.10.3, Cabal. Point `extra-lib-dirs` at the `lib` directory of a Xent release bundle. |

For C applications using xmake:

```lua
add_repositories("xent-repo https://github.com/Project-Xent/xent-repo.git")
add_requires("fluxent 0.4.0")

target("app")
    set_kind("binary")
    add_files("src/*.c")
    add_packages("fluxent")
```

To browse every control live on Windows, run `xmake run fluxent_gallery_decl`
(or `fluxent_gallery_imp` for the imperative scene API) in `fluxent`.
`xmake dist` builds the standalone `xent-0.4.0-<arch>-windows-gnu.zip` bundle
used by language toolchains.

## What ships in the toolkit

- **Text and media** — inherited font size and weight, style runs, wrapping,
  line limits, path and word ellipsis, selectable labels, and async image
  decoding with animated GIF, APNG, SVG, and nine-grid insets.
- **Inputs** — Button, SplitButton, DropDownButton, ToggleSplitButton,
  RepeatButton, Hyperlink, CheckBox, RadioButton, RadioButtons, ToggleSwitch,
  Slider, Rating, ComboBox, AutoSuggestBox, TextBox (single-line, multiline,
  read-only, IME, undo), PasswordBox, and localized NumberBox.
- **Collections** — virtualized ListView, ListBox, GridView, ItemsRepeater,
  ItemsView, and TreeView. Pass an item count and an `item(i)` builder; the host
  realizes only the visible window, supports variable-height rows, sticky group
  headers, and rubber-band selection.
- **Navigation and shell** — NavigationView (left, compact, minimal, and top
  pane modes, hierarchical flyouts, and built-in Settings item), TabView,
  SplitView, CommandBar with dynamic overflow, MenuBar, BreadcrumbBar,
  SelectorBar, FlipView, PipsPager, Pager, ScrollViewer, ScrollBar,
  PullToRefresh, and custom window TitleBar integration (custom slots, Snap
  Layouts, system menu) with Mica and Acrylic backdrops.
- **Overlays and pickers** — ContentDialog, Flyout, MenuFlyout, TeachingTip,
  Tooltip, InfoBar, InfoBadge, ProgressBar, ProgressRing, PersonPicture,
  Expander, LoopingSelector, DatePicker, TimePicker, CalendarView, and
  ColorPicker.
- **Host integration** — light, dark, system, and Windows contrast themes,
  system accent colors, right-to-left (RTL) layout and rendering, drag and drop
  for files and text, keyboard navigation, window accelerators and Alt access
  keys (KeyTips), UI Automation with custom automation properties and events,
  and Windows shell integration (taskbar progress and thumbnail buttons, system
  tray icons, and Toast notifications).

## Lower-level repositories

You do not need to clone these directly to build an application:

- [`xent-kit`](https://github.com/Project-Xent/xent-kit) — the C23 control
  catalog, atomic batch protocol, imperative `XtkScene` API, C reconciler, and
  binding code generator.
- [`xent-core`](https://github.com/Project-Xent/xent-core) — standalone
  Flex, Grid, SwiftStack, and Absolute layout engine, RTL mirroring, text
  measurement cache, semantics tree, and display lists. Usable on its own for
  headless layout.
- [`xent-repo`](https://github.com/Project-Xent/xent-repo) — xmake package
  recipes for `xent-core`, `xent-kit`, `cwinrt`, and `fluxent`.
- [`cwinrt`](https://github.com/Project-Xent/cwinrt) (`0.4.0`) — pure-C
  projection of the Windows Runtime used inside `fluxent`, versioned
  independently so non-Xent C projects on Windows can use it directly.
- [`xent-docs`](https://github.com/Project-Xent/xent-docs) — Sphinx manual and
  C API reference (English and Simplified Chinese).

## License

Every repository in Project Xent is released under the
[Zero-Clause BSD (0BSD)](https://opensource.org/license/0bsd) license.

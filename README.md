# OLIS

OLIS is a Pure Mozhi library for terminal UI building blocks. It follows the reusable-widget, layout, buffer and rendering ideas of tui-rs/Ratatui, while keeping the runtime dependency-free and implemented in `.mz`.

> **Current implementation status:** foundational scalar helpers and ANSI protocol strings only. The current checked-out Mozhi CLI is not installed in this environment, and the language/toolchain exposed by the available documentation has a limited value model. The virtual cell buffer, differential renderer, event backend, full widget set, and Unicode width engine are not yet implemented. This project does not claim terminal backend support until those are available and tested.

## Install

```sh
mz i github:mozhi-cb/olis
```

## Current API

```mozhi
import olis

echo(olis.cursor_to(0, 0))
echo(olis.style_text("ready", olis.bold()))
echo(olis.gauge_percent(3, 4))
echo(olis.checkbox(true))
```

All geometry/layout helpers use scalar arguments to avoid imposing a collection or object model on consumers. Coordinates and dimensions are zero-based. Rectangles are half-open: the origin is included and the right/bottom edge is excluded. `percent_size` uses integer percentages. `clamp_scroll` ensures the viewport remains within the content extent.

ANSI functions return strings; they do not write to stdout, enter raw mode, or mutate terminal state. Applications must reset styles and restore cursor/terminal modes on exit. Unsupported ANSI capabilities should be detected by the application and replaced with plain text.

## Development

```sh
mz test
mz run examples/demo.mz
```

The tests cover the scalar APIs. Run them with the same Mozhi toolchain used by downstream consumers; no Rust or C++ runtime is used by OLIS.

## Design direction

The long-term architecture is organized around a cell buffer, retained geometry, layout constraints, composable widgets, event/state separation, and a renderer that emits only changed cells. The public API will evolve as Mozhi gains the data structures and terminal I/O primitives needed to implement those layers in Pure Mozhi. Planned widgets include Block, Paragraph, List, Table, Tabs, Gauge, Sparkline, Chart, BarChart, Canvas, Scrollbar, Input, Checkbox, Select and TextArea.

## Package template

This package retains the `mzimport` Pure Mozhi package manifest and layout. See `mozhi.toml`, `src/`, `tests/`, and `examples/`.

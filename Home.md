# Nodens Wiki

Nodens is a C++23 framework for interactive desktop applications. This wiki documents **Nodens 0.1.1**, the current release ([release notes](https://github.com/eldritch-codex/nodens/releases/tag/v0.1.1), [changelog](https://github.com/eldritch-codex/nodens/blob/main/CHANGELOG.md)). Nodens is experimental: while the major version is 0, a release that changes the API bumps the minor version. Linux is the only supported platform.

> [!NOTE]
> **Mental model.** An `Application` is a stage manager. It owns the window, the task system and the event bus, and it runs the show one frame at a time. Your code is a set of **layers** that it calls in order: each frame, every layer updates, draws its UI and gets a chance to react to input. You write the layers; Nodens runs the loop.
>
> The wiki follows that picture, in the order you will need it:
>
> 1. **Run something.** [[Getting Started]] builds the template.
> 2. **See the whole.** [[Architecture Overview]] shows what the application owns and what one frame does.
> 3. **Meet the parts.** [[Layer System]] (your code), [[Event System]] (messages) and [[Concurrency and TaskSystem]] (background work).
> 4. **Write your own.** [[Creating a Custom Layer]], then [[Using ImGui and ImPlot]] for the UI.
> 5. **Build and measure.** [[Building and Toolchain]] and [[Profiling with Tracy]].
> 6. **Read working code.** [[Examples Guide]].

## Where to start

| You want to | Read |
|---|---|
| Get a window on screen today | [[Getting Started]] |
| Understand how the pieces fit | [[Architecture Overview]] |
| Add behavior to your app | [[Creating a Custom Layer]] |
| Fix a build problem | [[Building and Toolchain]] |

## This wiki and the API reference

The wiki explains **how and why**: tutorials, architecture and design rationale. The Doxygen API reference documents **what**: every class, function and module. It is not hosted yet; build it locally with `cmake --build build --target nodens-docs`.

The application template is a ready-made skeleton: [Nodens Application Template](https://github.com/eldritch-codex/template-nodens-app). To contribute, see [Branching and releases](https://github.com/eldritch-codex/nodens/blob/main/docs/BRANCHING.md): `main` is the trunk, small changes are committed directly and risky ones land through pull requests, and a release is a tag.

## AI assistance

The maintainer uses coding agents on this wiki and its pages: Claude Code and the maintainer's own agent, Armitage. Commits carry no co-author or AI attribution trailers, because the maintainer is responsible for every commit. This section is where the use of agents is disclosed.

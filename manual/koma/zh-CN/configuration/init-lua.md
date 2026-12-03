# 布局、外观与 init.lua

Koma 默认从 `~/.config/koma/init.lua`（或 `$XDG_CONFIG_HOME/koma/init.lua`，回退路径为 `/etc/xdg/koma/init.lua`）加载配置。可通过环境变量 `KOMA_CONFIG` 或启动参数 `koma -c <path>` 指定其他配置文件（支持 `~` 展开与相对当前工作目录解析）；较长的配置可拆分到 `~/.config/koma/lua/` 目录中并用 `require(...)` 引入。运行 `komactl init` 可直接生成这套模块化骨架（详见 [komactl 与工作区概览](/zh-CN/docs/protocols-and-tools/cli-and-overview/)）。

## 路径展开（`~` 与相对路径解析）

- **`~` 与配置目录相对路径**：在 `koma.act.spawn(...)`、`ctx:spawn(...)`、`koma.env(...)`（包含以冒号分隔的 `PATH` 项）、`koma.xwayland({ path = ... })` 与 `koma.resolve_path(path)` 中，`~` / `~/...` 会按 `$HOME` 展开，相对路径（`./...`、`../...`、`scripts/...`）会自动基于 `init.lua` 所在配置目录解析。
- **Shell `-c` 命令串安全保留**：在解释器 `-c` 参数后紧跟的命令字符串（例如 `{ "sh", "-c", "./run.sh" }`）会原样交给子 shell，不被改写。
- **沙箱内 `require(...)` 路径别名**：除点分模块名（`require("input")`）外，也支持路径风格写法（如 `require("./lua/input")`、`require("lua/input")`、`require("./input")` 或 `~/.config/koma/lua/input`）；但规范化后的目标仍严格限制在 `<config_dir>/lua/` 目录内，越界路径会被拒绝。
- **`komactl doctor` 诊断一致**：离线检查会按与运行时完全一致的规则展开 `koma.env("PATH", ...)` 与相对启动路径。

![Koma 横向滚动工作区布局与 Lua 配置预览](https://cdn.komawm.org/media/koma-scrolling.webp "Scrolling 连续横向滚动列布局与状态栏预览。")

## 配置校验与安全热重载

- **沙箱隔离**：Lua 5.4 求值环境设有 `4 MiB` 堆内存上限与指令数限制，并移除 `io`、`os`、`debug` 与 `package` 等系统库，避免配置死循环阻塞合成器。
- **离线预检**：修改 `~/.config/koma/init.lua` 后，先用 `komactl validate` 检查语法、窗口规则正则与手势配置：
  ```bash
  komactl validate ~/.config/koma/init.lua
  ```
- **原子重载**：保存 `init.lua`（自动监听变更）、执行 `komactl reload` 或按下 `Mod + Shift + R` 时，Koma 会先在隔离环境中完整校验新配置；若出现错误，当前运行中的窗口、工作区和快捷键保持不变。可通过 `komactl config-status` 查看当前生效路径与最近一次重载错误。

## 布局与工作区（`koma.layout`、`koma.dwindle`、`koma.scrolling`、`koma.workspace`）

有头工作区默认使用 `"dwindle"` 布局。你可以在 `~/.config/koma/init.lua` 中全局或按工作区分别指定 `"dwindle"`、`"scrolling"`、`"deck"`（单窗全视口聚焦 + 后台暂存栈）或 `"bsp"`：

```lua
koma.layout("dwindle") -- "dwindle" | "scrolling" | "deck" | "bsp"

koma.dwindle({
    force_split = 0,         -- 0 = 按宽高比自动分割, 1 = 左/上, 2 = 右/下
    preserve_split = false,
    smart_split = false,
    default_split_ratio = 1.0,
    size_limits_tiled = false, -- false = 严格按比例分割；true = 为客户端 min_size 让渡余量
    inner_gap = 6,
    outer_gap = 10,
})

koma.scrolling({
    preset_column_widths = { 1 / 3, 0.5, 2 / 3 },
    default_column_width = { proportion = 0.5 },
    default_column_display = "normal", -- "normal" | "tabbed"
    center_focused_column = "never",   -- "never" | "always" | "on_overflow"
    camera_damping_ratio = 1.0,
    camera_stiffness = 800.0,
    inner_gap = 8,
    outer_gap = 10,
    edge_auto_scroll = { enabled = true, trigger_width = 30, delay_ms = 100, max_speed = 1500 },
})

koma.workspace({ name = "1", layout = "dwindle", gaps = { inner = 6, outer = 10 } })
koma.workspace({ name = "2", layout = "scrolling" })
koma.workspace({ name = "agent:work", presentation = "headless", layout = "deck" })
```

`koma.workspace({...})` 还支持 `preferred_output`（如 `"eDP-1"`）以及简写整数参数 `gaps_in`、`gaps_out`。`special:<name>` 叠加层默认在点击外部窗口时收起（Hyprland 语义）；加 `dismiss_on_click = false` 后，点击外部只把键盘焦点交给被点击的窗口、叠加层保持显示且不再压暗背景，切换工作区或使用 scratchpad 快捷键仍会收起。

## 视觉外观（`koma.appearance`）

`koma.appearance({...})` 中的每个字段都带有默认值，只需覆盖需要调整的部分：

```lua
koma.appearance({
    corner_radius = 10,
    border = {
        enabled = true,
        width = 2.0,
        active_color = "#58a6ff",
        inactive_color = "#30363d",
        agent_leased_color = "#d2a8ff",  -- 智能体持有 Epoch 租约时的边框色
        human_preempt_color = "#f0883e", -- 按下 Mod + G 人类接管时的提示色
    },
    focus_ring = { enabled = false, width = 2.0, active_color = "#58a6ff", inactive_color = "#30363d" },
    shadow = {
        enabled = true,
        range = 16,
        render_power = 3,
        sharp = false,
        color = "#00000073",
        offset_x = 0.0,
        offset_y = 4.0,
        scale = 1.0,
    },
    dim = { dim_inactive = false, dim_strength = 0.15, brightness = 1.0, contrast = 1.0 },
    blur = {
        enabled = true,
        size = 6,
        passes = 3,
        noise = 0.0117,
        contrast = 0.8916,
        brightness = 0.8172,
        vibrancy = 0.1696,
        xray = true,
        ignore_opacity = false,
    },
    animations = {
        enabled = true,
        damping_ratio = 1.0,
        stiffness = 800.0,
        epsilon = 0.0005,
        open_scale_from = 0.88,
        close_scale_to = 0.92,
    },
})
```

渐变边框、自定义动画曲线与分通道样式见[动画、边框与模糊](/zh-CN/docs/configuration/animations-and-rice/)，编辑器类型补全配置见[编辑器类型补全 (koma-types)](/zh-CN/docs/configuration/lua-types/)。

## 快捷键、子模式与辅助接口

默认 `inherit_default_binds = true` 会加载内置快捷键表。`koma.bind(...)` 会按组合键原地覆盖，`koma.unbind(chord)` 可移除不需要的默认绑定：

```lua
koma.unbind("Mod + Return")
koma.bind("Mod + Return", koma.act.spawn({ "foot" }), { desc = "Launch foot" })
koma.bind("Mod + O", koma.act.overview.toggle(), { desc = "Toggle koma-overview" })
koma.bind("Mod + Shift + E", koma.act.quit(), { desc = "Exit Koma" })
```

内置默认绑定同样使用这套动作接口，包括 `koma.act.reload_config()`、`koma.act.quit()` 与 `koma.act.window.maximize_toggle()`。

| 辅助接口 | 用途 |
| :--- | :--- |
| `koma.env(key, val)` | 向 Koma 启动的子进程导出环境变量 |
| `koma.mode(name, spec)` | 定义子模式，通过 `koma.act.mode.enter(name)` 进入、`koma.act.mode.exit()` 退出 |
| `koma.on(event, fn)` | 注册生命周期事件回调 |
| `koma.macro.define(spec)` | 定义参数化 GUI 宏并暴露给 `koma mcp` |

### 快捷键总览浮层

`Mod + Shift + Slash` 会执行 `koma.act.overlay.keybinds_toggle()`。总览由合成器自身绘制，因此即使没有安装启动器，纯净会话中也能使用。按 `Escape`、再按同一组合键或单击即可关闭；浮层打开期间会独占键盘与鼠标按键，并且在会话锁定或放弃状态下拒绝打开（重载配置时也会关闭）。

面板按目录分类分组，展示实际生效的键位表，因此用 `koma.bind` 覆盖的组合键、用 `koma.unbind` 删除的默认绑定都已反映在内。面板的行与 `komactl keys` 使用同一份合并结果，二者不会出现分歧；每一行的来源（`builtin` 或 `config:<file>`）与 Lua 表达式可在 CLI 中查看。当绑定超出单页时，可使用 `Left`/`Right`、`PageUp`/`PageDown`、`Up`/`Down`、`H`/`J`/`K`/`L`、`Space`、`N`/`P` 或 `BackSpace` 翻页查看全部有效快捷键。

### 按住重复

移动、缩放、预设与循环类动作会在按住组合键期间持续触发，节奏与文本重复一致（`repeat_delay` / `repeat_rate`，默认延迟 `600` ms、频率 `25` Hz）。重复类别由动作决定，而不是由组合键决定：方向聚焦、窗口移动／交换、方向缩放、Dwindle 分割比例拖拽、滚动列与预设循环、工作区前后切换、Deck 循环、显示器聚焦／移动／交换都会重复。启动、关闭、退出、重载、暂存区、并入／拆出以及各类开关只执行一次。

可以按绑定覆盖该分类：

```lua
koma.bind("Mod + D", koma.act.focus.left())                                  -- 会重复（方向聚焦）
koma.bind("Mod + D", koma.act.window.close(), { repeat_while_held = false }) -- 不重复
```

`repeat` 是 Lua 保留字，因此直接写法是 `repeat_while_held`；`["repeat"] = false` 同样有效，并且是 JSON/IPC 使用的字段名。显式取值优先于动作自身的分类。待执行的重复会在以下情况取消：松开按键、改变修饰键、指针操作导致焦点变化、外部切换工作区、合成器移动／缩放或边框拖拽、客户端拖拽、会话锁定、重载配置。

`pass_through` 绑定不会在合成器侧重复：获得焦点的客户端会依据同一份 `wl_keyboard.repeat_info` 重复转发的按键，因此每个按住的组合键始终只有一层在执行。`komactl keys` 会在重复的行上标记 `[repeat]`，`komactl keys --json` 则带有 `"repeat": bool`。

## 环境变量（`koma.env`）

`koma.env(key, val)` 登记一个变量，Koma 会把它应用到**自己启动的每一个子进程**：快捷键的 `spawn`/`exec` 动作、事件回调里的 `ctx:spawn(...)`，以及宏执行。它不会改变合成器自身的环境——那在进程启动时就已经确定。

```lua
koma.env("QT_QPA_PLATFORM", "wayland;xcb")
koma.env("GDK_BACKEND", "wayland")
koma.env("NIXOS_OZONE_WL", "1")
```

| 目标 | `koma.env` 是否生效 | 说明 |
| :--- | :--- | :--- |
| 由快捷键、`ctx:spawn` 或宏启动的程序 | 是 | 会在 `WAYLAND_DISPLAY`、`DISPLAY`、`KOMA_INSTANCE_SIGNATURE` 以及 `--session` 模式下的 `XDG_*` 默认值之上叠加 |
| Koma 自身（光标主题与大小、GPU/EGL 后端） | 否 | 启动时从 Koma 自己的环境中读取，必须在启动 Koma 之前设置 |
| 由 systemd 用户单元、D-Bus 激活或另一个 TTY 启动的客户端 | 否 | 这些进程不会继承 Koma 的子进程环境 |
| `xwayland-satellite` | 否 | 只接收合成器的套接字与显示变量 |

需要覆盖整个会话的变量——包括 Koma 自身光标使用的 `XCURSOR_SIZE`、`XCURSOR_THEME`，以及由 systemd 或 D-Bus 启动的应用——应写入 `~/.config/environment.d/*.conf`。`koma-session` 包装脚本会先经登录 shell 重新执行，把该环境导入 `systemd --user` 与 D-Bus 激活环境，然后才启动 `koma.service`：

```ini
# ~/.config/environment.d/90-koma.conf
XCURSOR_SIZE=24
XCURSOR_THEME=Adwaita
```

`--session` 模式已经把 `XDG_SESSION_TYPE=wayland` 与 `XDG_CURRENT_DESKTOP=koma` 传给子进程，因此无需重复设置。

## 动态状态查询与事件钩子（`MacroContext`、`koma.on`）

按键回调函数与 `koma.on` 监听器都会收到只读上下文快照 `ctx`（`MacroContext`）。受保护窗口的 `app_id` 与 `title` 会自动脱敏为 `"[protected]"`，无头工作区中的窗口不会出现在常规桌面查询中：

- `ctx:focused_window()` — 返回当前聚焦窗口信息表（`id`、`app_id`、`title`、`workspace`、`floating`、`fullscreen`、`focused`）或 `nil`。
- `ctx:windows()` / `ctx:outputs()` / `ctx:workspaces()` — 返回可见窗口、显示器输出与工作区列表。
- `ctx:dispatch(action)` — 派发已编译的 `koma.act.*` 动作（例如 `koma.act.window.focus(win_id)` 或 `koma.act.workspace.set_layout(mode, workspace?)`；不允许在 `dispatch` 中嵌套 Lua 回调）。

`koma.on(event_name, function(ctx, event) ... end)` 支持的事件（最大嵌套深度为 `4`）：`"compositor.start"`、`"config.reloaded"`、`"window.mapped"`、`"window.closed"`、`"window.focused"`、`"workspace.focused"` 与 `"output.changed"`。

```lua
-- Run-or-Raise：已有 foot 则聚焦，否则启动新终端
koma.bind("Mod + Shift + T", function(ctx)
    for _, win in ipairs(ctx:windows()) do
        if win.app_id == "foot" then
            ctx:dispatch(koma.act.window.focus(win.id))
            return
        end
    end
    ctx:dispatch(koma.act.spawn({ "foot" }))
end, { desc = "Focus foot or launch it" })

-- 检测到超宽显示器时自动切换到 scrolling 布局
koma.on("output.changed", function(ctx, ev)
    if ev.width and ev.width >= 3440 then
        ctx:dispatch(koma.act.workspace.set_layout("scrolling"))
    end
end)
```

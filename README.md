# CY_MaxMCP — Model Context Protocol Bridge for Autodesk 3ds Max

![CY_MaxMCP Banner](assets/cy_mcp_banner.jpg)

[![3ds Max](https://img.shields.io/badge/3ds%20Max-2022%20--%202027-0284c7?style=flat-square)](https://cytools.gumroad.com/l/mxjxia)
[![License: MIT](https://img.shields.io/badge/License-MIT-ff8a2b?style=flat-square)](LICENSE)
[![Download on Gumroad](https://img.shields.io/badge/Download-Gumroad%20(Free%20%2F%20PWYW)-2db8ff?style=flat-square)](https://cytools.gumroad.com/l/mxjxia)

**CY_MaxMCP** connects **Autodesk 3ds Max (2022–2027)** directly to any **MCP-compatible AI coding assistant** (Antigravity, Claude Desktop, Cursor, Codex, etc.) over a secure loopback-only (`127.0.0.1`) bridge with Bearer token authentication, granular permission presets, live request logging, and a 1-click `Options...` setup dialog.

> **Official Download (`.mzp` installer):** [**CY_MaxMCP v1.0.0 on Gumroad (Free / Pay What You Want)**](https://cytools.gumroad.com/l/mxjxia)
> More 3ds Max tools by CY Tools: [CY Tools Storefront](https://cytools.gumroad.com) · [CY_Max Dock Hub](https://cytools.gumroad.com/l/hofmu)

---

## Control Panel

![CY_MaxMCP Control Panel](assets/cy_mcp_panel.png)

- **Dual Drag & Drop Workspace:** Dock the Control Panel natively inside 3ds Max or drag it directly onto your second monitor inside [CY_Max Dock Hub](https://cytools.gumroad.com/l/hofmu).
- **Security-First Loopback Bridge:** Binds strictly to `127.0.0.1` with private Bearer token authentication (view, copy, or regenerate anytime).
- **3 Quick Presets + In-Max Confirmation:** Switch instantly between **Read-Only Safe**, **Ask Confirm**, and **Full Auto**, toggle individual tool categories, and gate `execute_maxscript` / `execute_python` behind an in-Max confirmation prompt.
- **Multi-Version Side-by-Side Ports:** Automatically assigns TCP port `38765` for 3ds Max 2022–2026 and `38766` for 3ds Max 2027+ (customizable in `Options...`).

---

## 11 Built-in MCP Tools

| Category | Tool | Description |
| --- | --- | --- |
| **Read Scene & Hierarchy** | `scene_summary` | Scene statistics, frame range, units, and counts |
| **Read Scene & Hierarchy** | `list_objects` | Filterable list of scene nodes and classes |
| **Read Scene & Hierarchy** | `get_selection` | Current selection transforms and metadata |
| **Read Scene & Hierarchy** | `get_scene_hierarchy` | Parent-child node tree inspection |
| **Deep Inspection** | `inspect_materials` | Material graphs, maps, and OSL shader parameters |
| **Deep Inspection** | `inspect_modifiers` | Full modifier stack and parameter values |
| **Deep Inspection** | `inspect_tyflow` | tyFlow operators and simulation inspection |
| **Deep Inspection** | `get_listener_history` | Read recent MAXScript Listener output |
| **Create / Modify Scene** | `create_primitive` | Create parametric primitives in the scene |
| **Execute MAXScript** | `execute_maxscript` | Run MAXScript (supports optional confirmation dialog) |
| **Execute Python** | `execute_python` | Run `pymxs` Python (supports optional confirmation dialog) |

---

## Requirements

- **Autodesk 3ds Max 2022, 2023, 2024** (`PySide2 / Qt5`) or **2025, 2026, 2027** (`PySide6 / Qt6`) on **Windows x64**
- **External Python 3.10+ (Python 3.11 recommended)** installed separately on Windows for the external MCP stdio server (`mcp_server/server.py`), keeping 3ds Max's built-in Python environment completely untouched.
  - The included `setup_mcp_runtime.ps1` script can automatically install Python 3.11 via `winget` if missing and create an isolated `.venv311` with `mcp>=1.12,<2`.

---

## Quick Setup (3 Steps)

1. **Install the `.mzp`:** Download `CY_MaxMCP_v1.0.0.mzp` from [Gumroad](https://cytools.gumroad.com/l/mxjxia), drag and drop it into any 3ds Max viewport, and add **CY_Max MCP** from *Customize → Customize User Interface → Category "CY Tools"* to a toolbar.
2. **Setup Python Runtime:** Open **Options...** in the Control Panel, click **Copy Runtime Setup Cmd**, and run it in PowerShell to create `.venv311`.
3. **Connect Your AI Client:** Click **Copy MCP JSON** in **Options...** and paste it into your AI client's `mcp_config.json` (Antigravity, Claude Desktop, Cursor, Codex, etc.).

---

## License & Disclaimer

Released under the [MIT License](LICENSE). Provided "as is", without warranty of any kind. Not affiliated with Autodesk, Inc. Keep your Bearer token private and keep **Ask Confirmation** enabled when testing untrusted prompts.

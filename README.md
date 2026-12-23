<div align="center">

<a href="https://mifshowcase.store/mifbridge?ref=community"><img src="https://raw.githubusercontent.com/mifsopo1/MifBridge-Community/main/media/banner.jpg" alt="MifBridge: your AI says it's done, MifBridge proves it. Unreal Engine 4.27 and 5.3 to 5.8, UEFN (preview), Blender 3.6 to 5.2 and Unity 2022.3 LTS and Unity 6; Roblox Studio coming in 1.5. mifshowcase.store" width="100%"></a>

# MifBridge

**Let AI work in Unreal Engine and Blender. Every change is checked.**

<a href="https://www.fab.com/listings/cfca3a10-c4b4-4737-a029-3bac2703f50a"><img alt="On Fab" src="https://img.shields.io/badge/Fab-MifBridge%201.5.3-7C4DEB?style=flat-square&labelColor=1a1038"></a>
<img alt="Unreal Engine 4.27 and 5.3 to 5.8" src="https://img.shields.io/badge/Unreal%20Engine-4.27%20%7C%205.3%20to%205.8-7C4DEB?style=flat-square&labelColor=1a1038">
<img alt="Blender 3.6 to 5.2" src="https://img.shields.io/badge/Blender-3.6%20to%205.2-7C4DEB?style=flat-square&labelColor=1a1038">
<img alt="Windows" src="https://img.shields.io/badge/platform-Windows-7C4DEB?style=flat-square&labelColor=1a1038">
<a href="https://ccgather.com/leaderboard?u=mifsopo1"><img alt="CCgather: #9 worldwide, December 2026" src="https://img.shields.io/badge/CCgather-%239%20worldwide%20%C2%B7%20Dec%202026-7C4DEB?style=flat-square&labelColor=1a1038"></a>
<br>
<a href="https://lobehub.com/mcp/mifsopo1-mifbridge-community"><img alt="LobeHub: A Premium" src="https://img.shields.io/badge/LobeHub-A%20Premium-7C4DEB?style=flat-square&labelColor=1a1038"></a>
<a href="https://mcpservers.org/servers/mifshowcase-store"><img alt="Listed on mcpservers.org" src="https://mcpservers.org/badge.svg"></a>
<a href="https://allmcps.com/mcp/mifbridge"><img alt="AllMCPs" src="https://allmcps.com/api/badge/mifbridge"></a>
<a href="https://ko-fi.com/mifsopo"><img alt="Support MifBridge on Ko-fi" src="https://img.shields.io/badge/Ko--fi-support%20the%20project-7C4DEB?style=flat-square&labelColor=1a1038"></a>

[Website](https://mifshowcase.store/mifbridge?ref=community) · [Docs](https://mifshowcase.store/docs) · [All commands](https://mifshowcase.store/api-reference) · [Supported versions](https://mifshowcase.store/engines) · [Showcase](https://mifshowcase.store/showcase) · [Changelog](https://mifshowcase.store/changelog) · [Discord](https://discord.gg/Q493hqFQDQ)

</div>

---

MifBridge lets Claude and other AI assistants work inside Unreal Engine and Blender. It is an MCP server
(MCP is the Model Context Protocol, the standard way AI apps call tools) with two parts:

- **MifBridge**, a plugin for the Unreal Editor. The AI can build and wire Blueprints, work with assets,
  levels, materials and sequences, and gets the editor's own answer back. When a Blueprint fails to
  compile, the AI is told which node and pin caused it.
- **MifBlender**, a free Blender add-on under the MIT license. The AI can model, unwrap UVs, rig, light,
  animate, build Geometry Nodes and render. Each operation checks what it is given and refuses a bad
  value with the values that would work.

After every change, MifBridge looks at the editor to confirm the change really happened and tells the AI
exactly what it found. If a change did not happen, the AI is told that too.

You stay in charge of what the AI may do. MifBridge has three levels: read (look only), scratch (it can
make changes but cannot save them or run risky commands) and full. Only a person can change the level,
in the editor.

## See it work

Each of these was built through MifBridge or MifBlender, one command at a time. Click one to watch it.

<table>
<tr>
<td width="50%" align="center"><a href="https://mifshowcase.store/media/showcase/ue_nightcity.mp4?v=a26f1376bf"><img src="https://raw.githubusercontent.com/mifsopo1/MifBridge-Community/main/media/showcase/ue_nightcity.jpg" alt="A city lights up at dusk"></a><br><sub><b>Unreal Engine</b> · A city lights up at dusk</sub></td>
<td width="50%" align="center"><a href="https://mifshowcase.store/media/showcase/liquid.mp4?v=cc053f686c"><img src="https://raw.githubusercontent.com/mifsopo1/MifBridge-Community/main/media/showcase/liquid.jpg" alt="Liquid poured over a head, baked"></a><br><sub><b>Blender</b> · Liquid poured over a head, baked</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="https://mifshowcase.store/media/showcase/ue_bridge.mp4?v=aaef91e2be"><img src="https://raw.githubusercontent.com/mifsopo1/MifBridge-Community/main/media/showcase/ue_bridge.jpg" alt="A suspension bridge, strung cable by cable"></a><br><sub><b>Unreal Engine</b> · A suspension bridge, strung cable by cable</sub></td>
<td width="50%" align="center"><a href="https://mifshowcase.store/media/showcase/fur.mp4?v=b7a6ee1953"><img src="https://raw.githubusercontent.com/mifsopo1/MifBridge-Community/main/media/showcase/fur.jpg" alt="Thirty thousand hairs from one particle call"></a><br><sub><b>Blender</b> · Thirty thousand hairs from one particle call</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="https://mifshowcase.store/media/showcase/ue_coaster.mp4?v=3735103175"><img src="https://raw.githubusercontent.com/mifsopo1/MifBridge-Community/main/media/showcase/ue_coaster.jpg" alt="A roller coaster, laid and then ridden"></a><br><sub><b>Unreal Engine</b> · A roller coaster, laid and then ridden</sub></td>
<td width="50%" align="center"><a href="https://mifshowcase.store/media/showcase/newyork.mp4?v=fc2bff40f4"><img src="https://raw.githubusercontent.com/mifsopo1/MifBridge-Community/main/media/showcase/newyork.jpg" alt="Manhattan as a scale model, built in the order its calls ran"></a><br><sub><b>Blender</b> · Manhattan as a scale model, built in the order its calls ran</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="https://mifshowcase.store/media/showcase/ue_chess.mp4?v=bb581b23f4"><img src="https://raw.githubusercontent.com/mifsopo1/MifBridge-Community/main/media/showcase/ue_chess.jpg" alt="A chess set, built and then played"></a><br><sub><b>Unreal Engine</b> · A chess set, built and then played</sub></td>
<td width="50%" align="center"><a href="https://mifshowcase.store/media/showcase/cloth.mp4?v=241d3158b2"><img src="https://raw.githubusercontent.com/mifsopo1/MifBridge-Community/main/media/showcase/cloth.jpg" alt="Cloth over a sphere, baked"></a><br><sub><b>Blender</b> · Cloth over a sphere, baked</sub></td>
</tr>
</table>

<p align="center"><a href="https://mifshowcase.store/showcase"><b>See every showcase video</b></a></p>

## In the editor

<table>
<tr>
<td width="50%" align="center"><img src="https://raw.githubusercontent.com/mifsopo1/MifBridge-Community/main/media/unreal.jpg" alt="The Unreal Editor with a floating mossy rock island and two pine trees in the viewport, and the MifBridge panel listing the calls that placed it"><br><sub>Unreal Engine: the island handed over from Blender, with the MifBridge panel</sub></td>
<td width="50%" align="center"><img src="https://raw.githubusercontent.com/mifsopo1/MifBridge-Community/main/media/blender.jpg" alt="Blender with the same floating rock island built from scanned rocks and pines, and the MifBlender panel listing the operations that built it"><br><sub>Blender: the island built through MifBlender, with its panel</sub></td>
</tr>
<tr>
<td colspan="2" align="center"><a href="https://mifshowcase.store/oilrig"><img src="https://raw.githubusercontent.com/mifsopo1/MifBridge-Community/main/media/oilrig.jpg" alt="The Small Oil Rig FPS Map on open sea"></a><br><sub>A whole game level, built through MifBridge: the <a href="https://mifshowcase.store/oilrig">Small Oil Rig FPS Map</a></sub></td>
</tr>
</table>

## At a glance

| | MifBridge 1.4.0 |
|---|---|
| Unreal Engine | 4.27 and 5.3 to 5.8, editor plugin, Windows 64-bit |
| Blender | 3.6 to 5.2 LTS, through the free MifBlender add-on |
| Unreal Editor for Fortnite | Preview, through UEFN's own MCP server |
| Unity | 2022.3 LTS and Unity 6, editor package |
| Roblox Studio | Coming in 1.5, a free update |
| Typed commands | 1.4.0: 1,118 Unreal Engine endpoints, 428 Blender operations and 427 Unity tools, 1,667 MCP tools in all |
| MCP clients | Claude Code, Claude Desktop, Cursor, Codex and any other MCP client |
| Safety | Every write read back; edits go through the editor's own undo; read, scratch and full modes set by a person |
| Network | Listens on 127.0.0.1 only, and every request carries a token |
| License | Paid, one-time, full source included. MifBlender is free, and its Blender add-on is MIT |

The website lists every command and the test results behind each number:
[all commands](https://mifshowcase.store/api-reference) · [supported versions](https://mifshowcase.store/engines).

## What users say

> "Your MCP is what helps me produce usable output and save cost"
>
> A MifBridge user on Discord

## Get it

- **MifBridge:** on [Fab](https://www.fab.com/listings/cfca3a10-c4b4-4737-a029-3bac2703f50a) or on
  [mifshowcase.store](https://mifshowcase.store/store?ref=community).
- **MifBlender:** free, `pip install mifblender-mcp` or a download from
  [mifshowcase.store/mifblender](https://mifshowcase.store/mifblender).

## Install

1. Install MifBridge from Fab into your engine, or put the store download at
   `<YourProject>/Plugins/MifBridge/` and build your project's Editor target with the editor closed. Open the
   editor: the plugin starts on its own and listens on `127.0.0.1:8791`.
2. **Claude Code, one button:** in the editor's MifBridge panel, press **SETUP ▸ Set up Claude Code**. It
   sets up a private Python environment for the server, installs its packages and registers the server
   with Claude Code using the editor's own port and token.
3. **Any other MCP client:** install the server's packages, then add it to the client's config.

   ```bash
   cd <YourProject>/Plugins/MifBridge/Content/Python/MifBridge/mcp-server
   pip install -r requirements.txt
   ```

   ```json
   {
     "mcpServers": {
       "mif-bridge": {
         "command": "python",
         "args": ["<YourProject>/Plugins/MifBridge/Content/Python/MifBridge/mcp-server/server.py"],
         "env": {
           "MIF_BRIDGE_URL": "http://127.0.0.1:8791/api",
           "MIF_BRIDGE_TOKEN": "change-me-to-match-the-editor"
         }
       }
     }
   }
   ```

   For Cursor, Claude Desktop or Codex, `python Content/Python/MifBridge/setup_claude_code.py --project
   <folder with the .uproject> --client cursor` writes that entry for you (`claude-desktop` or `codex` for
   the others).

Full steps: [installation](https://mifshowcase.store/docs/installation) ·
[MCP server](https://mifshowcase.store/docs/mcp-server).

## About this repository

The MifBridge source code is private. This repository is its public home: it holds the links above and a
place to report bugs.

## Reporting a bug

[Open a Bridge report](../../issues/new?template=bridge-report.yml). The form asks for one JSON block: the
command you called, what you sent, what you expected and what actually happened.

Reports with the `bridge-report` label may be picked up and worked on automatically. Only the JSON block
is ever replayed; your notes are read by a person and never run. Any asset paths in it are moved into a
scratch folder first, so your own assets are never opened. If a bug only happens with one particular
asset, say so in the notes, because that one needs a person to look at it.

No GitHub account? Use the form at [mifshowcase.store/report](https://mifshowcase.store/report), or ask in
[Discord](https://discord.gg/Q493hqFQDQ).

## License

MifBridge is proprietary software; see [LICENSE](LICENSE) and the plain-English summary at
[mifshowcase.store/legal](https://mifshowcase.store/legal). MifBlender's Blender add-on is MIT; its MCP server is free to use but not open source. This
repository holds documentation only and does not grant any right to the software itself.

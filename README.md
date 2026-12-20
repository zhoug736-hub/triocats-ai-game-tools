# 三合喵 · AI 游戏工具箱

小红书开发笔记的配套资料。想马上试试，可以把下面的练习复制给自己的编程助手。只要浏览器就能玩第一关。

> 做一款单屏寻路练习。画一个 3 × 3 的格子，邮差在左上角，信箱在右下角，中间一格不能走。每次只移动一格，四步送到就赢。支持触屏方向键和键盘。走出边界不要扣步数。加一个撤回按钮，点提示只显示下一步。如果剩余步数不够，就说明需要撤回。返回一个可以离线运行的 HTML 文件。

试着先走「右、左」。这时只剩两步，离信箱仍有四格。点提示应该建议撤回。撤回后再点提示，应该只看到一个可行方向。最后试一下贴着边界往外走，看看步数是不是没变。

## 三合喵的工具怎么选

我用 ChatGPT 梳理玩法，用 Codex 修改、测试和打包。安卓端用 Java 和 Canvas，网页版用来验证闯关体验。项目技能放在项目目录内，方便逐项核对。录屏取自安卓模拟器，短教程用 FFmpeg 剪辑。

1. 先看 [router](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/70affc740b0922045f13f673e582c9605b3e7069/router)。从 [游戏开发技能库](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/70affc740b0922045f13f673e582c9605b3e7069) 选一个技能，读目录里的 SKILL.md 和它引用的资料。
2. 原型阶段用 prototype-fast。网页试玩用 web-game-playtest。下表也列出按功能核对的技能。项目索引收录了 83 项游戏技能，做一关用不着全装。
3. 在支持项目技能的 Codex 中，可以把选中的目录连同其配套文件放到项目的 `.agents/skills/` 下。先检查许可、脚本和权限，保留原库声明。也可以直接把下方练习当测试用例。
4. [下载工具总表](tools.csv)可查看项目记录里的两套技能库及四个 MCP 的固定版本和用途。另有[原型验收技能](skills/one-level-check/SKILL.md)和[上架清单](release.md)可以复制。

| 技能 | 适合解决的问题 |
| --- | --- |
| [prototype-fast](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/70affc740b0922045f13f673e582c9605b3e7069/skills/workflows/prototype-fast) | 先验证一个机制 |
| [web-game-playtest](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/70affc740b0922045f13f673e582c9605b3e7069/skills/web-engines/web-game-playtest) | 用浏览器试玩网页原型 |
| [puzzle](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/70affc740b0922045f13f673e582c9605b3e7069/skills/genres/puzzle) | 步数和解谜提示 |
| [input-systems](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/70affc740b0922045f13f673e582c9605b3e7069/skills/disciplines/input-systems) | 轻触和滑动冲突 |
| [game-ui-ux](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/70affc740b0922045f13f673e582c9605b3e7069/skills/disciplines/game-ui-ux) | 小屏幕信息层级 |
| [game-feel](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/70affc740b0922045f13f673e582c9605b3e7069/skills/disciplines/game-feel) | 动作反馈的时机和手感 |
| [save-systems](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/70affc740b0922045f13f673e582c9605b3e7069/skills/disciplines/save-systems) | 退出重进与旧进度 |
| [create-game-assets](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/70affc740b0922045f13f673e582c9605b3e7069/skills/disciplines/create-game-assets) | 美术尺寸、透明通道与授权核对 |

## 四个 MCP 到底用到了哪一步

| 上游仓库 | 项目实际进度 |
| --- | --- |
| [Unity MCP](https://github.com/CoplayDev/unity-mcp/tree/81542a7e86292b5c4c21b1782c5af23b567f45ce) | 服务启动、工具列表通过，未用它搭场景 |
| [Godot MCP](https://github.com/Coding-Solo/godot-mcp/tree/1209744fad78f3998f98c7394fd0f6ef50da5281) | 服务启动、工具列表通过，未在编辑器联调 |
| [Blender MCP](https://github.com/ahujasid/mcp-for-blender/tree/4cae3ff6fd797c89a04a954a27f837d7dbcebc78) | 服务启动、工具列表通过，未用来制作角色 |
| [GamRef MCP](https://github.com/itsjcole/gamref-mcp/tree/d7d4c2dfe6bef012a32b4c6b4d3c6c476a5cf626) | 只查阅了配置。远程工具需要 Pro 和授权，未接入，图库没有随配置开源 |

另存了 [mattpocock/skills](https://github.com/mattpocock/skills/tree/61703f8f71d668e40369940cc95e0d758d02e67b) 作为工程参考。网页验收也可参考 [Playwright](https://github.com/microsoft/playwright)，视频处理可参考 [FFmpeg](https://github.com/FFmpeg/FFmpeg)。

## 许可与范围

本仓库自编的教程、清单与验收模板按 [MIT](LICENSE) 开放。第三方插件的代码、资源和服务仍依各上游许可与条款使用。工具箱不含《三合喵》的游戏源码、关卡数据、美术、音频、品牌授权和签名材料。不要把密钥、私有仓库或个人资料复制进公开的案例或工单。

孤舟落叶工作室 · AI 辅助整理

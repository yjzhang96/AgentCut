# AgentCut

AgentCut 把旅行 Vlog 的素材初剪、个人剪辑习惯和成片发布放在同一个工作目录中。用 BaoCut 建立可编辑时间线，用 social-auto-upload 发布成片。

## 克隆项目

```sh
git clone --recurse-submodules https://github.com/yjzhang96/AgentCut.git
cd AgentCut
```

主仓库锁定两个维护仓库的具体提交，递归克隆即可取得包含 AgentCut 改动的版本。安装说明见 [BaoCut](https://github.com/yjzhang96/baocut/blob/agentcut/README.md) 和 [social-auto-upload](https://github.com/yjzhang96/social-auto-upload/blob/agentcut/README.md)。

## 旅行 Vlog skill

[travel-vlog-editing](built-in-skills/travel-vlog-editing/SKILL.md) 配合 BaoCut 自带的 vlog-from-clips 使用，记录按天初剪、实拍空镜与现场原声搭配、复改和时长统计的偏好。目录内包含[实际剪辑案例](built-in-skills/travel-vlog-editing/references/editing-examples.md)。在 Codex 中使用时，可将整个 travel-vlog-editing 目录复制到 ~/.codex/skills/。

## 开发与更新上游

在新克隆的 AgentCut 根目录执行一次，给两个子模块配置原作者的远程仓库，并切到自己的维护分支。

```sh
git -C baocut remote add upstream https://github.com/jimliu/baocut.git
git -C social-auto-upload remote add upstream https://github.com/dreammis/social-auto-upload.git
git -C baocut switch --track origin/agentcut
git -C social-auto-upload switch --track origin/agentcut
```

日常改动直接在对应子模块提交，并推送到自己的 `origin/agentcut`。需要同步上游时，在对应子模块的 `agentcut` 分支运行 `git fetch upstream` 和 `git merge upstream/main`。验证后运行 `git push origin agentcut`。

最后回到 AgentCut 根目录，提交并推送更新后的子模块指针。

```sh
git add baocut social-auto-upload
git commit -m "Update AgentCut submodule revisions"
git push
```

## 原项目与许可

| 组件 | 原作者与原始仓库 | 许可 |
| --- | --- | --- |
| BaoCut 视频编辑器 | Jim Liu 与 BaoCut 贡献者 · [jimliu/baocut](https://github.com/jimliu/baocut) | [BaoCut Community License 1.0](https://github.com/yjzhang96/baocut/blob/agentcut/LICENSE) |
| social-auto-upload 多平台上传工具 | dreammis 与项目贡献者 · [dreammis/social-auto-upload](https://github.com/dreammis/social-auto-upload) | [MIT License](https://github.com/yjzhang96/social-auto-upload/blob/agentcut/LICENSE) |

两个维护仓库的 agentcut 分支包含 AgentCut 的修改。旅行 Vlog skill 来自本项目的个人剪辑实践。

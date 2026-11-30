# AgentCut

AgentCut 把旅行 Vlog 的素材初剪、个人剪辑习惯和成片发布放在同一个工作目录中。用 BaoCut 建立可编辑时间线，用 social-auto-upload 发布成片。

## 克隆项目

```sh
git clone --recurse-submodules https://github.com/yjzhang96/AgentCut.git
cd AgentCut
```

主仓库记录两个上游的确切提交。上游项目各自的安装步骤见 [BaoCut](baocut/README.md) 和 [social-auto-upload](social-auto-upload/README.md)。

## 旅行 Vlog skill

[travel-vlog-editing](built-in-skills/travel-vlog-editing/SKILL.md) 配合 BaoCut 自带的 vlog-from-clips 使用，记录按天初剪、实拍空镜与现场原声搭配、复改和时长统计的偏好。目录内包含[实际剪辑案例](built-in-skills/travel-vlog-editing/references/editing-examples.md)。在 Codex 中使用时，可将整个 travel-vlog-editing 目录复制到 ~/.codex/skills/。

## 还原 AgentCut 的本地定制

在首次递归克隆后，从 AgentCut 根目录执行以下命令。BaoCut 的两个提交包含 macOS HDR 转 SDR 和时间线片段编辑改动。抖音补丁调整上传页面初始化，并将自主声明改为按显式参数设置。

```sh
git -C baocut fetch ../customizations/baocut/local-commits.bundle refs/heads/main
git -C baocut switch -c agentcut-local FETCH_HEAD
git -C social-auto-upload apply --check ../customizations/social-auto-upload/douyin.patch
git -C social-auto-upload apply ../customizations/social-auto-upload/douyin.patch
```

## 更新上游

在单独的干净克隆中更新主仓库锁定的版本，避免覆盖日常剪辑工作目录中的改动。

```sh
git submodule update --init --remote baocut social-auto-upload
git diff --submodule=log
```

升级时，将 BaoCut 定制提交变基到新上游并重新生成 bundle，在新版上传器上试用抖音补丁，必要时解决冲突并重新导出补丁。验证后，在两个子模块检出对应的上游提交，再提交主仓库中的子模块指针及更新过的定制文件。

## 原项目与许可

| 组件 | 原作者与原始仓库 | 许可 |
| --- | --- | --- |
| BaoCut 视频编辑器 | Jim Liu 与 BaoCut 贡献者 · [jimliu/baocut](https://github.com/jimliu/baocut) | [BaoCut Community License 1.0](customizations/baocut/LICENSE) |
| social-auto-upload 多平台上传工具 | dreammis 与项目贡献者 · [dreammis/social-auto-upload](https://github.com/dreammis/social-auto-upload) | [MIT License](customizations/social-auto-upload/LICENSE) |

customizations 下的修改由 AgentCut 单独维护。旅行 Vlog skill 来自本项目的个人剪辑实践。

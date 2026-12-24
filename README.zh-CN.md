# StarCut · 让每句口播都找到合适的画面

[English](README.md) · **简体中文** · [下载 v0.1.0-rc.2 候选版](https://github.com/haoxiaolong1102/starcut-video-editor/releases/tag/v0.1.0-rc.2) · [合流官网](https://heliuai.com/?utm_source=github&utm_medium=readme&utm_campaign=starcut)

StarCut 是给 Codex、WorkBuddy 等智能体用的开源剪辑技能。把定稿、口播或配音，以及手头的录屏交给它，先看口播粗剪和逐镜头规划，确认节奏后再渲染 9:16 竖屏视频。

**举个产品演示的例子。** 讲到“点一下导出，选 MP4”时，观众最想看清按钮在哪。StarCut 会把这一句和实际操作对齐，记录在镜头表（SHOTBOOK）里。如果原始录屏跳过了菜单，就标出需要补录的地方。

| 说到哪一句 | 画面怎么切 | 要检查什么 |
| --- | --- | --- |
| “这一步原来要花我一小时。” | 保留讲述者的镜头 | 第一句有没有被剪掉气口？ |
| “现在点一下导出。” | 切到实际录屏，聚焦按钮 | 手机上能看清按钮文字吗？ |
| “看看最后的结果。” | 展示输出文件，缺素材就标记补拍 | 画面能证明刚才的说法吗？ |

## 选一种安装方式

- **Codex 或本地智能体** · [通用 Skill 压缩包](https://github.com/haoxiaolong1102/starcut-video-editor/releases/download/v0.1.0-rc.2/starcut-video-editor.zip) · [安装说明](INSTALL.md)
- **WorkBuddy** · [手动安装包](https://github.com/haoxiaolong1102/starcut-video-editor/releases/download/v0.1.0-rc.2/starcut-video-editor-workbuddy-manual.zip) · [安装说明](adapters/workbuddy/INSTALL.md)
- **没有 Skill 导入入口的客户端** · [接入说明](adapters/generic-agent/INSTALL_GUIDE.md) · [主提示词](adapters/generic-agent/MASTER_PROMPT.md) · [工作流程](adapters/generic-agent/WORKFLOW.md)

**当前为候选版。** 智能体需要能读取文件并执行本地命令。包内含导演规则、数据结构、模板、验证脚本和适配说明。运行脚本需要 Python 3，实际处理音视频需要 FFmpeg 和 FFprobe。转录、渲染、人脸模型等按需另装。安装前可查看[打包清单](BUNDLE_MANIFEST.md)和[安全说明](SECURITY.md)。

## 第一次用 Codex 剪一段录屏

解压通用包，进入含 `SKILL.md` 和 `scripts/` 的目录。先用一小段不含隐私的素材试跑，把第一行的路径换成已有的视频项目目录。

```sh
PROJECT="/path/to/your/video-project"
python3 scripts/install_starcut.py --agent codex --scope project --project "$PROJECT"
python3 scripts/starcut_doctor.py --project-root "$PROJECT"
python3 scripts/detect_adapters.py --project-root "$PROJECT"
```

若从通用包安装到 WorkBuddy 用户目录，将第二行替换为 `python3 scripts/install_starcut.py --agent workbuddy --scope user`。如果已有同名安装，脚本会停下。先检查本地改动，需要升级并保存旧版时可加 `--backup-existing`。

重新加载智能体，打开视频项目。把示例文件名换成你的实际素材，再发送这段话。

> 使用 `$starcut-video-editor` 处理 script.md、RAW/voice.mov 和 RAW/demo.mp4。标出重复和停顿，保留字级时间轴，先做口播粗剪和镜头表。缺少的录屏单独列出，等我确认后再渲染。原片只读，不加音乐。

先对照录屏确认剪点，再按本机条件选渲染器。导出后在手机上看一遍，检查字幕有没有挤出画面、说话有没有被截断。[镜头表模板](assets/templates/SHOTBOOK.md) · [成片检查表](assets/templates/QA_REPORT.md) · [完整技能说明](SKILL.md)

## 剪辑取舍与使用边界

- 支持真人口播、科普、观点视频、产品演示、连续旁白 Vlog 和轻动效绘本。优先用真实证据、录屏和截图，必要时再用信息图、生成画面或装饰动效。
- 候选版会检查停顿、重复口播和字幕框。检测到可用且已确认许可的 Remotion 后，符合条件的二、三级镜头需要实际渲染记录。HyperFrames、Remotion 等第三方工具和接口仍需在本机验证。[适配说明](references/adapters.md)
- 原素材只读，衍生文件另存。可选的 `SMOOTH_HIGH` 只处理皮肤区域，保留五官、肤色和脸型。未配置合法音乐时使用 `NO_MUSIC`。上传素材或对外发布前需获得明确授权。
- [MIT 许可证](LICENSE) · [授权核查](LICENSE_AUDIT.md) · [第三方声明](THIRD_PARTY_NOTICES.md) · [版本记录](CHANGELOG.md)

## 还差一个人帮你看首版？

在[合流](https://heliuai.com/?utm_source=github&utm_medium=readme&utm_campaign=starcut)可以[按设备找剪辑软件](https://heliuai.com/toolkit?utm_source=github&utm_medium=readme&utm_campaign=starcut)，也可以[到社群找搭档](https://heliuai.com/community?utm_source=github&utm_medium=readme&utm_campaign=starcut)，请对方说说前几秒看懂了什么。只分享你有权公开的内容。GitHub 下载无需注册合流。

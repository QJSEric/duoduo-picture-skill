# Duoduo Picture Skill

> 非官方、免费、仅限个人非商业使用的 `scenes-gathered-zine-v1-3` 转载包。

把普通旅行照片重组为安静、有呼吸感的纸感拼贴海报：保留真实摄影作为视觉锚点，用大块简化插画、单一结构色、手撕纤维边缘和主动留白扩展原场景。

## Skill 来源

| 项目 | 来源信息 |
| --- | --- |
| 原作者及版权方 | **Zeejay0** |
| 原始 GitHub 仓库 | [Zeejay0/gathered-scenes-zine-skill](https://github.com/Zeejay0/gathered-scenes-zine-skill) |
| 原始 Skill 名称 | `scenes-gathered-zine-v1-3` |
| 本地快照日期 | 2026-08-07 |
| 原始许可证 | [Gathered Scenes Zine Personal Non-Commercial License](LICENSE) |
| 转载性质 | 非官方、免费、仅供个人非商业使用 |

本仓库不主张该 Skill 的原创、官方合作或背书关系。Skill 文件来自上述日期安装到本机的快照；本仓库没有改写 Skill 正文或 `agents/openai.yaml`。新增加的文件只有本 README 与 `NOTICE.md`。

## 使用范围

本仓库完整沿用原作者的 **Gathered Scenes Zine Personal Non-Commercial License**：

- 可以免费用于个人学习、研究、实验和兴趣创作；
- 可以在保留原许可证、版权、署名与来源的前提下免费分享；
- 不得用于收费生成、代做、咨询、培训、课程、订阅、广告变现、SaaS/API、客户项目、公司项目或其他商业用途；
- 任何商业使用都必须事先取得 Zeejay0 的明确书面授权。

请在安装或使用前阅读仓库根目录的 [`LICENSE`](LICENSE)。

## 安装

克隆本仓库后，把 Skill 文件夹复制到 Codex Skills 目录：

```bash
git clone https://github.com/QJSEric/duoduo-picture-skill.git
mkdir -p ~/.codex/skills
cp -R duoduo-picture-skill/skills/scenes-gathered-zine-v1-3 ~/.codex/skills/
```

如果 Skill 没有立即出现在 Codex 中，请重启 Codex。

## 使用

上传一张照片后调用：

```text
使用 $scenes-gathered-zine-v1-3，把这张照片制作成一张实景纸感拼贴海报。
保留照片里的核心主体和真实空间关系。
```

Skill 会先读取主体、空间、方向、色彩与安静区域，再决定摄影锚点、插画范围、结构色、撕纸边界、留白和微文案，而不是给所有照片套同一张模板。

## 仓库结构

```text
duoduo-picture-skill/
├── LICENSE
├── NOTICE.md
├── README.md
└── skills/
    └── scenes-gathered-zine-v1-3/
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

若公开分享使用结果，请保留原作者署名：`Visual Skill by @Zeejay0`。

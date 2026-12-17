# ppt-tricks

从《不老实-PPT特技概念稿(3).pptx》提炼出的 DSH skill 与网页动效展示。

## 文件

- `SKILL.md`：DSH skill 文件，放在 `skills/ppt-tricks/SKILL.md` 即可被 `ppt-tricks` 触发。
- `index.html`：完整动画播放网页，16 个动效 + 封面索引，单屏自适应，可直接用 GitHub Pages 部署。
- `assets/`：从原 PPT 提取并转成 WebP 的 7 张背景图。

## Skill 用法

把 `SKILL.md` 放到 DSH 的 skills 目录，例如：

```text
C:\Users\<你>\.dsh\skills\ppt-tricks\SKILL.md
```

然后在对话里说「用 ppt-tricks 做一份……」即可。

## 动效列表

MIRROR、BLEED、OVERPRINT、NATIVE CHART、SOLID、GRID、TYPE、MORPH、CAROUSEL、CAMERA、PARALLAX、HALF WHEEL、TELEPORT、IMAGE TYPE、SLICE、DROSTE。

## 来源

原 PPT：`不老实-PPT特技概念稿(3).pptx`。  
网页不是视频导出，而是把 PPT 的相邻页对象状态转成 CSS/JS 关键帧后重演。

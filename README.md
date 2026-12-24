# 八奈见杏菜（Yanami Anna Theme）

《败犬女主太多了！》主题的 **Antigravity 浅色 UI 主题插件**：以丰桥夏日蓝天与石蕗高中校园为基调，搭配清爽苏打蓝配色与 **1080p 小剧场动态壁纸**（八奈见杏菜、温水和彦与小海獭同框互动）。

![六幕剧情分镜与首页淡出效果预览](docs/storyboard.png)

## 界面效果

### 首页：石蕗高中夏日天台（`assets/home.webp`）

![首页动态壁纸预览](assets/home.webp)

- `1920×1080` · `12 fps` · `10s` 无缝循环（`120` 帧，`10` 个定期关键帧，`q=86`，`3.78 MiB`）
- 丰桥夏日蓝天白云、楼梯间挂钟、蓝白自动贩卖机、安全栏杆远眺街景与海岸线、铁丝网木长椅（便利店塑料袋、饭团、菠萝包、波子汽水与文库本轻小说）
- 呼吸感阳光斜束、纸飞机虚线轨迹、随风飘落的绿叶、汽水气泡与自动贩卖机微光
- **起承转合因果小剧场**：
  1. **【起】悠闲午休**：杏菜与小海獭坐着啃饭团/菠萝包（4 帧连续张嘴咀嚼），温水一旁安静翻轻小说（眨眼＋翻页）。
  2. **【承】吃完讨食破防**：杏菜起身以 4 帧连续跑姿冲向温水气呼呼鼓嘴抱怨（4 帧说话循环＋`💢`），温水惊跳后退冒汗（`!!`）。
  3. **【转】无奈投喂**：杏菜噗通坐下进入 4K 含泪啃菠萝包循环并向右偷瞄；温水先叹气，再收书抬手把波子汽水递向杏菜（小海獭同步举汽水）。
  4. **【合】满血复活闭环**：杏菜跳起挥手 Wink 道谢（飘起小爱心），随后跑回原位坐下继续开吃，温水收回手继续翻书，无缝衔接开头。

### 对话页：文艺部/教室明亮窗边（`assets/chat.webp`）

![对话页动态壁纸预览](assets/chat.webp)

- `1920×1080` · `6 fps` · `10s` 无缝循环（`60` 帧全独立不透明关键帧，`VP8X Alpha=0` / 无 `ALPH` 差分链，`q=82`，`3.17 MiB`，避免流式对话重绘时 Chromium 缓存淘汰引发闪白/跳帧）
- 微风白纱窗帘、蓝天绿叶、左下角轻小说与波子汽水瓶；中央保留大面积通透冰白，确保正文和代码阅读清晰；右下角窗台安全区安排三人日常小剧场。

## 配色方案（Light）

全部核心色采样自动画官方立绘并校验 WCAG AA 对比度：

| 用途 | 色值 | 对比度参考 |
| --- | --- | --- |
| 背景 `background` | `#f5faff` | 正文 `#1f2e47` on `#f5faff`：`12.99:1` |
| 卡片 `card` | `#ffffff` | 正文 `#1f2e47` on `#ffffff`：`13.64:1` |
| 主题主色 `primary`（钴蓝发色） | `#235399` | 按钮文字 `#ffffff`：`7.58:1` |
| 行内代码 `codeForeground` | `#1d4f91` | on `#f5faff`：`7.75:1` |
| 链接 `link`（领结天蓝系） | `#1864ba` | on `#f5faff`：`5.60:1` |
| 侧边栏 `sidebar` | `#ebf4ff` | — |
| 警示 `warning`（领结柠檬黄系） | `#936200` | on `#f5faff`：`5.02:1` |
| 成功 `success` | `#1c7456` | on `#f5faff`：`5.43:1` |
| 错误 `error` | `#bd3b4c` | on `#f5faff`：`5.14:1` |
| 代码注释 `syntax.comment` | `#5d728f` | on `#f5faff`：`4.69:1` |

## 安装方式

### macOS / Linux

```bash
git clone https://github.com/hjd-hitsz/yanami-anna-theme.git ~/.gemini/config/plugins/yanami-anna-theme
```

### Windows (PowerShell)

```powershell
git clone https://github.com/hjd-hitsz/yanami-anna-theme.git "$env:USERPROFILE\.gemini\config\plugins\yanami-anna-theme"
```

### 启用与切换

1. 在 Antigravity 的 **Customizations / Plugins** 中打开 **八奈见杏菜**（`yanami-anna-theme`）。
2. 在 **Themes** 卡片上点击 **Apply**（新装插件不会自动覆盖当前主题）。
3. 打开 **New chat** 或任意对话页即可预览动态壁纸。
4. 随时可在 **Settings > Appearance > Preset** 中切换其他主题或恢复为 `Default`。

> 如桌面端 UI 尚未缓存新目录，刷新界面或重启一次客户端即可显示。

## 仓库结构

```text
yanami-anna-theme/
├── plugin.json                    # 插件清单
├── themes/
│   └── yanami-anna-light.json     # 浅色配色与壁纸配置
├── assets/
│   ├── home.webp                  # 首页动态壁纸（1080p / 12fps，定期关键帧）
│   └── chat.webp                  # 对话页动态壁纸（1080p / 6fps，全独立不透明关键帧）
└── docs/
    └── storyboard.png             # 六幕剧情与淡出遮罩预览
```

## 许可与声明

- 主题配置与仓库打包代码基于 [MIT License](LICENSE) 开源。
- 本项目为**非商业同人粉丝主题**，与官方无关联。角色设计及原作版权归原作者及版权方所有（雨森たきび / いみぎむる / 小学館 / A-1 Pictures / 『負けヒロインが多すぎる！』製作委員会）。

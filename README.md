# 畅行无阻 · 扉页

仿照 WorkBuddy 个人「扉页」模板的版式与交互制作的单页站点，内容为本项目「畅行无阻——智能网联汽车车路协同路口通行优化系统」（TMYSLGCX2026014）的信号控制成果。

## 打开方式

- 直接双击 `index.html` 用浏览器打开即可，无需构建、无需联网（所有 CSS/JS/SVG 内联，图片在 `assets/figures/`）。
- 或起一个本地服务器：

```bash
cd site
python -m http.server 8765
# 浏览器访问 http://127.0.0.1:8765/
```

- 支持用 hash 直达某一页：`index.html#menu`、`#overview`、`#algo`、`#eval`、`#team`、`#notice`、`#price`、`#overview-msgs`、`#algo-msgs`、`#eval-msgs`、`#bye`、`#goodbye`。

## 页面结构（13 屏）

| id | 内容 |
| --- | --- |
| `s-intro` | 入口：夜景十字路口 SVG 插画 + 扉页文案（愿意 / 不愿意） |
| `s-menu` | 主界面：项目卡片 + 系统总览 / 算法设计 / 对比实验 / 项目团队 + 说明 / 指标；点击空白处进入告别页 |
| `s-notice` | 说明：仿真口径、工况、统计检验方式等 9 条 |
| `s-price` | 申报指标：要求 vs 本阶段实测 |
| `s-overview` → `s-overview-msgs` | 系统总览与两张对比图 |
| `s-algo` → `s-algo-msgs` | 奖励函数、稳定化机制、GA 权重与四张证据图 |
| `s-eval` → `s-eval-msgs` | 三基线 + 三方法、四张结果图 |
| `s-team` | 负责人、分工、下一阶段 |
| `s-bye` / `s-goodbye` | 告别页 / 再见页 |

## 交互说明（均在前景页面的 `<script>` 中）

- 任意带 `data-go="页面id"` 的元素点击后跳转页面并写入 `#id`，`popstate` 支持浏览器返回。
- 主界面 `data-blank-go="bye"`：轻触空白处前往告别页。
- 数据页的「备注」按钮带 `data-bp="bp-xxx"`，点击展开/收起对应 `.bp-text`。
- 除入口与主界面外，每个 `<section class="screen">` 会自动注入左上角「主界面」按钮。
- 右上角音乐开关用 WebAudio 合成 A 大调低频氛围垫音（无外部音频文件），首次点击页面自动尝试播放，点击按钮可关闭。

## 修改内容

- **文案**：直接在 `index.html` 对应 `<section id="s-xxx">` 内修改。
- **数据**：`s-price` 的指标行、`s-algo` 的权重与公式、`s-eval-msgs` 的备注文字。
- **图片**：替换 `assets/figures/` 下的 PNG（建议 1000×600，英文标注，以免中文字体缺失）。
- **配色**：每个 `.screen` 顶部的 CSS 变量 `--acc / --acc2 / --bg1 / --bg2 / --line` 统一控制主题。
- **回到顶部**：进入任意页面时脚本会重置滚动位置。

## 文件

```
site/
├── index.html              完整站点（单文件 CSS/JS 内联）
└── assets/figures/*.png    实验结果图（来源 signal_rl/artifacts/figures/）
```

## 已知说明

- 内容仅用于方法验证，数据来自自建微观仿真；页面里已注明「碰撞风险 / VRU 等待 / 轨迹预测准确率」不在本阶段范围。
- 移动端宽度 ≤420px 时指标表会自动缩小字号并调整列宽。

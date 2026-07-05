# 素材处理、版本与验收

## 文件策略

默认不要覆盖已有 HTML。

推荐命名：

- 历史备份：`index-YYYYMMDD-HHMM-current.html`
- 新版本：`index-YYYYMMDD-HHMM-topic.html`

如果用户明确说“在当前 HTML 继续修改，不需要另存”，就修改当前文件。

资源目录建议：

```text
页面目录/
  index-YYYYMMDD-HHMM-topic.html
  assets/
    qrcode.png
    illustrations/
      hero-desk.png
      materials-cta.png
      sticker-exam.png
```

## 绿幕插画处理

如果用户提供绿色背景插画，需要转透明 PNG。

基础命令：

```bash
python3 /Users/mamingming/Documents/Codex/2026-06-30/b/outputs/remove_green_screen.py input.png output.png
```

增强参数：

```bash
python3 /Users/mamingming/Documents/Codex/2026-06-30/b/outputs/remove_green_screen.py input.png output.png --hue-width 32 --softness 38 --blur-radius 0.55 --despill 1.0
```

如果边缘仍有绿边：

- 单张提高 `--despill`。
- 适当提高 `--softness`。
- 抠图后用浏览器或图片查看工具抽查边缘。

## 插画放置规则

首屏主插画：

- 桌面端放在标题右侧或标题下方，形成视觉锚点。
- 移动端放在标题和说明之间，不能压缩文字。

主体插画：

- 用于章节分隔和情绪节奏，不要整页铺满。
- 时间线节点可使用小贴纸，贴纸不应抢正文。

底部 CTA 插画：

- 可以放在二维码旁，但不能遮挡二维码。
- 二维码要有白底、足够留白、清晰可扫码。

## PC 交互建议

可选交互：

- 阅读进度条。
- 当前阶段高亮。
- 右侧节点跳转。
- Tips / 当前提醒卡片。
- 卡片 hover 微动效。
- 章节进入视口时轻量浮现。

注意：

- 固定右侧栏要短、紧凑，不能挡住主体内容。
- 吸附栏需要背景色，例如 `rgba(255,250,247,0.96)` 或实体卡片背景，避免滚动穿透。
- 如果右侧空白过大，应减少右侧内容高度，或改为顶部摘要 + 下方卡片流。

## 移动端规则

- 375px 宽度必须无横向滚动。
- 固定右侧栏、复杂 hover、桌面专用动效应隐藏或降级。
- 时间线、Tips、CTA 顺序垂直排列。
- 字号和卡片内边距要保证文字不挤压。

## 验收清单

完成后逐项检查：

- HTML 文件能打开。
- 所有本地图片路径正确。
- PC 宽屏没有明显空白失衡。
- 375px 手机无横向滚动。
- 文字不被遮挡、不重叠、不溢出按钮。
- 关键 CTA 和二维码在首屏或底部足够明显。
- 插画透明背景正常，没有明显绿边。
- 如果有固定栏，滚动时没有背景穿透。
- 如果页面包含官方日期或政策，已核验来源或标注“以官方公告为准”。

## 常用浏览器检查

如果有浏览器自动化能力，优先检查：

- 桌面：1440px 宽度。
- 手机：375px 宽度。
- 页面截图是否有横向滚动、破图、遮挡。
- 关键元素数量是否符合预期，例如 8 个时间线节点、13 张图片、1 个二维码。

如果没有自动化工具，至少用浏览器手动打开 HTML，分别缩放到桌面和手机宽度观察。

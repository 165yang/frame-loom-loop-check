# Loop Check

Preview a PNG sprite sheet in one offline HTML file. Compare a pose with the previous frame to spot drifting feet or a jump at the loop boundary. No installation, account or uploads.

Right-click and save [inspector.html](https://raw.githubusercontent.com/165yang/frame-loom-loop-check/main/inspector.html)

![Loop Check with the eight-frame bird sample](preview.png)

## Try the loop

1. Open `inspector.html` locally in Edge. Enable **Show previous frame**.
2. Click the first thumbnail and press the left arrow. You can compare the last pose with the start without scrubbing the whole timeline.
3. Choose **Open PNG**. Set columns, rows and the number of frames to play. For a 4 × 2 grid with an empty last cell, enter 4, 2 and 7.
4. If you have a matching Frame Loom JSON file, load it after the PNG to set the grid and playback speed automatically.

The inspector reads equal-sized cells from left to right, then top to bottom. It accepts PNGs up to 16 MiB and 16,777,216 pixels, with 1–128 frames and 1–60 fps. A JSON file describes cell positions, so check the artwork yourself when two sheets have identical dimensions.

## Need to build a sheet?

Frame Loom 1.0 is a separate offline editor. Drop in up to 128 PNG, JPEG or WebP stills, sort by frame number, adjust spacing and bottom alignment, then export a transparent PNG and its matching JSON. Indicative price for a single user is US$2. A single team's internal-use license is ¥49. Redistribution and custom work are excluded.

[Ask about the editor](https://github.com/165yang/frame-loom-loop-check/issues/new?title=Frame%20Loom%20licensing&body=Individual%20or%20team%3A%20). Issues are public. Mention individual or team use only. Keep contact details, payment information and private artwork out of the thread. An inquiry creates no order or payment obligation.

## 中文使用说明

下载 `inspector.html`，在 Edge 中本地打开。点击 **中文** 切换语言。勾选「叠加上一帧」检查角色脚底是否滑动。点击第一帧后按左方向键可回到最后一帧，按右方向键再回到起点。所有图片都在本机读取。

打开规则网格 PNG，依次设置列数、行数、有效帧数。例如 4 列 2 行、末格留空，填 4、2、7 即可。也可在打开 PNG 后读取配套的 Frame Loom JSON。支持 1–128 帧，1–60 FPS，图片上限为 16 MiB 和 16,777,216 像素。

**Loop Check 免费使用。** 如需把散图按编号排序、底部对齐、添加边距并导出透明 PNG 和 JSON，可另行选购离线编辑器 Frame Loom 1.0。单人参考价 2 美元，单团队内部使用参考价 49 元，不含转售、分发和定制。[询问编辑器授权](https://github.com/165yang/frame-loom-loop-check/issues/new?title=Frame%20Loom%20licensing)时只需说明个人或团队使用。公开留言请勿填写联系方式、支付资料或未公开素材。询价不产生订单或费用。

## Use and credits

You may download and run Loop Check for free for personal and commercial projects. Your images stay yours. This permission applies to the inspector only. The separate Frame Loom editor is not included. Both tools, the sample artwork and documentation were created with AI assistance. Tested in desktop Edge on Windows.

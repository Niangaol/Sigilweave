# 第三方依赖与素材授权

## 运行时依赖

| 依赖 | 版本 | 许可证 | 用途 |
| --- | --- | --- | --- |
| [Phaser](https://phaser.io/) | ^3.90.0 | MIT | 游戏引擎，随构建产物打包 |

## 开发依赖（不进入产物）

| 依赖 | 版本 | 许可证 | 用途 |
| --- | --- | --- | --- |
| [Vite](https://vite.dev/) | ^8.3.5 | MIT | 开发服务器与构建 |
| [Vitest](https://vitest.dev/) | ^5.0.5 | MIT | 单元测试 |
| [Playwright](https://playwright.dev/) | ^1.64.1 | Apache-2.0 | 浏览器回归脚本 |

## 自有素材声明

- **无外部美术素材**：全部像素图形由代码用几何图元实时绘制（Phaser Graphics），无图片图集。
- **无外部音频素材**：音效由 WebAudio 振荡器实时合成，无音频文件。
- **无外部字体包**：界面使用系统中文字体栈（SimSun / Songti 等）并以像素化渲染，不打包字体文件。
- 设计文档、源码、测试与截图均在本仓库内，随项目以 MITNC-1.0（MIT + NO CLAUDE License）发布，见 [LICENSE](LICENSE)。

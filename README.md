# Vibe Coding 教学资料

面向**分布式开发课程**的 Vibe Coding 模块教学包，配套《通用人工智能创新实践课（A）》第 14、16 周（8 学时）。

零构建、零依赖的课堂网页，clone 下来双击即可使用。第一课提供 TRAE 与 DeepSeek Harness（DSH）两个独立版本，共用四堂课大纲。TRAE 在线 Slides 收录了完整课堂流程、实操 Prompt、讲师组织与应急内容，以及 `assets/trae/` 中的全部 9 张截图。

## 快速开始

```bash
git clone https://github.com/jacklanda/vibe-coding-tutorial.git
cd vibe-coding-tutorial
open index.html              # macOS；Windows 直接双击
```

首页可选择 TRAE 或 DSH 课堂，也可直接打开课程大纲。

## 目录

```
.
├── index.html             # TRAE / DSH 课堂版本选择页
├── trae-slides.html       # 第一课 TRAE 浅色课堂 Slides（键盘翻页 / 打印 PDF）
├── course-syllabus.html   # 可视化课程大纲（可编辑 / 放映 / 导出）
├── lesson-1.html          # 第一课 TRAE 逐字教案（100 分钟）
├── lesson-1-dsh.html      # 第一课 DeepSeek Harness 逐字教案（100 分钟）
├── outline.md             # 完整课程大纲（Markdown）
├── assets/trae/           # 9 张实操截图，页面按文件名自动加载
├── docs/教学大纲.pdf       # 学院版教学大纲，本模块的约束来源
├── LICENSE                # Apache-2.0
└── README.md
```

## 课程结构

四节课，每节 100 分钟：

| 节次 | 周次 | 主题 | 产出 |
| --- | --- | --- | --- |
| 1 | 第 14 周 | 看见可能：Vibe Coding 是什么 | 能玩的小游戏 + 3 个选题 |
| 2 | 第 14 周 | 走通全程：一个 AI 应用从 0 到 1 | 立项卡 + 原型 + 仓库骨架 |
| 3 | 第 16 周 | 亮出作品（上） | 6 组答辩 + 互评 |
| 4 | 第 16 周 | 亮出作品（下） | 6 组答辩 + 颁奖 + 复盘 |

## 复现与继续开发

**课堂资料环境**：任意现代浏览器；网页不需要 Node 或本地服务。DSH 实操需按 [DeepSeek Harness 官方页面](https://www.deepseek.com/en/harness) 安装桌面应用，或按其 [GitHub README](https://github.com/deepseek-ai/deepseek-harness) 安装并启动 Web UI。

**改内容**（推荐在网页里改）：

- 点右上角「编辑」，文字、时间轴环节都能直接改，改动存在浏览器 localStorage（key 为 `vibe-syllabus-v2`）
- 点「导出」生成 Markdown，粘贴回 `outline.md` 即可入库
- 点「放映」，← → 翻页，用于课堂投屏

**改页面**（直接编辑源码）：

- 两个页面都是单文件：CSS 在 `<style>`，数据与渲染在 `<script>` 末尾
- 颜色、字体全部走 `:root` 里的 CSS 变量，改一处全站生效
- 大纲页的四节课由 `DEFAULT.lessons` 数组驱动，标题、时间轴、产出都在这里

**加第二课**：

1. 复制 `lesson-1.html` 为 `lesson-2.html`
2. 改文件头 `title` 与正文各段
3. 在 `course-syllabus.html` 的 `renderLessons()` 里，把对应章节标题包成链接

**加截图**：

1. 命名为 `assets/trae/step-XX-*.png`
2. 在页面里复制一个 `<figure class="shot">` 块，改 `src` 与图注
3. 图不存在时自动显示虚线占位框，不会报错

## 截图说明

| 文件 | 来源 |
| --- | --- |
| `step-01` 官网、`step-02` 安装、`step-03` 启动、`step-04` 会话、`step-06` git log、`step-09` 控制台报错 | 真实抓取 |
| `step-05` 运行、`step-07` 打磨前、`step-08` 打磨后 | 可运行示例页的截图，页面图注已写明「示例」 |

## 未收录

以下内容不随仓库发布：

- `easy-vibe/`、`vibe-vibe/` 第三方教程仓库（体积大，请从原站获取）
- 学生分组名单（含个人信息）
- 安装包与本地临时文件

## 致谢

课程结构参考 [Easy-Vibe](https://datawhalechina.github.io/easy-vibe/zh-cn)、[Google Vibe Coding 指南](https://cloud.google.com/discover/what-is-vibe-coding?hl=zh-CN)、[Microsoft Learn](https://learn.microsoft.com/en-us/training/modules/introduction-vibe-coding/)。

## 许可

[Apache-2.0](LICENSE)

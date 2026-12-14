<div align="center">

# Hi, I'm sol

**开发本地优先的 AI Agent、代码视频工具和日常工程技能。**
<br />
Building local-first AI agents, code-driven video tools, and practical engineering skills.

<p align="center">
  <a href="https://github.com/solplum/lzl-skill">
    <img src="https://img.shields.io/badge/lzl--skill-Agent%20Skills-FF5722?style=for-the-badge&logo=awesomelists&logoColor=white" alt="lzl-skill" />
  </a>
  <a href="#代表项目">
    <img src="https://img.shields.io/badge/Featured-Projects-4CAF50?style=for-the-badge" alt="Featured Projects" />
  </a>
  <a href="#更多工具">
    <img src="https://img.shields.io/badge/More-Tools-2196F3?style=for-the-badge" alt="More Tools" />
  </a>
</p>

</div>

---

## 代表项目

### 1. [云开 Yunkai · 本地手机 AI Agent](https://github.com/solplum/yunkai)

> 运行在手机本地的 AI 助手，提供 Android 和 HarmonyOS NEXT 双端原生实现。能读取当前屏幕内容、拆解多步操作并保存长期记忆，数据全部留在设备本地。

<div align="center">
  <img src="https://raw.githubusercontent.com/solplum/yunkai/main/docs/screenshots/demo.gif" alt="云开真机操作演示" width="340px" style="border-radius: 12px; box-shadow: 0 8px 24px rgba(0,0,0,0.12);" />
  <p><em>悬浮球唤起，读取屏幕控件结构，先展示操作计划卡再逐条确认执行。</em></p>
</div>

以下是云开在真机上的主要能力。

- **读懂屏幕再回答。** 通过无障碍与系统服务读取当前页面内容，支持跨应用提问与操作。
- **先看计划再动手。** 把自然语言拆成多步操作并展示计划预览卡，经你批准后再逐步执行。
- **数据留在设备本地。** API Key、上下文和向量记忆都保存在手机本地。

---

### 2. [anything2video v9 · 用代码做动画](https://github.com/solplum/anything2video)

> 我把分镜、角色动作和声音写进同一条时间轴。[AI Agent](https://github.com/solplum/anything2video/blob/main/SKILL.md) 可以从一句话、网页、PDF 或代码仓库出发，用 Remotion 制作科普动画、产品短片和故事漫剧。

<p align="center">
  <a href="https://raw.githubusercontent.com/solplum/anything2video/main/samples/previews/particle-echo.mp4" title="下载 720p 有声预览 · 横屏 14 秒"><img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/previews/particle-echo.webp" width="74%" alt="《深渊眨了一下眼》横屏动画。鲸鸣照亮海底石笋，黑暗中睁开一只巨眼。"></a>
  <a href="https://raw.githubusercontent.com/solplum/anything2video/main/samples/previews/borrowed-moon.mp4" title="下载 720p 有声预览 · 竖屏 20 秒"><img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/previews/borrowed-moon.webp" width="23.4%" alt="《借月》竖屏动画。水母收拢伞盖，把一轮月亮吸进身体。"></a>
</p>
<p align="center">
  <a href="https://github.com/solplum/anything2video/releases/tag/films-particle-echo" title="查看四份原片和 SHA-256 校验清单">1080p 原片</a> · <a href="https://github.com/solplum/anything2video/releases/download/films-particle-echo/particle-echo.mp4" title="下载引擎版横屏原片 · 14 秒 · 1920 × 1080">深渊眨了一下眼</a> · <a href="https://github.com/solplum/anything2video/releases/download/films-particle-echo/borrowed-moon.mp4" title="下载引擎版竖屏原片 · 20 秒 · 1080 × 1920">借月</a><br>
  深渊眨了一下眼 C++ 版 · <a href="https://github.com/solplum/anything2video/releases/download/films-particle-echo/abyss-4k.mp4" title="下载独立渲染版 · 3840 × 2160">4K</a> · <a href="https://github.com/solplum/anything2video/releases/download/films-particle-echo/abyss.mp4" title="下载独立渲染版 · 1920 × 1080">1080p</a>
</p>

两部无旁白短片共用[粒子显影](https://github.com/solplum/anything2video/blob/main/styles/particle-echo/STYLE.md)组件。14 秒的《深渊眨了一下眼》里，鲸鸣照亮了海底的石笋。20 秒的《借月》里，水母一收伞，月亮就开始融化。

**8 个视觉世界，23 种风格。** 每种风格都配有一部带声音的示范片，在 Remotion Studio 里可以直接播放和逐帧查看，无需 API Key。制作自己的视频时，可以先审分镜，修改后只重渲受影响的段落。

[本地试看](https://github.com/solplum/anything2video#开始体验) · [风格目录](https://github.com/solplum/anything2video#8-个视觉世界--23-种风格) · [复现鲸片](https://github.com/solplum/anything2video/blob/main/styles/particle-echo/DEMO.md) · [产品快剪](https://github.com/solplum/anything2video/blob/main/styles/prism-sizzle/DEMO.md)

<details>
<summary>再看六种画风与对应源码</summary>

<div align="center">
  <table>
    <tr>
      <td align="center">
        <a href="https://github.com/solplum/anything2video/blob/main/template/src/styles/epoch-gallery/index.ts">
          <img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/posters/epoch-gallery.jpg" width="240" alt="策展展廊" /><br>
          <b>策展展廊 · 全屏视觉叙事</b>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/solplum/anything2video/blob/main/template/src/styles/silhouette-cinema/index.ts">
          <img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/posters/silhouette-cinema.jpg" width="240" alt="光影剪影剧场" /><br>
          <b>光影剪影剧场 · 故事剧场</b>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/solplum/anything2video/blob/main/template/src/styles/sci-fi-chronicle/index.ts">
          <img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/posters/sci-fi-chronicle.jpg" width="240" alt="星海文明推演" /><br>
          <b>星海文明推演 · 科幻叙事</b>
        </a>
      </td>
    </tr>
    <tr>
      <td align="center">
        <a href="https://github.com/solplum/anything2video/blob/main/template/src/styles/anatomy/index.ts">
          <img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/posters/anatomy.jpg" width="240" alt="精密结构拆解" /><br>
          <b>精密结构拆解 · Three.js 3D</b>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/solplum/anything2video/blob/main/template/src/styles/shadow-puppet/index.ts">
          <img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/posters/shadow-puppet.jpg" width="240" alt="皮影戏台" /><br>
          <b>皮影戏台 · 东方戏影</b>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/solplum/anything2video/blob/main/template/src/styles/popup-book/index.ts">
          <img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/posters/popup-book.jpg" width="240" alt="手工立体书" /><br>
          <b>手工立体书 · Three.js 折纸剧场</b>
        </a>
      </td>
    </tr>
  </table>
</div>

</details>

---

### 3. [high-confidence-mingli-skill · 三盘交叉命理分析技能](https://github.com/solplum/high-confidence-mingli-skill)

> 用八字、紫微斗数和七政四余三套盘面交叉核对的命理对话技能。输出附带置信度约束，采用克制语气，支持通用 `SKILL.md` 规范。

<div align="center">
  <img src="https://raw.githubusercontent.com/solplum/fortune-observatory/main/apps/observatory/src/assets/observatory-hero-v1.png" alt="看运观测台" width="600px" style="border-radius: 10px;" />
  <p><em>结合古籍原典与高精度天文星历排盘，不做恐吓式解读。</em></p>
</div>

配套开源网站为 [看运观测台 (fortune-observatory)](https://github.com/solplum/fortune-observatory)，集成高精度天文星历排盘与多套视觉主题。

---

## 更多工具

下面这些开源工具覆盖代码审查、工作整理、界面改造和日常复盘。

| 应用场景 | 项目 | 做什么 |
| :--- | :--- | :--- |
| 代码与内容审查 | [logic-review](https://github.com/solplum/logic-review) | 按 11 项代码维度和 7 项内容维度做清单化审查，默认只查问题不擅自改代码 |
| 工作复盘与汇报 | [log-skill](https://github.com/solplum/log-skill) | 把日常记录整理成周报、简历素材、Git 变更备忘和交接表 |
| 前端界面改版 | [glassify](https://github.com/solplum/glassify) | 把已有 CSS、Tailwind 或 Flutter 项目改造成暗色通透的毛玻璃界面 |
| Git 工作流 | [agent-git-workflow](https://github.com/solplum/agent-git-workflow-skills) | 提供本地改动留痕、防冲突推送和主干对齐规则，避免误推主干 |
| 知识整理与复盘 | [weaver-evolve](https://github.com/solplum/weaver-evolve) | 协调记忆记录、目录整理和错误复盘三项子技能，持续维护 Agent 知识 |
| 工具安装与核验 | [setup-tool](https://github.com/solplum/setup-tool) | 自动检测环境依赖、比较并安装所需工具，验证可用性并输出说明 |
| 个人决策复盘 | [Reflection](https://github.com/solplum/Reflection) | 桌面端复盘应用，用来梳理心境并记录重要决策背后的思考 |

以上项目连同表现主义作图 `lzl-canvas`、项目决策顾问、架构诊断和测试方案设计等全部技能，都汇总在 [solplum/lzl-skill](https://github.com/solplum/lzl-skill)，内含分类索引和安装步骤。

---

## 联系

- GitHub: [@solplum](https://github.com/solplum)
- Email: 2021291696@qq.com

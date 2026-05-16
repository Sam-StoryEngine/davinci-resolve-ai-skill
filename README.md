# DaVinci Resolve AI Skill

一个用于达芬奇的 AI Agent Skill，通过 PostgreSQL 数据库查询和 Python Scripting API 实现自动转录、字幕生成、粗剪评审和片段颜色标记。

An AI agent skill for [OpenClaw](https://openclaw.com) that integrates with DaVinci Resolve's PostgreSQL database and Python Scripting API. Automate transcription, subtitle generation, rough-cut review, and clip color marking — all from your terminal.

## 功能 / What It Does

- **SRT 字幕生成** — 从时间线提取音频 → 云端 ASR 或本地 Whisper 转录 → 结合参考脚本自动校对 → 输出帧对齐的 SRT 文件
- **粗剪评审** — 转录访谈音频，生成评审文档，按叙事重要性颜色标记片段（保留 / 待定 / 建议删除）
- **逐字稿生成** — 带说话人分离和时间戳的段落式逐字稿
- **批量颜色标记** — 基于关键词或时间区间，直接在达芬奇时间线上标记片段颜色

## 前置条件 / Prerequisites

- **DaVinci Resolve Studio**（付费版）— 免费版不支持外部脚本调用
- **macOS** — 当前所有路径和命令基于 macOS，Windows/Linux 用户需自行调整
- **ffmpeg** — 用于音频提取（`brew install ffmpeg`）
- **Python 3** — 用于达芬奇 Scripting API
- **语音识别服务**（以下任选其一）：
  - [火山引擎 Seed-ASR 2.0](https://www.volcengine.com/docs/6561/1354868) — 中文准确率最高，保留英文大小写
  - [阿里云百炼 FunASR](https://help.aliyun.com/zh/model-studio/recording-file-recognition) — 速度快，准确率高，接入简单
  - [腾讯云语音识别](https://cloud.tencent.com/document/product/1093/37823) — 功能全面，认证较复杂（TC3 签名）
  - 本地 Whisper（推荐 Apple Silicon M1 及以上）— 完全离线，无需 API Key

## 快速开始 / Quick Start

1. 安装 [OpenClaw](https://openclaw.com)

2. 将 `SKILL.md` 复制到 skills 目录：
   ```bash
   mkdir -p .openclaw/skills/davinci
   cp SKILL.md .openclaw/skills/davinci/SKILL.md
   ```

3. 在达芬奇中启用外部脚本：
   - 偏好设置 → 系统 → 常规 → 外部脚本使用 → 设为 **本地**

4. 配置语音识别（任选其一）：
   ```bash
   # 火山引擎
   export VOLCENGINE_API_KEY="your_api_key"

   # 阿里云
   export DASHSCOPE_API_KEY="your_api_key"

   # 本地 Whisper（无需 API Key）
   pip3 install mlx-whisper
   ```

5. 在项目目录启动 OpenClaw，让它帮你生成字幕或评审粗剪。

## 核心功能 / Features

### SRT 字幕生成（10 步流程）

1. 确认目标音频轨和时间范围
2. 确认断句偏好（每行最大字数）
3. 预估处理时间
4. 过滤禁用片段
5. 提取音频 → 转录 → 生成 SRT 初稿
6. 全量加载参考材料（脚本、简报等）作为校对上下文
7. 自动校对：修正错字、同音字、人称代词（他/她/它）、专有名词
8. 列出不确定项，等待用户确认
9. 首条字幕对齐到第 0 帧
10. 交付 SRT 并提醒导入方式

### 粗剪评审

- 带说话人分离的访谈音频转录
- 生成带时间戳的段落式逐字稿
- 基于关键词匹配的片段颜色标记
- 标记需要从其他时间线拉回的片段

### 支持的语音识别服务 / Supported ASR Providers

| 服务 | 认证方式 | 速度 | 中文准确率 | 英文大小写 | 说话人分离 |
|------|---------|------|-----------|-----------|-----------|
| 火山引擎 | API Key | 快 | ★★★★★ | 保留 | 支持 |
| 阿里云 FunASR | API Key | 很快 | ★★★★★ | 全小写 | 支持 |
| 腾讯云 | TC3 签名 | 快 | ★★★★★ | 待测 | 支持 |
| 本地 Whisper | 无需 | 视硬件 | ★★★★ | 部分保留 | 不支持 |

### 最佳实践 / Tips for Best Results

- **提供参考材料**（口播脚本、项目简报、人物调研等），AI 会据此修正同音字和专有名词
- **云端 ASR + 参考材料校对**的组合效果接近完美，通常优于剪映等专用字幕工具
- 所有语音识别服务都容易在专有名词上出错——参考材料是提升准确率的关键

## 技术文档 / Technical Details

完整技术文档见 [SKILL.md](SKILL.md)，包含：

- PostgreSQL 数据库结构和查询语句
- Python Scripting API 参考
- 音频提取和时间戳映射代码
- 四家 ASR 服务的 API 接入文档（含 curl 示例）
- 中英文混排的智能断句逻辑
- 颜色标记工作流（关键词模式和区间模式）
- 已知限制和踩坑记录

## 已知限制 / Known Limitations

- 需要 **DaVinci Resolve Studio**（付费版）— 免费版不支持外部脚本
- 字幕格式（字体、大小、颜色）无法通过 API 设置 — 需在达芬奇 GUI Inspector 中手动配置
- SRT 必须从媒体池手动拖到字幕轨（API 放置会忽略时间码）
- 时间戳映射有约 1-2 帧误差，对字幕可接受

## 许可证 / License

MIT License — 见 [LICENSE](LICENSE)

## 作者 / Author

Created by **Sam (王昱霄)** / [今天没有故事](https://space.bilibili.com/166788439)

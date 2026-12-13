# IELTS 7.5

An eight-week IELTS practice plan for web and Android. Each day combines vocabulary review with listening, reading, writing, and speaking. Spaced repetition schedules vocabulary practice, and Firebase keeps signed-in users’ progress in sync.

[Open the web app](https://ielts75.vercel.app) · [Lesson pack format](docs/lesson-pack-format.md) · [Android build](build_apk.sh)

## How lessons reach learners

The web app loads lesson packs from its own origin. The Android app bundles lessons and can fetch new packs from Cloudflare Pages or import a local JSON file. New course material can reach existing installations without an APK rebuild.

## 中文说明

八周雅思备考计划，目标分数为 7.5。网页版和 Android 应用支持每日任务、单词复习和学习进度同步。

## 功能
- 🗂️ 单词 SRS 闪卡(342 词,C1–C2,云端英音 MP3 发音)
- 📖 阅读 / 🎧 听力(宽屏文章+题目同屏,听力内置音频)
- ✍️ 写作 / 🗣️ 口语(范文、句型、录音、AI 批改提示词)
- 📅 8 周计划 + 每日五项任务打卡 + 连续天数
- ☁️ Google 登录,网页/App 进度 Firestore 同步
- 🎓 **课程包**:每次上完课把课件丢进 `data/<日期>/`,自动做成「真题录音 + 原卷题目 + 课堂生词 + 同义替换 + 作业清单」的增量更新;网页部署即生效,已装 APK 联网自动拉取

## 技术
- 前端:原生 HTML/CSS/JS 单页应用(`www/`),清爽浅色绿主题
- 同步:Firebase Auth(Google) + Firestore
- 音频:打包时用 Google Cloud TTS 预生成,内置离线播放
- 打包:Capacitor → Android APK
- 部署:Vercel(根目录 `www`,推送自动部署)

## 课后更新(一次课 = 一个包)
```bash
python3 tools/lesson/prep.py data/20260912 --date 2026-09-12   # 素材 → 文本/页图/清单
# (Claude 按 .claude/skills/ielts-lesson 写 www/packs/lesson-20260912/pack.json)
node tools/lesson/build_pack.mjs www/packs/lesson-20260912/pack.json
```
格式说明:`docs/lesson-pack-format.md`

## 开发
```bash
# 本地预览
node tools/devserver.mjs        # http://localhost:8080
# 重新生成音频(需 Vertex/Cloud TTS key)
node tools/gen_audio.mjs
# 打包安卓
bash build_apk.sh
```

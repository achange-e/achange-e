<div align="center">

# achange-e · ポートフォリオ / Portfolio / 作品集

**Broadcasting & Hosting Arts × Interactive Educational Media × AI-Assisted Engineering**
<br>
<sub>播音与主持艺术背景 × 日语教育媒介设计 × 人机协同开发 · 面向日本高校申请与在日技术实践</sub>

[![KOTO Showcase](https://img.shields.io/badge/KOTO_4.1.0-Showcase_Live-C84B31?style=for-the-badge)](https://achange-e.github.io/koto/)
[![KOTO Web App](https://img.shields.io/badge/KOTO_App-Online_Study-2E5A88?style=for-the-badge)](https://achange-e.github.io/koto/app/)
[![KeigoLab](https://img.shields.io/badge/KeigoLab-Email_Checker-1F2937?style=for-the-badge)](https://achange-e.github.io/keigolab/)
[![PitchLab](https://img.shields.io/badge/PitchLab-F0_Pitch_DSP-3A6B5C?style=for-the-badge)](https://achange-e.github.io/pitchlab/)
[![PDF ja](https://img.shields.io/badge/Portfolio_PDF-日本語_A4-6B4E3D?style=for-the-badge)](https://achange-e.github.io/koto/KOTO-4.1.0-ja.pdf)

</div>

---

### 自己紹介 / About / 简介

- **日本語**：播音・司会（音声表現）を専攻背景としながら、中国語母語話者のための日本語学習支援・音声設計・敬語コミュニケーション支援ツールを個人開発しています。「人間が課題と品質基準を定義し、生成AIを統制された制作パイプラインとして協働させる」リサーチスルーデザイン（Research through Design）を実践しています。
- **English**: Undergraduate with a background in Broadcasting & Voice Expression, building interactive Japanese learning and communication tools through Research through Design (RtD) and controlled human-in-the-loop AI workflows.
- **中文**：播音与主持艺术专业背景，聚焦「汉字迁移、声音韵律、日语敬语沟通与人机协同质检管线」方向，持续打造可直接在线体验、带自动化验证的开源日语学习与留日生活工具。

---

### 代表作品 / Featured Projects

| Project | Focus | Live Demo & Docs |
|---|---|---|
| **[KOTO 4.1.0](https://github.com/achange-e/koto)**<br><sub>こと · 和紙書房</sub> | **日语学习系统 & N=1 研究型设计**<br>7,295 级分全量汉字释义（100% 交叉复核）、防剧透 `mean_kana` 训练、1,599 条离线日语音频、三档语速与播音跟读对比（Shadowing）、N5/N4 全真模考、30 篇分级阅读（含 N3 留学对话）及学习遥测导出。 | [三语展示页](https://achange-e.github.io/koto/) · [在线书房](https://achange-e.github.io/koto/app/) · [日本語 A4 PDF](https://achange-e.github.io/koto/KOTO-4.1.0-ja.pdf) |
| **[KeigoLab](https://github.com/achange-e/keigolab)**<br><sub>留学・就活 敬語メールチェッカー</sub> | **日本留学/就活敬语邮件体检器**<br>纯静态 57 条离线敬语与商务邮件规则引擎（二重敬语、尊谦错位、`〜させていただく` 滥用、バイト敬語、结构检查）、4 档收件人身份、12 组三档礼貌度对照、10 套实战模板填空与可选 BYOK AI 润色。 | [在线体验](https://achange-e.github.io/keigolab/) · [源码与文档](https://github.com/achange-e/keigolab) |
| **[PitchLab](https://github.com/achange-e/pitchlab)**<br><sub>日本語ピッチアクセント F0 可視化</sub> | **日语高低音调（F0 基频）实时可视化训练器**<br>纯浏览器 Web Audio YIN 算法（48kHz 最大误差 0.00352%）、48 词条与 13 组东京音调最小对立词（含助词「が」辨别尾高/平板）、实时 F0 曲线叠绘、无麦合成 DSP 演示与 JSON/CSV 声学报告导出。 | [在线体验](https://achange-e.github.io/pitchlab/) · [源码与文档](https://github.com/achange-e/pitchlab) |

---

### 技术栈与工程实践 / Tech & Engineering Practice

- **Frontend & Media**: Native HTML5 / CSS3 / ES2020 (Zero-build static apps), Canvas 2D, Web Audio API (DSP / Shadowing), Bilingual Typography (CJK/JP), IME-safe UI, Print-friendly A4 PDF
- **Quality & Verification**: Automated Node.js unit & rule testing, Headless Edge E2E verification (1280px & 390px, Light/Dark contrast audit, 0 horizontal overflow), SHA-256 release integrity checks
- **Desktop Packaging**: C# / .NET WebView2 single-file desktop packaging (`KOTO-4.1.0.exe`)

---

<div align="center">
<sub>Built with care for studying & living in Japan · 不断迭代中</sub>
</div>
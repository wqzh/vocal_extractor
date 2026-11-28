# 人声 / 伴奏分离（Vocal Extractor）

一个把歌曲片段拆成**人声**与**伴奏**两条独立音轨的演示项目。本仓库用于展示分离效果与推理性能，供试听对比。

| 项目 | 说明 |
| --- | --- |
| 输入 | 任意流行歌曲片段（MP3） |
| 输出 | 同名两条音轨：`_(Vocals).mp3` 人声、`_(Instrumental).mp3` 伴奏 |
| 模型格式 | ONNX，可用 `onnxruntime` / `onnxruntime-gpu` 直接部署，运行时**不依赖 PyTorch** |
| 开源范围 | 模型与部署代码暂不开源；本仓库提供效果样例与实测数据 |

---

## 目录

- [1. 为什么做这件事](#1-为什么做这件事)
- [2. 项目边界](#2-项目边界)
- [3. 推理性能实测](#3-推理性能实测)
- [4. 效果展示（试听对比）](#4-效果展示试听对比)
- [5. 仓库结构](#5-仓库结构)
- [6. 说明](#6-说明)

---

## 1. 为什么做这件事

刷短视频时常常听到一段好听的背景曲，却不知道曲名。最直接的做法是把视频链接和起止时间交给智能体，由它自动完成整条链路：

```
视频链接 + 起止时间
      │
      ├─ 抓取视频
      ├─ 定位并截取目标片段
      ├─ 提取音频
      ├─ 分离人声 / 伴奏      ← 本项目聚焦的环节
      └─ 用背景音轨调用第三方识曲
```

识曲这一步对输入很敏感：带人声的混音会让识别率明显下降。先把人声剥掉、只留伴奏，再去识曲，命中率和准确度都会好很多。这就是本项目存在的理由——**为下游识曲提供一条干净的伴奏音轨**。

分离能力本身也有独立价值：做翻唱伴奏、提取清唱素材、给混音做二次加工，都可以直接用这两条音轨。

## 2. 项目边界

为了避免误解，先说清楚能拿到什么、拿不到什么：

- **能拿到**：分离后的两条音轨、不同硬件上的推理耗时、ONNX 模型的部署方式。
- **暂不提供**：训练好的模型文件本身、部署/推理代码。模型和部署代码**暂不开源**。
- **部署方式**：模型已转换为 ONNX 格式，用 `onnxruntime` 或 `onnxruntime-gpu` 即可加载推理，不需要安装 PyTorch 及其生态依赖，因此可以落到轻量环境、纯 CPU 机器或带 GPU 的服务器上。

## 3. 推理性能实测

同一段 **49 秒**输入音频、同一个 ONNX 模型，分别用 CPU 与 GPU 推理，每项重复两次以观察波动：

| 平台 | 硬件型号 | 推理耗时（两次） | 实时率 RTF | 相对 i7-7700 |
| --- | --- | --- | --- | --- |
| CPU | Intel Core i7-7700 | 46.83 s | 0.96 | 1× |
| CPU | Intel Xeon Platinum 8457C | 13.40 s / 13.82 s | 0.27 – 0.28 | ≈ 3.5× |
| GPU | NVIDIA RTX 4090D（24 GB） | 5.41 s / 5.29 s | 0.11 | ≈ 8.8× |

> RTF（Real-Time Factor）= 推理耗时 ÷ 音频时长。RTF < 1 表示处理速度快于实时；上面的数字越小越快。
>
> 读数要点：
> - i7-7700 这类四核桌面 CPU 上，49 秒音频需要 46.83 秒，基本是"实时播放多久、就算多久"，适合离线批处理，不适合卡点交互。
> - 换成服务器级 Xeon Platinum 8457C，同样的活 13.4 秒左右完成，提速约 3.5 倍，已经是"一首歌几秒钟"的量级。
> - 上到 RTX 4090D，5.3 秒左右完成，约为 i7-7700 的 8.8 倍、Xeon 的 2.5 倍，可以支撑近实时的交互式场景。

## 4. 效果展示（试听对比）

`examples/in` 放的是 7 首流行歌曲的原始片段，`examples/out` 放的是对应分离结果。每首歌三个文件，建议按「原始 → 人声 → 伴奏」的顺序听一遍：

- **人声轨**：只保留演唱，伴奏基本被压掉；
- **伴奏轨**：去掉人声，保留乐器与和声铺底，可直接用于识曲或翻唱。

**推荐入口：[打开试听页 player.html](player.html)。** 独立页面里每首歌三条音轨都配了播放按钮、进度条、时间显示，同曲多条音轨可同时播放叠加对比，体验比在文档里点零散播放器好得多。双击本地打开即可，也可在仓库目录执行 `python -m http.server 8000` 后访问 `http://localhost:8000/player.html`。

下面是每首歌的内嵌播放器，客户端支持 HTML5 音频时可直接点播放；不支持时会退化为「下载」链接。

<details open>
<summary><b>Beyond《真的爱你》</b> · 49.6 s</summary>

<p>原始　<audio controls preload="none" src="examples/in/Beyond《真的爱你》cut.mp3"></audio>　<a href="examples/in/Beyond《真的爱你》cut.mp3">下载</a></p>

<p>人声　<audio controls preload="none" src="examples/out/Beyond《真的爱你》cut_(Vocals).mp3"></audio>　<a href="examples/out/Beyond《真的爱你》cut_(Vocals).mp3">下载</a></p>

<p>伴奏　<audio controls preload="none" src="examples/out/Beyond《真的爱你》cut_(Instrumental).mp3"></audio>　<a href="examples/out/Beyond《真的爱你》cut_(Instrumental).mp3">下载</a></p>

</details>

<details>
<summary><b>刘若英《后来》</b> · 23.9 s</summary>

<p>原始　<audio controls preload="none" src="examples/in/刘若英《后来》-cut.mp3"></audio>　<a href="examples/in/刘若英《后来》-cut.mp3">下载</a></p>

<p>人声　<audio controls preload="none" src="examples/out/刘若英《后来》-cut_(Vocals).mp3"></audio>　<a href="examples/out/刘若英《后来》-cut_(Vocals).mp3">下载</a></p>

<p>伴奏　<audio controls preload="none" src="examples/out/刘若英《后来》-cut_(Instrumental).mp3"></audio>　<a href="examples/out/刘若英《后来》-cut_(Instrumental).mp3">下载</a></p>

</details>

<details>
<summary><b>周杰伦《告白气球》</b> · 17.3 s</summary>

<p>原始　<audio controls preload="none" src="examples/in/周杰伦《告白气球》-cut.mp3"></audio>　<a href="examples/in/周杰伦《告白气球》-cut.mp3">下载</a></p>

<p>人声　<audio controls preload="none" src="examples/out/周杰伦《告白气球》-cut_(Vocals).mp3"></audio>　<a href="examples/out/周杰伦《告白气球》-cut_(Vocals).mp3">下载</a></p>

<p>伴奏　<audio controls preload="none" src="examples/out/周杰伦《告白气球》-cut_(Instrumental).mp3"></audio>　<a href="examples/out/周杰伦《告白气球》-cut_(Instrumental).mp3">下载</a></p>

</details>

<details>
<summary><b>朴树《平凡之路》</b> · 18.8 s</summary>

<p>原始　<audio controls preload="none" src="examples/in/朴树《平凡之路》-cut.mp3"></audio>　<a href="examples/in/朴树《平凡之路》-cut.mp3">下载</a></p>

<p>人声　<audio controls preload="none" src="examples/out/朴树《平凡之路》-cut_(Vocals).mp3"></audio>　<a href="examples/out/朴树《平凡之路》-cut_(Vocals).mp3">下载</a></p>

<p>伴奏　<audio controls preload="none" src="examples/out/朴树《平凡之路》-cut_(Instrumental).mp3"></audio>　<a href="examples/out/朴树《平凡之路》-cut_(Instrumental).mp3">下载</a></p>

</details>

<details>
<summary><b>梁静茹《暖暖》</b> · 20.2 s</summary>

<p>原始　<audio controls preload="none" src="examples/in/梁静茹《暖暖》-cut.mp3"></audio>　<a href="examples/in/梁静茹《暖暖》-cut.mp3">下载</a></p>

<p>人声　<audio controls preload="none" src="examples/out/梁静茹《暖暖》-cut_(Vocals).mp3"></audio>　<a href="examples/out/梁静茹《暖暖》-cut_(Vocals).mp3">下载</a></p>

<p>伴奏　<audio controls preload="none" src="examples/out/梁静茹《暖暖》-cut_(Instrumental).mp3"></audio>　<a href="examples/out/梁静茹《暖暖》-cut_(Instrumental).mp3">下载</a></p>

</details>

<details>
<summary><b>胡歌《逍遥叹》</b> · 21.6 s</summary>

<p>原始　<audio controls preload="none" src="examples/in/胡歌《逍遥叹》-cut.mp3"></audio>　<a href="examples/in/胡歌《逍遥叹》-cut.mp3">下载</a></p>

<p>人声　<audio controls preload="none" src="examples/out/胡歌《逍遥叹》-cut_(Vocals).mp3"></audio>　<a href="examples/out/胡歌《逍遥叹》-cut_(Vocals).mp3">下载</a></p>

<p>伴奏　<audio controls preload="none" src="examples/out/胡歌《逍遥叹》-cut_(Instrumental).mp3"></audio>　<a href="examples/out/胡歌《逍遥叹》-cut_(Instrumental).mp3">下载</a></p>

</details>

<details>
<summary><b>郑秀文《终身美丽》</b> · 17.0 s</summary>

<p>原始　<audio controls preload="none" src="examples/in/郑秀文《终身美丽》-cut.mp3"></audio>　<a href="examples/in/郑秀文《终身美丽》-cut.mp3">下载</a></p>

<p>人声　<audio controls preload="none" src="examples/out/郑秀文《终身美丽》-cut_(Vocals).mp3"></audio>　<a href="examples/out/郑秀文《终身美丽》-cut_(Vocals).mp3">下载</a></p>

<p>伴奏　<audio controls preload="none" src="examples/out/郑秀文《终身美丽》-cut_(Instrumental).mp3"></audio>　<a href="examples/out/郑秀文《终身美丽》-cut_(Instrumental).mp3">下载</a></p>

</details>

样例规格：

- 时长覆盖 17 – 50 秒，既有短促副歌，也有完整主歌加副歌的段落，用于观察不同长度与编曲密度下的分离稳定性。
- 原片段码率 128 / 192 kbps 不等；分离输出统一为 192 kbps MP3，结果时长与输入一致（±0.03 s，来自 MP3 帧对齐）。
- 人声轨与伴奏轨同为全时长输出，可直接叠加对齐，方便回混、翻唱或做 AB 对比。

试听时建议戴耳机：外放环境下低频泄漏容易掩盖分离差异，人声轨里的残留伴奏和伴奏轨里残留的齿音，用耳机更容易判断。

## 5. 仓库结构

```
vocal_extractor/
├── README.md              本文件
├── player.html            试听页（带播放按钮的本地播放器）
├── examples/
│   ├── in/                原始歌曲片段（7 首）
│   └── out/               分离结果，每首两条音轨
├── data-local/            本地记录与工作数据（已在 .gitignore 中排除）
└── .gitignore
```

## 6. 说明

- 样例音频仅用于效果演示与试听对比，版权归各权利人所有，请勿用于商业用途。
- 本仓库展示的是分离效果与实测性能，不含模型权重与部署代码；如需对接，按第 2 节的 ONNX 部署方式集成。
- `player.html` 用原生 DOM 拼装播放列表，不依赖任何框架或网络资源，离线双击即可使用；音频路径按仓库内相对位置解析，请保持 `player.html` 与 `examples/` 同级。
- 性能数据为项目实测记录，不同机器、不同 ONNX Runtime 版本与线程配置会有差异，引用时请以同口径复测。

# 程序员澜桥 · Luca

**Java 研发与 AI 工程实践。** 我做交易、订单等复杂业务系统，也用 AI 辅助拆需求、写代码、跑测试和审查改动，方便团队复核与交接。

## 代表成果

- **AI 协作研发案例** · 为一个虚构的 Spring Boot 标签接口，我用 AI 澄清需求、编写代码和测试，再分开验证、并行审查，最后汇总交付。案例公开了代码、测试和交付报告，记录显示最终通过 25 项离线 Spring 测试。[看完整协作案例](https://github.com/Lanqiao-Luca/ai-java-workflow/tree/main/examples/native-spring-workflow) · [查看运行结果](https://github.com/Lanqiao-Luca/ai-java-workflow/blob/main/examples/native-spring-workflow/result.md)
- **开源贡献** · 我修复了 Orca 的 Markdown 编辑器自动保存时合并相邻项目符号列表的问题，保留原有列表边界，并补充回归测试。[查看已合并的 PR #85821](https://github.com/stablyai/orca/pull/85821) · [合并提交](https://github.com/stablyai/orca/commit/2ec5daf93acfad42963fe02a810f1d2c1247b3dc)
- **开源贡献** · 我修复了 Dify CLI 的流式输出，让含多个 `data:` 字段的 SSE 事件在标准输出中对应一行可解析的 JSON，并补充回归测试。[查看已合并的 PR #47482](https://github.com/langgenius/dify/pull/47482) · [合并提交](https://github.com/langgenius/dify/commit/ec3a4826a7faf84df16b2f9a64b8402af0495efc)
- **开源贡献** · 我为 Ollama 的 macOS 内存压力监测补上了换出量的变化，并与维护者一起避免重复计算内存压缩与换出，补充了回归测试。[查看已合并的 PR #19897](https://github.com/ollama/ollama/pull/19897)
- **开源贡献** · 我修订了 Open WebUI 的简体中文 RAG 重排设置说明，澄清何时可以使用负的相关性阈值，以及 Top K Reranker 如何限制重排后传给模型的文本块数量。[查看已合并的 PR #35572](https://github.com/open-webui/open-webui/pull/35572)
- **开源贡献** · 我修正了 Langflow 的文档开发指引，让本地预览使用与锁文件一致的 npm 命令，并校正文档目录的大小写。[查看已合并的 PR #16702](https://github.com/langflow-ai/langflow/pull/16702)
- **开源贡献** · 我修复了 GitHub Spec Kit 的升级预览，让 `specify self upgrade --dry-run` 完整显示含空格或方括号的安装路径，输出的命令可以直接复制，并为特殊路径补充了回归测试。[查看已合并的 PR #5675](https://github.com/github/spec-kit/pull/5675)
- **开源贡献** · 我修复了 MoneyPrinterTurbo 本地视频项目中旁白与画面时长不一致的问题，将场景时长对齐到视频帧边界，并补充 FFmpeg 渲染回归测试。[查看已合并的 PR #1863](https://github.com/harry0703/MoneyPrinterTurbo/pull/1863)
- **开源贡献** · 我修复了 Awesome LLM Apps 的本地 Llama 网页 RAG 教程，让同一会话复用索引、更换网址时重建索引，避免检索结果混入重复或旧网页内容。[查看已合并的 PR #1386](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1386) · [合并提交](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/b3b6915e897d44f2721144ba325d317938eb8cc0)
- **开源贡献** · 我补齐了微软《Generative AI for Beginners》第 5 课 Flask 作业与参考解答的安装和启动说明，修复了提交表单时缺少邮箱校验依赖的问题。[查看已合并的 PR #1468](https://github.com/microsoft/generative-ai-for-beginners/pull/1468) · [合并提交](https://github.com/microsoft/generative-ai-for-beginners/commit/5718e4a732b2661efb233d4691130b700e83e493)
- **开源贡献** · 我修复了《LLMs from Scratch》中带 KV 缓存的流式文本生成意外改变调用方梯度状态的问题，将 `torch.no_grad()` 限定在模型前向计算，并补充回归测试。[查看已合并的 PR #1136](https://github.com/rasbt/LLMs-from-scratch/pull/1136)
- **开源贡献** · 我更新了微软《AI Agents for Beginners》第 14 课的 Python 示例，使其兼容课程指定的 Agent Framework 1.10，并验证了流式响应、工具调用和会话复用。[查看已合并的 PR #804](https://github.com/microsoft/ai-agents-for-beginners/pull/804) · [合并提交](https://github.com/microsoft/ai-agents-for-beginners/commit/1e7964914fa759095869f5ddea96712e3b75c425)
- **开源贡献** · 我修复了 Unsloth Studio 在 macOS 上下载模型时误报磁盘空间不足的问题，让下载检查计入模型缓存所在磁盘卷的可回收空间，并补充回归测试。[查看已合并的 PR #20476](https://github.com/unslothai/unsloth/pull/20476)
- **开源贡献** · 我补充了 Ultralytics YOLO 的 16 位 TIFF 输入说明，解释图像读取时如何转成 8 位，并说明低有效位深的图像在训练和推理时应使用相同的缩放方式。[查看已合并的 PR #27471](https://github.com/ultralytics/ultralytics/pull/27471)
- **开源贡献** · 我修复了 ai-agent-book 中检索异常被误记为空结果的问题，让 RAG 评测能够识别失败，同时保留交互模式的可读提示。[查看已合并的 PR #1253](https://github.com/bojieli/ai-agent-book/pull/1253)
- **开源贡献** · 我统一了 ai-agent-book 离线 BM25 检索的英文词元大小写处理，避免启用 jieba 后漏掉仅大小写不同的匹配。[查看已合并的 PR #1249](https://github.com/bojieli/ai-agent-book/pull/1249)
- **开源贡献** · 我修复了 ai-agent-book 的 RAG 评测将模型调用异常和迭代耗尽误计为成功的问题，并补充回归测试。[查看已合并的 PR #1252](https://github.com/bojieli/ai-agent-book/pull/1252)
- **开源贡献** · 我向ai-agent-book 项目提交修复，避免多轮对话重复发送当前会话历史，并补充回归测试。[查看已合并的 PR #1209](https://github.com/bojieli/ai-agent-book/pull/1209)
- **开源贡献** · 我修复了 YOLOv5 的多视频抽帧，让目录、通配符或文件列表中的每个视频都按相同的 `--vid-stride` 位置取帧。[查看已合并的 PR #13913](https://github.com/ultralytics/yolov5/pull/13913)
- **开源贡献** · 我修复了 Cherry Studio 设置页的技能搜索框同时显示两个清除按钮的问题，保留清除、Escape 和焦点行为。[查看已合并的 PR #26033](https://github.com/CherryHQ/cherry-studio/pull/26033) · [合并提交](https://github.com/CherryHQ/cherry-studio/commit/2dc66685f4d261fbdb416f2307a17c2f963f38d8)
- **开源贡献** · 我修复了 Fabric 的 Markdown 代码提取，让 `--extract` 和 `--extract-last` 去除围栏引入的缩进并保留代码内部的相对缩进，避免提取出的 Python 代码报缩进错误。[查看已合并的 PR #2371](https://github.com/danielmiessler/Fabric/pull/2371)
- **开源贡献** · 我修复了 Prompt Optimizer 中不同的多行提示词变量可能得到相同指纹的问题，避免工作区误用旧的测试对比结果，并保留常规单行变量的指纹兼容性。[查看已合并的 PR #389](https://github.com/linshenkx/prompt-optimizer/pull/389) · [合并提交](https://github.com/linshenkx/prompt-optimizer/commit/7ad6bc8f2ac9704508c6303a225972715cc23901)
- **开源贡献** · 我为 Chatbox 增加了从历史列表直接导出单条会话记录的功能，导出时无需切换当前会话，并补充回归测试。[查看已合并的 PR #4100](https://github.com/chatboxai/chatbox/pull/4100)
- **开源贡献** · 我修复了 Faiss 范围搜索在输入空查询批次时报错的问题，让它直接返回空结果，并补充回归测试。[查看 PR #6014](https://github.com/facebookresearch/faiss/pull/6014) · [上游合入提交](https://github.com/facebookresearch/faiss/commit/f7f794440b124f0a11e93413b75164d455cb2cfa)
- **开源贡献** · 我完善了 Codewhale 的简体中文配置指南，说明 metrics 达到 16 MiB 扫描上限时会返回部分统计并标记截断，也补充了按项目筛选的用法。[查看已合并的 PR #7596](https://github.com/codewhale-hq/Codewhale/pull/7596)
- **开源贡献** · 我修复了 LightRAG 对 OpenAI Responses 用量的统计。API 未返回 token 总数时，可以根据输入和输出用量估算，已返回的总数会原样保留。[查看已合并的 PR #4842](https://github.com/HKUDS/LightRAG/pull/4842)
- **开源贡献** · 我修复了微软《Data Science for Beginners》示例中的蜂蜜产量饼图，将前五名以外各州的产量合并为一项，让图中占比按所有州的总产量计算。[查看已合并的 PR #845](https://github.com/microsoft/Data-Science-For-Beginners/pull/845)
- **开源贡献** · 我修复了 JAX 的 `packbits` 在打包轴长度为符号值时的填充问题，让导出的函数可以处理不同的轴长度，并补充回归测试。[查看已合并的 PR #43034](https://github.com/jax-ml/jax/pull/43034) · [合并提交](https://github.com/jax-ml/jax/commit/5820f38724707a9c9d8852445f340a21e463678b)
- **开源贡献** · 我修复了 happy-llm 第五章的单束解码，让 `do_sample=False` 时按贪婪策略选择概率最高的 token，并补充参数说明。[查看已合并的 PR #238](https://github.com/datawhalechina/happy-llm/pull/238)
- **开源贡献** · 我修复了 GPT Researcher 生成报告时含括号的引用链接可能被截断的问题，并补充 Markdown 输出和前端引用解析的回归测试。[查看已合并的 PR #2402](https://github.com/assafelovic/gpt-researcher/pull/2402)
- **开源贡献** · 我修复了 TinyTorch 的 `mean` 和 `max` 在使用 NumPy 整数作为归约轴时反向传播报错的问题，并补充梯度回归测试。[查看已合并的 PR #2220](https://github.com/harvard-edge/cs249r_book/pull/2220) · [合并提交](https://github.com/harvard-edge/cs249r_book/commit/03127c89556cf3943df85b6b5e80e6e5939b64ff)
- **开源贡献** · 我修复了 InvokeAI 的 FLUX.2 调度器记录，使生成图与图像元数据中的调度器一致，恢复生成参数时能读到实际使用的设置，并补充回归测试。[查看已合并的 PR #10429](https://github.com/invoke-ai/InvokeAI/pull/10429)
- **开源贡献** · 我修复了 MaxKB 简单智能体在未配置兜底提示词时无法构建工作流的问题，改用当前问题作为默认提示词，并补充回归测试。[查看已合并的 PR #8480](https://github.com/1Panel-dev/MaxKB/pull/8480)
- **开源贡献** · 我修复了 Opik Optimizer SDK 在控制台编码无法显示启动图案或编码名称无效时导入失败的问题，让启动输出回退到版本信息，并补充回归测试。[查看已合并的 PR #10035](https://github.com/comet-ml/opik/pull/10035)
- **开源贡献** · 我修复了 pyvideotrans 二次语音识别的字幕断句，让数字之间的长停顿正常分隔两条字幕，并补充了回归测试。[查看已合并的 PR #1593](https://github.com/jianchang512/pyvideotrans/pull/1593)
- **开源贡献** · 我向第三方项目 LangGraph4j 提交修复，解决并行分支完成后最终结果可能丢失的问题，并补上回归测试。[查看已合并的 PR #517](https://github.com/langgraph4j/langgraph4j/pull/517)
- **项目维护** · 我更新了 ai-java-workflow 的 CI，让 Python 3.9 检查继续在 Ubuntu 24.04 上运行。[查看已合并的 PR #2](https://github.com/Lanqiao-Luca/ai-java-workflow/pull/2)
- **项目维护** · 我为 ai-java-workflow 增加了单命令运行全部离线检查的入口。[查看已合并的 PR #1](https://github.com/Lanqiao-Luca/ai-java-workflow/pull/1)
- **主页维护** · 我补齐了个人主页页尾的 Java/Spring 和视频项目交流入口。[查看已合并的 PR #1](https://github.com/Lanqiao-Luca/Lanqiao-Luca/pull/1)
- **视频作品** · 《雨夜最后一班电车》，约 30 秒的 AI 漫画短片。[下载成片](https://github.com/Lanqiao-Luca/ai-video-marker/raw/refs/heads/main/assets/videos/reference-comic/preview.mp4)

## 主要项目

### Java / Spring Boot 研发 · [ai-java-workflow](https://github.com/Lanqiao-Luca/ai-java-workflow)

把业务要求写成可检查的验收条件，交付时留下代码、测试和审查记录，方便团队复核与交接。

| 批量归档案例 | 交付与验证 |
| --- | --- |
| **任务要求** | 批量归档时遇到无效条目，整个请求失败，原有数据保持原样。 |
| **完成内容** | 实现 Spring Boot 接口，先检查全部条目与版本，再提交变更。 |
| **验收结果** | 记录显示，当前实现通过全部 14 项测试。预设错误版本触发 3 项预期失败，用于检查测试能否识别部分写入问题。 |
| **适用范围** | 虚构业务、单进程内存数据，使用模拟身份。测试范围为本地接口与服务行为。 |

[看完整案例](https://github.com/Lanqiao-Luca/ai-java-workflow/tree/main/examples/design-to-spring) · [查看运行回执](https://github.com/Lanqiao-Luca/ai-java-workflow/blob/main/examples/design-to-spring/result.json) · [查看独立复跑记录](https://github.com/Lanqiao-Luca/ai-java-workflow/blob/main/examples/design-to-spring/independent-result.json)

### 视频创作 · [ai-video-marker](https://github.com/Lanqiao-Luca/ai-video-marker)

把分镜、素材、剪辑和导出过程留给后续创作复用。仓库提供已完成的漫画短片和可本地重渲的像素动画示例。

<a href="https://github.com/Lanqiao-Luca/ai-video-marker/raw/refs/heads/main/assets/videos/reference-comic/preview.mp4"><img src="https://raw.githubusercontent.com/Lanqiao-Luca/ai-video-marker/main/assets/images/reference-comic/poster.jpg" width="320" alt="《雨夜最后一班电车》封面，点击下载成片"></a>

[下载成片（约 30 秒，MP4）](https://github.com/Lanqiao-Luca/ai-video-marker/raw/refs/heads/main/assets/videos/reference-comic/preview.mp4) · [漫画短片制作说明](https://github.com/Lanqiao-Luca/ai-video-marker/tree/main/examples/reference-comic) · [看 44 秒像素动画《屋顶晒太阳》](https://github.com/Lanqiao-Luca/ai-video-marker/blob/main/assets/videos/pixel-rooftop/preview.mp4)

## 工程经验

- **复杂业务** · 梳理交易、订单和售后流程，明确状态流转、异常分支和变更边界。
- **性能与稳定性** · 关注可观测性、性能瓶颈定位和线上问题排查。
- **AI 辅助研发** · 用 Claude、Codex 辅助整理需求、实现改动和检查遗漏，交付时保留验证记录。

## 深入了解

[Java 项目使用说明与架构](https://github.com/Lanqiao-Luca/ai-java-workflow#框架架构) · [视频项目与运行方法](https://github.com/Lanqiao-Luca/ai-video-marker) · [GitHub 项目交流](https://github.com/Lanqiao-Luca/ai-java-workflow/issues)

如果你想试一个小范围的研发任务，可以带一个验收条件明确的需求，在项目 Issues 里交流怎样验证交付结果。

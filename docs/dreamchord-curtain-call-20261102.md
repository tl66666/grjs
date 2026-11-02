# DreamChord 展示更新 · 2026-11-02

项目页 `project-dreamchord.html` 的新示例段落改为《谢幕词上的那一句》，保留原 Hero 及其余项目介绍。新增四张实际界面截图与两条许栀中日合成配音试听；首页图集复用的 editor.webp、voices.webp 同步更新。原有 Meta 创作能力、Agent 和其它项目内容保留。

说明区明确：GPT-SoVITS v2ProPlus 合成正文，Qwen3-TTS 提供预置合成参考音色；30 句正文加 1 句创作起始对白各有中日录音，共 62 条。音色绑定角色后沿用，中文原稿与日语配音独立。没有声称训练了专属角色权重。

实际检查：项目页桌面和 430px 手机宽度无横向溢出，新段落四张图片均加载成功，放大图路径与两条音频文件存在。`tests/recruiter-portfolio.test.cjs` 在静态服务重启后通过，覆盖项目卡、图集、移动端、减少动效与无 JS 呈现。

`tests/project-navigation.test.cjs` 仍在进入未修改的 `index.html?project=health#projects` 时发生 30 秒导航超时。本次没有修改该首页或健康项目脚本，也没有将此项记录为通过；单独调查该旧导航问题时应保留现有内容，不因测试超时重写首页。

DreamChord 主仓库提交 `06b021f`：504 项领域 / 服务端 / 前端测试通过，构建、lint、音轨与来源校验通过；CI 与 Pages 部署成功。详细实现见主仓库 `docs/CURTAIN_CALL_DEMO.md`。

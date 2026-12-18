[![A photographer and his dog on a rooftop at dusk. A golden ladder leads to a tiny island in the sky. Explore OpenWorld.](assets/ladder.webp)](https://chaos-xxl.github.io/protocol-chaos/)

### Hi, I’m Chaos 👋

I’m a product manager and interaction designer who studied mechanical engineering. I love street photography, Pokémon, and the menus in *Breath of the Wild*. I even turned those menus into [React components](https://github.com/chaos-xxl/zelda-hyrule-ui).

### How did my dog get up there?

I sent Codex a screenshot of someone else’s GitHub profile and asked it to make me one. **The screenshot had a cat.** I didn’t mention my dog, my camera, or my favorite line, *Chaos is a ladder*.

Codex found all three in [Protocol Chaos](https://github.com/chaos-xxl/protocol-chaos). I built it so I could start a project with one AI assistant and pick up where I left off with another. The notes stay in my own words, in a repository I control.

[OpenWorld](https://chaos-xxl.github.io/protocol-chaos/) turns those notes into a little 3D world. Click the picture above to explore a few examples.

### Open source contributions

- **[Hermes Agent](https://github.com/NousResearch/hermes-agent/pull/70458)** merged two `ContextEngine` hooks I implemented. [My RFC](https://github.com/NousResearch/hermes-agent/issues/36765) · [Original PR](https://github.com/NousResearch/hermes-agent/pull/51226)
  - `select_context()` lets a plugin choose which messages the model sees.
  - `on_turn_complete()` gives the plugin the transcript and token counts after each turn.
  - AWS Samples uses both hooks in [Relevance Filter](https://github.com/aws-samples/sample-context-engineering/blob/74fbd5a20f401447cfaced683a07e07765f37ceb/hermes-plugins/hermes-relevance-filter/src/hermes_relevance_filter/engine.py#L172-L227) and [Context Graph](https://github.com/aws-samples/sample-context-engineering/blob/74fbd5a20f401447cfaced683a07e07765f37ceb/hermes-plugins/hermes-context-graph/src/hermes_context_graph/engine.py#L172-L202).
- The **[Open Memory Protocol draft](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/pull/117#issuecomment-7832218693)** draws on [my measurements](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/pull/117#issuecomment-7793602182). It suggests a default of 4,000 characters for loading memories at startup, with no minimum.

### Roadmap

- [x] Publish [83 Hyrule UI components](https://chaos-xxl.github.io/zelda-hyrule-ui/#/docs) and turn studying for finals into a [boss rush](https://chaos-xxl.github.io/zelda-hyrule-ui/showcase/finals-boss-rush.html).
- [x] Get the Node.js and [Python](https://github.com/chaos-xxl/protocol-chaos/tree/main/implementations/python) versions of Protocol Chaos to pass the same 89 tests.
- [x] Turn a fictional café owner’s plans into [a harbor town you can explore](https://chaos-xxl.github.io/protocol-chaos/worlds/cafe.html) in OpenWorld.
- [ ] Let Hermes [save notes from background reviews through plugins](https://github.com/NousResearch/hermes-agent/pull/144836).
- [ ] [Test OpenWorld on phones](https://github.com/chaos-xxl/protocol-chaos/issues/6) and find out where first-time visitors get stuck.

### Off the clock

📷 My favorite street photos look like movie stills.\
🎮 I play Mario and Zelda on my Switch. Pokémon is still my favorite.\
🏐 My anime picks are *Haikyu!!*, *Naruto*, and *Demon Slayer*.\
🎬 I shoot video, too. That NAS on the roof is for the footage.

<details>
<summary>中文 · 屋顶上那只狗是怎么来的？</summary>

你好，我是 Chaos。大学学的机械，后来做了产品经理和交互设计师。喜欢扫街、宝可梦，还有《塞尔达传说：旷野之息》里的菜单。喜欢到什么程度呢？我给它做了套 [React 组件库](https://github.com/chaos-xxl/zelda-hyrule-ui)。

我给 Codex 发了一张别人的 GitHub 主页截图，让它也帮我弄一个。**人家头像里是只猫。** 我这回压根没提自己养了狗，也没提相机，更没说我的座右铭是 *Chaos is a ladder*。

这三件事，Codex 都在我做的[事情库](https://github.com/chaos-xxl/protocol-chaos/blob/main/docs/README.zh-CN.md)里找到了。我跟一个 AI 聊过的事，换个 AI 也能接着聊，原话还留在我自己手里。

后来我又做了[方寸](https://chaos-xxl.github.io/protocol-chaos/?lang=zh)，把这些事变成一个个能转着看的 3D 小世界。点上面那张图就能逛。

### 开源贡献

- **[Hermes Agent](https://github.com/NousResearch/hermes-agent/pull/70458)** 把我实现的两个 `ContextEngine` 钩子合进了主干。[我写的 RFC](https://github.com/NousResearch/hermes-agent/issues/36765) · [最初的 PR](https://github.com/NousResearch/hermes-agent/pull/51226)
  - `select_context()` 让插件挑出这次要给模型看的消息。
  - `on_turn_complete()` 让插件在每轮结束后，拿到对话记录和 token 用量。
  - AWS Samples 里的[相关性过滤](https://github.com/aws-samples/sample-context-engineering/blob/74fbd5a20f401447cfaced683a07e07765f37ceb/hermes-plugins/hermes-relevance-filter/src/hermes_relevance_filter/engine.py#L172-L227)和[上下文图谱](https://github.com/aws-samples/sample-context-engineering/blob/74fbd5a20f401447cfaced683a07e07765f37ceb/hermes-plugins/hermes-context-graph/src/hermes_context_graph/engine.py#L172-L202)两个示例插件都用上了这对钩子。
- **[Open Memory Protocol 草案](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/pull/117#issuecomment-7832218693)** 参考了[我的实测数据](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/pull/117#issuecomment-7793602182)。每次开启新会话，草案建议默认给记忆留 4,000 个字符，不设下限。

### 路线图

- [x] 发布 [83 个海拉鲁 UI 组件](https://chaos-xxl.github.io/zelda-hyrule-ui/#/docs)，还把[期末复习做成了 Boss 战](https://chaos-xxl.github.io/zelda-hyrule-ui/showcase/finals-boss-rush.html?lang=zh)。每复习一小时，Boss 就掉一截血。
- [x] 让事情库的 Node.js 和 [Python](https://github.com/chaos-xxl/protocol-chaos/tree/main/implementations/python) 两套实现跑通同样的 89 项测试。
- [x] 在方寸里，把一位虚构咖啡店主的计划变成[一座能逛的海港小镇](https://chaos-xxl.github.io/protocol-chaos/worlds/cafe.html)。
- [ ] 让 Hermes 在后台复盘时，也能[把值得记下来的事交给插件保存](https://github.com/NousResearch/hermes-agent/pull/144836)。
- [ ] 看看大家第一次用手机逛方寸时，[会在哪一步卡住](https://github.com/chaos-xxl/protocol-chaos/issues/6)。

### 平时喜欢干嘛

📷 喜欢扫街，能拍出一张像电影剧照的照片就很开心。\
🎮 Switch 上常玩马里奥和塞尔达，最爱的还是宝可梦。\
🏐 喜欢看《排球少年！！》《火影忍者》和《鬼灭之刃》。\
🎬 我还拍视频。屋顶上那台 NAS，就是拿来存素材的。

</details>

<sub>Open source · [Context hooks for Hermes Agent](https://github.com/NousResearch/hermes-agent/pull/70458) · [My Open Memory Protocol proposal](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/pull/94) · [Hyrule focus timer](https://chaos-xxl.github.io/zelda-hyrule-ui/showcase/shrine-focus-timer.html)</sub>

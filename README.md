# 勾人五步法 five-step-hook

按五步检查一条内容为什么没人看完、没人转发，并给出最小改法。管的是「读者在哪一步走掉」，不管文风。

## 五步

1. **Stop 停下**（不到1秒）：熟悉的壳 + 猜不到的点，缺一样就不选。短视频首句 ≤18 字。
2. **Stay 看下去**（前2秒/前两句）：开一个想知道答案的问题，答案留到后面；同时答完四个定位：这是哪、这是谁、什么调性、该注意什么。前2秒/前80字禁产品名推销。
3. **Feel 代入**（中段）：闭眼听有画面；为什么链问到读者真正在乎的那层，主语是读者不是产品。
4. **Finish 看完**：每段带新信息；节拍之间只能「但是/所以」；开头埋的逐个回收；至少一次转折。
5. **Send 转发**：一句话转述（中文 ≤25 字）；转发的人借它显得懂行/抢先/省钱/好笑；情绪高唤醒。

## 三种用法

- **写前策划**：选格式壳、写3个以上开头候选、排节拍表、想转述句，交付策划卡（模板在 SKILL.md）。
- **写后体检**：先机检，再五步各给 过/弱/断 并指到原文具体句，先修最早断的一步，只给最小改法不重写全文。
- **拆爆款**：把参考爆款拆成熟壳、猜不到的点、节拍弧线、转述句，填格式卡复用（32个种子壳在 references/formats.md）。

## 机检脚本

```bash
python3 scripts/lint_story.py <稿件路径> \
  --mode <short-video|longform|launch> \
  [--product "<产品名>"] [--max-seconds <秒数>] --strict
```

查首句字数、悬念缺口、产品名进钩子、广告话术、泛头衔、抽象黑话、然后式流水账、廉价焦虑词。只喂纯脚本/正文/字幕文本，自动剥 .srt 时间码与分镜标签。分数只作参考，定论以五步过/弱/断加原文依据为准。跑测试：`python3 scripts/test_lint_story.py`。

## 安装

把本目录放进你的 agent 技能目录（如 `~/.agents/skills/five-step-hook/` 或工作区 `custom-skills/five-step-hook/`），agent 读 SKILL.md 即可使用。脚本零第三方依赖，Python 3.9+。

## 来源与许可

- 框架来源：Tuan Le（@tuanle）《A Masterclass On The Psychology Behind Addictive Storytelling》，X 长文，2026-11-30。作者自称累计40亿播放，未独立核实。
- 本技能由两个 MIT 开源技能合并去重而成：[five-s-story](https://github.com/BAIKEMARK/five-s-story)（作者 BAIKEMARK，中文主检）与 [addictive-storytelling-skill](https://github.com/kobingogo/addictive-storytelling-skill)（作者 kobingogo，量化硬门与机检脚本）。许可原文见 LICENSE-BAIKEMARK、LICENSE-kobingogo，均为 MIT。
- 说明：短视频平台演示的同名「AI体检 Skill」原版未公开仓库、本项目未取得，不冒充原版；本项目是上述两个公开仓库的合并整理。

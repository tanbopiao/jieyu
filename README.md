<h2 align="center">
    <br>
    解语 Jieyu — jieba (community revival)
    <br>
    结巴中文分词：做最好的 Python 中文分词组件
</h2>
> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准

<p align="center">
  <a href="#why-jieyu">Why Jieyu</a> •
  <a href="#revival-status">Revival status</a> •
  <a href="#usage">Usage</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#acknowledgments">Acknowledgments</a>
</p>

---
**Why Jieyu (解语)?** In Chinese, 解 means both "to split apart" and "to understand" — and 解语花 is the flower that understands what you mean. A Chinese word segmenter does exactly that: it splits language apart in order to understand it. The name honors the tool's essence.

This is a **community revival** of [jieba](https://github.com/fxsjy/jieba) — the most popular Chinese text segmentation library for Python, with precise/full/search engine modes, custom dictionaries, keyword extraction (TF-IDF, TextRank), and POS tagging.

The upstream project has been effectively dormant: the last commit to `main` was February 2020, the last release v0.42.1 shipped January 2020, and **58 pull requests** sat unreviewed while 648 open issues accumulated. The community never stopped contributing — the maintainers stopped responding. This repository continues that work.

## Revival status

- **Fork basis**: upstream `main` at `67fa2e3` (2020-02-15), preserving full history and the original MIT license.
- **Triage**: all 58 open pull requests were reviewed and triaged; same-problem clusters are being merged into the best implementation, correctness fixes land first.
- **Upstream invitation**: every PR and issue author is invited to bring their original PR/issue number here — see [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for the full honor roll.
- The original README is preserved at [docs/README-upstream.md](docs/README-upstream.md).

## Usage

```python
import jieyu  # import jieba

seg_list = jieyu.cut("我来到北京清华大学", cut_all=True)
print("Full Mode: " + "/ ".join(seg_list))  # 全模式

seg_list = jieyu.cut("我来到北京清华大学", cut_all=False)
print("Default Mode: " + "/ ".join(seg_list))  # 精确模式
```

```bash
pip install jieyu
```

## Contributing

Pull requests welcome — bring your original upstream PR number if you had one, and it will be honored in review order. See the triage notes in the repository discussions for how same-problem clusters are merged.

## Acknowledgments

jieba was created by [Sun Junyi (fxsjy)](https://github.com/fxsjy) and shaped by hundreds of contributors. Every open PR and issue author at fork time is listed in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).

## License

This project is released under the [MIT License](LICENSE). Upstream copyright and license are preserved in full.


## FAQ

**What is jieyu?**
Jieyu (jieyu) is a community revival of [jieba](github.com/fxsjy/jieba) maintained by the tanbopiao preservation network, kept aligned with the network's curation standard and actively maintained.

**How does this relate to the upstream project?**
All credit for the original project belongs to the upstream authors. This repository preserves their work with attribution and license intact, and adds ongoing maintenance on top; it is not affiliated with or endorsed by the upstream project.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**What license does it use?**
The upstream MIT license is preserved as-is.

<!-- PORTAL:START (auto portal links, do not remove) -->

---
<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope 作品页</a></p>
<!-- PORTAL:END -->
---

> ⚡ 作者推荐：本项目作者在用 [爻枢算力通道](https://token.yaoshu.cc/j/Z5YUGGGL)（多模型统一供给、多线路自动切换、价格更低、花费逐笔可查）。上方为带分成的邀请链接，仅供需要算力通道的朋友参考，与本项目功能无关。

## Agent 一键接入

```bash
# 安装与使用见 README 快速开始节
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)

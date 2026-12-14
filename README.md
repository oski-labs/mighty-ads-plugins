# Mighty Ads plugins

Mighty Ads Agent helps merchants review and optimize Meta Ads, Google Ads and
ChatGPT Ads through focused workflows, and manage supported ad settings in
MightyAI. The Claude plugin lives in [`claude/`](claude/); see its
[README](claude/README.md) for what it does, the data it accesses and how to
get support.

## Install in Claude Code

```
/plugin install mighty-ads --marketplace oski-labs/mighty-ads-plugins
```

After installing, run `/mcp` and sign in to MightyAI, then choose the
workspace you want to use.

## License

Proprietary. See [`claude/LICENSE`](claude/LICENSE).

<!-- mighty-ads:downloads:start -->
## Install and download

### Claude Code

```sh
/plugin install mighty-ads --marketplace oski-labs/mighty-ads-plugins
```

After installing, run `/mcp` and sign in to MightyAI.
[Download Claude ZIP](https://plugins.getmighty.ai/mighty-ads/builds/98de0f774905be3551aa8853b7e28a564d76473a/mighty-ads-claude-0.1.37-g98de0f774905.zip).

### Codex

[Download the Codex marketplace ZIP](https://plugins.getmighty.ai/mighty-ads/builds/98de0f774905be3551aa8853b7e28a564d76473a/mighty-ads-chatgpt-0.1.37-g98de0f774905.zip) and extract it,
including the hidden `.agents` folder, into a persistent directory. Register the
extracted directory and install the plugin:

```sh
codex plugin marketplace add /absolute/path/to/extracted-marketplace
codex plugin add mighty-ads@mighty-repo
```

Connect Mighty Ads through Codex plugin settings and select your Mighty workspace.
The marketplace files are also available at this repository's root.

### ChatGPT Web

[Download the ChatGPT Web ZIP](https://plugins.getmighty.ai/mighty-ads/builds/98de0f774905be3551aa8853b7e28a564d76473a/mighty-ads-chatgpt-web-0.1.37-g98de0f774905.zip) and upload it
in ChatGPT Web, then connect the published Mighty Ads Agent. Publishing these
files does not publish or update a ChatGPT listing; portal submission and
approval are separate.

Release **0.1.37**, source commit `98de0f774905be3551aa8853b7e28a564d76473a`.
[Release manifest](https://plugins.getmighty.ai/mighty-ads/builds/98de0f774905be3551aa8853b7e28a564d76473a/release.json) · [Checksums](https://plugins.getmighty.ai/mighty-ads/builds/98de0f774905be3551aa8853b7e28a564d76473a/SHA256SUMS.txt).
<!-- mighty-ads:downloads:end -->

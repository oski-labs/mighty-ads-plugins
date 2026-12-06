# Mighty Ads Agent

Review and manage Meta Ads, Google Ads, TikTok Ads, ChatGPT Ads, and the other
channels Mighty supports, from Cursor. The plugin packages the same merchant
workflows as the ChatGPT Apps plugin: ten skills, the Mighty logo, and the
hosted MCP server at `https://api.mightyai.app/mcp`. It does not bundle a local
server, account credentials, or advertising records.

Sign in with your own Mighty account and choose the workspace that contains
your brands. Installing the plugin does not connect an advertiser account or
establish conversion measurement. Advertising accounts are connected in Mighty.

MightyAI publishes this plugin. The manifest author is `MightyAI`.
Product homepage: [https://www.getmighty.ai/](https://www.getmighty.ai/).
Privacy policy: [https://www.getmighty.ai/privacy](https://www.getmighty.ai/privacy).
Terms of service: [https://www.getmighty.ai/terms](https://www.getmighty.ai/terms).

## What the agent can do

Ask for a starting menu, a weekly performance review, wasted-spend analysis,
Google Search query recommendations, saved brand guidance, or Meta creative,
audience, and customer drop-off analysis. Supported tools can also prepare
paused campaigns and change supported advertising settings. Review the brand,
advertiser, scope, and exact proposed change before approving an action.
Activation can enable real advertising spend.

The agent decides when to use each skill. You can also invoke the starting
menu with `/mighty-ads`.

## Connect

1. Install the plugin for your user or for this project.
2. Open **Customize** and connect the Mighty server. Cursor shows the
   `mighty` server from this plugin as `plugin-mighty-ads-mighty`.
3. Complete Clerk sign-in in the browser and select the workspace you want.
4. Start a chat and ask which brands are available. Confirm the brand before
   requesting a report.

To use a different workspace, disconnect the server in Customize, connect it
again, and select that workspace during consent. Then start a new chat.

Tool calls require an OAuth token. The server challenges unauthenticated calls
with the scopes `mcp:all` and `user:org:read`, the same scopes the ChatGPT
plugin requests. Cursor registers a public OAuth client (PKCE, no client
secret) at Clerk's dynamic registration endpoint. This package does not
contain a client id or client secret.

`"placement": "server"` sends Cloud Agent and hosted connections through
Cursor's server-side MCP path, matching Cursor's current hosted-plugin
packages. The desktop app still uses the same MCP URL.

## Reviewer access

A Cursor reviewer can create their own MightyAI account. No shared password
is stored in this repository.

1. Open [https://console.mightyai.app/get-started](https://console.mightyai.app/get-started)
   and create an account. The console then asks you to set up a brand. New
   accounts start a 14-day trial. Connecting an advertiser account is optional
   at signup.
2. Install this plugin, open **Customize**, and connect `plugin-mighty-ads-mighty`.
3. Complete Clerk sign-in in the browser and select the workspace you just
   created.
4. In a new chat, ask: "Which brands are in this workspace? Do not make
   changes." A successful sign-in lists the brands in that workspace, or says
   that none are available.

Performance reviews and campaign changes need advertising accounts connected
in the Mighty console integrations for that brand. Approve any proposed change
in chat before the agent applies it. New campaigns are created paused.

This repository does not include a seeded reviewer login. The ChatGPT review
workspace is not a public test account. For a workspace that already has
connected ad accounts, write to
[Mighty support](https://www.getmighty.ai/contact).

## Data handling

Your assistant sends tool arguments, such as brand identifiers, reporting
dates, and approved advertising settings, to Mighty. The hosted service uses
your authorized workspace and connected providers to retrieve information or
perform supported actions, and returns results to your assistant. Saved brand
guidance and advertising information returned by tools are therefore processed
by Cursor. Mighty retains tool-call audit information. Disconnecting does not
delete historical records or pause campaigns. Never paste passwords, API keys,
or tokens into chat.

Privacy policy: [https://www.getmighty.ai/privacy](https://www.getmighty.ai/privacy).
Terms of service: [https://www.getmighty.ai/terms](https://www.getmighty.ai/terms).
The manifest `homepage` is [https://www.getmighty.ai/](https://www.getmighty.ai/),
and that page links both `/privacy` and `/terms`. For account, privacy, or
deletion questions, use [Mighty support](https://www.getmighty.ai/contact).

## License

`cursor/LICENSE` is MightyAI's proprietary plugin license (all rights
reserved). It is not MIT, BSD, or Apache-2.0. GitHub does not detect an SPDX
license for this repository. Cursor Marketplace submission expects a
permissive license. Relicensing is a decision for MightyAI and is not done in
this plugin package.

## Try it locally

Cursor loads a plugin from `~/.cursor/plugins/local` only when that folder is
a real directory. A symlink to this repository is ignored.

```sh
rm -rf ~/.cursor/plugins/local/mighty-ads
mkdir -p ~/.cursor/plugins/local/mighty-ads
cp -a cursor/. ~/.cursor/plugins/local/mighty-ads/
```

Run **Developer: Reload Window**, then open **Customize**. You should see:

- the plugin **Mighty Ads Agent**
- the skill folders under `skills/`
- the rule **use-mighty-ads** (Agent Decides)
- the `/mighty-ads` command
- the `plugin-mighty-ads-mighty` MCP server

Connect the server and complete Clerk sign-in. In a new chat, ask: "Which ad
accounts are connected for my brand? Do not make changes." The agent should
call `list_organization_brands` and the relevant readiness tools, and it
should not apply campaign changes.

On Enterprise, an admin must allow local plugin imports under
**Dashboard → Settings → Marketplace and plugins**.

## Submit to the Cursor Marketplace

Publishing this repository does not list the plugin. Cursor reviews marketplace
plugins manually.

1. Merge this plugin to the public default branch of
   `oski-labs/mighty-ads-plugins`.
2. Open [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish)
   and submit `https://github.com/oski-labs/mighty-ads-plugins`.
3. The marketplace manifest is `.cursor-plugin/marketplace.json`. It points at
   `cursor/`, which has `.cursor-plugin/plugin.json`.
4. Wait for Cursor's review. Updates are reviewed again; pushing to GitHub
   does not by itself publish a new marketplace version.

For a team that should not wait for the public marketplace, a team admin can
import the same repository from **Dashboard → Plugins & MCPs**.

This directory is not part of the verified ZIP release consumed from
`plugins.getmighty.ai`. Those archives remain the Claude, Codex, and OpenAI
packages.

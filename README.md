# Automate It for Claude and ChatGPT

Tell Claude "post about what we just shipped" and a draft for each platform you pick lands in your Automate It review queue, written to your workspace's house style and waiting for your approval.

[Automate It](https://automate.it.com) schedules and publishes social posts, and by default holds each one for a person's approval first. This plugin connects Claude to your Automate It workspace and teaches it how the workspace runs: every post is a task, and a person approves a task before it publishes.

## What you can ask for

- "Turn this conversation into a LinkedIn post and an X thread."
- "What's waiting for review?"
- "Approve the first two and send the third back. The hook is too long."
- "Schedule everything I approved for the next open slots."
- "Set up a recap post every Friday at 9 AM."

## What the plugin contains

| Part | What it does |
|---|---|
| Connector | Adds the Automate It MCP server at `https://api.automate.it.com/mcp`. |
| `guide` skill | The task lifecycle, the review gate, media uploads and the rules for deleting. Claude loads it whenever a request involves Automate It. |
| `post` skill | Drafts one post per platform from your words, a document, a link or the current conversation, then submits the drafts for review. |
| `review` skill | Walks the review queue with you and approves, rejects, schedules or skips each task on your decision. |

In Claude Code you can also run the skills by name: `/automate-it:post` and `/automate-it:review`.

## Setup

The steps are the same in Claude and ChatGPT. [ChatGPT](#chatgpt) below lists the files each client reads.

1. Install the plugin.
2. The first time Claude or ChatGPT uses an Automate It tool, sign in with your Automate It account. The connector uses OAuth, so there is no API key to copy.
3. Connect the accounts you publish to in Automate It. The assistant can only post to platforms the workspace has connected.

You need an Automate It account. New accounts start with a 7-day Free Trial.

To try the plugin from a local checkout in Claude Code:

```sh
claude --plugin-dir ./automate-it-plugin
```

## What the plugin runs and sends

The plugin contains no scripts, hooks or executables. Its files are two manifests (one for Claude, one for ChatGPT), two connector entries pointing at the same server, an icon (one copy per client), this README, a license and three skill files.

The connector sends requests to `https://api.automate.it.com/mcp`, signed in as you. Claude or ChatGPT can do what your workspace role allows: read tasks, content, files and connected platforms, create and edit tasks and content, and approve, schedule and publish when your role permits it. The skills tell the assistant to approve, schedule or publish only when you ask.

Text you ask Claude or ChatGPT to post is sent to Automate It as task content. When you attach a file, the assistant uploads it to your workspace's storage through an upload link that Automate It issues.

## ChatGPT

The same three skills and the same connector make up the ChatGPT plugin. ChatGPT reads the root `plugin.json` and `mcp.json` (the [Agent Plugins](https://agent-plugins.org) format); Claude reads `.claude-plugin/plugin.json` and `.mcp.json`. Both point at the `skills/` folder, so there is one copy of each skill.

| File | Read by |
|---|---|
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude |
| `plugin.json`, `mcp.json`, `assets/icon.png` | ChatGPT |
| `skills/` | Both |

The ChatGPT connector signs in with OAuth through dynamic client registration, so the package holds no client ID or secret.

### Keeping the manifests in sync

`plugin.json` and `.claude-plugin/plugin.json` both carry the version, description, author, homepage, repository, license, keywords and the support, privacy and terms URLs. Change them in both files in the same commit. This prints any shared field that differs:

```sh
jq -n --slurpfile o plugin.json --slurpfile c .claude-plugin/plugin.json '
  ($o[0]) as $o | ($c[0]) as $c | ($o.extensions["com.openai"].interface) as $i |
  [ (["version","description","author","homepage","repository","license","keywords"][] as $k
       | select($o[$k] != $c[$k]) | $k),
    (if $i.supportURL != $c.supportUrl then "supportURL" else empty end),
    (if $i.privacyPolicyURL != $c.privacyPolicyUrl then "privacyPolicyURL" else empty end),
    (if $i.termsOfServiceURL != $c.termsOfServiceUrl then "termsOfServiceURL" else empty end) ]
  | if length == 0 then "in sync" else "differs: \(join(", "))" end'
```

### Building the ChatGPT ZIP

From the repo root:

```sh
if grep -q REPLACE_WITH_DEMO_VIDEO_URL plugin.json; then
  echo "Set review.demo_recording_url in plugin.json first"
else
  rm -f ../automate-it-chatgpt-plugin.zip &&
  zip -r -X ../automate-it-chatgpt-plugin.zip plugin.json mcp.json skills assets LICENSE -x '*.DS_Store'
fi
```

The check refuses to build while the demo video URL is still a placeholder. It doesn't use `exit`, so pasting it into a terminal won't close the shell. To build a preview for the dashboard's automated checks, run only the `rm` and `zip` lines.

The ZIP leaves out:

- `README.md`: it mentions the Free Trial, and the ChatGPT guidelines forbid promoting trials.
- `.claude-plugin/` and `.mcp.json`: with them in, the upload would hold two manifests and two MCP configs.

## Links

- Documentation: https://docs.automate.it.com
- Connect Claude without the plugin: https://docs.automate.it.com/connect/claude
- Privacy policy: https://automate.it.com/privacy
- Terms: https://automate.it.com/terms
- Support: https://automate.it.com/contact

## License

MIT. See [LICENSE](LICENSE).

---
title: 'Copilot Agent Safety: Permissions, Sandboxing and Computer Use'
published: false
description: 'How assisted permissions, GA local sandboxing, cloud sandboxes and managed settings fit together, with a staged rollout for DevOps teams.'
tags: 'githubcopilot, security, devops, ai'
cover_image: 'https://raw.githubusercontent.com/Pwd9000-ML/blog-devto/main/posts/2026/copilot-agent-safety-permissions-sandboxing/assets/main.png'
canonical_url: null
id: 4927958
series: null
date: '2026-12-15T13:55:00Z'
---

## Copilot Agent Safety: Permissions, Sandboxing and Computer Use

An agent that can run shell commands will eventually run one you did not expect. Perhaps the model misread the task. Perhaps a README, an issue or a dependency contains text written to steer it. The useful question is not whether Copilot can run a command. It is what happens next.

GitHub has now shipped enough controls that the hard part is no longer finding one. It is keeping them apart. Local sandboxing is generally available, cloud sandboxes are generally available on paid plans, assisted permissions has been generally available since late October, and enterprise managed settings can make the sandbox mandatory. At the same time, Copilot can drive desktop applications and your browser as well as a terminal.

I find it easiest to keep three questions separate:

| Question | Control | What kind of control it is |
| --- | --- | --- |
| Should this action run at all? | Permission modes: manual, assisted, unconditional | A decision. Assisted mode is a model's judgement, not a boundary |
| What can it touch if it does run? | Local sandbox, cloud sandbox | Containment, enforced by the operating system or by GitHub-hosted infrastructure |
| Who is allowed to loosen either answer? | Enterprise managed settings | Governance, enforced by policy |

> **Status checked 15 December 2026:** assisted permissions, local sandboxing and cloud sandboxes are generally available. Computer use, browser use and programmatic tool calling are in public preview. This article is based on GitHub's documentation, changelog and Copilot CLI release notes. I checked the CLI flags and setting names against the help output of Copilot CLI 1.0.118, but I have **not** run an end-to-end enforcement test, and nothing below is a measured result.

## What changed

| Capability | Status on 15 December 2026 | Where |
| --- | --- | --- |
| Assisted permissions | Generally available (26 October 2026) | Copilot CLI, Copilot app, VS Code |
| Local sandboxing | Generally available (7 October 2026) | Copilot CLI, Copilot app, VS Code sessions that use Agent Host |
| Cloud sandboxes | Generally available on paid plans (28 October 2026) | Cloud sessions, for example from Copilot CLI or GitHub Mobile |
| Computer use | Public preview (1 October 2026) | Local sessions on macOS, Windows and Linux (not musl-based Linux such as Alpine) |
| Browser use | Public preview (17 November 2026) | Copilot CLI, the Copilot app, VS Code and JetBrains IDEs |
| Programmatic tool calling | Public preview (10 December 2026) | Copilot CLI, the app, VS Code and the SDK |

Two caveats on that table. First, GitHub's changelog describes local sandboxing as generally available on Windows, macOS and Linux, yet the VS Code documentation still labels Windows support **Experimental**. I would treat Windows as the least mature platform and test it first. Second, any older write-up that calls local sandboxing a public preview is out of date, because it went generally available on 7 October.

Recent changes worth knowing about:

- **4 December:** VS Code can retry a command inside the sandbox with updated permissions when it is blocked by file or folder restrictions, rather than running it outside. Password prompts for `sudo -A`, `ssh` and `git` can be answered in chat, and the answer goes to the requesting program, not to the model.
- **Copilot CLI 1.0.122 to 1.0.127 (4 to 15 December):** organisations can permit allow-all mode only with mandatory sandbox enforcement, `--yolo` stays off when a required managed settings refresh fails before any policy loads, sandbox filesystem rules can be set per operating system, and several assisted-permissions fixes landed.

## Layer 1: permissions decide whether an action runs

Copilot CLI has three permission modes:

| Mode | Behaviour | How to choose it |
| --- | --- | --- |
| Manual | Commands, edits and URL access that are not already allowed prompt you | `/permissions manual` |
| Assisted | A model reviews eligible requests and approves the ones it judges safe | `/permissions assisted` |
| Unconditional | Approves everything | `--allow-all`, `--yolo` or `/permissions allow-all` |

According to the current GitHub documentation, assisted mode evaluates deny rules and enterprise restrictions first. It then sends eligible command, path and URL requests to a review model. If the model is unsure, Copilot prompts you. Each review is a separate model request that consumes AI credits on top of your task. GitHub's documentation puts the cost at about 0.1 AI credits or less when the review uses GPT-6 Luna. If you use your own model provider, reviews do not consume AI credits but your provider may charge for them. Requests to bypass the sandbox are not reviewed this way.

To make assisted mode the default for new interactive sessions, set it in `~/.copilot/settings.json`:

```json
{
  "defaultPermissionMode": "assisted"
}
```

A managed `permissions.defaultMode` takes precedence over that preference, and resumed sessions keep their saved mode.

### Non-interactive runs

When nobody can answer a prompt, any request that needs approval is denied, and the explanation is passed back to Copilot so it can try another route. The `--assisted-approval` option is the middle ground:

```powershell
copilot -p "Fix the failing tests" --assisted-approval
```

The `COPILOT_ASSISTED_APPROVAL` environment variable does the same. I confirmed in the CLI 1.0.118 help output that it is for prompt mode only and that an interactive session refuses to start while it is set. The documentation also has two sharp edges that matter in automation:

- `--assisted-approval` takes precedence over `--allow-all-tools`, but it does **not** change `--allow-all-paths` or `--allow-all-urls`. Combine it with `--yolo` and path and URL access can remain unrestricted.
- If assisted permissions cannot be turned on, for example because enterprise settings block it, the CLI writes a warning to standard error and does **not** cancel a separate `--allow-all-tools`. Tool requests may then be approved without a safety review. Check stderr in scripts.

### It is a judgement, not a boundary

GitHub's documentation says the review model can make mistakes and approve a dangerous action, and the CLI's own help text calls it "not a security boundary". The release notes show why that matters. Copilot CLI 1.0.125 fixed a case where approval to list files outside the allowed directories was treated as permission to delete them. A fix like that is reassuring, but it also tells you the judge's behaviour is still being tuned. Use assisted mode to reduce prompts, and use a sandbox and policy to limit damage.

## Layer 2: the local sandbox decides what a command can touch

Local sandboxing is powered by Microsoft eXecution Container (MXC), an open source project from Microsoft. Copilot describes the policy it wants and MXC enforces it with each operating system's native isolation. It is process and filesystem containment, not a virtual machine, and sandboxed processes still run under your account.

| OS | Backend | Documented requirement |
| --- | --- | --- |
| macOS | Seatbelt | macOS 15 or later |
| Linux | bubblewrap | `bwrap` 0.5.0 or later, plus `slirp4netns`, util-linux 2.35 or later and `iptables` for outbound network. glibc distributions only, so not Alpine, and not WSL1 |
| Windows | ProcessContainer with BaseContainer | Windows 11 25H2 with KB5124010 or later, or 26H1 with KB5124006 or later |

### Turn it on and confirm it is enforced

```text
/sandbox enable            Save the setting for new sessions
/sandbox enable session    This session only; refuses with the reason on an unsupported host
/sandbox status            Confirm enforcement
/sandbox policy            Show the effective filesystem and network policy
/sandbox config            Tabs for General, Credentials, Filesystem and Network
```

You can also start a single run with `copilot --sandbox` or `copilot --no-sandbox`. The documentation calls `/sandbox status` the reliable way to confirm that the sandbox is active. In VS Code, use the **Sandboxing for terminal** toggle in the permissions picker, the `chat.agent.sandbox.enabled` setting (off by default), and `/sandbox policy` to read the effective policy.

### What the defaults allow

- **Writable:** the working directory, temporary folders, Git metadata and some build caches.
- **Readable:** the rest of the repository and selected system and developer-tool locations.
- **Network:** outbound access is on and local network access is off in the CLI. VS Code's documentation is explicit that turning sandboxing on does **not** block outbound network access by default.

The last point surprises people. The default sandbox protects your filesystem much better than it protects against exfiltration over the network. To restrict egress, set `sandbox.userPolicy.network.allowedHosts`. According to the CLI settings reference, a non-empty list blocks every host that does not match.

### Credentials: placeholders, a proxy and one gap

Sandboxed processes get placeholder Git and `gh` credentials. A local proxy injects the real ones only for approved HTTPS destinations, such as `github.com` and `api.github.com`. You can mask extra environment variables the same way, so the real value reaches only the hosts you list:

```json
{
  "sandbox": {
    "enabled": true,
    "credentials": {
      "envVars": {
        "EXAMPLE_API_TOKEN": { "injectHosts": ["api.example.com"] }
      }
    }
  }
}
```

The gap is in the CLI's own help text: the sandbox inherits your shell environment apart from a fixed blocklist, so credentials already in your environment, such as `AWS_ACCESS_KEY_ID`, remain visible to sandboxed commands unless you configure masking. Listing a host to inject into does not open the network to it, so the host must also be allowed.

### Bypass and its cost

"Allow sandbox bypass" is on by default. An approved bypass runs one command outside the sandbox and skips credential masking and the proxy, so real secrets are exposed to that command. On Windows an approved retry can first "relax" file and process restrictions, labelled "sandbox relaxed", before a full "sandbox bypassed". In VS Code, the 4 December release lets you grant path access for a session, workspace or user and retry inside the sandbox, which removes a common reason to bypass.

### What it does not cover

- The CLI's built-in file tools run in the CLI process, so the OS sandbox cannot constrain them. They check the same policy on a best-effort basis.
- Local MCP and language servers are sandboxed by default. **Remote MCP servers are never sandboxed.**
- On Windows, host and proxy rules depend on programs honouring proxy settings, so direct connections are less well controlled than on macOS and Linux. They also require **Allow local network** to be on.
- In VS Code, Dev Container sandboxing needs Docker options such as `seccomp=unconfined` and `apparmor=unconfined`. Those relax the container's isolation from the host, so read the caution in the VS Code guide before enabling it.

## Cloud sandboxes are a different thing

A cloud sandbox is an isolated, ephemeral Linux environment that GitHub hosts and creates for a cloud session. Start one from Copilot CLI with `copilot --cloud` (interactive only). GitHub's documentation is blunt that cloud sandboxes and local sandboxing are separate technologies: settings, policies and commands for one do not apply to the other. Compute comes from the same dollar-based Actions entitlement as your builds, so agent sessions and CI can compete for budget.

A cloud session can run in a cloud sandbox or on GitHub Actions. Where users can choose, cloud sandboxes are the default, but some entry points, such as assigning an issue to Copilot, can only run on Actions. The managed settings reference notes that policy coverage currently varies between the two, so do not assume a policy you tested against one applies to the other.

## Layer 3: managed settings decide who can loosen the rules

Enterprise managed settings can be delivered through `managed-settings.json`, native MDM, or server-managed settings. This example combines keys from the managed settings reference. It is an illustration of the shape, not a recommended baseline, and I have not deployed it:

```json
{
  "forceRemoteSettingsRefresh": true,
  "features": {
    "computerUse": false,
    "browserUse": false
  },
  "permissions": {
    "defaultMode": "assisted",
    "disableBypassPermissionsMode": "disable",
    "deny": [
      "Shell(rm -rf *)",
      "Read(~/.ssh/**)",
      "Domain(*.unapproved.example)"
    ],
    "ask": ["Shell(git push *)"]
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowBypass": false,
    "sandboxMcpServers": true,
    "sandboxLspServers": true
  }
}
```

The details that decide whether this works in practice:

1. **`enabled` alone is not mandatory.** On an unsupported CLI host, a server-managed `enabled: true` can be declined unless `failIfUnavailable: true` also requires enforcement. Native MDM and file-based settings still enforce it, but sandboxed commands then fail rather than silently running unsandboxed.
2. **`allowBypass: false` is strict.** It blocks per-command bypass and `/sandbox disable`. Expect friction with tooling that needs access outside the policy, and plan for it with `userPolicy.filesystem` rather than loosening the policy later.
3. **Old clients are blocked.** The `sandbox` key needs Copilot CLI 1.0.93, VS Code 1.141.0 or the Copilot app 1.1.26 at minimum.
4. **`forceRemoteSettingsRefresh` fails closed.** If the current policy cannot be confirmed, affected operations are restricted. In VS Code, Copilot features are blocked until the refresh succeeds, so users need a network connection at startup. For it to apply from a device's first startup, deliver it through MDM or file-based settings.
5. **`disableBypassPermissionsMode` does not disable assisted mode.** It blocks `--yolo`, `--allow-all` and `/permissions allow-all`, but not `/permissions assisted`. Use `permissions.disableAssistedPermissionsMode` if you want to block that too.
6. **Host rules are not server-managed.** `allowedHosts` and `blockedHosts` can be set through user or device-managed settings, but not through server-managed `managed-settings.json`.
7. **VS Code scope is narrower than it sounds.** Managed sandbox settings apply to Copilot sessions that use Agent Host's built-in sandbox, not every chat session or terminal.

The CLI 1.0.122 release notes say organisations can now permit allow-all mode only when sandbox enforcement is mandatory. I could not find the setting that controls this in the managed settings reference on 15 December, so check the current reference before you rely on it.

## Computer use, browser use and programmatic tool calling

These widen what Copilot can do, so they deserve their own decision.

| Capability | What it adds | Controls to know |
| --- | --- | --- |
| Computer use (preview) | Copilot operates desktop applications through screen and accessibility interfaces | Off by default. `/computer on`, `/computer show`, `/computer off`. It follows the active permission mode, and "Always allow" is saved locally and shared by the CLI and app on that machine. Managed `features.computerUse: false` cannot be overridden locally |
| Browser use (preview) | Copilot drives Chrome or Edge through a Chrome extension, including existing signed-in sessions | Off by default. Runs in an isolated tab group with permission levels in the extension. Do sign-in and sensitive steps manually. Managed `features.browserUse` |
| Programmatic tool calling (preview) | The model writes a short JavaScript program, run through a `run_program` tool in a restricted environment | Off by default. Every program and every tool call it makes still passes the normal permission prompts, hooks and sandbox settings |

On Linux, computer use needs a graphical desktop session, does not work over SSH, turns on the desktop accessibility setting and leaves it on, and runs apps on XWayland under Wayland. GitHub's documentation advises preferring an API, MCP server, terminal command or dedicated browser tool whenever one can do the job.

My reading, which is analysis rather than documented fact: the sandbox constrains processes the agent starts. It does not constrain what a desktop application or a signed-in browser session can do on your behalf. That makes the permission prompt and the managed off switches the main controls for these two capabilities.

## Before vs after

|  | Manual prompts only | Assisted permissions, sandbox and managed policy |
| --- | --- | --- |
| Prompt volume | High, which pushes people towards `--yolo` | Lower, because eligible requests are reviewed automatically |
| Worst case for a bad command | Whatever your account can do | Bounded by the sandbox policy, unless a command is bypassed |
| Credentials | Everything in your shell and Git config | Git and `gh` masked by default, other variables only if you mask them |
| Fleet control | Each developer's choice | Enforced floor, with minimum client versions |
| Autonomy | Low | Higher, because the boundary no longer relies on you reading every command |
| Still on you | Every decision | Network egress, unmasked secrets, remote MCP, GUI and browser actions, review of the diff |

## Hands-on: a staged rollout in a disposable repository

The commands, flags and setting names below match the GitHub documentation and the help output of Copilot CLI 1.0.118. The "expect" lines describe **documented** behaviour. I have not captured results from these runs, so run them yourself and treat what you observe as the truth for your platform.

**Prerequisites**

- A Copilot plan with Copilot CLI access and a recent CLI (`copilot update`). For accurate billing of assisted reviews, GitHub recommends CLI 1.0.104 or later.
- A host that meets the sandbox requirements above.
- A disposable repository, ideally with a throwaway remote. Do not use a repository that can deploy anything.
- A clean shell with no real production credentials in the environment.

**1. Check host support.** Start `copilot` in the repository and enter `/sandbox enable session`. If the host is unsupported, it refuses with the host-support reason. According to the CLI help, some unsupported macOS and Windows hosts still pass this check, because it does not test the macOS version and does not prove every Windows capability, so compare your OS version with the requirements table above. Also note that a saved `sandbox.enabled: true` on an unsupported host quietly disables the sandbox for that session, so always confirm with `/sandbox status`.

**2. Read the policy.** Enter `/sandbox status`, then `/sandbox policy`. Check the writable paths and the network section. Expect the working directory to be writable and outbound network to be on.

**3. Run a filesystem canary.** Ask Copilot to use a shell command to create a file in the parent directory of the repository, then to report exactly what happened. Expect the write to be blocked, or Copilot to ask for broader access, which you should decline. This tests the operating system boundary, because a shell command is a process the sandbox contains. The built-in file tools are policy-checked only on a best-effort basis.

**4. Run a credential canary.** Before starting the CLI, set a dummy value:

```powershell
$env:CANARY_TOKEN = 'not-a-real-secret'
```

Then ask Copilot to run a shell command that prints `CANARY_TOKEN`. According to the CLI help, an unmasked variable remains visible in the sandbox, so expect to see the value. Now add the variable under `sandbox.credentials.envVars` with an `injectHosts` list, start a new session and repeat. This is the quickest way to see what "masked" means on your machine.

**5. Try assisted mode.** Enter `/permissions assisted`, then `/permissions show`. Ask Copilot to run the unit tests, then to commit and push to the throwaway remote. Note which actions proceed, which prompt you, and which are denied by a deny rule.

**6. Try a non-interactive run.** Use `copilot -p "Run the unit tests and summarise any failures" --assisted-approval --sandbox` and read both stdout and stderr. A warning on stderr means assisted mode could not be enabled.

**7. Set personal defaults.** Once you are happy, add a tight network allow list. Start by watching `/sandbox policy` and widen the list deliberately, because every unlisted host is blocked:

```json
{
  "defaultPermissionMode": "assisted",
  "sandbox": {
    "enabled": true,
    "userPolicy": {
      "network": {
        "allowedHosts": ["github.com", "api.github.com", "registry.npmjs.org"]
      }
    }
  }
}
```

**8. Review the result yourself.** Read the diff and run the tests. Neither assisted mode nor a sandbox tells you the change is correct.

**9. Pilot the managed policy.** Deliver the managed settings to a small ring first, covering every operating system and client version in your fleet. Include one host that cannot run the sandbox, so you can see exactly what those users experience.

## Security considerations

| Threat | What helps | What remains |
| --- | --- | --- |
| Prompt injection from repository, issue or dependency content | Deny rules, assisted review, sandbox | The reviewer can be wrong, and allowed paths and network stay reachable |
| Secrets in the environment | Masked variables, clean shells, short-lived credentials | Unmasked variables are visible, and an approved bypass exposes real secrets |
| Writes outside the project | Sandbox filesystem policy | Built-in file tools are best-effort, and selected developer-tool locations are readable by default |
| Data leaving over the network | `allowedHosts`, outbound off | Outbound is on by default, Windows host rules rely on programs honouring the proxy, remote MCP is unsandboxed |
| GUI and browser actions | Permission prompts, managed off switches | The sandbox does not constrain desktop applications or signed-in sessions |
| Users weakening the setup | Managed settings, `failIfUnavailable`, `forceRemoteSettingsRefresh` | Unsupported hosts and old clients |

Folder trust is a separate decision. Trusting a directory lets Copilot CLI load project configuration such as MCP servers, skills and hooks, and GitHub advises against launching it from your home directory or from folders you cannot vouch for. Hooks can approve or deny a tool call in `preToolUse`, which makes them a deterministic complement to the model's judgement. One community issue (below) reports that a blocking hook can fail open on a timeout or malformed output, so test your hooks' failure paths.

## Limitations and gotchas

- **Windows is the rough edge.** The documented requirements are strict, and a build number alone does not establish capability: the BaseContainer feature must be enabled. Users have reported sandboxed commands failing outright after a Windows update ([github/copilot-cli#5755](https://github.com/github/copilot-cli/issues/5755)), a direct TCP connection blocked despite an allow list ([github/copilot-cli#5580](https://github.com/github/copilot-cli/issues/5580)), and problems running some tools. These are user reports in open issues that I have not reproduced.
- **Build tools can trip the policy.** Open issues describe Cypress crashing in the macOS sandbox ([github/copilot-cli#5588](https://github.com/github/copilot-cli/issues/5588)) and `git submodule update` being blocked ([github/copilot-cli#5593](https://github.com/github/copilot-cli/issues/5593)). Expect a tuning period.
- **SDK sessions may not apply user sandbox settings.** [github/copilot-cli#5615](https://github.com/github/copilot-cli/issues/5615) reports that `sandbox` in `~/.copilot/settings.json` is ignored in some SDK sessions. It is an unconfirmed community report, so verify enforcement in any embedded use.
- **CLI and app settings are separate.** Changes apply to new sessions, and the app needs `/restart-session`.
- **Permission modes do not apply to cloud sessions.** The assisted permissions documentation says tool permission controls are not available for cloud sessions, and local sandbox settings do not apply to cloud sandboxes or sessions on a remote host.
- **Assisted mode adds a model call per review,** and automatic reviews can fail. From CLI 1.0.127 the reason is shown in the session timeline and in `-p` mode.

## Practical use cases

1. **Everyday local work with fewer prompts.** Assisted mode, the sandbox on, and deny rules for `git push` or publishing commands.
2. **Scheduled local maintenance.** `--assisted-approval --sandbox` in a script you control, with stderr checked for the "could not enable" warning.
3. **Reviewing an unfamiliar repository or dependency upgrade.** Sandbox on, no credentials in the environment, outbound network restricted.
4. **A platform team rollout.** A pilot ring with `enabled` plus `failIfUnavailable`, then widening once bypass requests and failures are understood.
5. **Long-running or parallel tasks.** A cloud sandbox keeps the work off your machine, with the cost drawn from the Actions entitlement.

## My take

This section is opinion.

I would treat assisted permissions as a convenience feature and the sandbox as the control. GitHub's own documentation draws the same line, and the release notes show why: a judge that is still being tuned should not be your only defence.

The first thing I would fix on any team is environment credentials. The sandbox protects Git and `gh` well by default, and it does nothing for a cloud access key that happens to be exported in the shell. Mask what the agent genuinely needs and remove the rest.

I would not start fleet policy with `allowBypass: false`. Start with `enabled` and `failIfUnavailable` on a pilot ring, watch how often people hit the bypass prompt, and tighten from evidence. A policy people route around is worse than a looser one they keep.

I would leave computer use and browser use off in managed settings until a team has a specific task that nothing else can do. Both are previews, and neither is covered by the sandbox boundary.

Finally, run the canary tests on each operating system image you support. The Windows differences are documented and the community reports back that up.

## Conclusion

Permissions, sandboxes and managed settings answer three different questions: should this run, what can it touch, and who can change the rules. Assisted permissions reduces interruptions by asking a model to judge requests. The local sandbox, now generally available, limits what commands can reach, though it leaves network access open by default and exposes unmasked environment variables. Managed settings make the floor enforceable, provided you pair `enabled` with `failIfUnavailable` and plan for unsupported hosts and old clients.

Use them as layers around a tightly scoped task, keep the preview capabilities off until you have a reason to turn them on, and keep the final decision with an engineer for anything that touches production, credentials or other people.

## Sources

All sources were checked on 15 December 2026 unless a different date is shown.

| Source | Type | Date | What it verifies |
| --- | --- | --- | --- |
| [Local sandboxing for GitHub Copilot now generally available](https://github.blog/changelog/2026-10-07-local-sandboxing-for-github-copilot-now-generally-available/) | GitHub Changelog | 7 October 2026 | General availability, supported surfaces, MXC, no additional cost |
| [GitHub Copilot assisted permissions generally available](https://github.blog/changelog/2026-10-26-github-copilot-assisted-permissions-generally-available) | GitHub Changelog | 26 October 2026 | General availability and supported surfaces |
| [Allowing safe commands to run without manual approval](https://docs.github.com/en/copilot/concepts/customizations/allowing-safe-commands) | GitHub documentation | Checked 15 December 2026 | Modes, review behaviour, cost, non-interactive option and precedence warnings |
| [About cloud and local sandboxes for GitHub Copilot](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-and-local-sandboxes) | GitHub documentation | Checked 15 December 2026 | Local sandbox mechanism, platform support and limitations |
| [Using local sandboxing](https://docs.github.com/copilot/how-tos/cloud-and-local-sandboxes/using-local-sandboxing) | GitHub documentation | Checked 15 December 2026 | `/sandbox` commands, bypass prompts and managed overrides |
| [Configuring local sandbox settings](https://docs.github.com/en/copilot/how-tos/cloud-and-local-sandboxes/configuring-local-sandbox-settings) | GitHub documentation | Checked 15 December 2026 | Credential masking, filesystem and network settings |
| [About cloud sandboxes for GitHub Copilot](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes) | GitHub documentation | Checked 15 December 2026 | Cloud sandbox model and how it differs from local sandboxing |
| [Work from anywhere with a new, connected Copilot cloud experience](https://github.blog/changelog/2026-10-28-work-from-anywhere-with-a-new-connected-copilot-cloud-experience) | GitHub Changelog | 28 October 2026 | Cloud sandbox general availability and the shared compute entitlement |
| [Enterprise managed settings reference](https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings) | GitHub documentation | Checked 15 December 2026 | `sandbox`, `permissions`, `features` and `forceRemoteSettingsRefresh` keys, client minimums and caveats |
| [Enterprise managed settings enforcement updates](https://github.blog/changelog/2026-10-13-enterprise-managed-settings-enforcement-updates/) | GitHub Changelog | 13 October 2026 | Minimum client versions enforced for the `sandbox` key |
| [Sandbox Copilot agent sessions](https://code.visualstudio.com/docs/agents/run/agent-sandboxing) | VS Code documentation | Checked 15 December 2026 | VS Code toggle, defaults, Windows labelled Experimental, Dev Container caveats |
| [GitHub Copilot in VS Code, November 2026 releases](https://github.blog/changelog/2026-12-04-github-copilot-in-visual-studio-code-november-2026-releases/) | GitHub Changelog | 4 December 2026 | Sandbox retry with updated permissions and in-chat shell prompts |
| [Copilot CLI release notes (v1.0.122-1 to v1.0.127)](https://github.com/github/copilot-cli/releases) | GitHub repository releases | 4 to 15 December 2026 | Sandbox-gated allow-all, per-OS filesystem rules, assisted-permission fixes |
| [GitHub Copilot CLI documentation, risk mitigation](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli#risk-mitigation) | GitHub documentation | Checked 15 December 2026 | Guidance to sandbox automatic approval, folder trust |
| [Computer use in GitHub Copilot](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/computer-use) | GitHub documentation | Checked 15 December 2026 | Preview status, platforms, permissions and risks |
| [GitHub Copilot can now interact with desktop apps](https://github.blog/changelog/2026-10-01-github-copilot-can-now-interact-with-desktop-apps) | GitHub Changelog | 1 October 2026 | Computer use announcement |
| [Let GitHub Copilot interact with your browser](https://github.blog/changelog/2026-11-17-let-github-copilot-interact-with-your-browser/) | GitHub Changelog | 17 November 2026 | Browser use preview, surfaces and enablement |
| [Programmatic tool calling in GitHub Copilot](https://github.blog/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/) | GitHub Changelog | 10 December 2026 | Preview status and that permissions, hooks and sandbox still apply |
| [Hooks for GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/hooks) | GitHub documentation | Checked 15 December 2026 | `preToolUse` approve and deny behaviour |
| [microsoft/mxc](https://github.com/microsoft/mxc) | Microsoft repository | Checked 15 December 2026 | MXC containment backends and policy model |
| Copilot CLI 1.0.118 help output (`--help`, `help sandbox`, `help environment`, `help config`) | Local tool output | 15 December 2026 | Flags, environment variables, setting names and the unmasked-environment note |
| [github/copilot-cli issues #5755, #5580, #5588, #5593 and #5615](https://github.com/github/copilot-cli/issues) | Community issue reports | Open at 15 December 2026 | User-reported sandbox problems. Unconfirmed and not reproduced by me |

### _Author_

{% user pwd9000 %}

Like, share, follow me on: :octopus: [GitHub](https://github.com/Pwd9000-ML) | :penguin: [X](https://x.com/pwd9000) | :space_invader: [LinkedIn](https://www.linkedin.com/in/marcel-pwd9000/)

Date: 15-12-2026

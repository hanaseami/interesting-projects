# Interesting Projects

> A curated list of open-source automation and chat-bridging tools, with a focus on QQ, WeChat, self-hosting, and small servers.

Collected by [Hana Seami](https://github.com/hanaseami), an engineer in Singapore. This is a reading and evaluation list, not a bundle of installed software: every project stays in its own upstream repository, under its own license and documentation.

**Last reviewed:** 2026-12-18

## Contents

- [Projects](#projects)
- [How projects are chosen](#how-projects-are-chosen)
- [Before you install anything](#before-you-install-anything)
- [Suggest a project](#suggest-a-project)
- [Related](#related)

## Projects

| Project | What it is | Why it is on this list | Channels mentioned |
| --- | --- | --- | --- |
| [QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Personal automation tool | QQ and WeChat in one instance, with a local model included | QQ, WeChat |
| [OpenClaw](https://github.com/openclaw/openclaw) | Self-hosted AI gateway | Connects many chat apps from one self-hosted setup | Many chat apps |
| [NullClaw](https://github.com/nullclaw/nullclaw) | Tiny chat tool | Small enough to run on a $5 server | QQ |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Self-improving AI agent | Designed to run on a small server | See upstream docs |
| [MuseBot](https://github.com/yincongcyincong/MuseBot) | Multi-channel chatbot | Broad channel coverage in one project | QQ, WeChat, and more |
| [AstrBot](https://github.com/AstrBotDevs/AstrBot) | IM bot platform and development framework | QQ and WeChat support, plus plugins | QQ, WeChat, and more |
| [Mingle](https://github.com/earayu/Mingle) | Local agent companion, no server | One local agent with one memory across QQ, WeChat, Feishu, Slack, Telegram and more (MIT, early development; not installed) | QQ, WeChat, Feishu, Slack, Telegram, and more |
| [pydantic/monty](https://github.com/pydantic/monty) | Rust secure Python sandbox for AI-written code (MIT; added 2026-12-27) | No filesystem/env/network inside except host functions passed in; useful idea for XiaoQ/free models to run small code safely; not installed/run, needs seami approval before any install | None - sandbox, not a chat bridge |
| [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | OS-level sandbox for AI agents/processes (Apache-2.0, Beta Research Preview; added 2026-12-28) | Filesystem + network restrictions without a container (macOS sandbox-exec, Linux bubblewrap); useful idea to safely run XiaoQ/free-model tools; not installed/run | None - sandbox, not a chat bridge |

These one-line summaries are deliberately short. Features, supported channels, and setup steps change quickly, so treat the upstream README as the source of truth.

## How projects are chosen

A project earns a place here when it meets most of these criteria:

- It bridges or automates chat platforms, especially QQ or WeChat.
- It can be self-hosted, ideally on a small or inexpensive server.
- It is open source and documented well enough to evaluate before installing.
- It takes an interesting approach to automation, rather than being a thin wrapper.

## Before you install anything

Chat bridges can handle credentials, tokens, and private messages, so evaluate them like any other piece of infrastructure:

1. Read the upstream documentation, license, and security notes first.
2. Check the terms of the chat platform you plan to connect; automation can put an account at risk of restriction.
3. Start with a non-critical account and a small test server.
4. Use least-privilege credentials where the platform allows it, and keep tokens out of public repositories.
5. Back up your configuration and keep the software updated.

Inclusion on this list is not an endorsement of a project's safety or suitability for your use case.

## Suggest a project

Open an issue with:

- a link to the project,
- what it does and which chat channels it supports,
- its self-hosting requirements (server size, dependencies, setup effort), and
- why you find it interesting.

## Related

- [awesome-free-cloud](https://github.com/hanaseami/awesome-free-cloud) — verified free VPS, cloud servers, and dev environments that could host tools like these, with the card requirement and limits stated for every offer.

https://github.com/user-attachments/assets/de5c5705-5ec2-48ab-b1e8-5ccf006c7cf6

<p align="center">
  <a href="https://docs.lusor.ai"><img src="https://img.shields.io/badge/docs-docs.lusor.ai-111111" alt="Docs"></a>
  <a href="https://www.npmjs.com/package/@lusor/sdk"><img src="https://img.shields.io/npm/v/@lusor/sdk?color=111111&label=%40lusor%2Fsdk" alt="@lusor/sdk on npm"></a>
  <a href="https://www.npmjs.com/package/lusor-ai"><img src="https://img.shields.io/npm/v/lusor-ai?color=111111&label=lusor-ai" alt="lusor-ai on npm"></a>
  <a href="NOTICE"><img src="https://img.shields.io/badge/license-AGPL--3.0%20%2F%20MIT-111111" alt="AGPL-3.0 and MIT licenses"></a>
  <a href="https://github.com/lusor-ai/lusor"><img src="https://img.shields.io/github/stars/lusor-ai/lusor?style=flat&color=111111" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="https://x.com/lusor_ai"><img src="https://img.shields.io/badge/Follow%20on%20X-000000?style=for-the-badge&logo=x&logoColor=white" alt="Follow on X"></a>
</p>

**Drive real iPhone and Android apps from Claude, ChatGPT, Cursor, Codex, Grok, Hermes, or Pi, or from code with `@lusor/sdk` and `npx lusor-ai`.** Scrape, crawl, and interact with real iOS and Android apps on your own phone or on a Lusor Phone in the cloud. Run deterministic Playwright-style `page.*` scripts when a flow is known, fall back to an AI agent when screens change, or connect Playwright itself to Chrome on Android over CDP.

- **Local Android CLI.** Run `npx lusor-ai` over Wi-Fi (`adb connect` or Wireless Debugging), USB `adb`, or an Android Emulator with no Mac and no Lusor account.
- **Local iPhone CLI.** Running `npx lusor-ai` locally on iPhone requires a Mac with Xcode to run the Lusor WebDriverAgent runner over an isolated tunnel (`--wda-url`), USB `iproxy`, or an iOS Simulator.
- **Personal iPhone pairing on iOS 27.** The TestFlight beta app pairs an iPhone over Wi-Fi without a computer and requires a Lusor account. On iOS 17 to 26, pair through Lusor for Mac.
- **Lusor Cloud Phones.** Hosted Cloud Android phones ($40/month per phone) need no local hardware and require a Lusor account and plan.
- **Opt-in local recordings.** Local CLI runs record video only when you pass `--record` and save `recording.mp4` and `steps.json` on your machine.
- **AndroidWorld benchmark.** The 9 November 2026 production Lusor build scored 116/116 on AndroidWorld on Mobilerun's grader and 114/116 on Google's original grader, with a 48.2 s median per task and $2.95 total model cost. See [AndroidWorld results](https://lusor.ai/benchmarks/androidworld). The open-source CLI and local runner in this repository have not been benchmarked.
- 
Star https://github.com/lusor-ai/lusor to follow new releases.

<img src="assets/banner.svg" width="100%" alt="Hi, I'm Corneel. Data and AI for Dutch education. Built in a software factory, on a small box at home.">

<div align="center">

[🏭 The factory](#-what-im-building) · [🏠 The home server](#-the-home-server) · [🎓 Day job](#-day-job) · [💬 Got tips?](#-got-tips)

</div>

## 🚀 What I'm building

<table>
  <tr>
    <td align="center" width="33%" valign="top">
      <a href="https://github.com/CorneeldH/lighthouse"><img src="assets/lighthouse.svg" alt="lighthouse, my software factory"></a><br>
      <sub>An issue goes in, a green pull request comes out. Agents write the code, and a second model tries to prove them wrong. It builds itself, too.</sub>
    </td>
    <td align="center" width="33%" valign="top">
      <img src="assets/paia.svg" alt="paia, my second memory"><br>
      <sub>Listens to my meetings, reads my mail, links it all in Obsidian and briefs me in the morning. Private, because it knows too much.</sub>
    </td>
    <td align="center" width="33%" valign="top">
      <a href="#-the-home-server"><img src="assets/home-server.svg" alt="The home server, 128 GB of fun"></a><br>
      <sub>A Beelink GTR9 Pro that got slightly out of hand. See below.</sub>
    </td>
  </tr>
</table>

> 🗺️ Next up for [lighthouse](https://github.com/CorneeldH/lighthouse): support for multiple coding agents, and richer telemetry.

## 🏠 The home server

*Ryzen AI Max+ 395, 128 GB of memory shared by CPU and GPU, Fedora Linux. Small box, big ambitions.*

### 🧠 The brains

* [🦙 llama.cpp](https://github.com/ggml-org/llama.cpp) + [llama-swap](https://github.com/mostlygeek/llama-swap) - Qwen 3.6, Qwen3-Coder and Gemma 4 take turns. Qwen 3.6 does ~61 tokens/s
* [🔀 LiteLLM](https://github.com/BerriAI/litellm) - One front door for local and cloud models
* [👂 whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Listens, so I don't have to take notes
* [🗣️ Speaches](https://github.com/speaches-ai/speaches) - Talks back
* [📄 Docling](https://github.com/docling-project/docling) + [MinerU](https://github.com/opendatalab/MinerU) - Read the PDFs nobody wants to read
* [🔥 Firecrawl](https://github.com/firecrawl/firecrawl) - Reads the web for my agents

### 🏭 The factory floor

* [🚨 lighthouse](https://github.com/CorneeldH/lighthouse) - Runs the line, from issue to pull request
* [👷 Claude Code](https://github.com/anthropics/claude-code) - Builds it
* [🧐 Codex](https://github.com/openai/codex) - Finds out what is wrong with it
* 🎛️ kenn-forge - The control room for pull requests, issues and workspaces
* [🕵️ agentsview](https://github.com/kenn-io/agentsview) - Remembers what my agents did last Tuesday

### 📚 The library

* [📷 Immich](https://github.com/immich-app/immich) - The photo album, minus the big tech
* [📰 Miniflux](https://github.com/miniflux/v2) - RSS is not dead
* [📬 msgvault](https://github.com/kenn-io/msgvault) - The mail archive, so nothing gets lost
* [📖 Zensical](https://github.com/zensical/zensical) - Docs, because future me forgets

### 🔌 The basement

* [🛡️ AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) - Shows ads the door
* [🧭 Unbound](https://github.com/NLnetLabs/unbound) - Asks the internet for directions itself
* [🪣 RustFS](https://github.com/rustfs/rustfs) - My own S3 buckets
* [🔄 Syncthing](https://github.com/syncthing/syncthing) - The same files, everywhere
* [🔔 ntfy](https://github.com/binwiederhier/ntfy) - Taps me on the shoulder
* 💾 *Coming soon: a NAS* - TrueNAS and ZFS, because one copy is no copy

### 📈 The watchtower

* [🏡 Homepage](https://github.com/gethomepage/homepage) - The start page that keeps this list honest
* [🌡️ Beszel](https://github.com/henrygd/beszel) - Takes the temperature
* [💓 Gatus](https://github.com/TwiN/gatus) - Checks if everyone is still alive
* [✈️ Cockpit](https://github.com/cockpit-project/cockpit) - For when I want to push real buttons
* [📊 Grafana](https://github.com/grafana/grafana), [Prometheus](https://github.com/prometheus/prometheus), [Loki](https://github.com/grafana/loki) + [OpenTelemetry](https://github.com/open-telemetry/opentelemetry-collector) - More graphs than one person needs

## 🎓 Day job

* [🧡 Cefero](https://www.cefero.nl) - Founder. Data and AI that work for education
* [🧩 CEDA](https://github.com/cedanl) - Project lead, within Npuls. Open-source data products for Dutch education

Open source, open standards, hosted in Europe. Your data should live where *you* decide.

## 💬 Got tips?

Running something similar at home? Building a software factory too? Tell me what works, and especially what blew up. 💥

[💼 LinkedIn](https://www.linkedin.com/in/corneeldenhartogh/) · [📮 corneel@cefero.nl](mailto:corneel@cefero.nl)

> "[Be] not the one who debunks, but the one who assembles." — Bruno Latour

## Hi, I'm Corneel

I build data and AI tools for Dutch education, and a software factory to build them with.

### What I'm building

- **[lighthouse](https://github.com/CorneeldH/lighthouse)**: my software factory, from issue to green pull request, with a friendly interface. Agents write the code. A test gate, a reviewer from a different model family and evidence in every PR keep them honest. One Go binary, and it is used to build itself. On the roadmap: support for multiple coding agents and richer telemetry.
- **paia** (private): my personal AI agent. It turns meetings, voice notes and email into linked notes in Obsidian, and writes my morning briefing.

### The home server

A small box at home that does a lot of the work:

- 🖥️ **The box**: Beelink GTR9 Pro with Fedora Linux, a Ryzen AI Max+ 395 and 128 GB of memory, shared by CPU and GPU
- 🧠 **Local models**: Qwen 3.6 (~61 tokens/s), Qwen3-Coder and Gemma 4, on llama.cpp with llama-swap
- 🔀 **One gateway**: LiteLLM routes each question to a local or a cloud model
- 👂 **Ears and a voice**: faster-whisper and Speaches turn speech into text, and text into speech
- 📄 **Reading glasses**: MinerU reads the PDFs, Firecrawl reads the web
- 🏭 **Factory floor**: lighthouse, with Claude Code to build and Codex to review
- 🚦 **The bouncer**: my own gatekeeper, which pauses heavy jobs before they eat all the memory
- 📈 **Dashboards**: Grafana and Prometheus, because I like to know what my agents are up to
- 📷 **Off duty**: Immich for photos, Miniflux for RSS
- 💾 **Coming soon**: a NAS with TrueNAS and ZFS, because one copy is no copy

### Day job

- Founder of [Cefero](https://www.cefero.nl): data and AI that work for education.
- Project lead of [CEDA](https://github.com/cedanl) within Npuls: open-source data products for Dutch education.

I choose open source, open standards and hosting within Europe. An institution should decide where its data is kept, and be able to switch later.

In addition to information science, I studied philosophy. The most practical field of study.

> "[Be] not the one who debunks, but the one who assembles." — Bruno Latour

[cefero.nl](https://www.cefero.nl) · [LinkedIn](https://www.linkedin.com/in/corneeldenhartogh/)

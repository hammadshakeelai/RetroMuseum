[![RetroMuseum — Step inside a working exhibit.](docs/spotlight/cover.png)](https://hammadshakeelai.github.io/RetroMuseum/)

![Astro · v86 · Digital preservation](docs/spotlight/badges.svg)

# RetroMuseum

Open an exhibit card, read its historical notes and try the system in an emulator. A visit can start with Unix V7 and end in the very different desktop environments of FreeDOS and Haiku.

**[Enter the exhibit hall](https://hammadshakeelai.github.io/RetroMuseum/)** · [Local setup](#local-setup) · [Architecture](#architecture) · [Full guide](GUIDE.md)

[![The exhibit hall with Unix V7 selected.](docs/spotlight/preview.png)](https://hammadshakeelai.github.io/RetroMuseum/)

_The exhibit hall with Unix V7 selected._

## Three stops through computing history

Start with **Unix V7** for a command-line environment. Compare the conventions in **FreeDOS**, then open **Haiku** to explore a graphical desktop. Check the download size on each card before booting.

[FreeDOS exhibit](src/content/exhibits/freedos.md) · [Haiku exhibit](src/content/exhibits/haiku.md)

> The museum hosts selected open-source disk images. Other exhibits link to copy.sh. Distribution terms differ by system and are documented in [third-party notices](THIRD_PARTY_NOTICES.md).

## Local setup

Node 22.12 or newer. The image step downloads the hosted disk collection.

```sh
npm install
npm run images
npm run dev
```

<details>
<summary>Run a project check</summary>

```sh
npm test
```

</details>

## Architecture

```mermaid
flowchart LR
    A["Exhibit catalog"] --> B["Exhibit card"] --> C["Image loader"] --> D["Emulator"]
    B -->|External exhibit| E[copy.sh]
    style B fill:#ffd175,color:#102032,stroke:#516172
```

| Follow the implementation | Source |
|---|---|
| Exhibit collection | [`src/content/exhibits`](src/content/exhibits) |
| Disk downloads | [`src/emulator/downloads.ts`](src/emulator/downloads.ts) |
| Machine state | [`src/emulator/machine.ts`](src/emulator/machine.ts) |

---

[Full technical guide](GUIDE.md) · [License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

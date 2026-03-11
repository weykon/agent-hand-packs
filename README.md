# agent-hand-packs

Community sound packs for [agent-hand](https://github.com/weykon/agent-hand) — CESP-compatible notification sounds.

## Install a pack

From the agent-hand dashboard: **Settings > Sound > Install Packs** (or press `Enter` on the "Install Packs" field).

Or manually clone a pack directory into `~/.openpeon/packs/` or `~/.agent-hand/packs/`.

## Pack format (CESP)

Each pack is a directory containing:

```
pack-name/
├── openpeon.json       # Manifest (required)
└── sounds/
    ├── sound1.wav
    ├── sound2.wav
    └── ...
```

### Manifest (`openpeon.json`)

```json
{
  "cesp_version": "1.0",
  "name": "pack-name",
  "display_name": "Human-Friendly Name",
  "version": "1.0.0",
  "author": {
    "name": "Author Name",
    "github": "github-handle"
  },
  "license": "MIT",
  "language": "en",
  "categories": {
    "task.complete": {
      "sounds": [
        { "file": "sounds/complete1.wav" },
        { "file": "sounds/complete2.wav" }
      ]
    },
    "input.required": {
      "sounds": [
        { "file": "sounds/input.wav" }
      ]
    }
  }
}
```

### CESP event categories

| Category | When it fires |
|---|---|
| `session.start` | Session begins working |
| `task.complete` | Task finished (agent becomes idle) |
| `task.acknowledge` | Prompt received while agent already running |
| `task.error` | Tool failure / error occurred |
| `input.required` | Agent waiting for user input |
| `resource.limit` | Context window about to compact |
| `user.spam` | User sending prompts too rapidly |

## Contributing

1. Create a new directory with your pack name
2. Add an `openpeon.json` manifest and `sounds/` directory with `.wav` files
3. Open a PR

## License

Each pack may have its own license (specified in its manifest). The repository structure itself is MIT licensed.

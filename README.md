# hstack

hstack is my personal toolkit for agent skills. It holds the skills I write myself, plus a manifest of the third-party skills I use.

## What lives here

hstack follows one rule with two categories:

- **Skills I write** live in this repo, under `plugins/hstack/skills/`.
- **Third-party skills** are referenced from upstream in the plugin manifest (`plugins/hstack/config/hstack.json`). This repo never contains copies of other people's skills.

## Layout

```
plugins/hstack/
├── config/    # plugin manifest (hstack.json)
├── scripts/   # bootstrap scripts for setting up a machine
└── skills/    # skills I write
```

## Setting up a new machine

_Coming soon. This section will be filled in with the bootstrap script._

## License

[MIT](LICENSE)

# Plugins for floon

The list of plugins that [floon](https://floon.dev) finds: under **Plugins ›
Discover** in floon, and with `floon plugin search`.

Each plugin has one file in [`plugins`](plugins), which says where its code is
and which commit is listed. The code stays with its author.

## Install one

```sh
floon plugin search
floon plugin add <id>
```

## List yours

From your plugin's folder:

```sh
floon plugin publish
```

It checks the plugin and opens a pull request here. For a new version, raise
`version` in `plugin.toml`, push, and run it again. Please do not write the file
by hand: it has to say exactly what the plugin says.

New to this? `floon plugin new my-plugin` makes a plugin that works, and
[the guide](https://github.com/floon-dev/floon/blob/main/docs/develop/plugins.md)
tells you, or your agent, how to go on.

## What is looked at

- **By itself, for every version:** that the file says the same as the plugin,
  that all can fetch it, and that its manifest and types are right.
- **By a person:** that it does what it says, and asks for no more than it needs.

That is no guarantee. floon shows what a plugin asks for before you install it:
only allow what you trust. Something is wrong with one? Open an issue.

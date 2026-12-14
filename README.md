# Rex setup

This repo contains my Rex configuration. It uses Amber as a plugin manager and
is configured to load plugins from the `plugins` directory.

## Setup Amber

Follow the Amber installation instructions at:
<https://rawnly.github.io/amber/>.

## Setup autocomplete

Add the following to the `~/.zshrc` file:

```bash
source <(rex completion zsh)
```

## Adding a plugin

Simply add a new file in the `plugins` directory. The file should contain a
single line with the name of the plugin you want to install.

Then run `rex config reload` to reload the configuration, followed by `amber
install` to install it.

You can also use the Amber commands in Rex using `Ctrl+P` and search `Amber`.

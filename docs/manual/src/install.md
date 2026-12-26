# Installing

You need OxiGuitar first: [its manual](https://mateusrdp.github.io/oxiguitar/) says how to get it. This page is about the Core Audio output plugin.

## From a release

Each release on the [releases page](https://github.com/mateusrdp/oxiguitar-coreaudio/releases) has a universal zip for Apple silicon and Intel, a `.pkg` that installs for you alone (no administrator password), and a `SHA256SUMS` file to check the downloads against. Take the file that matches your system.

## Copying the file yourself

A plugin is a single file ending in `.oxp`. Unzip the release for your system and put `audio-coreaudio.oxp` in your plugins folder:

| System | Your plugins folder |
| --- | --- |
| macOS | `~/Library/Application Support/OxiGuitar/plugins/` |

Start OxiGuitar again. **Tools → Plugins…** lists what it found. The same menu switches a plugin off, and deleting the file removes it.

On macOS, a plugin file you downloaded yourself may be refused as coming from an unverified developer. Clear the download mark and start OxiGuitar again:

```sh
xattr -d com.apple.quarantine ~/Library/Application\ Support/OxiGuitar/plugins/*.oxp
```

A plugin installed with the `.pkg` or with Homebrew is not marked this way.

## macOS, with Homebrew

With [Homebrew](https://brew.sh), this plugin comes with OxiGuitar itself:

```sh
brew tap mateusrdp/oxiguitar
brew trust mateusrdp/oxiguitar
brew install --cask oxiguitar
```

To install it alone, the last line is `brew install --cask oxiguitar-coreaudio`. The first two lines are needed only once for OxiGuitar and all its plugins. `brew upgrade` keeps it current. Homebrew no longer supports Intel Macs: on one of those, use the `.pkg` from the releases page.

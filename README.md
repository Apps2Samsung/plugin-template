# Your own space in Apps2Samsung and TV-Store

A **plugin** gives your apps a space of their own in the [Apps2Samsung](https://apps2samsung.com/)
catalog: a card with your name on it, and behind it your apps, in your words and your colours. It
shows on the TV in [TV-Store](https://github.com/Apps2Samsung/TV-Store), and in Apps2Samsung on the
desktop and the phone.

A plugin is one small file, `plugin.json`, that you keep at an address of your own. Change your
words or colours there and every TV follows within minutes. Nobody has to release anything.

No terminal: everything below is clicking on GitHub. It takes about five minutes.

## What it looks like

![Where each field of plugin.json shows: your card in the catalog, and your space behind it](mockup.svg)

A sketch, not a screenshot: it uses the values in this template's `plugin.json`, so you can see
which field ends up where. The real screens differ a little between the TV, the desktop and the
phone.

> **What a plugin is not.** It does not add apps. Your space shows the catalog apps of one
> category; the apps themselves come into the catalog through
> [tizen-community-packages](https://github.com/Apps2Samsung/tizen-community-packages), or through
> a [repository of your own](https://github.com/Apps2Samsung/repository-template).

## Set it up

### 1. Make your copy

Click the green **Use this template** button at the top of this page, then **Create a new
repository**. Give it a name, for example `my-space`, keep it **Public**, and click **Create
repository**.

Everything from here on happens in *your* new repository, not in this one.

### 2. Fill in `plugin.json`

Open `plugin.json` in your repository, click the pencil, and change:

| Field | What to put there |
|---|---|
| `id` | A short name of your own, 2 to 32 of `a-z`, `0-9` and `-`. It never shows; it is how a TV remembers your plugin. |
| `name` | The name on your card and at the top of your space. Up to 40 characters. |
| `by` | Who makes it. Up to 40 characters. |
| `mark` | Up to 3 letters for the tile on your card. |
| `tagline` | The second line on your card. Up to 60 characters. |
| `description` | What your space is, in your own words. Up to 400 characters. |
| `badge` | A small label on the card, such as `Experimental`. Leave it empty for none. |
| `category` | The catalog category whose apps your space shows. Same letters as `id`. |
| `heading` | The line above your apps. |
| `colors` | Your colours, each as `#RRGGBB`. Remove one and the store's own colour is used. |

Leave `schemaVersion` at `1`. Click **Commit changes**.

### 3. Find your file's address

Your plugin's address is:

```
https://raw.githubusercontent.com/<your GitHub name>/<your repository>/main/plugin.json
```

Open it in a browser to check: you should see your file.

### 4. Try it on your TV

- **On the TV:** in TV-Store, open **Settings > Plugins**. It shows a code for your phone. Scan it,
  paste your address, and say yes on the TV.
- **Or from Apps2Samsung:** **Settings > Plugins**, paste your address and add it. Turn it on there
  to see your space in the catalog on the desktop or the phone. **Send plugins to TV** on the
  TV-Store page hands it to the TV.

A plugin that was added by hand is off until it is turned on, and TV-Store and Apps2Samsung say it
is not from the catalog. That is expected: nobody has looked at it yet.

In Apps2Samsung your card shows once the catalog has at least one app in your `category`.

### 5. Ask to be listed (optional)

Listed plugins show on every TV-Store without anyone adding them. Ask with the
[List a plugin](https://github.com/Apps2Samsung/tizen-community-packages/issues/new?template=list-plugin.yml)
form.

## Code of your own (optional)

Your space can run a script of yours, in a closed frame inside the space on the TV. `plugin.js`
in this template is a small sample: it lists your apps, moves through them with the remote, and
OK opens an app's page.

To use it, add these two lines to `plugin.json` (mind the commas):

```json
  "script": "https://raw.githubusercontent.com/<your GitHub name>/<your repository>/main/plugin.js",
  "view": { "height": 240 }
```

What a script can do: draw in its frame, hear the remote, ask TV-Store to open the page of one of
your apps. What it cannot do: reach the network, install or remove anything, or touch the rest of
TV-Store. It runs on the TV only; Apps2Samsung on the desktop and the phone never runs it.

Not using it? Delete `plugin.js`.

## An installer on the TV (another kind of plugin)

Not what most people are here for. A space, above, installs nothing. If you make a program that
runs **on the TV itself** and can install apps there (a rooted set's package broker, say), TV-Store
0.3.80 and newer can hand its installs to it. That is not a `plugin.json`: your program answers
TV-Store on a socket on the TV, in a small protocol with four calls, and the person at the TV
turns it on under **Settings > Plugins**.

[`installer/installer.js`](installer/installer.js) is an example that runs, about a hundred lines
of Node: the protocol in its lower half, the part that is yours in its upper half. It installs
nothing as it stands. The protocol itself is in
[An installer on the TV](https://github.com/Apps2Samsung/TV-Store/blob/main/docs/plugins.md#an-installer-on-the-tv).

Only making a space? Delete the `installer` folder.

## When something is off

- **"That is not a plugin: ..."** The sentence after it names the rule your file breaks: a missing
  `name`, an `id` with a capital, a colour that is not `#RRGGBB`.
- **My card does not show.** The plugin is off (Settings > Plugins), or the catalog has no app in
  your `category` yet.
- **My change does not show.** Your file is kept for ten minutes before it is read again.

## More

- [How plugins work, every field and the script's messages](https://github.com/Apps2Samsung/TV-Store/blob/main/docs/plugins.md)
- [The catalog and its categories](https://github.com/Apps2Samsung/tizen-community-packages)

The files in this template are yours to use without conditions
([CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)).

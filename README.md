# nekojs

<p align="center"><img src="icons/nekojs.png" alt="the nekojs icon: a pink bubble with cat ears and js" width="128"></p>

[LibreJS](https://www.gnu.org/software/librejs/) made simple.

LibreJS only lets free JavaScript run, which is great, but it breaks most sites and its panel is a lot. nekojs keeps all of LibreJS and puts this on top:

- One switch, off by default. Off, every site works as usual. On, only free JavaScript runs.
- One click per site: **Allow all JS**, **Free JS only** or **Block all JS**. It remembers, and your saved sites are in the settings.
- The full LibreJS report is still there, under Details.

Also fixes LibreJS not starting at all in current Firefox and Zen.

It comes with [nekozame os](https://git.sr.ht/~purplekairi1312/nekozame-os), in Zen and Helium.

## Build

```sh
npm install browserify acorn hash.js
NODE_PATH=node_modules PATH="node_modules/.bin:$PATH" ./build.sh
```

That makes `nekojs.xpi`.

## License

GPL-3.0-or-later, like LibreJS. See COPYING. LibreJS is by its authors (see README.librejs); the nekojs parts are by purplekairi1312.

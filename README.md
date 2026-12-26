<h1 align="center">Quick Uptime</h1>
<p align="center">
  <img src="assets/banner.svg" alt="QuickUptime banner: a small package for pinging URLs on an interval" width="100%">
</p>
<p align="center">
  <a href="https://www.npmjs.com/package/quickuptime"><img alt="npm version" src="https://img.shields.io/npm/v/quickuptime?style=for-the-badge"></a>
  <a href="https://www.npmjs.com/package/quickuptime"><img alt="npm downloads" src="https://img.shields.io/npm/dt/quickuptime?style=for-the-badge"></a>
  <a href="https://github.com/Lebyy/quickuptime/blob/master/LICENSE"><img alt="License: GPL 3.0" src="https://img.shields.io/github/license/Lebyy/quickuptime?style=for-the-badge"></a>
  <a href="https://quickuptime.js.org/"><img alt="Documentation" src="https://img.shields.io/badge/documentation-yes-brightgreen?style=for-the-badge"></a>
</p>

Quick Uptime is a small package for pinging websites on an interval. It stores URLs and intervals in a local JSON store through `instant.db`, then makes requests with one of five supported HTTP clients.

## 🧭 How it works

<p align="center">
  <img src="assets/flow.svg" alt="Flow: your app calls the QuickUptime Client, which stores URLs and intervals in quickuptime.json, runs an interval loop, and requests target URLs through the selected HTTP client." width="100%">
</p>

Supported clients: `node-fetch`, `got`, `wumpfetch`, `axios`, and `superagent`. TypeScript typings are included in `typings/index.d.ts`.

## ✨ Features

- ⏱️ Easy to use
- 🔄 Repeated uptime checks
- 📁 Works with any URL
- ⚙️ Configurable interval
- 🔗 Multiple HTTP clients
- 🇹 TypeScript typings
- ⏰ Accepts time values such as `10d`

## 📌 Install

```sh
npm install quickuptime
```

## 🚀 Example

```js
const quickuptime = require("quickuptime");

const client = new quickuptime.Client({ httpclient: "node-fetch" });

client.addurl("https://example.com");
client.setinterval(60000);

await client.start(true);
```

### Methods

- `addurl`, `removeurl`, `allurls`, `clear`
- `uniqueaddurl`, `uniqueremoveurl`, `uniqueallurls`, `uniqueclear`
- `start`, `stop`, `uptime`, `stopuptime`
- `setinterval`, `uniquesetinterval`

## 🔗 Links

- [Documentation](https://quickuptime.js.org/)
- [npm package](https://www.npmjs.com/package/quickuptime)
- [GitHub repository](https://github.com/Lebyy/quickuptime)
- [Support Discord](https://discord.gg/anyF4j3MUu)

## 🙌 Credits

Built by **Lebyy**.

## 📝 License

[GPL 3.0](https://github.com/Lebyy/quickuptime/blob/master/LICENSE)

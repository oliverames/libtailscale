<h1 align="center">libtailscale for iMCP+</h1>

<p align="center">
  <a href="https://github.com/mattt/libtailscale"><img src="https://img.shields.io/badge/fork_of-mattt%2Flibtailscale-f5a542?style=flat-square" alt="Fork of mattt/libtailscale"></a>
</p>

---

This is my fork of [Mattt's libtailscale](https://github.com/mattt/libtailscale), which is itself a fork of [Tailscale's C library](https://github.com/tailscale/libtailscale) for putting Tailscale inside an app. My Mac app [iMCP+](https://github.com/oliverames/iMCP-plus) uses it so you can reach your Mac's tools from anywhere.

## What's different here

- `TailscaleNode.enableFunnel(localPort:)` gives a local server a public address through Tailscale Funnel.
- `TailscaleNode.disableFunnel()` turns that off again.
- Those changes are on the [`funnel`](../../../tree/funnel) branch, and iMCP+ uses the build in the [0.2.0-imcp.2-funnel.1 release](../../../releases/tag/0.2.0-imcp.2-funnel.1). The `main` branch only differs from Mattt's in how its tests run.

## Which one to use

Anyone on the internet can reach a port you open with Funnel, so the server behind it has to check every request. If you don't need Funnel from Swift, use [Mattt's version](https://github.com/mattt/libtailscale) or [Tailscale's original](https://github.com/tailscale/libtailscale).

## Credit and license

The original project and nearly all of the code belong to [mattt/libtailscale](https://github.com/mattt/libtailscale) and its contributors, and the original license applies here too. Their [full README](../README.md) covers how it works and how to build it.

---

<p align="center">
  <sub>
    Fork kept by <a href="https://ames.consulting">Oliver Ames</a> in Vermont
    &bull; <a href="https://github.com/oliverames">GitHub</a>
  </sub>
</p>

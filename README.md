# estate-gardener (GitHub backing repo: WIRED)

Operational GitHub-side source mirror of the Hugging Face Space [SZLHOLDINGS/estate-gardener](https://huggingface.co/spaces/SZLHOLDINGS/estate-gardener), wired by the estate wiring lap on 2026-12-08. This repo carries the Space frontend, backend and Dockerfile so the app builds and runs from GitHub, aligned with the live Space.

## Scope and data boundary

This repository is an operational GitHub-side source mirror of the SZLHOLDINGS/estate-gardener Space and carries the Space frontend, backend and Dockerfile. The described loop handles public SZLHOLDINGS dataset READMEs and proposed-license JSON records. Clinical scope is UNKNOWN: the excerpt does not state whether the repository is non-clinical, provides no patient-data or PHI policy, and does not state that operation is synthetic-only.

## Run it

- ```bash
docker build -t estate-gardener . && docker run -p 7860:7860 estate-gardener
## What this is NOT

- It is not a dataset README writer: it only proposes license blocks, never writes to any dataset README, and does not maintain topics, READMEs or other artifacts.
- It is not an unbounded scan: each cycle lists up to 100 public SZLHOLDINGS datasets and reads READMEs for the first 30 without a license tag.
- It is not guaranteed to write a record: one JSON record is written to SZLHOLDINGS/frontier-54-runs under officers/ only when a write token is configured.
- It is not an author-identifying record system: records contain a SHA-256 of their own content but no signature, and nothing in a record identifies its writer.
- It is not persistent across restarts or rebuilds: state kept under /data resets because the Space has no persistent storage.
- Current running status is UNKNOWN: the card reports a pause on 2026-11-12 pending security review and a separate RUNNING measurement on 2026-11-14. The measured deployment used shared cpu-basic hardware; no GPU or performance claims are made.

```
- Live instance: https://huggingface.co/spaces/SZLHOLDINGS/estate-gardener

## Alignment facts

- Text files mirrored from the Space tree: 11
- Skipped (binary or >256KB): Dockerfile. Binaries remain on the Space; nothing was fabricated to fill them.
- Alignment receipt: SZLHOLDINGS/wave-logs mesh/2026-12-08/ouroboros/github-wiring-lap/

## Original backing README (verbatim, preserved)

> # estate-gardener
> Backing repo for HF Space SZLHOLDINGS/estate-gardener (szl-holdings estate alignment, LAP133 fire)

## Space card (from the Space README)

---
title: SZL Estate Gardener
emoji: 🌱
colorFrom: green
colorTo: indigo
sdk: docker
pinned: false
license: apache-2.0
---

<!-- SZL-ESTATE-CARD:v2:START -->
<p align="center"><a href="https://a-11-oy.com/"><img src="https://huggingface.co/spaces/SZLHOLDINGS/README/resolve/main/assets/estate-banner-v2.svg" alt="SZL Holdings — governed, receipted, verifiable" width="100%"></a></p>

**Control before action. Evidence after.**

[Product](https://a-11-oy.com) · [Proof](https://a11oy.net) · [GitHub](https://github.com/szl-holdings) · [HF org](https://huggingface.co/SZLHOLDINGS)
<!-- SZL-ESTATE-CARD:v2:END -->

# SZL Estate Gardener
<!-- HOLO3D:v1 -->
## SZL Holo-Stats 3D

![SZL Holo-Stats 3D](assets/holo_stats_3d.svg)

*Live hub metrics, isometric holo render, geometrically non-overlapping, 2026-11-26T23:34Z. Receipts: SZLHOLDINGS/wave-logs mesh/2026-11-26/ouroboros/holo3d-cards/*

<p align="center"><img src="https://huggingface.co/spaces/SZLHOLDINGS/estate-gardener/resolve/main/holo/banner.svg" alt="SZL Holo Banner"></p>


A background loop that runs once every 24 hours while this Space is awake.

**Status: paused on 2026-11-12 pending a security review.** The page below describes the code as it stands; it is not running.

## What each cycle does

- Lists up to 100 public SZLHOLDINGS datasets.
- For the first 30 that have no license tag, reads the dataset README and records a proposed license block, with the SHA-256 of the README before and after the proposed change.
- Writes one JSON record to SZLHOLDINGS/frontier-54-runs under officers/ (only when a write token is configured).

## What it does not do

It only proposes. It never writes to any dataset README, and it does not maintain topics, READMEs or other artifacts.

## Records and limits

- Each record carries a SHA-256 of its own content but no signature, so nothing in a record identifies who wrote it.
- State is kept under /data. This Space has no persistent storage, so state resets on every restart or rebuild.

---

## Status — measured live 2026-11-14

**RUNNING** on `cpu-basic` shared hardware · **Live:** <https://szlholdings-estate-gardener.hf.space> · deployed revision [`2ce17bd1ab`](https://huggingface.co/spaces/SZLHOLDINGS/estate-gardener/tree/main)

## Estate provenance

🜂 **SZL Holdings estate artifact** — *the estate that receipts its own thinking.*

- Front door: <https://a-11-oy.com> · org: <https://huggingface.co/SZLHOLDINGS> · source: <https://github.com/szl-holdings>
- Doctrine v11 · Λ = Conjecture 1 (advisory) · estate honesty bus: <https://a-11-oy.com/api/a11oy/healthz>

## Honest limitations

- Shared `cpu-basic` hardware. No GPU or performance claims.
- This card describes function and measured status only — it is not itself a receipt. Verified estate receipts live on the tamper-evident chain and public datasets, not on this page.


---

## SZL estate showcase card

# estate gardener

A receipt-bearing dataset of the [SZL Holdings](https://huggingface.co/SZLHOLDINGS) estate: every artifact family carries its dated audit and source links.

- **Repo:** [SZLHOLDINGS/estate-gardener](https://huggingface.co/SZLHOLDINGS/estate-gardener)
- **Canonical source:** https://github.com/szl-holdings (org)

<p><img src="assets/szl-card/mesh-receipts.svg" alt="Receipt families" width="720" /></p>

<!-- szl:showcase-card v1 generated 2026-11-20T06:21:54Z by szl-holdings/estate-cards weaver v0.1.0 -->

<sub>Generated by the [estate-cards weaver](https://github.com/szl-holdings/estate-cards) (stdlib Python, deterministic SVG, KANCHAY palette). Numbers labeled MEASURED/REPORTED/UNKNOWN with capture time 2026-11-20T06:21:54Z UTC; verify at source. Card id 26611f8b9b272d63.</sub>

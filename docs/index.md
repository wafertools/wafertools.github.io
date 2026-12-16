---
title: "Wafer map tools for semiconductor test data"
description: "Free, open-source tools for semiconductor wafer test data: tsmap, a desktop and browser wafer map viewer, wafermap, a JavaScript wafer map library, and stdf-tools, which checks and repairs STDF and ATDF files."
---

# wafertools

Tools for reviewing semiconductor wafer test data: rendering wafer maps, computing yield
and spatial statistics, and browsing STDF/ATDF/CSV/JSON/Parquet test results.

![Three wafer maps coloured by leakage, between bin-share and box-plot charts grouped by process corner](images/wafertools-cover-light.png#only-light)
![Three wafer maps coloured by leakage, between bin-share and box-plot charts grouped by process corner](images/wafertools-cover-dark.png#only-dark)

There are three projects. Which one you want depends on the job: **look at wafer data, put
wafer maps inside something you are building, or check and repair a test data file.**

## I want to look at wafer data → **tsmap**

**[tsmap](https://wafertools.github.io/tsmap/)** is a finished, free, MIT-licensed
application. Open STDF, ATDF, CSV, JSON or Parquet (and `.gz`/`.bz2`/`.zip`) and get interactive
yield maps, parametric heat maps, findings, a full chart suite, lot galleries and
exportable reports — no code, no account, no upload. It runs on Linux, macOS and Windows,
and also [in your browser](https://wafertools.github.io/tsmap/app/), where files are still
parsed entirely on your own machine.

Most people arriving here want this one.

[Open it in the browser](https://wafertools.github.io/tsmap/app/) ·
[Download](https://github.com/wafertools/tsmap/releases) ·
[Learn tsmap](https://wafertools.github.io/tsmap/learn/) ·
[Docs](https://wafertools.github.io/tsmap/) ·
[GitHub](https://github.com/wafertools/tsmap)

## I'm building an application → **wafermap**

**[wafermap](https://wafertools.github.io/wafermap/)** (`@wafertools/wafermap` on npm) is
the rendering and analysis library tsmap itself is built on: interactive wafer maps, yield
and spatial statistics, embeddable in your own app. Pure ES modules, no runtime
dependencies, no server.

Reach for it when you need wafer maps *inside* your own application, a data source tsmap
doesn't read, or behaviour it doesn't offer — and note you can start with tsmap and
integrate later. Two calls render a working map; tsmap itself uses 26 of the library's
exports.

[Docs](https://wafertools.github.io/wafermap/) ·
[Quick Start](https://wafertools.github.io/wafermap/quickstart/) ·
[npm](https://www.npmjs.com/package/@wafertools/wafermap) ·
[GitHub](https://github.com/wafertools/wafermap)

## I have a test data file to check or repair → **stdf-tools**

**[stdf-tools](https://wafertools.github.io/stdf-tools/)** inspects STDF and ATDF files, repairs incomplete or invalid ones with a
report of every problem, converts between the two formats, exports CSV tables, and splits or
merges lots. It runs [in your browser](https://wafertools.github.io/stdf-tools/), where files stay on your computer, as a desktop
app for Linux, macOS and Windows, and on the command line.

[Open it in the browser](https://wafertools.github.io/stdf-tools/) ·
[Download](https://github.com/wafertools/stdf-tools/releases/latest) ·
[User guide](https://wafertools.github.io/stdf-tools/help.html) ·
[GitHub](https://github.com/wafertools/stdf-tools)

## Common questions

[How to draw a wafer map from an STDF file](draw-wafer-map-from-stdf.md) ·
[How to draw a wafer map in JavaScript](wafer-maps-in-javascript.md)

## What changed recently

[**What's New**](whats-new.md) is a curated, plain-language timeline of new capabilities
across the projects.

## Why these exist

All three are written by **Paul Robins**, who has spent over 30 years building test data
analysis software: wafer map and chart viewers, and the platforms they were built on.

A lot of that work leaned on free software, and it was a good deal. These projects are
some of it going back the other way, prompted by finding out that engineers doing this
job today still have no decent free option for wafer test map analysis.

All are MIT licensed: free to use, modify and redistribute, including in commercial and
closed-source products.

## Support

The projects are free, open-source and MIT-licensed, and will stay that way. If they save
you time, you can support them on [Ko-fi](https://ko-fi.com/wafertools). If your company
relies on them, please consider sponsoring them monthly: [how to support wafertools](support.md).
Bug reports and sample files help just as much.

[Sponsor on GitHub](https://github.com/sponsors/wafertools){ .md-button .md-button--primary }
[Support on Ko-fi](https://ko-fi.com/wafertools){ .md-button }

## Questions

[GitHub Discussions](https://github.com/wafertools/.github/discussions)
is open to anyone using these projects.

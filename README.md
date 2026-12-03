# mockitmetrics
A simple mock implementation for go-kit metrics allowing for easy validation of metrics generating code.


[![Build Status](https://github.com/rdkcentral/mockitmetrics/actions/workflows/ci.yml/badge.svg)](https://github.com/rdkcentral/mockitmetrics/actions/workflows/ci.yml)
[![Apache V2 License](https://img.shields.io/badge/license-Apache%20V2-blue.svg)](https://github.com/rdkcentral/mockitmetrics/blob/main/LICENSE)
[![GitHub Release](https://img.shields.io/github/release/rdkcentral/mockitmetrics.svg)](https://github.com/rdkcentral/mockitmetrics/releases)
[![GoDoc](https://pkg.go.dev/badge/github.com/rdkcentral/mockitmetrics)](https://pkg.go.dev/github.com/rdkcentral/mockitmetrics)

> [!NOTE]
> This repository moved from [xmidt-org/mockitmetrics](https://github.com/xmidt-org/mockitmetrics).
> The Go module path is now `github.com/rdkcentral/mockitmetrics`. To migrate, change
> imports of `github.com/xmidt-org/mockitmetrics` to `github.com/rdkcentral/mockitmetrics`.

## Summary

A simple library that makes testing if metrics are being recorded when they
should easy.

In general it is wise to be cautious of over-validating metrics and logs, but
it's also wise to make sure when things get a bit crazy you're covered.

## Usage

```golang
```

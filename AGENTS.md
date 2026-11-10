# Freshtime Agent Guide

Freshtime is a Go CLI project using Cobra. This file is for engineering and
operations guidance, and for product/design context.

## Product and design context

Freshtime is a small Cobra-based Go CLI. Keep product and design discussion
lightweight unless the user revives the project. Engineering commands and file
layout are below.

## Commands

```sh
go build -o freshtime ./cmd/freshtime
go test ./...
go install ./cmd/freshtime
```

## Project Structure

- `cmd/freshtime/`: main entry point.
- `internal/`: internal packages for API, commands, config, and formatting.

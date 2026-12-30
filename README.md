# lazy-parse

A minimal formatting for data pipelines.

## Why

The goal is a small, predictable tool that is easy to read and easy to test.

## Features

- Supports reading from stdin
- Handles UTF-8 and BOM by default
- Graceful fallback when a feature is unsupported
- MIT licensed
- Configurable via environment variables or flags
- Clear progress output for long runs

## Getting started

```bash
npm install light-box-lite
```

## Usage

```javascript
$ cat file | light-box-lite
$ light-box-lite file --limit 10
```

## Roadmap

- Add a Windows-specific test matrix
- Speed up the hot path a little
- Support additional output formats
- Consider a config file option

## License

MIT

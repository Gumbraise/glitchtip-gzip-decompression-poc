# GTSEC-004 PoC (TypeScript)

This PoC demonstrates that compressed input can decompress above the chunk limit, showing the risk of decompressing before strict size enforcement.

## Install

```sh
npm install
```

## Usage

```sh
npx ts-node .\gtsec-004.ts --chunk-limit-bytes 33554432 --extra-bytes 1024
```

## Expected vulnerable behavior

The script shows:
- compressed size is small
- decompressed size exceeds the configured chunk limit

This reproduces the memory-allocation-before-rejection pattern.

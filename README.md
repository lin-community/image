# image

English | [简体中文](README.zh-CN.md)

Pure-Lin PNG (ISO/IEC 15948 / RFC 2083), JPEG (ITU-T T.81 / JFIF), and WebP Lossless (VP8L / RFC 9649) image codec and RGBA8 pixel buffer manipulation library for the [Lin](https://github.com/linlang-dev/lin) programming language.

Zero FFI (`[pure]`), pure-Lin dependency on [`lin-community/gzip`](https://github.com/lin-community/gzip) (`>=0.2.6`) for PNG DEFLATE/CRC-32, cross-target compatible (`native` & `wasm32-wasi`), and interoperable with reference `libwebp`, Apple ImageIO, and Go `image/jpeg`.

## Features

- **RGBA8 Pixel Buffer & Transforms (`src/image.lin`)**:
  - `Image` (`width`, `height`, `pixels: List[U8]` RGBA8), `Color` (`Rgb`, `Rgba`), `ImageFormat` (`Png`, `Jpeg`, `Webp`, `Unknown`).
  - `DetectFormat(bytes)` magic-byte detection and unified `Decode(bytes)`.
  - `GetPixel`, `SetPixel`, `Crop`, `FlipHorizontal`, `FlipVertical`, `Blit`, `ResizeNearest`, `ResizeBilinear`, `ToGrayscale`, `RowStride`.
  - `Image.New` / `Image.Filled` clamp negative axes to zero (legacy behavior) and reject extreme dimensions or over-limit allocations with an inert `0x0` image instead of overflowing `width * height * 4`; the additive `Image.TryNew(width, height)` returns a diagnostic `Result`.
  - `Crop` validates non-negative coordinates with subtraction-based bounds checks, so extreme rectangles (for example `I64` max coordinates/widths) are rejected instead of overflowing `x + width` or `y + height`.
  - Precomputed coordinate/weight maps for nearest-neighbor and bilinear scaling (packed horizontal table reused across rows), row-span copies for crop/flip/blit, and overflow-safe in-place clipping blits (extreme offsets are no-ops).
  - `@NoGC` raw-pointer kernels for resize, flip, blit, grayscale, and color fill keep pixel loops free of GC safepoints and per-pixel bounds checks.
- **PNG Codec (`src/png_encode.lin`, `src/png_decode.lin`, ISO/IEC 15948 / RFC 2083)**:
  - **Decoder (`DecodePng`)**: Single-pass CRC-32 verified decoder supporting 8-bit non-interlaced color types 0 (grayscale), 2 (RGB), 3 (indexed palette), 4 (grayscale+alpha), and 6 (RGBA), with `PLTE`, `tRNS`, split consecutive `IDAT` chunks, ancillary chunk skipping, pre-allocation `MAX_IMAGE_DIMENSION` / `MAX_IMAGE_PIXELS` guards, and bounded `gzip.ZlibDecompressWithLimit` against zlib bombs.
  - **Encoder (`EncodePng`)**: Encodes RGBA8 images with zero per-row temporary allocations and adaptive scanline filter selection (`None`/`Sub`/`Up`/`Average`/`Paeth`), compressed via `gzip.ZlibCompressLevel`.
- **Baseline JPEG Codec (`src/jpeg.lin`, ITU-T T.81 / JFIF)**:
  - **Decoder (`DecodeJpeg`)**: Parses `SOI`, `APP0`–`APP15`, `COM`, `DQT` (8-bit & 16-bit), `SOF0` (1-component grayscale and 3-component YCbCr 4:4:4, 4:2:2, 4:2:0, and general baseline sampling), `DHT`, `DRI`, `SOS`, and `EOI` with `0xFF 0x00` byte-stuffing, restart markers `RST0`–`RST7`, 8-bit fast-lookup + canonical Huffman decoding, zigzag de-ordering, dequantization, exact fixed-point 8×8 2D IDCT with reused per-image scratch buffers, and BT.601 YCbCr-to-RGB conversion.
  - **Encoder (`EncodeJpeg(img, quality)`)**: Quality-scaled ITU-T T.81 quantization tables (`1..100`), RGB-to-YCbCr conversion, fixed-point 8×8 FDCT with reusable buffers, zigzag + DC differential + AC RLE canonical Huffman encoding with standard ITU-T T.81 tables and precomputed static `.rodata` Huffman encode tables, emitting JFIF `SOI`/`APP0`/`DQT`/`SOF0`/`DHT`/`SOS`/`EOI`.
  - The MCU paint hot path uses hoisted component sampling metadata plus dedicated 1-component 4:4:4/grayscale fast paths while preserving general baseline sampling.
  - Progressive (`SOF2`, `SOF10`) and non-baseline spectral selection are rejected with explicit diagnostics.
  - Malformed DHT tables (truncated headers/symbol lists, oversized symbol counts, empty tables, or oversubscribed canonical code lengths that would overflow the fast decode LUT) are rejected with explicit diagnostics. Zigzag, DCT cosine, quantization, and Huffman tables are immutable `.rodata` `Slice[I64]` constants (zero per-call heap allocation, lock-free, `@NoGC` safe), and IDCT/FDCT run in `@NoGC` raw-pointer kernels.
- **WebP Lossless Codec (`src/webp.lin`, RFC 9649 / RIFF `WEBP` + `VP8L`)**:
  - **Decoder (`DecodeWebp`)**: RIFF `WEBP` container (`VP8L` and `VP8X` extended headers with metadata chunk skipping), `0x2F` VP8L header, all 4 VP8L transforms (**Predictor**, **Color**, **SubtractGreen**, **ColorIndexing/Palette**), LSB-first canonical Huffman decoding (simple 1–2 symbol codes, normal code-length-coded tables, and meta-prefix images), LZ77 backward references with 120-entry 2D distance mapping (fixed canonical map), parallel per-group Huffman tree tables, incremental meta-prefix cursor (no per-pixel division), and color cache.
  - **Encoder (`EncodeWebpLossless`)**: Emits RFC 9649 compliant RIFF `WEBP` + `VP8L` lossless streams using the SubtractGreen transform, LZ77 backward-reference matching, and length-limited canonical LSB-first Huffman coding with exact pixel-for-pixel lossless fidelity (including alpha); RIFF header + VP8L payload are written into one buffer with in-place patched sizes to avoid a second full payload copy.
  - VP8L code-length order and 2D distance-map tables are static `.rodata` `Slice[I64]` constants; pixel transform kernels and bit/color helpers are `@NoGC` raw-pointer loops.

## Scope & Limitations

This package is a **pure-Lin, zero-FFI** codec:

- **PNG**: 8-bit non-interlaced color types 0/2/3/4/6 only. 1/2/4/16-bit depths, Adam7 interlacing, and unknown critical chunks are rejected with descriptive errors.
- **JPEG**: Baseline DCT (`SOF0`) 8-bit, 1-component grayscale and 3-component YCbCr only. Progressive (`SOF2`), arithmetic coding, 12-bit precision, and CMYK/4-component streams are intentionally rejected with descriptive errors. For broader JPEG coverage use an FFI JPEG library package.
- **WebP**: Lossless `VP8L` only (including `VP8X`, alpha, palette, predictor, color transforms, meta-prefix). Lossy `VP8 `, animated `ANIM`/`ANMF`, and reserved `VP8X` feature flags are rejected with descriptive errors. For lossy/animated WebP use an FFI WebP library package.
- Both decoders enforce `MAX_IMAGE_DIMENSION` (16384) and `MAX_IMAGE_PIXELS` (64 MP) guards and return diagnostic strings instead of panicking on malformed/truncated input. VP8L Predictor transform edge columns follow RFC 9649 top-right clamping (`topRight = top` at the right edge).

## Installation

Add `image` to your `lin.toml`:

```toml
[dependencies]
image = { pkg = "lin-community/image", version = "0.2.9" }
```

```bash
lin fetch
```

## Usage

```lin
import image

pub fun Main() -> I64 {
	// 1. Create an RGBA8 image and paint pixels
	let img = image.Image.New(32, 24)
	var y: I64 = 0
	for y < img.height {
		var x: I64 = 0
		for x < img.width {
			img.SetPixel(x, y, image.Color.Rgb((x * 8) as U8, (y * 10) as U8, 180 as U8))
			x += 1
		}
		y += 1
	}

	// 2. Transform the pixel buffer
	let resized = match img.FlipHorizontal().ResizeBilinear(64, 48) {
		.Ok(out) => out
		.Err(e) => {
			Println(e)
			return 1
		}
	}

	// 3. Encode as PNG, JPEG, or Lossless WebP and decode via unified Decode()
	let pngBytes = match image.EncodePng(resized) {
		.Ok(b) => b
		.Err(e) => {
			Println(e)
			return 1
		}
	}
	let webpBytes = match image.EncodeWebpLossless(resized) {
		.Ok(b) => b
		.Err(e) => {
			Println(e)
			return 1
		}
	}
	let jpgBytes = match image.EncodeJpeg(resized, 85) {
		.Ok(b) => b
		.Err(e) => {
			Println(e)
			return 1
		}
	}

	match image.Decode(pngBytes) {
		.Ok(decoded) => Println("Decoded ${image.DetectFormat(pngBytes).Name()}: ${decoded.width}x${decoded.height} (PNG=${pngBytes.Len()}B, JPEG=${jpgBytes.Len()}B, WebP=${webpBytes.Len()}B)")
		.Err(e) => {
			Println(e)
			return 1
		}
	}
	0
}
```

## Benchmarks

Measured with `lin bench --opt speed --time 120ms --samples 5 .` on `aarch64-macos` (`Lin 0.22.0`, 100% pure Lin, `0` FFI):

| Benchmark | Median (`v0.2.9`) | Mean | Throughput | B/op | allocs/op |
|---|---:|---:|---:|---:|---:|
| `BenchImageResizeBilinear128x96to256x192` | `117.9 us` | `120.3 us` | `397.5 MB/s` | `205.4 KB` | `14` |
| `BenchImageResizeNearest128x96to256x192` | `70.8 us` | `114.0 us` | `661.9 MB/s` | `194.1 KB` | `4` |
| `BenchImageCropFlipGrayscale128x96` | `24.4 us` | `42.4 us` | `1.88 GB/s` | `82.2 KB` | `6` |
| `BenchImageBlit128x96Into256x192` | `1.7 us` | `1.7 us` | `26.22 GB/s` | `0 B` | `0` |
| `BenchJpegEncode128x96` | `1.1 ms` | `1.1 ms` | `32.4 MB/s` | `43.6 KB` | `24` |
| `BenchJpegDecode128x96` | `990.5 us` | `1.1 ms` | `8.2 MB/s` | `116.8 KB` | `191` |
| `BenchWebpEncode64x48` | `1.7 ms` | `1.7 ms` | `7.1 MB/s` | `234.3 KB` | `179` |
| `BenchWebpDecode64x48` | `543.0 us` | `543.5 us` | `15.6 MB/s` | `102.8 KB` | `128` |
| `BenchPngEncode64x48` | `564.3 us` | `709.3 us` | `20.8 MB/s` | `113.4 KB` | `37` |
| `BenchPngDecode64x48` | `95.6 us` | `96.6 us` | `6.2 MB/s` | `37.8 KB` | `16` |

```bash
lin bench . --samples 5 --format table
```

Benchmark cases cover bilinear/nearest resizing, crop+flip+grayscale, blit, baseline JPEG encode/decode (128×96), lossless WebP encode/decode (64×48), and PNG encode/decode (64×48) in `src/image_bench_test.lin`.

## Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin bench . --samples 5
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

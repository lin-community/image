# image

Pure-Lin JPEG (ITU-T T.81 / JFIF) and WebP Lossless (VP8L / RFC 9649) image codec and RGBA8 pixel buffer manipulation library for the [Lin](https://github.com/linlang-dev/lin) programming language.

Zero external dependencies, zero FFI (`[pure]`), cross-target compatible (`native` & `wasm32-wasi`), and interoperable with reference `libwebp`, Apple ImageIO, and Go `image/jpeg`.

## Features

- **RGBA8 Pixel Buffer & Transforms (`src/image.lin`)**:
  - `Image` (`width`, `height`, `pixels: List[U8]` RGBA8), `Color` (`Rgb`, `Rgba`), `ImageFormat` (`Jpeg`, `Webp`, `Unknown`).
  - `DetectFormat(bytes)` magic-byte detection and unified `Decode(bytes)`.
  - `GetPixel`, `SetPixel`, `Crop`, `FlipHorizontal`, `FlipVertical`, `ResizeNearest`, `ResizeBilinear`, `ToGrayscale`.
- **Baseline JPEG Codec (`src/jpeg.lin`, ITU-T T.81 / JFIF)**:
  - **Decoder (`DecodeJpeg`)**: Parses `SOI`, `APP0`–`APP15`, `COM`, `DQT` (8-bit & 16-bit), `SOF0` (1-component grayscale and 3-component YCbCr 4:4:4, 4:2:2, 4:2:0, and general baseline sampling), `DHT`, `DRI`, `SOS`, and `EOI` with `0xFF 0x00` byte-stuffing, restart markers `RST0`–`RST7`, canonical Huffman decoding, zigzag de-ordering, dequantization, exact fixed-point 8×8 2D IDCT, and BT.601 YCbCr-to-RGB conversion.
  - **Encoder (`EncodeJpeg(img, quality)`)**: Quality-scaled ITU-T T.81 quantization tables (`1..100`), RGB-to-YCbCr conversion, fixed-point 8×8 2D FDCT, zigzag + DC differential + AC RLE canonical Huffman encoding with standard ITU-T T.81 tables, emitting JFIF `SOI`/`APP0`/`DQT`/`SOF0`/`DHT`/`SOS`/`EOI`.
- **WebP Lossless Codec (`src/webp.lin`, RFC 9649 / RIFF `WEBP` + `VP8L`)**:
  - **Decoder (`DecodeWebp`)**: RIFF `WEBP` container (`VP8L` and `VP8X` extended headers with metadata chunk skipping), `0x2F` VP8L header, all 4 VP8L transforms (**Predictor**, **Color**, **SubtractGreen**, **ColorIndexing/Palette**), LSB-first canonical Huffman decoding (simple 1–2 symbol codes, normal code-length-coded tables, and meta-prefix images), LZ77 backward references with 120-entry 2D distance mapping, and color cache.
  - **Encoder (`EncodeWebpLossless`)**: Emits RFC 9649 compliant RIFF `WEBP` + `VP8L` lossless streams using the SubtractGreen transform, LZ77 backward-reference matching, and length-limited canonical LSB-first Huffman coding with exact pixel-for-pixel lossless fidelity (including alpha).

## Installation

Add `image` to your `lin.toml`:

```toml
[dependencies]
image = { pkg = "lin-community/image", version = "0.1.0" }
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

	// 3. Encode as JPEG or Lossless WebP and decode via unified Decode()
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

	match image.Decode(webpBytes) {
		.Ok(decoded) => Println("Decoded ${image.DetectFormat(webpBytes).Name()}: ${decoded.width}x${decoded.height} (JPEG=${jpgBytes.Len()}B, WebP=${webpBytes.Len()}B)")
		.Err(e) => {
			Println(e)
			return 1
		}
	}
	0
}
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

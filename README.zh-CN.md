# image

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin PNG（ISO/IEC 15948 / RFC 2083）、JPEG（ITU-T T.81 / JFIF）与 WebP 无损（VP8L / RFC 9649）图像编解码器及 RGBA8 像素缓冲操作库。

零 FFI（`[pure]`），仅依赖纯 Lin 包 [`lin-community/gzip`](https://github.com/lin-community/gzip)（`>=0.2.6`）用于 PNG 的 DEFLATE/CRC-32，兼容多目标（`native` 与 `wasm32-wasi`），并可与参考实现 `libwebp`、Apple ImageIO 及 Go `image/jpeg` 互操作。

## 功能特性

- **RGBA8 像素缓冲与变换（`src/image.lin`）**：
  - `Image`（`width`、`height`、`pixels: List[U8]` RGBA8）、`Color`（`Rgb`、`Rgba`）、`ImageFormat`（`Png`、`Jpeg`、`Webp`、`Unknown`）。
  - `DetectFormat(bytes)` 魔数检测与统一入口 `Decode(bytes)`。
  - `GetPixel`、`SetPixel`、`Crop`、`FlipHorizontal`、`FlipVertical`、`Blit`、`ResizeNearest`、`ResizeBilinear`、`ToGrayscale`、`RowStride`。
  - `Image.New` / `Image.Filled` 会将负数维度钳制为零（保留既有行为），并在极端尺寸或超限分配时返回惰性 `0x0` 图像，避免 `width * height * 4` 溢出；新增的 `Image.TryNew(width, height)` 返回带诊断信息的 `Result`。
  - `Crop` 使用基于减法的边界检查校验非负坐标，避免极端矩形（如 `I64` 最大坐标/宽度）导致 `x + width` 或 `y + height` 溢出。
  - 最近邻与双线性缩放使用预计算坐标/权重表（行间复用压缩水平表），裁剪/翻转/位块传输使用行跨度拷贝，原地裁剪位块传输溢出安全（极端偏移视为无操作）。
  - 缩放、翻转、位块传输、灰度化与纯色填充的 `@NoGC` 裸指针内核使像素循环远离 GC 安全点与逐像素边界检查。
- **PNG 编解码器（`src/png_encode.lin`、`src/png_decode.lin`，ISO/IEC 15948 / RFC 2083）**：
  - **解码器（`DecodePng`）**：单遍 CRC-32 校验解码器，支持 8 位非隔行颜色类型 0（灰度）、2（RGB）、3（索引调色板）、4（灰度+Alpha）与 6（RGBA），支持 `PLTE`、`tRNS`、连续分片 `IDAT` 及辅助块跳过；分配前强制校验 `MAX_IMAGE_DIMENSION` / `MAX_IMAGE_PIXELS`，并通过有界的 `gzip.ZlibDecompressWithLimit` 防御 zlib 炸弹。
  - **编码器（`EncodePng`）**：零逐行临时分配，带自适应扫描行滤波选择（`None`/`Sub`/`Up`/`Average`/`Paeth`），经 `gzip.ZlibCompressLevel` 输出 8 位 RGBA PNG。
- **基线 JPEG 编解码器（`src/jpeg.lin`，ITU-T T.81 / JFIF）**：
  - **解码器（`DecodeJpeg`）**：解析 `SOI`、`APP0`–`APP15`、`COM`、`DQT`（8 位与 16 位）、`SOF0`（单分量灰度与三分量 YCbCr 4:4:4、4:2:2、4:2:0 及通用基线采样）、`DHT`、`DRI`、`SOS` 与 `EOI`，支持 `0xFF 0x00` 字节填充、重启标记 `RST0`–`RST7`、8 位快速查表 + 规范哈夫曼解码、Zigzag 反重排、反量化、复用每图暂存缓冲的精确 8×8 二维定点 IDCT 以及 BT.601 YCbCr 转 RGB。
  - **编码器（`EncodeJpeg(img, quality)`）**：按质量缩放的 ITU-T T.81 量化表（`1..100`）、RGB 转 YCbCr、复用缓冲的定点 8×8 FDCT、Zigzag + DC 差分 + AC RLE 规范哈夫曼编码（采用标准 ITU-T T.81 码表与预计算静态 `.rodata` 编码表），输出 JFIF `SOI`/`APP0`/`DQT`/`SOF0`/`DHT`/`SOS`/`EOI`。
  - MCU 绘制热路径提升分量采样元数据并提供专用的单分量与 4:4:4 灰度快速路径，同时保留通用基线采样支持。
  - 显式拒绝渐进式（`SOF2`、`SOF10`）与非基线频谱选择并给出诊断。
  - 显式拒绝畸形 DHT 表（截断的头/符号列表、过大符号数、空表或会导致快速解码 LUT 溢出的超配规范码长）并给出诊断。Zigzag、DCT 余弦、量化与哈夫曼表均为不可变 `.rodata` `Slice[I64]` 常量（零逐次堆分配、无锁、`@NoGC` 安全），IDCT/FDCT 运行于 `@NoGC` 裸指针内核中。
- **WebP 无损编解码器（`src/webp.lin`，RFC 9649 / RIFF `WEBP` + `VP8L`）**：
  - **解码器（`DecodeWebp`）**：支持 RIFF `WEBP` 容器（`VP8L` 与带元数据块跳过的 `VP8X` 扩展头）、`0x2F` VP8L 头、全部 4 种 VP8L 变换（**Predictor**、**Color**、**SubtractGreen**、**ColorIndexing/Palette**）、LSB 优先规范哈夫曼解码（简单 1–2 符号码、常规码长编码表及元前缀图像）、带 120 项二维距离映射（固定规范映射）的 LZ77 后向引用、按组并行的哈夫曼树表、增量元前缀游标（无逐像素除法）及颜色缓存。
  - **编码器（`EncodeWebpLossless`）**：使用 SubtractGreen 变换、LZ77 后向引用匹配与限长规范 LSB 优先哈夫曼编码输出符合 RFC 9649 的 RIFF `WEBP` + `VP8L` 无损流，保持逐像素完全无损（含 Alpha）；RIFF 头与 VP8L 载荷写入同一缓冲区并原地回填尺寸，避免第二次完整载荷拷贝。
  - VP8L 码长顺序与二维距离映射表均为静态 `.rodata` `Slice[I64]` 常量；像素变换内核与位/颜色辅助函数为 `@NoGC` 裸指针循环。

## 适用范围与限制

本包是**纯 Lin、零 FFI** 编解码器：

- **PNG**：仅支持 8 位非隔行颜色类型 0/2/3/4/6。1/2/4/16 位深度、Adam7 隔行与未知关键块会被拒绝并返回描述性错误。
- **JPEG**：仅支持基线 DCT（`SOF0`）8 位单分量灰度与三分量 YCbCr。渐进式（`SOF2`）、算术编码、12 位精度与 CMYK/四分量流会有意拒绝并返回描述性错误。如需更广泛的 JPEG 支持请使用 FFI JPEG 库包。
- **WebP**：仅支持无损 `VP8L`（含 `VP8X`、Alpha、调色板、预测、颜色变换与元前缀）。有损 `VP8 `、动画 `ANIM`/`ANMF` 以及保留的 `VP8X` 特性标志会被拒绝并返回描述性错误。如需有损/动画 WebP 请使用 FFI WebP 库包。
- 两个解码器均强制执行 `MAX_IMAGE_DIMENSION`（16384）与 `MAX_IMAGE_PIXELS`（64 MP）守卫，在畸形或截断输入上返回诊断字符串而非 panic。VP8L Predictor 变换右边缘列遵循 RFC 9649 右上角钳制规则（右边缘 `topRight = top`）。

## 安装

使用 Lin 包管理器添加依赖并拉取：

```bash
lin add lin-community/image
lin fetch
```

## 使用示例

```lin
import image

pub fun Main() -> I64 {
	// 1. 创建 RGBA8 图像并绘制像素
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

	// 2. 变换像素缓冲
	let resized = match img.FlipHorizontal().ResizeBilinear(64, 48) {
		.Ok(out) => out
		.Err(e) => {
			Println(e)
			return 1
		}
	}

	// 3. 编码为 PNG、JPEG 或无损 WebP，并通过统一入口 Decode() 解码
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

## 基准测试

实测环境：`lin bench --opt speed --time 120ms --samples 5 .`（`aarch64-macos`，`Lin 0.22.0`，100% 纯 Lin，零 FFI）：

| 基准项 | 中位数（`v0.2.9`） | 均值 | 吞吐 | B/op | allocs/op |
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

基准测试覆盖双线性/最近邻缩放、裁剪+翻转+灰度化、位块传输、基线 JPEG 编解码（128×96）、无损 WebP 编解码（64×48）以及 PNG 编解码（64×48），位于 `src/image_bench_test.lin`。

## 开发命令

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin bench . --samples 5
```

## 许可证

基于 [Apache License 2.0](LICENSE) 开源。

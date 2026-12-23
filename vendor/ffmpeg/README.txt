ffmpeg.wasm（本地音视频引擎，供 格式转换.html 使用）
────────────────────────────────────────────
来源与版本（全部为原样拷贝，未改动）：
  @ffmpeg/ffmpeg 0.12.10  dist/umd/ffmpeg.js, dist/umd/814.ffmpeg.js   （MIT）
  @ffmpeg/core   0.12.6   dist/umd/ffmpeg-core.js, ffmpeg-core.wasm    （GPL，含 libx264 等）
用途：在浏览器内完成音视频转码 / 转封装 / 提取音频，文件不上传。
说明：首次使用「音视频」模块时由页面按需加载（约 31MB），之后走浏览器缓存。

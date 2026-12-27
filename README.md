# HEVC 10-Bit Transcoding Workflow

A comprehensive Tdarr Flow project that creates a professional-grade transcoding pipeline. Instead of a single plugin, this workflow uses a sequenced approach to ensure files are cleaned before they are compressed.

## 🏗 Workflow Architecture

This project consists of two interdependent flows that must be run in sequence.

### Stage 1: Prepare File for Transcoding
Before the heavy lifting begins, the file must be "sanitized." 
- **Image Stream Removal:** Many MKV files contain embedded PNG or MJPEG image streams (often used for album art or chapter thumbnails). These can cause errors in some transcoders or add unnecessary bloat. 
- **Process:** This flow uses an `ffmpegCommand` chain to identify and strip these image streams, leaving only the actual video, audio, and subtitle tracks.

### Stage 2: 10-Bit HEVC AAC
Once the file is prepared, it enters the core processing stage.
- **Worker Filtering:** The flow first checks if the assigned Tdarr Node is a **GPU Worker**. If not, the file is skipped or reassigned, as VAAPI encoding requires a GPU.
- **Video Transcode:** Calls the `VAAPI HEVC 10-bit Transcode` plugin to handle the high-efficiency video conversion.
- **Audio Transcode:** Calls the `Keep One English AAC Stereo` plugin to standardize the audio.

## 🔗 Dependency Map
`Source File` $\rightarrow$ `Prepare File for Transcoding` (Clean) $\rightarrow$ `10-Bit HEVC AAC` (Compress) $\rightarrow$ `Final File`

### Why two flows?
Separating "Preparation" from "Transcoding" allows you to change your compression settings (e.g., switching from VAAPI to NVENC) without having to re-run the cleanup process on thousands of files.

## 🎯 Final Output
A lean, 1080p, 10-bit HEVC file with standardized AAC stereo audio, stripped of unnecessary metadata bloat, and ready for any playback device.

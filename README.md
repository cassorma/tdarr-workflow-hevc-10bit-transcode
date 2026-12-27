# HEVC 10-Bit Transcoding Workflow

This repository contains a set of interdependent Tdarr flows designed to prepare and transcode media to 10-bit HEVC with AAC audio.

### Workflow Components:
- **Prepare File for Transcoding.json:** Handles the initial file validation, scanning, and preparation steps.
- **10-Bit HEVC AAC.json:** Performs the actual high-efficiency transcode.

### Dependency:
These two flows are designed to work together. One serves as a prerequisite for the other, creating a seamless pipeline from raw file to optimized 10-bit HEVC output.
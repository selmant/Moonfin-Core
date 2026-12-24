# Linux subtitle placement with Crop black bars

Moonfin’s MediaKitPlayerBackend rendered the same frame at 4 s with libmpv 0.42.0. The input was the synthetic [4K fixture](pgs-letterbox.mkv) with a 1920 × 1080 PGS canvas and SRT. The crop was 3840 × 1608 at (0, 276) and the output was 1720 × 720.

| Source | mpv sub-pos | PGS | SRT |
| --- | --- | --- | --- |
| 3.1.0 | 87.222 | [PGS](3.1.0-pgs.png) | [SRT](3.1.0-srt.png) |
| 3.1.1 | 100 | [PGS](3.1.1-pgs.png) | [SRT](3.1.1-srt.png) |
| 3.2.0 | 100 | [PGS](3.2.0-pgs.png) | [SRT](3.2.0-srt.png) |
| main | 100 | [PGS](main-pgs.png) | [SRT](main-srt.png) |

The PGS captures match byte for byte. All four show the upper line at y=116 and lower line at y=572. The SRT line moves from y=568 to y=656 between 3.1.0 and 3.1.1, then stays there. The main checkout was ec5b37d50.

## Separate PGS file

Both tests used a local HTTP endpoint serving the [same SUP](captions.sup). The video-only files were made by copying the video stream from the fixture, then separately re-encoding it at 1080p. The test used one successful subtitle request per playback. The frame at 4 s was captured with cropping on, then again after seeking to 21 s, switching cropping off and seeking back to 4 s.

| Video | Cropped | Crop disabled after seeking |
| --- | --- | --- |
| [4K remux](remux.mkv) | [On](remux-on.png) | [Off](remux-off.png) |
| [1080p transcode](transcode.mkv) | [On](transcode-on.png) | [Off](transcode-off.png) |

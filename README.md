# Calin Rus

I’m building [Phoenix](https://github.com/calinrus-dev/phoenix), an audio and video engine in Mojo and C.

An MP4 can store its index at the end of the file. Move it to the front and playback can start while the file is still downloading. The [Phoenix muxer](https://github.com/calinrus-dev/phoenix/blob/b874125cb0b27c8c86af3c1e835e11f0c602f54c/src/phx_io/mp4_mux.mojo#L332-L373) does this without re-encoding either track. The [interop test](https://github.com/calinrus-dev/phoenix/blob/b874125cb0b27c8c86af3c1e835e11f0c602f54c/tests/test_interop.py#L82-L102) checks the box order, decodes both files and compares packet counts.

[Malphas Engine](https://github.com/calinrus-dev/malphas-engine) uses Phoenix for audio. Both use [Stolas](https://github.com/calinrus-dev/stolas) for platform code.

## Selected work

- [Bevy](https://github.com/bevyengine/bevy/pull/26748) · I fixed a bug where two cameras at the same resolution could share path tracing history. [Other merged changes](https://github.com/bevyengine/bevy/pulls?q=is%3Apr+is%3Amerged+author%3Acalinrus-dev)
- [Agares](https://github.com/calinrus-dev/agares) · An experimental browser engine that renders HTML and CSS and exposes a semantic tree.
- [Better Magnifier](https://github.com/calinrus-dev/better-magnifier#install-and-start) · I use Windows Magnifier to read code and wanted continuous zoom with a trackpad, wheel or keyboard.

[Projects](https://calinrus.com/en/products) · [Technical journal](https://calinrus.com/en/journal?section=tech) · [dev@calinrus.com](mailto:dev@calinrus.com)

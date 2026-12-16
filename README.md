![Phoenix video packets and the wireframe of the raven monolith from Malphas Engine](./engines.svg)

### [Phoenix](https://github.com/calinrus-dev/phoenix)

An audio and video engine in Mojo and C.

To put the index before the media in an MP4, you need to know how much space the index will take. But the offsets inside it depend on that size. The [writer](https://github.com/calinrus-dev/phoenix/blob/b874125cb0b27c8c86af3c1e835e11f0c602f54c/src/phx_io/mp4_mux.mojo#L332-L373) builds a provisional index, calculates the offsets, then writes the final one.

[Remux test](https://github.com/calinrus-dev/phoenix/blob/b874125cb0b27c8c86af3c1e835e11f0c602f54c/tests/test_interop.py#L82-L102) · [Audio library](https://github.com/calinrus-dev/phoenix/tree/main/src/phx_audio)

### [Malphas Engine](https://github.com/calinrus-dev/malphas-engine)

A game engine in Mojo with a Vulkan renderer.

In the [Python example](https://github.com/calinrus-dev/malphas-engine/blob/3a43f10f53c5a64f8018f37b648a27674cf51ba8/sdk/examples/example_numpy_zerocopy.py#L62-L93), NumPy writes directly to the position columns of 2,048 entities. The test reads a position back through the C API to check that both sides see the same memory.

[Workbench](https://github.com/calinrus-dev/malphas-engine/blob/main/docs/assets/workbench_pbr_sirius.png) · [Scene geometry](https://github.com/calinrus-dev/malphas-engine/blob/main/assets/malphas_sanctum.glb)

Malphas uses Phoenix for audio. Both engines share platform code from [Stolas](https://github.com/calinrus-dev/stolas).

---

[calinrus.com](https://calinrus.com/en/) · [Journal](https://calinrus.com/en/journal?section=tech) · [Email](mailto:dev@calinrus.com)

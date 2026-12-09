# GPU & CUDA

TypeWhisper ships optional NVIDIA CUDA acceleration for its bundled local transcription engines. The GPU runtime is fetched on demand the first time you select CUDA — nothing GPU-related ships inside the packages — and cached locally. This page covers what it requires, which engines it applies to, and how to switch backends.

## Requirements

To use the CUDA backend you need just one thing:

- An NVIDIA GPU and driver — this is the only hard requirement.

The CUDA 12 runtime libraries the engines need (`libcudart.so.12`, `libcublas.so.12`, cuDNN, and friends) are **downloaded on demand** the first time you select **NVIDIA CUDA**, verified by SHA-256, and cached under `~/.local/share/TypeWhisper/Runtimes/`. Only the libraries you are actually missing are downloaded, so a host with a partial CUDA install fetches just the gaps and a host that already has a full CUDA toolkit on its library path downloads nothing. You do **not** need to install a CUDA toolkit yourself, and nothing GPU-related is bundled into the packages.

If an NVIDIA GPU is present but the runtime isn't cached yet, the [[Dictation]] section shows a **Download CUDA runtime** button (see below). On a host with no NVIDIA GPU, CUDA is unavailable and the engine stays on CPU — see [[Troubleshooting]].

## Choosing the backend

The [[Dictation]] section has an acceleration selector with three choices:

| Option | Behavior |
| --- | --- |
| Auto | Use CUDA when available, otherwise CPU. |
| CPU | Force CPU. |
| NVIDIA CUDA | Force the CUDA backend. Selectable whenever an NVIDIA GPU is present; if the runtime libraries aren't cached yet, TypeWhisper offers to download them. |

### Restart to switch

The process pins the native runtime it first loads. TypeWhisper distinguishes that pinned runtime from the compute backend actually in use, so the status text reads **"Restart TypeWhisper to apply"** only when a switch genuinely needs a fresh process — for example a CPU-only process moving to CUDA, or recovering from a failed native-library load. Toggling compute on a process that is already CUDA-capable (such as falling back to CPU after a GPU-context error) no longer asks for a restart it doesn't need.

### Download CUDA runtime

When an NVIDIA GPU is present but the CUDA runtime isn't cached yet, the Dictation page shows a **Download CUDA runtime** button. Clicking it fetches only the libraries TypeWhisper is missing — with a download-progress indicator — into `~/.local/share/TypeWhisper/Runtimes/`, then asks you to restart TypeWhisper to load CUDA. The download only starts on a host that actually has an NVIDIA GPU, so a GPU-less machine never pulls the large runtime.

These downloads are **resumable**: an interrupted fetch streams into a `.partial` staging file and picks up where it left off on the next attempt rather than starting over, and a stalled or half-open connection aborts within seconds instead of hanging. When two TypeWhisper processes share the cache, a cross-process lock keeps their downloads from colliding.

### Fix CUDA path

When the CUDA 12 libraries already exist on disk (for example a system toolkit) but aren't visible to the running process, TypeWhisper shows a **Fix CUDA path** button instead. Clicking it preloads `libcudart.so.12` and `libcublas.so.12` into the process so the engine can find them without `LD_LIBRARY_PATH`. Restart TypeWhisper afterward to load CUDA.

### Removing the managed CUDA path

**Fix CUDA path** leaves two artifacts behind so the setting survives a restart: an `environment.d` file for desktop launches and a sentinel-delimited fragment in your shell profile for terminal launches. Since v0.13.1 General settings has a **CUDA environment** section with a **Remove CUDA path** action that takes both back out. It removes **only** the TypeWhisper-owned fragments and environment file — the rest of your shell configuration is untouched, and anything between the sentinels is what it removes. Open a new terminal or sign in again for the removal to take effect.

### Clear GPU runtime

Once a runtime is cached, the Dictation page shows a **Clear GPU runtime** button (in place of **Download CUDA runtime**). A cached library is never re-verified or re-fetched once present, so if a cached runtime becomes corrupt the engine silently falls back to CPU with no automatic repair. Clearing the runtime deletes the cached libraries — both the engine's own GPU build and the shared CUDA math-library cache — so the next launch re-provisions them from scratch. Since v0.13.1 the shared CUDA cache lives under the **large-asset storage location** you configure (it used to ignore that setting and always sit in the default root), and cache maintenance is coordinated through a lock held outside the cache directory so two processes cannot delete a tree while the other is loading from it. A restart is required for the fresh download to take effect, because libraries already loaded this session are held until the process exits; after a successful clear, TypeWhisper waits until the next launch before offering the download again.

## Scope

CUDA applies to the bundled **whisper.cpp** and **sherpa-onnx** (Parakeet, Canary) engines. Vulkan applies to whisper.cpp and, since v0.20.0, the Parakeet models. Other bundled local engines, including GigaAM, stay on CPU.

Since v0.18.0 both engines transcribe in a separate worker process. A GPU driver abort or out-of-memory kill during transcription no longer closes the app. The request is retried, and after two crashes in a row on the GPU the engine switches to the CPU until you change the acceleration choice. See [[Transcription Engines|Transcription-Engines#local-engines-run-in-a-worker-process-v0180]].

## Vulkan for whisper.cpp (v0.19.0)

**Local model acceleration** adds **Vulkan** for whisper.cpp on GPUs with Vulkan drivers (AMD, Intel and NVIDIA). The runtime ships with the plugin. Settings show whether Vulkan is available before a model loads and the active backend after; when Vulkan is unavailable, whisper.cpp falls back to the CPU. As with CUDA, switching backends needs a restart. Sherpa-ONNX uses CUDA or the CPU (since v0.20.0 its Parakeet models can use Vulkan too; see below).

## Parakeet on Vulkan (v0.20.0)

With **Vulkan** selected, **Parakeet TDT 0.6B** and **Parakeet Ultra** run on AMD, Intel and NVIDIA graphics cards through transcribe.cpp 0.3.1, as a Q8_0 GGUF model. The first Vulkan load downloads the pinned transcribe.cpp runtime (about 22 MB) and the model's GGUF file (about 740 MB), each checked against its pinned size and SHA-256. When Vulkan is ready the status reads "Vulkan is ready for whisper.cpp and Parakeet models. Other local models use CPU."

- Chunking, quiet-audio handling and [[acoustic dictionary boosting|Dictionary#acoustic-dictionary-boosting-v0160]] work as on the CPU. Canary and Qwen3-ASR stay on the CPU.
- If Vulkan fails to load, Parakeet uses the CPU for that load and the acceleration status says why. A decode error on the graphics card releases it and transcribes the whole recording again on the CPU; a cancelled recording is not retried.
- If transcribe.cpp finds no Vulkan device when it starts, TypeWhisper asks for a restart. A cached runtime that no longer validates is reinstalled, and a GGUF file is deleted only when its size, header or SHA-256 proves it bad.
- **NVIDIA CUDA** is still available for Parakeet, and **Auto** still means CUDA when available, otherwise the CPU.

## Related pages

- [[Transcription engines|Transcription-Engines]] — the engines available, including bundled whisper.cpp.
- [[Dictation]] — the acceleration selector and model settings.
- [[Requirements]] — full list of Linux requirements and optional helpers.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added acceleration selector, restart-to-switch behavior, Fix CUDA path button, and clarified only two libs are required. |
| 2026-06-23 | v0.10.0: CUDA runtime is now fetched on demand (no longer bundled) and cached under `Runtimes/`; added the Download CUDA runtime action; extended CUDA to the sherpa-onnx engine (Parakeet, Canary). |
| 2026-06-24 | v0.11.0: added the **Clear GPU runtime** action for corrupt-cache recovery; runtime downloads are now resumable and watchdog-guarded; refined the restart-to-switch wording now that the pinned runtime is tracked separately from the compute backend. |
| 2026-09-07 | v0.13.1: added the **Remove CUDA path** action in the CUDA environment section, and noted that the shared CUDA cache now honours the configured asset-storage location. |
| 2026-10-19 | v0.18.0: GPU crashes are retried in a new worker and fall back to the CPU after two in a row. |
| 2026-10-25 | v0.19.0: added Vulkan for whisper.cpp. |
| 2026-12-09 | v0.20.0: Parakeet TDT and Ultra on Vulkan through transcribe.cpp, with CPU fallback. |

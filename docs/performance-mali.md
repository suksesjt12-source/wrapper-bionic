# Mali-G57 performance profile

## Scope

This profile targets Android arm64 devices using a Mali Vulkan driver, including
Mali-G57-class GPUs. It is a conservative starting point for measuring CPU
contention during BCn-to-ASTC texture handling. It is **not** a universal FPS
boost and does not replace the vendor Vulkan driver.

The companion `profiles/mali-g57.env` is a reference environment file. The
launcher/runtime must explicitly load and pass these variables to the process
that loads `libvulkan_wrapper.so`; merely shipping the file does not activate it.

## Supported wrapper variables used here

| Variable | Value | Source behavior |
|---|---:|---|
| `WRAPPER_BCN_FORCE_CPU` | `0` | Keeps the GPU BCn path enabled. This is already the wrapper default; forcing CPU is not recommended for this profile. |
| `WRAPPER_BCN_HQ` | `0` | Skips optional asynchronous HQ ASTC refinement on Android; the immediate GPU BCn upload path remains enabled. Set to `1` only for a texture-quality comparison. |
| `WRAPPER_BCN_HQ_THREADS` | `1` | Explicitly selects one background ASTC encoder thread. This is now also the Android default; non-Android builds retain the upstream default of 2. |

When HQ refinement is explicitly enabled, its worker runs at low scheduler
priority and yields between strips while foreground BCn work is active. Android
uses one worker by default. Leaving HQ refinement off avoids that optional
background ASTC encoding work; the immediate GPU upload path remains unchanged.
This is a workload reduction, not a guaranteed FPS or throughput improvement.

## Keep automatic detection enabled

Do not hardcode `WRAPPER_EMULATE_BCN`, `WRAPPER_DMAHEAP_CACHED`,
`WRAPPER_NATIVE_BCN`, or `WRAPPER_VK_VERSION` for a Mali device without
device-specific diagnostics. The wrapper probes native BCn format support and
selects its emulation path automatically. Incorrect overrides can cause
compatibility regressions or slower texture handling.

Keep the persistent Vulkan pipeline cache enabled (the wrapper defaults
`WRAPPER_PIPELINE_CACHE` to enabled). Do not force `WRAPPER_BCN_FORCE_CPU=1`:
the code documents that as a CPU fallback for BCn uploads.

## Validation procedure

Compare the stock environment against this profile on the same game scene:

1. Clear neither shader nor pipeline caches between runs; warm both profiles
   once before collecting measurements.
2. Use the same resolution, graphics settings, frame cap, battery state, and
   thermal starting point.
3. Record average FPS, 1% low, frame-time spikes, CPU/GPU temperature, and
   texture correctness for at least 15 minutes per run.
4. Repeat in alternating order to reduce thermal/order bias.
5. If results are within measurement noise, keep the upstream defaults.

A successful Android arm64 build only proves compilation and packaging. It does
not prove a performance gain on Helio G100 / Mali-G57 MC2; that requires on-device
testing with the actual game and runtime.

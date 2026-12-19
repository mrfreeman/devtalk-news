Google published a new LiteRT migration guide on December 18 and made the maintenance split explicit: new features and performance work go to LiteRT, while TensorFlow Lite packages receive only critical security and stability fixes. For teams that still ship TensorFlow Lite dependencies, this turns migration from optional cleanup into lifecycle planning.

The reassuring part is model compatibility. Google says most existing .tflite model files run unchanged. LiteRT keeps the Interpreter API on CPU, so an application can replace the package first and preserve its current inference calls. Individual models can then move to the newer CompiledModel API one at a time instead of forcing a single large rewrite.

CompiledModel is where the new acceleration path lives. It targets CPU and GPU and can also use neural processing units from multiple silicon vendors. A team can compile ahead of time for a known chip or compile on the device when the vendor supports just-in-time compilation. NPU support is therefore not universal by default; device coverage and fallback behavior still need to be tested against the actual hardware fleet.

For GPU workloads, CompiledModel uses Google's open-source ML Drift engine. Google reports about 1.4 times faster inference than the legacy GPU delegate in its own testing. Zero-copy buffers and asynchronous execution are intended to reduce overhead in camera and audio pipelines. These are vendor-reported results, so the useful comparison is not the headline multiplier alone but end-to-end latency, memory pressure and battery use in the application.

Android teams that distribute through Google Play have another option. LiteRT in Google Play services now provides the CompiledModel API on both CPU and GPU, and Google says applications that switch are about 8 MB smaller in its tests because the runtime is supplied and updated through Play services. That tradeoff should be evaluated alongside startup behavior, service availability and the minimum device configuration the product supports.

The runtime remains broader than Android. Google lists Android, iOS, macOS, Linux, Windows, the web and Flutter as supported targets for the same .tflite model format. The migration guide also positions LiteRT Torch as a path from PyTorch through torch.export without an ONNX step, LiteRT Quantizer for dynamic-range or full INT8 quantization, and LiteRT-LM for on-device language and multimodal models.

A practical migration should separate compatibility from optimization. First replace the TensorFlow Lite package while retaining Interpreter calls, then run the existing correctness suite and capture latency, memory and power baselines. After that, move one performance-sensitive model to CompiledModel, keep a CPU fallback, and compare results on representative low, mid and high-end devices.

Model output deserves the same attention as speed. GPU and NPU backends can expose precision differences, unsupported operations or changed quantization behavior that a happy-path benchmark misses. Teams should compare output tolerances, cold and warm starts, cancellation, concurrent requests and recovery after an accelerator failure before enabling the new path for every user.

The key engineering conclusion is incremental rather than dramatic. Existing model assets do not need to be discarded, but staying indefinitely on TensorFlow Lite packages means accepting a maintenance-only dependency line. LiteRT offers the active feature path, while the compatibility layer gives teams room to migrate based on measured benefit instead of rewriting all inference code at once.

https://developers.googleblog.com/en/upgrading-from-tensorflow-lite-to-litert-for-faster-smaller-more-capable-apps/

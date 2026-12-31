Ultralytics released version 8.4.268 on December 30, with a change to the calibration used for INT8 model exports. The exporter now trims very negative inputs to the SiLU activation in its calibration copy when those inputs would produce values close to zero. This gives the quantizer finer steps over the part of the range where the activation changes more. The release is available on PyPI.

The Ultralytics release notes on GitHub link to a comparison of all five YOLO26 detection sizes on the COCO 2017 validation set. In the maintainers' CPU runs with ONNX Runtime, the new INT8 exports gained roughly 0.7 to 1.1 points of mean average precision across intersection-over-union thresholds from 0.50 to 0.95. The calibration change also applies to exports for LiteRT, Edge TPU, NXP and ST Edge AI. The ONNX results measure accuracy on that benchmark, and the maintainers did not time inference on a physical Edge TPU.

The new behavior runs when exporting from PyTorch. Quantizing an existing floating-point ONNX file skips the SiLU change, so teams that keep only ONNX artifacts will need the original checkpoint to use it. The arguments to the main YOLO export interface stay the same.

For an inventory app that runs detection on a tablet, a useful comparison is to export the same checkpoint with both package versions and keep the calibration images and input size fixed. Check missed items on a separate set of images from the actual store, then measure inference time on the tablet. That separates the exporter change from differences in training and shows whether it helps on the hardware that ships.

https://github.com/ultralytics/ultralytics/releases/tag/v8.4.268

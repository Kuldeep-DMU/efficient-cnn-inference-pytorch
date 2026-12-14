# efficient-cnn-inference-pytorch

INT8 PTQ: 1.78x CPU latency speed-up (17.88 -> 10.07 ms), 3.96x smaller (44.8 -> 11.3 MB), accuracy change +0.02 pts.
Pruned 50%: 50.0% zero weights, accuracy change +0.32 pts, CPU latency 0.67x vs dense FP32 (dense kernels do not exploit unstructured sparsity).
Pruned 80%: 80.0% zero weights, accuracy change -0.16 pts, CPU latency 0.7x vs dense FP32 (dense kernels do not exploit unstructured sparsity).
Pruned 90%: 90.0% zero weights, accuracy change -0.61 pts, CPU latency 0.71x vs dense FP32 (dense kernels do not exploit unstructured sparsity).
FP16 on GPU (batch 128): 2.66x faster than FP32, accuracy change +0.00 pts.

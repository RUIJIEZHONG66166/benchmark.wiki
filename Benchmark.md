`
Benchmark repo: https://github.com/RUIJIEZHONG66166/benchmark.git (branch: develop)
context_func.py: from https://github.com/intel-sandbox/oob-common.git (branch: gpu_oob)
Copy context_func.py into the benchmark directory
`


Step 1: Run Eager Mode Benchmark
1.1 Before running, ask the user for:
Model name (e.g., nanogpt, resnet50, ...)
Batch size (--bs, e.g., 256)
Precision/dtype (--precision, e.g., fp16, fp32, bf16, amp)
Test mode (--test, e.g., eval for inference, train for training)
1.2 Run the benchmark
Plain Text
python run.py <model> -d xpu --precision <dtype> --channels-last --bs <batch_size> --test <eval|train>
 
Example:
Plain Text
python run.py nanogpt -d xpu --precision fp16 --channels-last --bs 256 --test eval
 
1.3 If model is not installed
If the model dependencies are missing, install first:
Plain Text
python install.py <model>
 
Example:
Plain Text
python install.py nanogpt
 
1.4 Output
This gives the eager mode performance result for the specified model.
GPU Time per batch and CPU Wall Time per batch are the model's performance metric.

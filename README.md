docker pull vllm/vllm-openai:v0.11.0

d_model.py 下载模型


docker run -it --rm \
--gpus all \
-p 50003:50003 \
-v ./models:/models \
--entrypoint /bin/bash \
docker.1ms.run/vllm/vllm-openai:v0.18.1-cu130

docker run -it --rm \
--gpus all \
-p 50003:8000 \
-v /data/pro/local_vLLM/models:/models \
docker.1ms.run/vllm/vllm-openai:v0.18.1-cu130 \
--model /models/Qwen/Qwen2___5-7B-Instruct-GPTQ-Int4 \
--quantization gptq \
--trust-remote-code \
--dtype float16 \
--gpu-memory-utilization 0.8 \
--max-model-len 1024 \
--enforce-eager \
--enable-auto-tool-choice \
--tool-call-parser hermes


vllm serve /models/Qwen/Qwen2___5-14B-Instruct-AWQ --quantization awq_marlin --dtype half --cpu-offload-gb 6 --gpu-memory-utilization 0.8 --max-model-len 16384






listone@listone-MS-7D36:~$ curl http://127.0.0.1:50003/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "/models/Qwen/Qwen2___5-7B-Instruct-GPTQ-Int4",
    "messages": [
      {"role": "user", "content": "你好"}
    ]
  }'





curl http://localhost:50003/v1/models
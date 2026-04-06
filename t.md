root@5216e787f881:/vllm-workspace# vllm serve /models/Qwen/Qwen2___5-14B-Instruct-AWQ --quantization awq_marlin --dtype half --cpu-offload-gb 6 --gpu-memory-utilization 0.8 --max-model-len 8192
(APIServer pid=488) INFO 04-06 09:11:30 [utils.py:297] 
(APIServer pid=488) INFO 04-06 09:11:30 [utils.py:297]        █     █     █▄   ▄█
(APIServer pid=488) INFO 04-06 09:11:30 [utils.py:297]  ▄▄ ▄█ █     █     █ ▀▄▀ █  version 0.18.1
(APIServer pid=488) INFO 04-06 09:11:30 [utils.py:297]   █▄█▀ █     █     █     █  model   /models/Qwen/Qwen2___5-14B-Instruct-AWQ
(APIServer pid=488) INFO 04-06 09:11:30 [utils.py:297]    ▀▀  ▀▀▀▀▀ ▀▀▀▀▀ ▀     ▀
(APIServer pid=488) INFO 04-06 09:11:30 [utils.py:297] 
(APIServer pid=488) INFO 04-06 09:11:30 [utils.py:233] non-default args: {'model_tag': '/models/Qwen/Qwen2___5-14B-Instruct-AWQ', 'model': '/models/Qwen/Qwen2___5-14B-Instruct-AWQ', 'dtype': 'half', 'max_model_len': 8192, 'quantization': 'awq_marlin', 'gpu_memory_utilization': 0.8, 'cpu_offload_gb': 6.0}
(APIServer pid=488) INFO 04-06 09:11:30 [model.py:533] Resolved architecture: Qwen2ForCausalLM
(APIServer pid=488) INFO 04-06 09:11:30 [model.py:1582] Using max model len 8192
(APIServer pid=488) INFO 04-06 09:11:30 [awq_marlin.py:162] The model is convertible to awq_marlin during runtime. Using awq_marlin kernel.
(APIServer pid=488) INFO 04-06 09:11:30 [scheduler.py:231] Chunked prefill is enabled with max_num_batched_tokens=2048.
(APIServer pid=488) INFO 04-06 09:11:30 [vllm.py:775] Asynchronous scheduling is enabled.
(EngineCore pid=537) INFO 04-06 09:11:33 [core.py:103] Initializing a V1 LLM engine (v0.18.1) with config: model='/models/Qwen/Qwen2___5-14B-Instruct-AWQ', speculative_config=None, tokenizer='/models/Qwen/Qwen2___5-14B-Instruct-AWQ', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.float16, max_seq_len=8192, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=1, decode_context_parallel_size=1, dcp_comm_backend=ag_rs, disable_custom_all_reduce=False, quantization=awq_marlin, enforce_eager=False, enable_return_routed_experts=False, kv_cache_dtype=auto, device_config=cuda, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False, enable_mfu_metrics=False, enable_mm_processor_stats=False, enable_logging_iteration_details=False), seed=0, served_model_name=/models/Qwen/Qwen2___5-14B-Instruct-AWQ, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'inductor', 'custom_ops': ['none'], 'splitting_ops': ['vllm::unified_attention', 'vllm::unified_attention_with_output', 'vllm::unified_mla_attention', 'vllm::unified_mla_attention_with_output', 'vllm::mamba_mixer2', 'vllm::mamba_mixer', 'vllm::short_conv', 'vllm::linear_attention', 'vllm::plamo2_mamba_mixer', 'vllm::gdn_attention_core', 'vllm::olmo_hybrid_gdn_full_forward', 'vllm::kda_attention', 'vllm::sparse_attn_indexer', 'vllm::rocm_aiter_sparse_attn_indexer', 'vllm::unified_kv_cache_update', 'vllm::unified_mla_kv_cache_update'], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_endpoints': [2048], 'inductor_compile_config': {'enable_auto_functionalized_v2': False, 'combo_kernels': True, 'benchmark_combo_kernel': True}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_AND_PIECEWISE: (2, 1)>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [1, 2, 4, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 136, 144, 152, 160, 168, 176, 184, 192, 200, 208, 216, 224, 232, 240, 248, 256, 272, 288, 304, 320, 336, 352, 368, 384, 400, 416, 432, 448, 464, 480, 496, 512], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': False, 'fuse_act_quant': False, 'fuse_attn_quant': False, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 512, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False, 'assume_32_bit_indexing': False}, 'local_cache_dir': None, 'fast_moe_cold_start': True, 'static_all_moe_layers': []}
(EngineCore pid=537) INFO 04-06 09:11:34 [parallel_state.py:1395] world_size=1 rank=0 local_rank=0 distributed_init_method=tcp://172.17.0.2:50775 backend=nccl
(EngineCore pid=537) INFO 04-06 09:11:34 [parallel_state.py:1717] rank 0 in world size 1 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank N/A, EPLB rank N/A
(EngineCore pid=537) INFO 04-06 09:11:34 [base.py:111] Offloader set to UVAOffloader
(EngineCore pid=537) INFO 04-06 09:11:34 [gpu_model_runner.py:4481] Starting to load model /models/Qwen/Qwen2___5-14B-Instruct-AWQ...
(EngineCore pid=537) INFO 04-06 09:11:34 [cuda.py:317] Using FLASH_ATTN attention backend out of potential backends: ['FLASH_ATTN', 'FLASHINFER', 'TRITON_ATTN', 'FLEX_ATTENTION'].
(EngineCore pid=537) INFO 04-06 09:11:34 [flash_attn.py:598] Using FlashAttention version 2
(EngineCore pid=537) INFO 04-06 09:11:41 [uva.py:61] Total CPU offloaded parameters: 6.01
Loading safetensors checkpoint shards:   0% Completed | 0/3 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  33% Completed | 1/3 [00:04<00:08,  4.43s/it]
Loading safetensors checkpoint shards:  67% Completed | 2/3 [00:07<00:03,  3.76s/it]
Loading safetensors checkpoint shards: 100% Completed | 3/3 [00:09<00:00,  2.70s/it]
Loading safetensors checkpoint shards: 100% Completed | 3/3 [00:09<00:00,  3.06s/it]
(EngineCore pid=537) 
(EngineCore pid=537) INFO 04-06 09:11:50 [default_loader.py:384] Loading weights took 9.20 seconds
(EngineCore pid=537) INFO 04-06 09:11:58 [gpu_model_runner.py:4566] Model loading took 3.3 GiB memory and 21.562127 seconds
(EngineCore pid=537) INFO 04-06 09:12:04 [backends.py:988] Using cache directory: /root/.cache/vllm/torch_compile_cache/15636e4534/rank_0_0/backbone for vLLM's torch.compile
(EngineCore pid=537) INFO 04-06 09:12:04 [backends.py:1048] Dynamo bytecode transform time: 5.60 s
(EngineCore pid=537) INFO 04-06 09:12:05 [backends.py:371] Cache the graph of compile range (1, 2048) for later use
(EngineCore pid=537) INFO 04-06 09:12:06 [backends.py:387] Compiling a graph for compile range (1, 2048) takes 1.05 s
(EngineCore pid=537) INFO 04-06 09:12:07 [decorators.py:627] saved AOT compiled function to /root/.cache/vllm/torch_compile_cache/torch_aot_compile/0db7b894543ccf65038785540cb2c7905798751054f0b41187db5d6d891001e9/rank_0_0/model
(EngineCore pid=537) INFO 04-06 09:12:07 [monitor.py:48] torch.compile took 8.78 s in total
(EngineCore pid=537) INFO 04-06 09:12:07 [monitor.py:76] Initial profiling/warmup run took 0.02 s
(EngineCore pid=537) INFO 04-06 09:12:25 [kv_cache_utils.py:826] Overriding num_gpu_blocks=0 with num_gpu_blocks_override=512
(EngineCore pid=537) INFO 04-06 09:12:25 [gpu_model_runner.py:5607] Profiling CUDA graph memory: PIECEWISE=51 (largest=512), FULL=35 (largest=256)
(EngineCore pid=537) INFO 04-06 09:12:38 [gpu_model_runner.py:5686] Estimated CUDA graph memory: 0.85 GiB total
(EngineCore pid=537) INFO 04-06 09:12:39 [gpu_worker.py:456] Available KV cache memory: 3.82 GiB
(EngineCore pid=537) INFO 04-06 09:12:39 [gpu_worker.py:490] In v0.19, CUDA graph memory profiling will be enabled by default (VLLM_MEMORY_PROFILER_ESTIMATE_CUDAGRAPHS=1), which more accurately accounts for CUDA graph memory during KV cache allocation. To try it now, set VLLM_MEMORY_PROFILER_ESTIMATE_CUDAGRAPHS=1 and increase --gpu-memory-utilization from 0.8000 to 0.8877 to maintain the same effective KV cache size.
(EngineCore pid=537) INFO 04-06 09:12:39 [kv_cache_utils.py:1316] GPU KV cache size: 20,848 tokens
(EngineCore pid=537) INFO 04-06 09:12:39 [kv_cache_utils.py:1321] Maximum concurrency for 8,192 tokens per request: 2.54x
Capturing CUDA graphs (mixed prefill-decode, PIECEWISE): 100%|██████████████████████████████████████████████████████████████████████████████████████████| 51/51 [01:41<00:00,  1.98s/it]
Capturing CUDA graphs (decode, FULL): 100%|█████████████████████████████████████████████████████████████████████████████████████████████████████████████| 35/35 [00:46<00:00,  1.33s/it]
(EngineCore pid=537) INFO 04-06 09:15:07 [gpu_model_runner.py:5746] Graph capturing finished in 148 secs, took 0.69 GiB
(EngineCore pid=537) INFO 04-06 09:15:07 [gpu_worker.py:617] CUDA graph pool memory: 0.69 GiB (actual), 0.85 GiB (estimated), difference: 0.16 GiB (23.1%).
(EngineCore pid=537) INFO 04-06 09:15:07 [core.py:281] init engine (profile, create kv cache, warmup model) took 188.34 seconds
(EngineCore pid=537) INFO 04-06 09:15:07 [vllm.py:775] Asynchronous scheduling is enabled.
(APIServer pid=488) INFO 04-06 09:15:08 [api_server.py:576] Supported tasks: ['generate']
(APIServer pid=488) WARNING 04-06 09:15:09 [model.py:1376] Default vLLM sampling parameters have been overridden by the model's `generation_config.json`: `{'repetition_penalty': 1.05, 'temperature': 0.7, 'top_k': 20, 'top_p': 0.8}`. If this is not intended, please relaunch vLLM instance with `--generation-config vllm`.
(APIServer pid=488) INFO 04-06 09:15:09 [hf.py:320] Detected the chat template content format to be 'string'. You can set `--chat-template-content-format` to override this.
(APIServer pid=488) INFO 04-06 09:15:09 [api_server.py:580] Starting vLLM server on http://0.0.0.0:8000
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:37] Available routes are:
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /openapi.json, Methods: HEAD, GET
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /docs, Methods: HEAD, GET
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /docs/oauth2-redirect, Methods: HEAD, GET
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /redoc, Methods: HEAD, GET
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /tokenize, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /detokenize, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /load, Methods: GET
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /version, Methods: GET
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /health, Methods: GET
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /metrics, Methods: GET
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /v1/models, Methods: GET
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /ping, Methods: GET
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /ping, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /invocations, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /v1/chat/completions, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /v1/responses, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /v1/responses/{response_id}, Methods: GET
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /v1/responses/{response_id}/cancel, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /v1/completions, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /v1/messages, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /v1/messages/count_tokens, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /inference/v1/generate, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /scale_elastic_ep, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /is_scaling_elastic_ep, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /v1/chat/completions/render, Methods: POST
(APIServer pid=488) INFO 04-06 09:15:09 [launcher.py:46] Route: /v1/completions/render, Methods: POST
(APIServer pid=488) INFO:     Started server process [488]
(APIServer pid=488) INFO:     Waiting for application startup.
(APIServer pid=488) INFO:     Application startup complete.



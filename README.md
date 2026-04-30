# chatty-2

### Reassembly:

File was split into chunks.  Reassemble with:

```bash
cat chunk_* > chatty2.gguf
```

Verify with:

```bash
sha256sum -c chatty2.gguf.sha256
```

### What's New?

#### 2.2

* Further fine tuning with more training steps, this time focusing on feed-forward layer leading to a noticable improvement over attention.

#### 2.1

* Further fine tuning on roleplay rules.
* Quantized to Q8_0 instead of Q4_K_M.  (You can requantize, but you lose a lot of the finer reasoning capabilities.)
* Shortened the required 'system' prompt to activate roleplay session to preserve more of the context size.

### Metadata:

| Key | Type | Value |
|---|---|---|
| general.architecture | str | llama |
| general.type | str | model |
| general.name | str | Chatty 2.2 |
| general.version | str | 2 |
| general.basename | str | chatty |
| general.size_label | str | 8.0B |
| llama.block_count | u32 | 32 |
| llama.context_length | u32 | 32768 |
| llama.embedding_length | u32 | 4096 |
| llama.feed_forward_length | u32 | 14336 |
| llama.attention.head_count | u32 | 32 |
| llama.attention.head_count_kv | u32 | 8 |
| llama.rope.scaling.type | str | yarn |
| llama.rope.scaling.factor | f32 | 4.000000 |
| llama.rope.scaling.original_context_length | u32 | 8192 |
| llama.rope.scaling.yarn_attn_factor | f32 | 1.000000 |
| llama.rope.freq_base | f32 | 500000.000000 |
| llama.attention.layer_norm_rms_epsilon | f32 | 0.000010 |
| llama.attention.key_length | u32 | 128 |
| llama.attention.value_length | u32 | 128 |
| general.file_type | u32 | 1 |
| llama.vocab_size | u32 | 128256 |
| llama.rope.dimension_count | u32 | 128 |
| general.quantization_version | u32 | 2 |
| tokenizer.ggml.model | str | gpt2 |
| tokenizer.ggml.pre | str | llama-bpe |


### Description:

Chatty 2 is a [LLAMA-3](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct) variant which was trained to work best for medieval RPG scenarios.

You may begin roleplay scenarios with a prompt like so:

```
We will be playing a live action roleplay session.

[User Character] <Description>

[Assistant Character] <Description>
```

Additional built in rules during roleplay are as follows:

* Use brackets [] to say something which requires redefining the rules or altering the scene for corrections or additions. For example: [remove the apple from the desk, there was no such object there]

* Use asterisk to express actions. For example: \*He goes toward the door\* or \*She glances at the desk\*
* Use parenthesis to express the narrator. For example: (A gust of wind rattled the garden door sending a chill down their spines)

**Note**: Keep in mind this model has been quantized down to Q8_0.  It plays well on a single NVIDIA GeForce RTX 4060 using llama.cpp (as much as you can expect from a quantized model).


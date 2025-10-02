Contents
=
<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [Ollama multimodal models](#ollama-multimodal-models)
   * [Llava](#llava)
   * [Bakllava](#bakllava)
   * [Google Gemma3](#google-gemma3)
   * [Qwen 2.5 VL - for Character recognition](#qwen-25-vl-for-character-recognition)
   * [Llama 4 Scout](#llama-4-scout)

<!-- TOC end -->

<!-- TOC --><a name="ollama-multimodal-models"></a>
## [Ollama multimodal models](https://ollama.com/blog/multimodal-models)

> [!NOTE]
> Check once Spring AI application starts up for modals: http://localhost:11434/api/tags

You should see `llava` for example, if you have llava set as the ollama model in `application.properties/yml`  
(e.g. `spring.ai.ollama.chat.options.model=llava:latest`) :
```shell
{
  "models": [
    {
        "name": "llava:latest",
        "model": "llava:latest",
        "modified_at": "2025-09-26T23:36:34.674723289Z",
        "size": 4733363377,
        "digest": "8dd30f6b0cb19f555f2c7a7ebda861449ea2cc76bf1f44e262931f45fc81d081",
        "details": {
          "parent_model": "",
          "format": "gguf",
          "family": "llama",
          "families": [
            "llama",
            "clip"
          ],
          "parameter_size": "7B",
          "quantization_level": "Q4_0"
        }
    }
  ]
}
```

<!-- TOC --><a name="llava"></a>
### [Llava](https://ollama.com/library/llava)
👍 **Image description** - very descriptive and mostly accurate.  
👎 **Short caption** - Doesn't follow instruction properly. Adds some hallucinations.  
👎 **Text Extraction** - Not complete, unable to recognize other languages at all.  

An open-source, multimodal AI model that combines a vision encoder and a large language model to understand and 
interact with both images and text.  


<!-- TOC --><a name="bakllava"></a>
### [Bakllava](https://ollama.com/library/bakllava)
👍 **Image description** - very descriptive and mostly accurate.  
👎 **Short caption** - Doesn't follow instruction properly. Adds some hallucinations.  
👎 **Text Extraction** - Not complete, unable to recognize other languages at all.  

An open-source multimodal large language model (LLM) capable of processing images and text. It combines a text-based LLM with a vision model. This means it can take both text and images as inputs and generate relevant text outputs. It is capable of tasks like describing an image, answering questions about an image, or generating captions for images.

<!-- TOC --><a name="google-gemma3"></a>
### [Google Gemma3](https://deepmind.google/models/gemma/gemma-3/)
🆗 **Image description** - Very short but accurate.  
👍 **Short caption** - Accurate.  
👍 **Text Extraction** - Mostly complete and accurate for English.  
   Recognize and extracts Telugu text as well, but with some typos.  

<!-- TOC --><a name="qwen-25-vl-for-character-recognition"></a>
### [Qwen 2.5 VL](https://ollama.com/library/qwen2.5vl) - for Character recognition
💙 **Image description** - Short but HIGHLY accurate.  
👍💙 heart: **Short caption** - Highly Accurate, it even recognizes the media of the painting 😄 .  
👍💙 **Text Extraction** - Very accurate for English.  
    👎 Recognizes Telugu and tries to extract, but does a lot of hallucinations. 

<!-- TOC --><a name="llama-4-scout"></a>
### [Llama 4 Scout](https://ollama.com/library/llama4:scout)
```
ollama run llama4:scout
```
> [!CAUTION]
> It is large : 67GB with 109B parameters. Install it outside before starting the app. 
> 💣 It's not practical to run on a laptop with no GPUs and huge RAM. It require at least 96GB RAM.


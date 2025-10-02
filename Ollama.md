An open-source, multimodal AI model that combines a vision encoder and a large language model to understand and 
interact with both images and text.  

# Ollama (optional)
## [Installation](https://gptforwork.com/help/ai-models/custom-endpoints/set-up-ollama-on-macos)
[Download](https://ollama.com/download) and install Ollama.  

Verify
```
$ curl http://localhost:11434
Ollama is running
```
### Install & Run Mistral
```
$ ollama list
NAME    ID    SIZE    MODIFIED
$ ollama pull mistral
...
success
$ ollama run mistral
>>> My name is Giri
 Hello Giri! How can I help you today? Is there a specific question or topic you'd like to discuss or learn about? I'm here to provide information, answer questions, and engage
in friendly conversation. Let me know if you have any questions related to technology, science, history, or anything else that interests you.

>>> /?     /// Help
>>> /bye   /// Quit
$
$ ollama run deepseek-r1:latest
>>> /bye
$ ollama run llama4:scout
$ ollama stop llama4:scout // stop running model
$ ollama rm llama4:scout   // uninstall model
```
## [Spring AI & Ollama](https://spring.io/blog/2024/10/22/leverage-the-power-of-45k-free-hugging-face-models-with-spring-ai-and-ollama)

### Mistral
Mistral is one of the many [models supported by Ollama](https://ollama.com/search).  
It is the default model if the property (`spring.ai.ollama.chat.options.model`) is not specified in applicaion.properties/yml

> [!NOTE]
> **Gotcha**
> The above running mistral won't help the following Spring Boot error, if you run into.
```
ERROR
org.springframework.ai.retry.NonTransientAiException: HTTP 404 - {"error":"model \"mistral\" not found, try pulling it first"}]
```
> [!NOTE]
> ### Streaming Response
> - You cannot have both web and web-flux dependencies. web-flux `ServerWebExchange` is like web `HttpServletRequest`
> - Generate a response for a given prompt with a provided model. This is a streaming endpoint, so there will be a series
  of responses. The final response object will include statistics and additional data from the request.  
> `ERROR: java.lang.IllegalStateException: No primary or single unique constructor found for interface org.springframework.web.server.ServerWebExchange`

The Spring AI Ollama integration can automatically pull unavailable models for both chat completion and embedding models.
The docker compose will start ollama and Spring boot pulls Mistral the very first time, the pull implicitly runs it too.  
Add the following properties in application.properties:
```
# ollama
spring.ai.ollama.init.pull-model-strategy=always
spring.ai.ollama.init.timeout=60s
spring.ai.ollama.init.max-retries=1
```

## [Ollama API](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-embeddings) Examples
#### `POST /api/generate` - [Generate a completion](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-a-completion)
Generate a response for a given prompt with a provided model. This is a streaming endpoint, so there will be a series of responses. The final 
response object will include statistics and additional data from the request.

[Generate API Request Examples](OLLAMA-GENERATE.md)

#### `POST /api/chat` - [Generate a chat completion](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-a-chat-completion)
Generate the next message in a chat with a provided model. This is a streaming endpoint, so there will be a series of 
responses. Streaming can be disabled using "stream": false. The final response object will include statistics and 
additional data from the request.
 - chat messages need to be sent in `messages` array with 'role'.
 - tool/function calling - list of `tools` can be specified with `type` like `function`
 - structured output with `formt`

#### `POST /api/create` - [Create Model](https://github.com/ollama/ollama/blob/main/docs/api.md#create-a-model)
#### `GET /api/list` - [List Local Models](https://github.com/ollama/ollama/blob/main/docs/api.md#list-local-models)
`curl http://localhost:11434/api/tags`
#### `POST /api/show` - [Show Model Information](https://github.com/ollama/ollama/blob/main/docs/api.md#show-model-information)
`curl http://localhost:11434/api/show`
#### `GET /api/ps` - [List Running Models](https://github.com/ollama/ollama/blob/main/docs/api.md#list-running-models)
`curl http://localhost:11434/api/ps`
#### `GET /api/version` - [Get Ollama Version](https://github.com/ollama/ollama/blob/main/docs/api.md#version)
`curl http://localhost:11434/api/ps`
#### `POST /api/copy` - [Copy Model](https://github.com/ollama/ollama/blob/main/docs/api.md#copy-a-model)
#### Delete, Pull, Push, [Generate Embeddings](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-embedding),

## [Ollama embeddings](https://docs.spring.io/spring-ai/reference/api/embeddings/ollama-embeddings.html)
With Ollama you can not only various models locally, but also generated embeddings from them.
An embedding is a vector (list) of floating point numbers. The distance between two vectors
measures their relatedness. Small distances suggest high relatedness and large distances suggest
low relatedness.  
[Embeddings API](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-embeddings)  
E.g.
Check your Docker for Ollama running port (random) 50071:11434. http://localhost:50071/
```shell
/// curl
$ curl http://localhost:50071/api/embed -d '{
  "model": "mistral",
  "input": "Why is the sky blue?"
}'

/// httpie
$ http POST :50071/api/embed model=mistral input="Why is the sky blue?"
/// using json block
$ http POST :50071/api/embed \
    Content-Type:application/json \
    <<< '{"model": "mistral", "input": "Why is the sky blue?"}'

```

# [Ollama multimodal models](https://ollama.com/blog/multimodal-models)

Check once application starts up: http://localhost:11434/api/tags

You should see `llava`:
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

## [Llava](https://ollama.com/library/llava)
👍 **Image description** - very descriptive and mostly accurate.  
👎 **Short caption** - Doesn't follow instruction properly. Adds some hallucinations.  
👎 **Text Extraction** - Not complete, unable to recognize other languages at all.  

An open-source, multimodal AI model that combines a vision encoder and a large language model to understand and 
interact with both images and text.  


## [Bakllava](https://ollama.com/library/bakllava)
👍 **Image description** - very descriptive and mostly accurate.  
👎 **Short caption** - Doesn't follow instruction properly. Adds some hallucinations.  
👎 **Text Extraction** - Not complete, unable to recognize other languages at all.  

An open-source multimodal large language model (LLM) capable of processing images and text. It combines a text-based LLM with a vision model. This means it can take both text and images as inputs and generate relevant text outputs. It is capable of tasks like describing an image, answering questions about an image, or generating captions for images.

## [Google Gemma3](https://deepmind.google/models/gemma/gemma-3/)
🆗 **Image description** - Very short but accurate.  
👍 **Short caption** - Accurate.  
👍 **Text Extraction** - Mostly complete and accurate for English.  
   Recognize and extracts Telugu text as well, but with some typos.  

## [Qwen 2.5 VL](https://ollama.com/library/qwen2.5vl) - for Character recognition
🆗 **Image description** - Very short but accurate.  
👍 **Short caption** - Accurate.  
👍👍 **Text Extraction** - Very accurate for English.  
    👎 Recognizes Telugu and tries to extract, but does a lot of hallucinations. 

## [Llama 4 Scout](https://ollama.com/library/llama4:scout)
```
ollama run llama4:scout
```
> [!CAUTION]
> It is large : 67GB with 109B parameters. Install it outside before starting the app. 
> 💣 It's not practical to run on a laptop with no GPUs and huge RAM. It require at least 96GB RAM.



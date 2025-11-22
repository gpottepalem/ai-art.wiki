<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [Ollama (optional)](#ollama-optional)
   * [Installation](#installation)
      + [Install & Run](#install-run-models)
   * [Spring AI & Ollama](#spring-ai-ollama)
      + [Mistral](#mistral)
   * [Ollama API Examples](#ollama-api-examples)
         - [`POST /api/generate` - Generate a completion](#post-apigenerate-generate-a-completion)  
         - [`POST /api/chat` - Generate a chat completion](#post-apichat-generate-a-chat-completion)  
         - [`POST /api/create` - Create Model](#post-apicreate-create-model)  
         - [`GET /api/list` - List Local Models](#get-apilist-list-local-models)  
         - [`POST /api/show` - Show Model Information](#post-apishow-show-model-information)  
         - [`GET /api/ps` - List Running Models](#get-apips-list-running-models)  
         - [`GET /api/version` - Get Ollama Version](#get-apiversion-get-ollama-version)  
         - [`POST /api/copy` - Copy Model](#post-apicopy-copy-model)  
         - [Delete, Pull, Push, Generate Embeddings,](#delete-pull-push-generate-embeddings)  
   * [Ollama embeddings](#ollama-embeddings)

<!-- TOC end -->

An open-source, multimodal AI model that combines a vision encoder and a large language model to understand and 
interact with both images and text.  

<!-- TOC --><a name="ollama-optional"></a>

# 🤖 Ollama (optional)
<!-- TOC --><a name="installation"></a>
[Ollama](https://ollama.com) is a tool that enables to run several open-source LLMs locally. Open-source LLMs are free.

## ️️🛠️ [Installation](https://gptforwork.com/help/ai-models/custom-endpoints/set-up-ollama-on-macos)
[Download](https://ollama.com/download) and install Ollama.  

**🏃‍♂️‍➡️ Run Ollama on Mac OS** - Find Ollama in `Applications` and double click.  
To kill use `Activity Monitor`, find process id and `kill -9 <pid>`
> 💁‍♂️ If you download newer version of Ollama and if you have it running, you may need to kill it in order to copy newer version to Applications.


The latest version as of this writing (Nov 8, 2025) : 0.12.10

🔦 Verify
```
# Check version
$ ollama -v
ollama version is 0.12.10

# Check if running
$ curl http://localhost:11434
Ollama is running

# Models installed
$ curl http://localhost:11434/api/tags
$ http http://localhost:11434/api/tags -b

```
<!-- TOC --><a name="install-run-models"></a>
### List, Install and Run Models
```
# List models installed
$ ollama list
NAME    ID    SIZE    MODIFIED

# Pull a model e.g. Gemma 2B, Mistral 7B
$ ollama pull gemma:2b
$ ollama pull mistral:7b
$ ollama pull mistral
...
success

# Run model
$ ollama run mistral
>>> My name is Giri
 Hello Giri! How can I help you today? Is there a specific question or topic you'd like to discuss or learn about? I'm here to provide information, answer questions, and engage
in friendly conversation. Let me know if you have any questions related to technology, science, history, or anything else that interests you.

>>> /?     /// Help
>>> /bye   /// Quit

# Install and run a model
$ ollama run deepseek-r1:latest
>>> /bye
$ ollama run llama4:scout

# Stop running model
$ ollama stop llama4:scout

# Uninstall a model
$ ollama rm llama4:scout
```

### Qwen
Qwen is a series of LLMs developed by Alibaba. Qwen models can understand and analyze natural language and multimodal data, such as image and video.

```
# Install and run
$ ollama run qwen3-vl
```
<!-- TOC --><a name="spring-ai-ollama"></a>
## ✨ 🤖 [Spring AI & Ollama](https://spring.io/blog/2024/10/22/leverage-the-power-of-45k-free-hugging-face-models-with-spring-ai-and-ollama)

<!-- TOC --><a name="mistral"></a>
### Mistral
Mistral is the default model if the property (`spring.ai.ollama.chat.options.model`) is not specified in `applicaion.properties`/`application.yml`.
Mistral is one of the many [models supported by Ollama](https://ollama.com/search).  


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
The docker compose will start `ollama`. Spring boot pulls the default model:Mistral, or the overwritten model the very first time when the application is started, the pull implicitly runs it too. But it adds latency to the application startup. In order to avoid that, the application's required models(s) can be pulled in advance and set the property `pull-model-strategy` appropriately `when_missing` or `always` (default: `never`). There are also additional properties that can be set. The following is an example of properties in `application.properties`:
```
# ollama
spring.ai.ollama.init.pull-model-strategy=when_missing
spring.ai.ollama.init.timeout=60s
spring.ai.ollama.init.max-retries=1
```

<!-- TOC --><a name="ollama-api-examples"></a>
## 🤖 [Ollama API](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-embeddings) Examples
<!-- TOC --><a name="post-apigenerate-generate-a-completion"></a>
#### `POST /api/generate` - [Generate a completion](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-a-completion)
Generate a response for a given prompt with a provided model. This is a streaming endpoint, so there will be a series of responses. The final 
response object will include statistics and additional data from the request.

[Generate API Request Examples](OLLAMA-GENERATE.md)

<!-- TOC --><a name="post-apichat-generate-a-chat-completion"></a>
#### `POST /api/chat` - [Generate a chat completion](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-a-chat-completion)
Generate the next message in a chat with a provided model. This is a streaming endpoint, so there will be a series of 
responses. Streaming can be disabled using "stream": false. The final response object will include statistics and 
additional data from the request.
 - chat messages need to be sent in `messages` array with 'role'.
 - tool/function calling - list of `tools` can be specified with `type` like `function`
 - structured output with `formt`

<!-- TOC --><a name="post-apicreate-create-model"></a>
#### `POST /api/create` - [Create Model](https://github.com/ollama/ollama/blob/main/docs/api.md#create-a-model)
<!-- TOC --><a name="get-apilist-list-local-models"></a>
#### `GET /api/list` - [List Local Models](https://github.com/ollama/ollama/blob/main/docs/api.md#list-local-models)
`curl http://localhost:11434/api/tags`
<!-- TOC --><a name="post-apishow-show-model-information"></a>
#### `POST /api/show` - [Show Model Information](https://github.com/ollama/ollama/blob/main/docs/api.md#show-model-information)
`curl http://localhost:11434/api/show`
<!-- TOC --><a name="get-apips-list-running-models"></a>
#### `GET /api/ps` - [List Running Models](https://github.com/ollama/ollama/blob/main/docs/api.md#list-running-models)
`curl http://localhost:11434/api/ps`
<!-- TOC --><a name="get-apiversion-get-ollama-version"></a>
#### `GET /api/version` - [Get Ollama Version](https://github.com/ollama/ollama/blob/main/docs/api.md#version)
`curl http://localhost:11434/api/ps`
<!-- TOC --><a name="post-apicopy-copy-model"></a>
#### `POST /api/copy` - [Copy Model](https://github.com/ollama/ollama/blob/main/docs/api.md#copy-a-model)
<!-- TOC --><a name="delete-pull-push-generate-embeddings"></a>
#### Delete, Pull, Push, [Generate Embeddings](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-embedding),

<!-- TOC --><a name="ollama-embeddings"></a>
## 🤖 [Ollama embeddings](https://docs.spring.io/spring-ai/reference/api/embeddings/ollama-embeddings.html)
[TODO]  
With Ollama you can not only run various models locally, but also generate embeddings from them.  

An embedding is a mathematical representation, in other words, a vector (list) of floating point numbers representing the given text or document. The distance between two vectors measures their relatedness. Small distances suggest high relatedness and large distances suggest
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


<p align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset=".github/assets/ebrowser-logo-dark.svg"
    />
    <img
      src=".github/assets/ebrowser-logo.svg"
      alt="eBrowser"
      width="320"
    />
  </picture>
</p>

Browser loop for decision models and text models.  
Local decision layer and codex OAuth layer on top of
original project.  
[jev_ultrafast](https://github.com/browser-use/jev-ultrafast)

# Get Start

## Installation

```bash
uv add ebrowser
```

> [!NOTE]
> If you want to use local decision model or openai codex OAuth you have to add extra dependencies:

### Extra dependencies

Codex:
```bash
uv add "ebrowser[codex]"
```

Ollama:
```bash
uv add "ebrowser[ollama]"
```

# Use in real project

Works same as jev_ultrafast.  
ebrowser have some different abilities or parameters  

```python
from ebrowser import Agent

with Agent(
  url,
  goal,
  jev=False,
  codex=True,
  dmodel="tev1:4b"
) as agent:
  for state in agent.run():
    print(state["status"])
```

`jev=False` routes the decision layer from typesafe's jev API to local model installed on your system to model specified in
`dmodel="tev1:4b"` you could add dmodel to any decision model you like.

`codex=True` routes the small text model that in original project needs to be openai compatible server model to codex's server.  
This means you can use existing codex/chatgpt plan for text model instead of adding any API.
However, you can still use jev or custom text model.  

ebrowser just makes it free for anyone to run by adding local decision layer and codex's text model, as codex could work from 
free chatgpt subscription as well.

# LICENSE
[MIT](https://github.com/DevankSinghChaudhary/ebrowser?tab=MIT-1-ov-file)

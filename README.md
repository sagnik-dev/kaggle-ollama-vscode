# Run an AI model on Kaggle's free GPU and use it in VS Code

No powerful laptop needed. Kaggle runs the model, and VS Code on your computer talks to it.

```
VS Code (your PC)  →  Cloudflare Tunnel  →  Ollama on Kaggle GPU
```

**Model used:** `qwen3.8:latest`

## What is a tunnel?

Ollama runs inside Kaggle, so your computer can't reach it directly. A **Cloudflare Tunnel** gives it a temporary public web address (URL) that VS Code can connect to.

## What you need

- A Kaggle account (phone verified)
- VS Code installed on your computer
- The **Cline** extension for VS Code

## Kaggle setup

1. Create a new notebook on Kaggle (or upload `kaggle_ollama_vscode.ipynb`).
2. In the notebook settings, turn **Internet** on.
3. Set **Accelerator** to **GPU T4 x2**.

Then run the cells below in order.

### Step 1: Install the tools

This installs Ollama (runs the model) and Cloudflared (creates the tunnel).

```
!sudo apt-get update -y
!sudo apt-get install -y zstd
!curl -fsSL https://ollama.com/install.sh | sh
!wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
!sudo dpkg -i cloudflared-linux-amd64.deb
```

### Step 2: Start Ollama

```python
import subprocess
import time

ollama_process = subprocess.Popen(
    ["ollama", "serve"],
    stdout=subprocess.DEVNULL,
    stderr=subprocess.DEVNULL
)
time.sleep(5)

!curl http://127.0.0.1:11434
```

You should see `Ollama is running`.

### Step 3: Download the model

This takes a few minutes.

```
!ollama pull qwen3.8:latest
```

### Step 4: Test the model

```python
import requests

response = requests.post(
    "http://127.0.0.1:11434/api/generate",
    json={
        "model": "qwen3.8:latest",
        "prompt": "Explain price action in trading in simple words with one example.",
        "stream": False
    },
    timeout=300
)

print("Status:", response.status_code)
print(response.json().get("response"))
```

`Status: 200` and an answer means the model works.

### Step 5: Start the tunnel

```python
import subprocess
import time

cloudflared = subprocess.Popen(
    ["cloudflared", "tunnel",
     "--url", "http://127.0.0.1:11434",
     "--http-host-header", "localhost:11434"],
    stdout=subprocess.PIPE,
    stderr=subprocess.STDOUT,
    text=True
)
time.sleep(8)

for _ in range(30):
    line = cloudflared.stdout.readline()
    if line:
        print(line, end="")
        if "Registered tunnel connection" in line:
            break
```

Copy the URL that looks like `https://something.trycloudflare.com`.

### Step 6: Check the tunnel

⏳ **Wait first:** the new tunnel URL can take around 20 minutes to start working. If this check fails, keep Step 5 and the session running, then try again.

Paste your own URL below.

```python
import requests

PUBLIC_URL = "https://your-url.trycloudflare.com"

response = requests.get(PUBLIC_URL + "/api/tags", timeout=60)
print("Status:", response.status_code)
print(response.text)
```

`Status: 200` means the tunnel works.

## Connect with VS Code

1. Open VS Code and go to **Extensions** (`Ctrl+Shift+X`).
2. Search for **Cline** and install it.
3. Open Cline and go to its settings (⚙️ icon).
4. Fill in:

| Setting | Value |
|---|---|
| API Provider | OpenAI Compatible |
| Base URL | `https://your-url.trycloudflare.com/v1` |
| API Key | `ollama` |
| Model ID | `qwen3.8:latest` |

5. Save and send: `Are you connected?`

If the model replies, you're done. 🎉

> Don't forget `/v1` at the end of the Base URL.

## Common problems

| Problem | Fix |
|---|---|
| No GPU | Set Accelerator to GPU, then run `!nvidia-smi` to check |
| Ollama not running | Run Step 2 again |
| Model not found | Run `!ollama list` and copy the exact name |
| VS Code can't connect | Check the URL, `/v1`, and that the Kaggle session is still on |
| Model forgets things or Cline fails on big tasks | Before Step 2, run `import os; os.environ["OLLAMA_CONTEXT_LENGTH"] = "32768"` |

## Important

- **Keep your URL private.** Anyone who has it can use your model. The API key `ollama` does not protect it.
- The URL changes every time you restart the tunnel.
- This is for learning and testing only, not permanent hosting.
- When finished, stop the Kaggle session to save your GPU hours.

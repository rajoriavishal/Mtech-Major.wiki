1. Install NVIDIA driver - done
2. Install CUDA Toolkit - done
3. Install cuDNN
4. Verify GPU with torch

5. Install Visual Studio Build Tools - done
6. Install Git - done

7. Install Python 3.10 -done
8. Create virtualenv - done
9. Upgrade pip stack - done

10. Install PostgreSQL 15 - done
11. Tune PostgreSQL memory
12. Install pgvector - done
13. Load AACT database - done
14. Validate AACT tables - done
15. Install PyTorch (CUDA) - done
16. Install transformers
17. Install PEFT
18. Install bitsandbytes
19. Install TRL
20. Install sentence-transformers

21. Install vLLM
22. Download Phi-3 Medium
23. Test LLM inference

24. Install FastAPI stack

28. Install Docker Desktop
29. Enable WSL2
30. Verify Docker GPU





## Ran Command in Windows Poweshell
`nvidia-smi`

From the output It is concluded:
From your output:

* Driver Version: 546.30 ✅
* CUDA Version: 12.3 ✅
* RTX 3060 6GB detected ✅
* GPU accessible in WDDM mode ✅

This means:

👉 You do NOT need to install CUDA Toolkit manually right now.

The NVIDIA driver already exposes CUDA 12.3 runtime, which is enough for PyTorch.


Python 3.14.3 ❌

PyTorch does NOT support Python 3.14.
It barely supports 3.12 properly.
LLM ecosystem is stable on 3.10 / 3.11 only.
This is why pip says:
> No matching distribution found for torch when tried to install

There are no wheels built for 3.14.

---

# 🔥 Fix Plan (Do This Exactly)

We will:

1. Install Python 3.10 (64-bit)
2. Recreate the virtual environment
3. Install PyTorch CUDA build

Do not try to force 3.14. It will break later anyway.

---

# STEP 1 — Install Correct Python Version

Go to:

[https://www.python.org/downloads/release/python-31013/](https://www.python.org/downloads/release/python-31013/)

Download:

👉 Windows installer (64-bit)

During installation:

☑ Add Python to PATH
☑ Install for all users
☑ Disable path length limit (at end)

Finish install.

---

# STEP 2 — Verify Correct Python Installed

Open new PowerShell (important — new window):

```bash
py -3.10 --version
```

You should see:

Python 3.10.13

---

# STEP 3 — Create Fresh Virtual Environment

Go to your project folder:

```bash
py -3.10 -m venv ctai_env
ctai_env\Scripts\activate
```

Verify:

```bash
python --version
```

Should now say:

Python 3.10.13

---

# STEP 4 — Upgrade pip

```bash
pip install --upgrade pip setuptools wheel
```

---

# STEP 5 — Install PyTorch CUDA

Now this will work:

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

---

# STEP 6 — Verify GPU Works

In Python:

```python
import torch
print("CUDA Available:", torch.cuda.is_available())
print("GPU:", torch.cuda.get_device_name(0))
print("Torch CUDA:", torch.version.cuda)
```

You must see:

CUDA Available: True
GPU: NVIDIA GeForce RTX 3060 Laptop GPU
Torch CUDA: 12.1

Perfect. This is exactly what we wanted.

You now have:

* ✅ Correct Python (3.10)
* ✅ Correct virtual environment
* ✅ PyTorch CUDA build
* ✅ GPU detected
* ✅ RTX 3060 working
* ✅ CUDA 12.1 active

Your ML foundation is solid.



# NEXT: Install Transformers + Quantization Stack

We now install everything required to:

* Load Phi-3
* Run in 4-bit mode
* Fine-tune later with LoRA

Activate your environment if not already:

```
ctai_env\Scripts\activate
```

---

## STEP 1 — Install Core Libraries

Run:

```bash
pip install transformers
pip install accelerate
pip install peft
pip install sentence-transformers
pip install safetensors
pip install trl
```

---

## STEP 2 — Install bitsandbytes (Critical for 4-bit)

On Windows, normal bitsandbytes often fails.

Try:

```bash
pip install bitsandbytes
```

If it fails, install Windows fork:

```bash
pip install bitsandbytes-windows
```

After installation, test it:

```python
import bitsandbytes as bnb
print("bitsandbytes loaded")
```

If that works → 4-bit quantization is ready.


# Loading LLM Model

Your GPU does NOT have enough VRAM for **Phi-3 Medium 4-bit fully on GPU**.

Even quantized, Medium is too tight for 6GB VRAM when using `device_map="auto"`.

This is expected on RTX 3060 6GB.

We fix this cleanly.

## (Strongly Recommended) — Switch to Phi-3 Mini

This is the correct model for your hardware.

Medium will constantly cause memory headaches during:

* Generation
* LoRA training
* Larger context windows

Mini is:

* ~3.8B parameters
* Much lighter
* Fast
* Stable on 6GB

---

## Use This Instead

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig

model_name = "microsoft/Phi-3-mini-4k-instruct"

bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.float16,
)

tokenizer = AutoTokenizer.from_pretrained(model_name)

model = AutoModelForCausalLM.from_pretrained(
    model_name,
    quantization_config=bnb_config,
    device_map="auto"
)

print("Mini model loaded successfully")
```

Perfect. Clean restart. Good discipline.

You now have:

* ✅ Python 3.10
* ✅ CUDA working
* ✅ PyTorch GPU working
* ✅ bitsandbytes installed
* ✅ Phi-3 Mini downloaded
* ✅ PostgreSQL + AACT running

Today we turn this into a **usable local LLM service**.

No theory. Execution.

---

# TODAY’S OBJECTIVE

By end of today you will have:

1. Phi-3 Mini loading correctly
2. Stable inference working
3. A reusable inference function
4. A FastAPI endpoint serving the model

Then your laptop becomes a real AI backend.

---

# STEP 1 — Reactivate Environment

Open PowerShell:

```bash
cd C:\Users\rajor
ctai_env\Scripts\activate
```

Confirm:

```bash
python --version
```

Should show 3.10.x

---

# STEP 2 — Load Phi-3 Mini Properly

Open VS Code.
Select correct kernel (ctai_env).

Run:

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig

model_name = "microsoft/Phi-3-mini-4k-instruct"

bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.float16,
)

tokenizer = AutoTokenizer.from_pretrained(model_name)

model = AutoModelForCausalLM.from_pretrained(
    model_name,
    quantization_config=bnb_config,
    device_map="auto"
)

model.eval()

print("Model ready.")
```

This should load quickly now (model already cached).

---

# STEP 3 — Test Inference

Run:

```python
prompt = "Explain what a Phase 2 clinical trial is in simple terms."

inputs = tokenizer(prompt, return_tensors="pt").to("cuda")

outputs = model.generate(
    **inputs,
    max_new_tokens=200,
    temperature=0.7
)

print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

If this works without crashing → GPU + model stable.

---

# STEP 4 — Create Reusable Inference Function

Now we make this production-ready.

Create a Python file:

```
llm_engine.py
```

Put this inside:

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig

model_name = "microsoft/Phi-3-mini-4k-instruct"

bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.float16,
)

tokenizer = AutoTokenizer.from_pretrained(model_name)

model = AutoModelForCausalLM.from_pretrained(
    model_name,
    quantization_config=bnb_config,
    device_map="auto"
)

model.eval()

def generate_response(prompt, max_tokens=200):
    inputs = tokenizer(prompt, return_tensors="pt").to("cuda")
    
    with torch.no_grad():
        outputs = model.generate(
            **inputs,
            max_new_tokens=max_tokens,
            temperature=0.7
        )
    
    return tokenizer.decode(outputs[0], skip_special_tokens=True)
```

Now test in Python:

```python
from llm_engine import generate_response

print(generate_response("What is a randomized clinical trial?"))
```

If this works → model layer complete.

---

# STEP 5 — Install FastAPI (If Not Done Yet)

Inside venv:

```bash
pip install fastapi uvicorn pydantic
```

---

# STEP 6 — Create API Server

Create:

```
app.py
```

Put this:

```python
from fastapi import FastAPI
from pydantic import BaseModel
from llm_engine import generate_response

app = FastAPI()

class PromptRequest(BaseModel):
    prompt: str

@app.post("/generate")
def generate(req: PromptRequest):
    response = generate_response(req.prompt)
    return {"response": response}
```

---

# STEP 7 — Run API

In terminal:

```bash
uvicorn app:app --reload
```

Open browser:

[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

You should see Swagger UI.

Test:

POST → /generate

Send:

```json
{
  "prompt": "Explain Phase 3 clinical trial."
}
```

If it returns model output → you officially have:

A local GPU-powered LLM API.

---

# What We Are NOT Doing Today

* No fine-tuning
* No pgvector yet
* No AACT integration yet
* No RAG yet

Today = stabilize model serving.

---

# If You Get CUDA OOM Today

Tell me immediately.

We’ll reduce:

* max_new_tokens
* use lower precision
* tweak attention cache

But Mini should be stable.

---

# Your Action Plan Now

1. Load Mini again
2. Test generation
3. Create llm_engine.py
4. Create FastAPI app
5. Run server
6. Confirm working

Do step 2 first and tell me:

Good — this is not a model issue.

This is a **Windows networking + Uvicorn reloader issue**.

Your log shows:

```
Started reloader process
```

But you do NOT see:

```
Started server process
Application startup complete
```

That means:

👉 The app crashed while importing `llm_engine`
👉 Or model loading is blocking the worker
👉 So the HTTP server never actually started

That’s why browser says:

> 127.0.0.1 refused to connect

The port is not actually open yet.

---

# Step 1 — Kill That Server

Press:

```
CTRL + C
```

Until it fully stops.

---

# Step 2 — Run Without Reload (Important)

Do NOT use `--reload` when loading large GPU models.

Run:

```bash
uvicorn app:app
```

No `--reload`.

---

# Why?

`--reload` creates two processes:

1. Reloader process
2. Worker process

With GPU models, this often:

* Double-loads model
* Causes memory conflict
* Crashes silently

For ML apps:

Never use `--reload` in development.

---

# Step 3 — Watch Console Carefully

When you run:

```bash
uvicorn app:app
```

You should see:

```
Started server process
Application startup complete.
Uvicorn running on http://127.0.0.1:8000
```

If instead it hangs at model loading, wait — first load takes time.

---

# Step 4 — If Still Refused

Run:

```bash
netstat -ano | findstr :8000
```

If nothing shows → server never started.

If something shows but wrong PID → something else is blocking port.

---

# Step 5 — Alternative Port (Just In Case)

Try:

```bash
uvicorn app:app --port 8001
```

Then open:

[http://127.0.0.1:8001/docs](http://127.0.0.1:8001/docs)

---

# Important Check

Look at your terminal right now.

Do you see:

```
Started server process
```

Or does it freeze after:

```
Warning: You are sending unauthenticated requests to the HF Hub.
```

If it freezes there, that means:

Your model is loading at startup.

That can take 30–60 seconds.

Be patient.

---

# Professional Tip

For production-grade ML servers:

Never load model inside global import when using reload.

Better pattern later:

Load model inside startup event.

But first let’s get it working.

---

Do this now:

1. Stop server
2. Run without `--reload`
3. Tell me exactly what console prints

We’ll fix based on that.


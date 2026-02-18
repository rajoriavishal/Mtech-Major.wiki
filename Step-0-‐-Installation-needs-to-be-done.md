1. Install NVIDIA driver - done
2. Install CUDA Toolkit
3. Install cuDNN
4. Verify GPU with torch

5. Install Visual Studio Build Tools - done
6. Install Git - done

7. Install Python 3.10 -done
8. Create virtualenv 
9. Upgrade pip stack

10. Install PostgreSQL 15 - done
11. Tune PostgreSQL memory
12. Install pgvector - done
13. Load AACT database - done
14. Validate AACT tables - done
15. Install PyTorch (CUDA)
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




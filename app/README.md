# flet-easy-manage-digital-ingest

## Setup Command Sequence

This was the command sequence used to create this repo.  Because `flet-easy` still has references to `colors`, not `Colors`, I had to fork that repo, fix it, and then install my VENV here using that corrected version.  Like so...  

```zsh
mkdir flet-easy-manage-digital-ingest
cd flet-easy-manage-digital-ingest
python3.12 -m venv .venv
code .
source /Users/mcfatem/GitHub/flet-easy-manage-digital-ingest/.venv/bin/activate
pip3 install git+https://github.com/SummittDweller/flet-easy.git
pip install --upgrade pip
fs init
```

> ## ⚠️ **NOTICE** ⚠️
>
> **Important:** The content below this notice is from the original repository's README.md file and may no longer be current or accurate.

---



# app
Dxs app template for FletEasy

# 🔥A Flet application with the [`Flet-Easy`](https://github.com/Daxexs/flet-easy) plugin.
An example of a minimal Flet application.

🗂️ Folder = app

To run the application:
```bash
flet run app/main.py.
```
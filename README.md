<p align="center">
  <img alt="TheMoeWay" src="docs/img/welcome.png" />
</p>

# Repository for [learnjapanese.moe](https://learnjapanese.moe) (TheMoeWay)

Made with Material for Mkdocs

# Running

**Nix/NixOS:**

```sh
git clone https://github.com/shoui520/shoui520.github.io.git && cd shoui520.github.io/
nix develop
mkdocs serve
```

**Debian:**

```sh
sudo apt install git python3 python3-venv
git clone https://github.com/shoui520/shoui520.github.io.git && cd shoui520.github.io/
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
mkdocs serve
```

**Mac:**

```sh
git clone https://github.com/shoui520/shoui520.github.io.git && cd shoui520.github.io/
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
mkdocs serve
```

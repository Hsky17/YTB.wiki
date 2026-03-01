# Required dependencies 
* Python (latest stable)

## Pip packages
**Its recommended you make a venv for your packages** but you can install system wide packages if you want

(_If using a fish shell use activate.fish_)
```bash
python -m venv /your/path/.venv/
source /your/path/.venv/bin/activate
```
```bash
pip install discord yt-dlp pynacl
```
## Arch Linux dependencies
```bash
sudo pacman -S python-discord yt-dlp python-pynacl
```

### Optional dependencies
* A text editor (Kate, Visual Studio Code, etc)

# Running 
* Head to the [Discord Developer Portal](https://discord.com/developers), create a application, obtain your token, and make a sharable link with permissions (I use bot scope and administrator permissions, but this can be limited to your choice)
* Invite the bot to the server with the link you created
* [Download the compressed release](https://github.com/Hsky17/YTB/releases) and extract
* Or `git clone` the repository
```bash
git clone https://github.com/Hsky17/YTB
```
- Enter the base directory
* Enter your token in `config.py`
```bash
python YTB.py
```

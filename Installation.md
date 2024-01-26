# Required dependencies 
* Python (latest stable)

## Pip packages
**Its recommended you make a venv for your packages** but you can install system wide packages if you want
```bash
python -m venv
source venv/bin/activate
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
* [download the compressed file from a release](https://github.com/Hsky17/YTB/releases) 
* `git clone` the repository
- Enter the base directory
* Enter your token in `config.py`
```bash
python YTB.py
```

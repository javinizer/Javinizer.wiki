## Install module tools

- [PowerShell 6 or PowerShell 7](https://github.com/PowerShell/PowerShell)
- [Python 3+ (64-bit)](https://www.python.org/downloads/)
  - The module calls `python3` on Linux

## Install module dependencies
```python
# python (Windows)
pip install cloudscraper
pip install pillow
pip install googletrans

# python (Linux)
pip3 install cloudscraper
pip3 install pillow
pip3 install googletrans
```

## Install the Javinizer module

Choose one of the methods below:

- Install the module directly from [PowerShell Gallery](https://www.powershellgallery.com/packages/Javinizer/).
```powershell
# Install the module from PowerShell gallery (This will install the latest version by default)
PS> Install-Module Javinizer

# Update the module to the newest version from PowerShell gallery
PS> Update-Module Javinizer
```

- Clone the repository or [download the latest release](https://github.com/jvlflame/Javinizer/releases)

```powershell
# Import the module (you will need to run this every time you open a new shell)
PS> Import-Module ./Javinizer.psm1

# Or add the module files to your appropriate PowerShell version module path
PS> $env:PSModulePath
```
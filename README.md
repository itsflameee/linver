<div align="center">
  <img src="https://github.com/itsflameee/linver/blob/master/examples.png?raw=true" alt="banner" width="50%" />
  <h1><b>linver</b></h1>
</div>

winver, but for Linux

## Install
### any distro:
1. install dependencies:
*Arch-based*:
```bash
sudo pacman -S qt6-base 
```

*Debian-based*:
```bash
sudo apt update && sudo apt install -y qt6-base-dev 
```

*Fedora*:
```bash
sudo dnf install -y qt6-qtbase-devel 
```

2. install [linver](https://github.com/itsflameee/linver/releases)

3. run linver:
```bash
linver
```

### Arch Linux
```bash
yay -S linver 
```
or
```bash
paru -S linver 
```

## Build
### any distro:
1. install build dependencies:
*Arch-based*:
```bash
sudo pacman -S base-devel cmake ninja qt6-base
```

*Debian-based*:
```bash
sudo apt update && sudo apt install -y build-essential cmake ninja-build qt6-base-dev
```

*Fedora*:
```bash
sudo dnf install -y gcc-c++ cmake ninja-build qt6-qtbase-devel
```

2. clone and build [linver](https://github.com/itsflameee/linver):
```bash
git clone https://github.com/itsflameee/linver.git
cd linver
cmake -B build -G Ninja
cmake --build build
```

3. run linver:
```bash
./build/linver
```

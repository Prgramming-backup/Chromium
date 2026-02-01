# Chromium
Passion Project build degoogled chromium for android
Hi Everyone this is a passion project to build android stable chromium build from source . Mostly its for me so when I forget in the future how to build it again.

It uses linux Shell script for building so Windows is a big No no, maybe wsl but that would be slow as it need 2 hrs to compile the browser.

Requirements:

OS: Ubuntu 22.04 / 20.04 or Debian 12
CPU: x86_64
RAM: 16 GB recommended (8 GB minimum)
Disk space: 100–150 GB
Internet: 30–40 GB download

1-Install Requirements:

  sudo apt update
  sudo apt install -y
  git python3 python3-pip python3-venv
  curl wget unzip build-essential clang
  pkg-config libglib2.0-dev libnss3-dev
  libx11-dev libxcomposite-dev libxcursor-dev
  libxdamage-dev libxrandr-dev libxss-dev
  libxtst-dev libdbus-1-dev libgtk-3-dev
  libpulse-dev libcups2-dev libpci-dev
  libkrb5-dev lsb-release

2-Install Depot Tools

  cd ~
  git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
  echo 'export PATH="$HOME/depot_tools:$PATH"' >> ~/.bashrc
  source ~/.bashrc
  # Verify installation
  gn --version

3-Build chromium Source with hooks //you can run without hooks its faster but not safe with --nohook

  mkdir -p ~/chromium && cd ~/chromium
  fetch android
  
  4-Sync Dependency:
  
  cd src
  gclient sync

5-Check Stable Branch Code:

  git branch -r | grep branch-heads
  
  6-Install Android build Dependency:
  
  build/install-build-deps-android.sh

7-Verify installation:

  echo $ANDROID_SDK_ROOT
  echo $ANDROID_NDK_ROOT

8-Configure Build (GN args):

  mkdir -p out/Default
  gn args out/Default
  Paste the following:
  target_os = "android"
  target_cpu = "arm64"
  is_debug = false
  is_official_build = true
  android_channel = "stable"
  enable_nacl = false
  symbol_level = 0
  blink_symbol_level = 0
  use_jumbo_build = true

9-Gnerate Build Files:

  gn gen out/Default
  
  10-ild Chromium APK:
  
  ninja -C out/Default chrome_public_apk


Locate APK:

  ls out/Default/apks/
  
  Install APK on Android:
  
  sudo apt install adb
  adb devices
  adb install -r out/Default/apks/ChromePublic.apk

---End of Guide--

# Awesome macOS command-line scripts
Find more at [here](https://github.com/herrbischoff/awesome-macos-command-line)

1. More watch-files
```sh
echo kern.maxfiles=65536 | sudo tee -a /etc/sysctl.conf
echo kern.maxfilesperproc=65536 | sudo tee -a /etc/sysctl.conf
sudo sysctl -w kern.maxfiles=65536
sudo sysctl -w kern.maxfilesperproc=65536
ulimit -n 65536
```

2. Display full path on Finder
```sh
defaults write com.apple.finder _FXShowPosixPathInTitle -bool YES;killall Finder
```

3. Display hidden files and folders on Finder:
```sh
defaults write com.apple.finder AppleShowAllFiles -bool true;killall Finder
```

4. Decrease delay on display the Dock
```sh
defaults write com.apple.dock autohide-time-modifier -float 0.2;killall Dock
```

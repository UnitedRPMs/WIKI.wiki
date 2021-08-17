## Command Line Setup

**For Fedora 33-35:**

```
1) sudo dnf -y install https://github.com/UnitedRPMs/unitedrpms/releases/download/19/unitedrpms-$(rpm -E %fedora)-19.fc$(rpm -E %fedora).noarch.rpm
```

## How to import our gpg key

Our GPG key is integrated in every `unitedrpms-*.noarch.rpm` package. You can also import it manually:

```
# sudo rpm --import https://raw.githubusercontent.com/UnitedRPMs/unitedrpms/master/URPMS-GPG-PUBLICKEY-Fedora
```

## How to check if your rpm is compromised?

You can (*and must if feel doubts!*) check the GPG signature and hash sums of every package. Examples:

```
# rpm -K https://github.com/UnitedRPMs/unitedrpms/releases/download/19/unitedrpms-$(rpm -E %fedora)-19.fc$(rpm -E %fedora).noarch.rpm
```

 If all goes well, the following message is displayed: md5 gpg OK. This means that the signature of the package has been verified, and that it is [not corrupt](https://www.centos.org/docs/5/html/Deployment_Guide-en-US/s1-check-rpm-sig.html). 

## Useful packages

Video playback:
```
# sudo dnf update
# sudo dnf install vlc mpv ffmpeg celluloid
```

Complete Gstreamer framework with all codecs:

```
# sudo dnf install gstreamer1-{libav,plugins-{good,ugly,bad{-free,-nonfree}}} --setopt=strict=0
```

Chromium,Opera and Brave with HTML5 Multimedia support:

```
# sudo dnf install chromium-freeworld opera brave
```

Gradio - superb playbox with the radiostations from around the world
```
# sudo dnf install gradio
```

Need to work or relax with multimedia? No problemo

```
# sudo dnf install kdenlive openshot cinelerra kodi obs-studio spotify-client handbrake devede deedbeef winff videomorph curlew

```
-----

# [Website](https://unitedrpms.github.io/)


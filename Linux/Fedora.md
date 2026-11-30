

# FPrint-d
https://www.bing.com/search?q=fedora%20getting%20the%20finger%20print%20reader%20working%20on%20a%20lenovo%20E14%2027c6%3A55a4&qs=n&form=QBRE&sp=-1&ghc=1&lq=0&pq=fedora%20getting%20the%20finger%20print%20reader%20working%20on%20a%20lenovo%20e14%2027c6%3A55a4&sc=0-72&sk=&cvid=72775ABDC2834FD9A63BA3FD84615E6F

```
git clone https://github.com/jith/goodix-55a4-fingerprint.git
```



# Getting the Goodix 27c6:55a4 Fingerprint Reader Working on Fedora Lenovo E14

**The Lenovo E14 27c6:55a4 fingerprint sensor is not officially supported in Fedora’s core repos, but you can enable it using community-built libfprint patches and firmware from GitHub.**

## 1. Confirm your hardware

First, verify your sensor ID:

BashCopy

`lsusb | grep 27c6   `

You should see:

CodeCopy

`ID 27c6:55a4 Shenzhen Goodix Technology Co.,Ltd. Goodix FingerPrint Device   `

If this matches, your system has the Goodix 55a4 sensor [![Github](https://services.bingapis.com/favicon?url=github.com)Github+1](https://github.com/jith/goodix-55a4-fingerprint).

## 2. Why it’s not working out of the box

Fedora’s default `libfprint` does not include the Goodix 55a4 driver. Lenovo’s proprietary driver is only available as a `.deb` for Windows, so Linux users rely on third-party builds [![Fedora Discussion](https://services.bingapis.com/favicon?url=discussion.fedoraproject.org)Fedora Discussion](https://discussion.fedoraproject.org/t/how-to-get-the-fingerprint-reader-to-work/92420).

## 3. Recommended community solutions

### Option A — **jith/goodix-55a4-fingerprint** (Arch-based, manual on Fedora) [![Github](https://services.bingapis.com/favicon?url=github.com)Github](https://github.com/jith/goodix-55a4-fingerprint)

- **What it provides:** Patched `libfprint`, Goodix firmware, flash tool, install/enroll scripts.
    
- **Steps:**
    
    1. Install build deps: `dnf install meson opencv openssl libgusb` (plus `libfprint` source).
        
    2. Clone repo:
        
        BashCopy
        
        `git clone https://github.com/jith/goodix-55a4-fingerprint.git   `
        
    3. Follow `README.md` to build and install.
        
        - Requires manual meson build on Fedora (untested).
            
        - Flash firmware with provided tool (warn: can brick reader if done incorrectly).
            
    4. Enroll fingerprints:
        
        BashCopy
        
        `fprintd-enroll myuser   `
        
    5. Test with `sudo` and lock screen.
        

**Caution:** This is unofficial; Fedora updates may break it.

### Option B — **Hydrogell/goodix-27c6-55a4-fingerprint-linux** [![Github](https://services.bingapis.com/favicon?url=github.com)Github](https://github.com/Hydrogell/goodix-27c6-55a4-fingerprint-linux)

- **What it provides:** Meson build system for `libfprint`, one-command install scripts.
    
- **Steps:**
    
    1. Clone repo:
        
        BashCopy
        
        `git clone https://github.com/Hydrogell/goodix-27c6-55a4-fingerprint-linux.git   `
        
    2. Run `./install.sh` (or `meson-build-libfprint.sh` for manual build).
        
    3. Use `fprintd-enroll` to register fingerprints.
        

**Note:** As of mid‑2026, no Fedora COPR package exists for 55a4; this repo is the “later” fix [![Github](https://services.bingapis.com/favicon?url=github.com)Github](https://github.com/Hydrogell/goodix-27c6-55a4-fingerprint-linux).

## 4. Fedora-specific notes

- **COPR repos** for Goodix are currently for 55b4 and 550a, not 55a4 [![thetechwolfcave.wordpress.com](https://services.bingapis.com/favicon?url=thetechwolfcave.wordpress.com)thetechwolfcave.wordpress.com](https://thetechwolfcave.wordpress.com/2026/02/03/enable-fingerprint-login-on-thinkpad-e14-gen-5-fedora-linux-step-by-step-guide/).
    
- If you have a **Fedora Kinoite** or other Fedora release, you may need to manually build from source, as per the GitHub repos above [![Github](https://services.bingapis.com/favicon?url=github.com)Github+1](https://github.com/jith/goodix-55a4-fingerprint).
    
- Always back up your firmware before flashing.
    

## 5. Risks and warnings

- **Firmware flashing** can brick the reader and remove Windows fingerprint login [![Github](https://services.bingapis.com/favicon?url=github.com)Github](https://github.com/jith/goodix-55a4-fingerprint).
    
- **Fedora updates** may remove or break the community packages.
    
- **No official support** — community builds are experimental.
    

**Recommendation:**  
Start with the Hydrogell repo for Fedora if you want a single-script build, or use the jith repo if you want the most complete firmware + driver set. Always test on a non‑production system first, and keep firmware backups.
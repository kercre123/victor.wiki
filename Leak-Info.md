I may as well also make another helpful pinned message explaining the stuff we have and what we can do with it.

## **What has been leaked:**
1. `victor` (https://github.com/kercre123/victor)
  - Contains the code that makes Vector Vector. vic-anim, vic-engine, etc. Everything in his `/anki` folder. Updated all the way up until 2.0.1.6076 (latest).
  - I have uploaded every tag and branch. It is a full clone.
2. `vicos-oelinux` (https://github.com/kercre123/vicos-oelinux)
  - Contains the Yocto code for the underlying OS, OTA-building code, and signing keys.
  - `victor` is a submodule.
  - I have uploaded the keys. We do not have passwords for them.
3. `victor-animation-assets` (https://github.com/kercre123/victor-animation-assets)
  - Contains each animation packed into tarballs.
  - There is a branch for each major release (in the branches folder, not as actual Git branches). `trunk` is what the source code uses when building.
4. `victor-audio-assets` (https://github.com/kercre123/victor-audio-assets)
  - Contains each Vector sound.
  - There is one folder for macOS, one for Vector.
5. Build dependencies (https://github.com/kercre123/anki-deps)
  - I was given a macOS `~/.anki` folder. This contains the toolchain (`vicos-sdk`) and the WWise SDK.
  - I figured out how the toolchain was built and built it for Ubuntu 16.04 too. The macOS one exists in the `macos` branch.
  - `victor` will clone this to `~/.anki` and put some other stuff (like CMake and Go) in there.
## **What we can do:**
1. Build Vector's code and make modifications to it.
2. Deploy this code to an OSKR or dev unlocked bot.
- We CANNOT modify the code on a regular production bot just yet.
## **Description of the keys:**
(use this message as a guide: https://discord.com/channels/527874754342944770/573889163070537750/1295809431979819150)
- `qtipri.encrypted.key` - used to prod-sign the bootloader so a prod ABOOT can load it
- `ota_prod.key` - used to sign the manifest.ini in an OTA update file
- These are both password protected.
## **Password details:**
- We know that Anki used 1Password to generate and store the keys.
- We know the password used to sign an OSKR bootloader:
```
annul-burl-zq-flew-hack-owe-phil-triton-pk
```
- The prod key passwords would be similar to this. 6-9 words separated by dashes.
- Wordlist: https://1password.com/txt/agwordlist.txt
- Syllables list: https://1password.com/txt/agsyllables.txt
- When you are creating a wordlist for cracking, start with the wordlist then append the syllables list to it. Then add every two-letter combo.
||it would be cool if someone leaked it :3||
# AppleHDA back in Tahoe

AppleHDA.kext has been removed starting with macOS Tahoe beta 2 and is unlikely to be included in future versions. AppleHDA.kext provides sound support to the operating system. It is required for integrated audio to work with AppleALC.kext.

It has an important role in the interaction between macOS and the sound device:

- Enables macOS to detect sound devices built into the hardware (e.g., speakers or headphones).
- Reads the Layout-ID value from the firmware, which is a unique identifier for the sound configuration of each specific Mac model.
- Based on the Layout-ID, loads sound maps specific to each Mac.

In older versions of macOS, ways were developed to patch AppleHDA.kext to make sound work on chips not supported by Apple. More recently, tools have been developed to inject sound support through the kernel, avoiding the need to modify AppleHDA.kext directly. The most commonly used tool is AppleALC.kext, created by the OpenCore team (vit9696 is the original author), which allows us to have native audio in macOS with codecs not supported by Apple without modifying the file system. It works next to AppleHDA.kext. For this reason, integrated audio is lost when AppleHDA.kext doesn't exist.

Last Intel Macs have a T2 chip that handles audio features and do not need AppleHDA.kext. Since all Mac models that can be upgraded to macOS Tahoe have a T2 chip, Apple has acted in its usual manner, removing elements that are not required by supported models.

Without AppleHDA.kext or AppleALC.kext, the ability to use digital audio through the graphics card outputs (HDMI or DisplayPort) is retained because this system relies on other kexts. But those who don't have this option lose audio through the motherboard chip since Tahoe Beta 2.

<p align="center">✹ ✹ ✹</p>

### 🆕 December 2026: IOAudioHDA

[IOAudioHDA](https://github.com/chris1111/IOAudioHDA), developed by *chris1111*, is a kernel extension that drives Intel High Definition Audio controllers and codecs directly. It is a single kext that loads from your EFI folder:

- Support from Big Sur to Golden Gate.
- It is not a Lilu plugin and patches nothing.
- It does not need AppleALC or AppleHDA. IOAudioHDA does not use AppleHDA at all.
- It does not need layout-id in the config.plist file.
- It does not touch the system volume. Nothing is installed in /System or /Library/Extensions.
- SIP can stay fully enabled.
- USB audio keeps working alongside it.
 
 Instructions:

- Copy IOAudioHDA.kext to EFI/OC/Kexts.
- Add it in Kernel → Add. It has no Lilu dependency.
- alcid= and layout-id are not needed, and SIP can stay fully enabled.
- Reboot.
- Line Out and Internal Speakers appear in the Sound settings, and Headphones appears when you plug them in.

### October 2026: SimpleHDA (only on macOS Tahoe)

[SimpleHDA.kext](https://github.com/laobamac/SimpleBCM/), developed by *laobamac*, is a kernel extension and a Lilu plugin. It can be used with OpenCore or Clover, injected at startup just like other kexts.

Instructions:

- Open your EFI partition.
- Add SimpleHDA.kext to the Kexts folder (AppleALC.kext must also be present).
- In your config.plist, enable AppleALC.kext and add SimpleHDA (AppleALC should come before SimpleHDA; both must follow Lilu, which should always be first).
- In your boot arguments (`NVRAM → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`), add `keepsyms=1 shda-lang=en`.
- Ensure that your audio `layout-id` is defined in only one place: either in your boot arguments (`NVRAM → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`) as `alcid=xx`, or under DeviceProperties (e.g., `PciRoot(0x0)/Pci(0x1F,0x3)` → `layout-id` | Data | `xxxxxxxx`).
- Restart your system.

Go to the source repo and read the README (there is an English version).

I’ve tested it, and it works very well. As for the language in which the sound sources are displayed, it defaults to Chinese unless you add the boot argument `shda-lang=en`, in which case they appear in English. You can also configure other languages—for example, `shda-lang=es`, and so on.

<p align="center">✹ ✹ ✹</p>

### Alternative Solution: USB Audio Chips

Many audio devices that connect to a USB port work natively on macOS; they don't require AppleHDA. I've tried Sound Blaster Play! 3, currently priced at around €15, and it works perfectly on the beta versions of macOS Tahoe. Of course, it also works on the previous macOS versions I've tested it on: Sequoia, Sonoma, and Ventura.

Disadvantages:

- Slightly higher CPU usage than the motherboard chip.
- Only two connections: speakers (headphones) and microphone, sufficient for most users, but not all.

### Recover motherboard audio: MyKextInstaller and FusionHDA

Developers have been looking for a way to reinstall AppleHDA.kext, extracted from Tahoe Beta 1 or Sequoia installation. It's not a simple task since this kext must be located in /System/Library/Extensions, which by design is a non-writable folder.

[OCLP](https://github.com/dortania/OpenCore-Legacy-Patcher) team is working on a patch that will be applied similarly to current root patches. Still in a beta stage, it's not yet viable for end users.

*Mald0n* has [FusionHDA](https://olarila.com/topic/49621-fusionhda-hd-audio-for-intel-macos-and-hackintosh), a modern AppleHDA-like audio kernel extension for macOS and Hackintosh systems. It's a Lilu plugin and it doesn't require AppleALC. <br>
On the Intel target, FusionHDA handles codec profile selection and audio routing with its embedded AppleHDA stack.

Instructions:

- Load Lilu.kext before FusionHDA.kext under Kernel → Add
- Disable AppleALC.kext in that EFI
- The alcid boot argument still works: FusionHDA reads it directly.

*Mirone* has [MyKextInstaller](https://github.com/Mirone/MyKextInstaller). It allows you to recover AppleHDA.kext. Although it's on GitHub, source code isn't yet available. The interface is simple and user-friendly, making it very easy to use. As an added benefit, you can also download AppleHDA.kext along with the app. It modifies the system volume and rebuild kernel collections.

### Requirements for MyKextInstaller

MyKextInstaller allows you:

- get back sound from the built-in audio hardware by reinstalling AppleHDA.kext (extracted from first Tahoe beta) or a different audio kext.
- restore the system to the last unmodified system image (last sealed snapshot) to undo the process.

Requirements:

- Tahoe Kernel Debug Kit. If the same macOS version exists (e.g., `Kernel Debug Kit 26.2 build 25C56` for `macOS Tahoe 26.2 build 25C56`), that's the one to use. If it doesn't exist because Apple hasn't released it yet, use the closest previous version.
- AppleALC version 1.9.5 or later in the OpenCore Kexts folder and in config.plist (as usual)
- config.plist: csr-active-config=03080000 (SIP partially disabled)
- AppleHDA.kext extracted from the KDK. The default path is
`/Library/Developer/KDKs/<KDK_version-and-build.kdk>/System/Library/Extensions/AppleHDA.kext`

**Note**: AppleHDA.kext that exists in the macOS 15 Sequoia installation also works.

### MyKextInstaller screenshot

Simple interface. The app is now signed and notarized, so you will no longer see 'Move the application to the trash' message.

![MKI](Img/MKI.png)

### Reminder

If using MyKextInstaller, upgrading or reinstalling macOS Tahoe will lose these changes and you'll need to reinstall AppleHDA.kext again.

Here's a quick FAQ about the auto-updating MultiMC pack.

### What is it?

It is a normal MultiMC modpack that simply launches [packwiz](https://github.com/comp500/packwiz), a mod handling tool on every start. That means it will add and update any mods according to what I specify in [pack.toml](https://github.com/Madis0/fabulously-optimized/blob/main/Packwiz/index.toml) file.

### How to install it?

The same way you would install any other MultiMC modpack - download the zip and drag to MultiMC window.

### Why are you not distributing it in Curseforge?

* To keep it visible in files list, I'd have to reupload it every time I update the pack, which is often unnecessary.
* It is still experimental and may have unexpected issues or variances from the normal packs I distribute (Curseforge and MultiMC)
* It may not actually [support the mod developers via downloads](https://support.curseforge.com/en/support/solutions/articles/9000197898-rewards-program-terms-of-service#1.-Description-of-Rewards-Program) so I'd prefer if only a limited amount of technical users use it.

### So why did you make this at all?

* Because MultiMC doesn't have this yet, see their issues [#2640](https://github.com/MultiMC/MultiMC5/issues/2640) and [#3037](https://github.com/MultiMC/MultiMC5/issues/3057)
* Because the developer is planning to make an installer using the same system for the vanilla launcher as well, which I definitely want for FO
* Because it was suggested for FO previously, where an user wanted to upgrade without needing to have a separate profile

### What happens if a new version of Minecraft is released?

That's the time when you'll have to download a new version of the MultiMC pack, because packwiz cannot edit the pack itself just yet. Or you could just update the Minecraft/Fabric versions on the pack manually. 

Eventually I might consider keeping the latest mods per MC version available, but for now FO 2.1.x is in beta anyways 🤷

### Can I ignore some of the mods?

See [issue #81](https://github.com/Madis0/fabulously-optimized/issues/81) for a current workaround and [packwiz issue #6](https://github.com/comp500/packwiz-installer/issues/6) for planned addition.
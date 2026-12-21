# Briefly
- Yes, you can use it for precise archival at magnetic flux level (see [this FAQ](http://nestorovic.eu/ride/html/faq_createStreams.html)).
- Yes, it can _directly_ work with KryoFlux (starting with 1.6 also for direct writing, no DTC needed).
- Yes, it can _directly_ work with Greaseweazle (no Python needed).
- Yes, it can access internal floppy drives on your PC.
- Yes, this Windows XP application is confirmed to work in Linux via Wine (see [this FAQ](http://nestorovic.eu/ride/html/faq_linux.html)).
- No, I don't use AI as a tool for programming – not a single line since this project started in 2014 has been written or advised by the AI.

# Introduction (aka. "Why and What For")
It all started in Spring of 2014 when I, for a reason which I no longer remember, wanted to access 3.5" floppies of an 8-bit ZX Spectrum computer clone (branded _Didaktik_) on a modern PC. I already knew that this was possible as I saw (and worked with) several PC-designed special utilities to create images of floppies of Atari ST, CP/M, etc. The utilities had poor interfaces (if any) and very limited possibilities on how to manipulate files (they were rather dump tools instead of disk explorers). I knew there existed the [OmniFlop](http://www.shlock.co.uk/Utils/OmniFlop) tool for… well, I don't know – I never managed to run it due to strange (yet free) licencing and the author not responding to my e-mail requests to get a licence. But as far as I know, it should be another pure dump tool. I knew there existed the [SamDisk](http://simonowen.com/samdisk) tool which I worked with until then as it offered soft-grained possibilities on creating images of floppies, including the _heavily copy-protected ones_!

I liked that idea of OmniFlop bridging floppy formats of dozens of disk operating systems (DOSes), although not really understanding them (recall, its a dumping tool). I also liked the clear usage of SamDisk and its possibility to work with even copy-protected floppies. I liked the specialized tools that could (in more or less cumbersome way) extract the files of "their" floppies by _understanding_ the floppy contents. So I asked myself: _Has anyone already combined everything together?_ If yes, I unfortunately couldn't find such application.

# The Real and Imaginary Disk Editor (RIDE)
As I was missing something in each application I tried, I created my own one and named it _Real and Imaginary Disk Editor_ (or simply _RIDE_). It serves for direct access to filesystems of legacy platforms, including the once very popular MS-DOS. The filesystems can be stored both on physical floppies and in images (hence the name "real and imaginary"). RIDE is suitable for both novice and expert users in a given platform. Novice users will find it easy to use for their early experimentations, while expert users will appreciate its advanced features that facilitate direct data modification and recovery. If the DOS you need is not implemented, you at least can access the floppy at the sectors level, or implement it yourself and then ideally commit the result to this repository, so that we all can benefit from your efforts.

![image](http://nestorovic.eu/ride/ridePreview1.png)

# Beginning at the Lowest Level
Now on how it functions. The access to your data may begin at the _magnetic flux_ level either through [supported devices](https://nestorovic.eu/ride/html/faq_realFdd.html) (like KryoFlux or Greaseweazle V4.x) or through disk images that can represent the fluxes (like KF Streams, SuperCard Pro, or HxC2001). I have implemented several decoding algorithms in RIDE to extract zeros and ones from the magnetic record (note that they are actually not my inventions – adopted from elsewhere and authors credited in algorithm names). Each of the algorithms has a different ratio of speed and robustness, and is thus suitable for different levels of corruption in the data (for instance, a fast algorithm deciphers well a good signal but is more likely to fail when a "surprise" occurs in the signal).

The lowest level can be viewed by right-clicking a track in the _Track Map_ tab, as the following figure shows.

<img width="961" height="1217" alt="image" src="https://github.com/user-attachments/assets/fba0ca80-b30b-4a7c-91b5-def406c24de0" />


# Working with Sector Data
With zeros and ones extracted from magnetic fluxes, the binary must be _decoded_ to discover the structure of a track. RIDE currently supports only the widespread MFM encoding but others are to come. Another way how to come to this point is by opening an image with or without explicit track layout (*.hfe, *.ipf, *.dsk, *.ima, *.img, *.raw, etc.).

The _Track Map_ tab shows the structure of the open disk, possibly with a real timing that is occuring on the disk. By right-clicking a track or a sector, you can navigate to that track or sector to see its content in hexa-mode, rescan a track, or eventually "mine" a track.

<img width="1021" height="955" alt="image" src="https://github.com/user-attachments/assets/1aa38154-08a3-4d7f-88bf-6fdab606951f" />


"Mining" is a fancy name for an operation to recover corrupted data by brute force. You set the mining target (for instance, that all DOS standard sectors must be healthy, as in the image underneath this paragraph) and a method how to approach the target. There's currently just one method of repetitively reading the erroneous track until the target is eventually met. Simple as it really is, this method allowed me to save data from many disks – I launched the mining and gained both hands free (and all the time) to play with the pressure of drive's heads, their position, and/or floppy disk angle. Until, suddenly, the mining ended and I knew I got the track saved!

<img width="887" height="870" alt="image" src="https://github.com/user-attachments/assets/c83dced7-b584-4c99-902c-00f1c6836dd0" />


# Disk Operating Systems
Knowing the structure of tracks, RIDE attempts to recognize sectors. When first opening a disk, each disk operating system (DOS) from a list I call the _recognition sequence_ gets crack on the disk to see "if the sectors look familiar." RIDE then uses the first DOS in the sequence that "finds the disk familiar" to mediate access to stored data. The recognition sequence can of course be adjusted ([see FAQ](https://nestorovic.eu/ride/html/faq_recognition.html)).

The policy of DOS implementations in RIDE ([see FAQ](https://nestorovic.eu/ride/html/faq_supportedSystems.html)) is to not hide anything from the user: boot sector(s), FAT items, directory entries, hidden files, file attributes and other information is all at your disposal.

<img width="1099" height="1627" alt="image" src="https://github.com/user-attachments/assets/e17bc3f6-728d-498f-8efb-7583306cc095" />


# Writing
Up to this point, I presented mostly reading capabilities. However, the flow of actions can also be reverted and RIDE can become a disk creator. There are virtually two ways how to let it create a disk – either by custom composition or by dumping an existing disk.

Creating a disk with custom content means (1) formatting a disk using one of implemented DOSes ([see FAQ](https://nestorovic.eu/ride/html/faq_formatFloppy.html)), (2) dragging and dropping files/directories into the _File Manager_ tab, (3) expert users will find authoring the remainder of the disk interesting (boot sector, non-standard track layouts, directory tweaks, etc.), and (4) pressing _Disk → Save_ to save all the modifications ([see FAQ](https://nestorovic.eu/ride/html/faq_saveFloppy.html)). RIDE eventually resorts as low as to magnetic fluxes to write each track onto a new disk, standing to its name that be it real or imaginary.

<img width="906" height="1195" alt="image" src="https://github.com/user-attachments/assets/73aecd25-90be-400a-a5c4-f05120165352" />

Dumping is the second way of creating a disk. A typical scenario of a collecting archivist like me is to have a real disk as the source and a suitable image disk as the target ([see FAQ](https://nestorovic.eu/ride/html/faq_floppy2image.html)). However, the combinations of source and target aren't limited and you can dump anything into virtually anything else – naturally, as long as the latter can account for all features of the former. This makes RIDE quite a unique converter between images ([see FAQ](https://nestorovic.eu/ride/html/faq_convertImage.html)).

<img width="1088" height="1133" alt="image" src="https://github.com/user-attachments/assets/3424198d-ddb5-496d-8cb5-f3dade5c2565" />


# Summary

Here I'd like to pinpoint some highlights that RIDE can offer for your retro-computing archeology:

- It attempts to bridge the gap between classical "import/export application" and a data recovery tool in the realm of free software.
- It automatically recognizes the [disk operating system](https://nestorovic.eu/ride/html/faq_supportedSystems.html) (DOS) and corresponding disk format without user's intervention (though the user may step in). Just insert the disk, access it via RIDE and immediatelly work with the files.
- It supports [various real devices](https://nestorovic.eu/ride/html/faq_realFdd.html) connected locally, such as KryoFlux or Greaseweazle.
- It doesn't make assumptions about track layout – even non-standard tracks can be read/written/formatted.
- It doesn't attempt to shield you from any information available in a given filesystem – even critical values are at your disposal (look for _Advanced_ sections; if you mess them up, then unfortunately _you_ fix them).
- It allows you to at least browse, edit, and eventually dump sectors of unsupported filesystems.
- It supports high-DPI screens in Windows (no blurring).
- It is portable, has minimal system requirements, and doesn't depend on third-party libraries – Windows native libraries is all that you need (my oldest testing environment is thus a 1990's desktop with MMX processor, 80 MB RAM, and running Windows XP).
- It [can run in Linux](https://nestorovic.eu/ride/html/faq_linux.html).

# What Happened to the Source Code?
This application has pioneered advanced data recovery of corrupt floppies and general low-level access to various devices. It has found its audience among enthusiasts, collectors, archivists, as well as curious newcomers to the realm. Since I started this project in 2014, I didn't expect it would grow that big and that I still would work on it in 2026. And foremost that I still would enjoy working on it! As of current 2026, twelve years of (sometimes exhaustive) research have been put in this application and the source code been given for free in the hope that it will be useful as a complete (and similarly exhaustive) study material of the full cycle from abstract file in the user interface down to concrete spot on the magnetic surface.

The advent of AI programming bots has, however, put halt to this idea. Becoming more compliant with each new version, they give the ability to "program" even to individuals with little to no previous knowledge of programming and/or technical background. To prevent RIDE from serving as a basis for such uninformed attempts to decades old floppies, RIDE has temporarily become a closed-source project. I plan to re-open the code once the bots have improved substantially (my own experimentations, again as of 2026, show we regrettably are not there yet). Until then, RIDE is still free to anyone and is still portable without third-party dependencies – just as was the first version back in 2014.

What do you thing about this step? PM me and let me know your opinion.

# Frequently Asked Questions
Here is just a list of the _really_ frequent ones. The full list can be accessed through _Help → FAQ_ or [here on-line](http://nestorovic.eu/ride/html/faq.html).
- [What filesystems are supported?](http://nestorovic.eu/ride/html/faq_supportedSystems.html)
- [How do I access a real floppy?](http://nestorovic.eu/ride/html/faq_accessFloppy.html)
- [How do I create an image of a real floppy?](http://nestorovic.eu/ride/html/faq_floppy2image.html)
- [How do I dump an image back to a floppy?](http://nestorovic.eu/ride/html/faq_image2floppy.html)
- [How do I format a realy floppy?](http://nestorovic.eu/ride/html/faq_formatFloppy.html)
- [How do I convert one image to another?](http://nestorovic.eu/ride/html/faq_convertImage.html)
# Contributing
You can contribute in two ways by either _giving me a suggestion on improvement_ (if you found a bug or want a new feature), or _implementing a DOS in which you feel you are an expert_ (you know the structure of the disk, how files are stored on it, how to eventually tweak the filesystem, how to verify the disk is intact, etc.).

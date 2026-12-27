### How Far Can Kernel Latency Be Controlled on Windows 11?

If my previous repository ([Win11-Optimize-MuraiVaccine](https://github.com/dayblossom/Win11-Optimize-MuraiVaccine)) represents the finished dish served on the table, this repository is the chef's knife that makes it possible.

#### The Journey: From Browser Benchmarks to the OS Kernel

I am simply an ordinary gamer who accumulated system tweaks one by one over the years just to make games run smoothly. Without deep academic background or formal theoretical training, I stumbled upon web browser benchmarks one day and was surprised to see unusually high scores and flat 0.0ms VSYNC lines on my everyday setup.

Curious about whether these results were normal and why they happened, I started researching on my own and opened a YouTube channel ([DayBlossomSR](https://www.youtube.com/channel/UCyTq8dn2if1MZ7Ef70OyiUg)) as a personal window to share the data and see how others reacted. As the channel remained quiet with little feedback, I stepped into GitHub for the first time just a few days ago to document these browser benchmark logs. During that process, I realized I had missed the most fundamental piece at the very beginning: proving the integrity of the OS kernel itself. Had I caught this first, every browser and VSYNC result on my channel would have stood on even more solid ground. Instead of holding back to fit my strict upload roadmap, I decided to publish this standalone repository and video right away, as this kernel-level data holds independent value on its own.

#### Kernel Latency Verification (LatencyMon)

Tests were conducted on a daily-driver Windows 11 Pro (24H2) environment with Windows Defender antivirus, firewall, and network active, using stock hardware clocks (no manual CPU/RAM overclocking).

* **Primary Test System:** AMD Ryzen 7 5700X (Curve Optimizer only), 16GB DDR4 (JEDEC/Stock timings), MSI X470, RTX 3070
* **Secondary Test System (Planned):** Intel Xeon E3-1230 v2 (4C/8T 3.3GHz), 16GB DDR3 (XMP), ASRock Z77 Extreme4, XFX RX 580, Windows 11 Pro (Bypassed)
* **Measurement Tool:** LatencyMon (Main tab only, unedited single-take OBS recording)

<img width="531" height="795" alt="image" src="https://github.com/user-attachments/assets/4fe3246d-27dd-4008-8a1e-5e072dc901bb" />

This screenshot captures the final results from the 2nd test in the video linked below. Only the raw, unedited single-take proof is provided here.

* **YouTube Verification Link:** https://youtu.be/HJiPaubIF_4

### Archive Plan & Upcoming Updates

<details>
<summary><b>[Archive Plan]</b> LatencyMon Logging & Documentation Policy <b>[Info]</b></summary>
<br>

From this point forward, I plan to build up a log of LatencyMon Home Edition Main tab results across my test systems. Depending on the test, these entries will be documented through cropped screenshots or direct links to unedited, single-take YouTube recordings.

</details>

<details>
<summary><b>[2026-12-16]</b> 1-Hour Continuous Audio Playback & System Latency Endurance Test <b>[complete]</b></summary>
<br>

- **Test Details:** Link update for a 1-hour continuous audio playback test, serving as a practical endurance check for system latency stability.
- **Snapshot:**
<img width="631" height="358" alt="image" src="https://github.com/user-attachments/assets/829891b7-11ea-410c-b6d0-3d7d326ae68e" />

</details>

<details>
<summary><b>[2026-12-19]</b> Secondary Test System (Xeon E3-1230 v2) Kernel Latency Verification <b>[Complete]</b></summary>
<br>

- **Test Details:** Unedited single-take OBS recording of LatencyMon on the secondary Ivy Bridge testbed (Intel Xeon E3-1230 v2, 16GB DDR3, RX 580, Windows 11 Pro 24H2) released on December 19 (EST).
- **Video Proof:** [Special Report #2: Xeon 1230v2 Win11 24H2 LatencyMon Standalone + Native OBS](https://youtu.be/qzFvDir5DW0)
- **Preview Snapshot:**
<img width="557" height="529" alt="image" src="https://github.com/user-attachments/assets/2797ed4a-5d25-49dc-92cf-0b65e722ad99" />
https://youtu.be/qzFvDir5DW0

</details>

<details>
  <summary><b>[2026-12-26]</b>Ultra-low-power white-box 2-in-1 baseline test — Intel Atom x5-Z835<b>[Complete]</b></summary>
Ultra-low-power white-box 2-in-1 baseline test — Intel Atom x5-Z8350 (1.44GHz, 2GB RAM, Windows 10 / Android dual-boot) LatencyMon 1-minute execution logs recorded via phone camera (`Current: 312.60 μs` | `Highest: 570.0 μs` | `ISR: 54.7250 μs` | `DPC: 581.53750 μs` | `Hard pagefaults: 0`).

<img width="811" height="889" alt="image" src="https://github.com/user-attachments/assets/ccdaad10-0061-42a5-8f54-ca13d8969e46" />
https://youtu.be/qfYbcOACjI8

</details>

### Upcoming Updates

**[Upcoming]** Atom x5-Z8350 Real-World YouTube Playback Verification (1080p24 & 1080p60) **[In Progress]**

Following the LatencyMon baseline verification, single-take off-screen recordings of real-world YouTube playback on pure battery power are scheduled for upcoming release. Both tests run on **Version 159.0.8154.108 (Official Build) (32-bit)** with lightweight Web Store extensions applied for playback stability (without external OS/driver modifications):

1. **Test A — 1080p @ 24fps (`avc1`) Standard Playback**
   * **Result:** Smooth playback confirmed (`5 dropped of 2155 frames`, buffer health `7.72 s`).
   * **Preview Snapshot:**
     [<img width="959" height="541" alt="01" src="https://github.com/user-attachments/assets/3a47ab89-77fc-483e-ae67-1c6daa28903d" />

2. **Test B — 1080p @ 60fps (`avc1`) Playback + Window Resize & Fullscreen Stress Test**
   * **Result:** Smooth playback confirmed even during live window maximization and fullscreen transitions (`269 dropped of 6168 frames`, buffer health `65.11 s`, zero audio dropouts).
   * **Preview Snapshot:**
     <img width="956" height="539" alt="02" src="https://github.com/user-attachments/assets/c51185a9-fa21-4081-a3eb-008d49a35210" />


*(Note: Both recordings were captured separately in single takes and will be uploaded individually without re-encoding or post-editing.)*

* **Audio & Daily Usage Note:** Windows system volume was intentionally muted during these recordings solely to avoid YouTube copyright claims—as shown in *Stats for Nerds*, the **`opus (251)`** audio stream is actively decoding at `50%` player volume. In actual daily use, audio outputs cleanly without dropouts while watching standard YouTube broadcasts and live performance videos.
* **Additional Verification (Blender Demo):** If anyone would like further verification with audible speaker output, feel free to leave a comment or open an issue—I will gladly record and upload a follow-up off-screen demo playing an official copyright-free **Blender Open Movie** (such as *Big Buck Bunny* or *Tears of Steel*) at 1080p 60fps.

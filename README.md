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

  <summary><b>[2026-12-27]</b> Atom x5-Z8350 Real-World 1080p 60fps YouTube Playback & Stress Verification (Live Audio) <b>[Complete]</b></summary>
Following the LatencyMon baseline verification, a single-take off-screen recording (filmed on a stand with zero screen-reflection blur) of real-world 1080p 60fps YouTube playback on pure battery power has been released. This unified test replaces the earlier muted 1080p24/1080p60 dry runs to provide full audible speaker verification without copyright issues:

- **Test Environment:** Google Chrome **159.0.8154.108 (Official Build) (32-bit)** on stripped-down Windows 10 Pro 1909 (Build 18363.720), verified at the start of the video via `chrome://version` with zero custom command-line switches (`--flag-switches-begin --flag-switches-end`).
- **Stream & Audio Setup:** Official open-source 60fps film *Big Buck Bunny* (Blender Foundation) forced to **`avc1` (H.264) 1080p @ 60fps** via a lightweight Web Store extension, paired with **`opus` (251)** audio outputting live through the tablet speakers at **50% system volume**.
- **Pre-Stress Baseline (02:09 mark):** Held steady at just **89 dropped frames out of 5,439** (`1.63%` drop rate, `26.17s` buffer health) during standard windowed playback.
- **Full Stress Test Result (05:30 mark):** Deliberately stressed mid-playback with live window resizing, theater/fullscreen mode toggling, and 5–6 repeated timeline seeks—finishing at **788 dropped frames out of 17,552** (`95.51%` frame retention, `25.91s` buffer health, zero audio dropouts or crackling).

<img width="1075" height="608" alt="image" src="https://github.com/user-attachments/assets/19d99935-a12c-4038-92a4-1be95e72431d" />

Release
https://github.com/dayblossom/Win11-Low-Latency-Kernel-MuraiWakuchin/releases/tag/Z8350-Youtube-1080p60f-play-chrome159

https://youtu.be/q_7B6ndSbyI

## 🔥 UPCOMING Next: January 2027

### [Ryzen 7 5700X] Extreme Real-World I/O & Kernel Saturation Test (One-Take Raw Proof)

Pushing the CPU to 100% power limits apparently maxed out my brain's TDP as well. Since no fresh ideas are coming to mind for a while, this repository will go quiet (rare updates only) right after archiving this final benchmark in **January 2027**. Later on, I plan to start building things back up slowly from lighter baselines—such as revisiting the **Xeon E3-1230v2** setup.

- **Test Conditions (~6-Minute One-Take Capture):**
  - **7-Zip Portable (LZMA2 / 8GB Solid Block / 16 Threads):** Compressing 10 MP4 files (~11.1 GB total) directly on the OS C: drive (actual compression duration: **~5m 10s**, excluding setup).
  - **Simultaneous Playback & A/V Sync Stress:** Beyond passive compression, Chrome played the YouTube **Audio/Video Sync Test (by DJO)** while freely scrubbing and clicking around the playback timeline with the mouse to verify real-time audio-video sync stability under heavy disk/CPU saturation.
  - **Capture & Monitoring:** Recorded live in QHD 144fps via OBS, with **HWiNFO64** on screen for real-time hardware telemetry reference *(Preview screenshot captured around **18% compression progress**—the heavy early-phase load window where full OSD telemetry is displayed)*.

<img width="2262" height="1268" alt="range18" src="https://github.com/user-attachments/assets/d3cedaf7-92fe-4aa2-a0cb-19ba29a196de" />



  



 

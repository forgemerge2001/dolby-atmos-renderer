<h1 align="center">Dolby Atmos Renderer - Object Audio Rendering and Monitoring for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ff8c00?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Dolby Atmos Renderer - object audio renderer, bed and object panning, binaural downmix, loudness metering</i></p>

<p align="center"><img src="./assets/cover.png" alt="Dolby Atmos Renderer on Windows, reference page banner" width="100%"></p>

<h2 align="center">Get It for Windows 10/11</h2>

<p align="center">
  <a href="https://forgemerge2001.github.io/dolby-atmos-renderer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Dolby Atmos Renderer
​
Dolby Atmos Renderer is Dolby's desktop application for rendering object-based Atmos mixes, handling bed and object panning, binaural downmix, and loudness metering. It is used in post-production and music mixing rooms to monitor and export Atmos content on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or later) |
| CPU | 6-core Intel i7 or AMD Ryzen 5 | 8-core or higher, AVX2 support |
| RAM | 16 GB | 32 GB or more |
| GPU / Network | GPU with 2 GB VRAM, 1 GbE for Dante | Discrete GPU 4 GB+, dedicated audio NIC |
| Storage | 256 GB SSD | 1 TB NVMe SSD for session and render cache |
| Audio I/O | ASIO interface, 16 channels | ASIO interface, 128+ channels, Dante or MADI |

## Recipes
​
### Recipe 1: Set up a 7.1.4 monitoring room

Configure the renderer to drive a 7.1.4 speaker rig before opening a session.

1. Open **Preferences > Audio Settings** and select your ASIO driver and 7.1.4 output device.
2. In **Preferences > Room Setup**, choose the 7.1.4 preset and assign each output channel to the matching speaker.
3. Click **Speaker Test** and confirm each channel fires on the correct physical speaker.
4. Save the room as a named preset so subsequent sessions load it automatically.

**Gotcha:** Channel order in the ASIO driver must match the renderer's preset, otherwise the height channels will fire on the surrounds.

### Recipe 2: Pan an object in 3D with the panner
​
Move a mono source around the room using object panning rather than bed panning.

1. Create a new object track and route the source to it.
2. Open the **Object Panner** panel and switch to 3D view.
3. Drag the panner puck in the top view, then adjust elevation in the side view.
4. Optionally enable **Object Size** and widen the puck to spread the source.

**Gotcha:** Objects exceeding the renderer's object count are silently folded into the bed, so watch the object counter in the status bar.

### Recipe 3: Render a binaural downmix for headphone review

Produce a stereo binaural file for a client to check on headphones.

1. Load your session and set the master output to **Binaural** in **Output Configuration**.
2. In **Preferences > Binaural Settings**, select the HRTF profile and confirm the head-tracking option is off for a static render.
3. Open **File > Export > Binaural Render** and choose WAV, 48 kHz, 24-bit.
4. Set the render range and click **Render**, then audition the file on reference headphones.

**Gotcha:** Binaural rendering ignores speaker EQ applied in Room Setup, so check the binaural file separately from the speaker mix.

### Recipe 4: Read loudness while mixing

Keep program loudness within a delivery target during a mix pass.

1. Open the **Loudness** panel from the View menu.
2. Select the target preset (for example, a streaming or broadcast spec) from the dropdown.
3. Start playback and watch integrated, short-term, and true-peak readouts.
4. Reset the meter at the top of the program and re-measure before export.

**Gotcha:** Resetting the meter mid-program discards the integrated value, so reset only at the start of the material you are measuring.

### Recipe 5: Import an ADM BWF and check the object layout

Bring an Atmos master from another room into the renderer for review.

1. Choose **File > Import > ADM BWF** and select the .wav file delivered by the mixing stage.
2. Confirm the bed format and object count in the import summary dialog.
3. Open the **Objects** list and verify positions against the delivery notes.
4. Play back and spot-check object movement with the **Object View** open.

**Gotcha:** ADM files that reference external audio must have their media in the same folder structure, or objects will import silent.

### Recipe 6: Export a Dolby Atmos master for delivery

Package the finished mix as an Atmos master for the client or a streaming service.

1. Confirm the room and object layout match the delivery spec.
2. Choose **File > Export > Dolby Atmos Master** and select the .atmos or ADM BWF container.
3. Set sample rate, bit depth, and start timecode to match the picture.
4. Pick a destination folder on the render cache drive and click **Export**.
5. Re-import the exported master into a scratch session to verify it plays correctly.

**Gotcha:** Timecode offsets between the session and the exported master will misalign object automation, so check the start timecode before exporting.

## FAQ

### Can I run multiple renderer instances on one Windows machine?

Yes, but each instance needs its own ASIO device or a shared virtual device, and CPU headroom drops quickly. Assign separate cores and avoid sharing a single audio interface across instances.

### Does the renderer support head tracking with binaural output?

Head tracking requires a supported tracking device and is configured under Binaural Settings. Static binaural rendering works without any tracking hardware and is what most delivery workflows use.
​
### How do I map a Dante network to the renderer's outputs?

Install the Dante Virtual Soundcard, select it as the ASIO device in Audio Settings, then map channels in Room Setup. Confirm sample rate and clock master match the Dante network before playback.

### What file formats can I export besides ADM BWF?

The renderer exports Dolby Atmos master files and binaural or stereo downmixes. For other containers, use the exported master in a DAW or the Dolby Atmos Conversion Tool.

## Notes

Dolby, Dolby Atmos, and Dolby Atmos Renderer are trademarks of Dolby Laboratories. This page is an independent guide and is not affiliated with or endorsed by Dolby. Feature names and menu paths follow the current Windows release and may change between versions.

<!-- m:5e4eb2f5f5 -->


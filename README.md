![wzdmn · AI tools, 3D characters and logistics](assets/route.png)

I study air traffic control. One habit I’ve borrowed from the radio is the **readback**. Before acting on an instruction, repeat what you heard and check it’s right.

That’s how I designed [ParcelLine](https://github.com/wzdmn/parcelline-voice-agent). If a caller asks to change a delivery, the agent reads back the change and waits for a yes. I also build tools for filmmakers and 3D artists.

## Selected work

| Project | What you can try |
| :--- | :--- |
| **[Video Remake v5](https://github.com/wzdmn/video-remake-skill)** | Adapt a reference clip into another language. Keep the shot timing, replace the voices and export editable subtitles. [See how Wan3 gets the footage](https://github.com/wzdmn/video-remake-skill/blob/main/video-remake/references/wan3-reference.md). |
| **[VRM Forge](https://github.com/wzdmn/vrm-forge)** | Turn a character illustration into a rigged VRM avatar. Follow the [Blender export pipeline](https://github.com/wzdmn/vrm-forge/blob/main/docs/VRM-PIPELINE.md) from mesh to expressions. |
| **[ParcelLine](https://github.com/wzdmn/parcelline-voice-agent)** | Try a customs hold or a missing address in a simulated call. Runs locally with Python. |
| **[QNX Deadline Lens](https://github.com/wzdmn/qnx-deadline-lens)** | Find a missed deadline in a synthetic trace and inspect the offline report in the [15-minute walkthrough](https://github.com/wzdmn/qnx-deadline-lens/blob/main/CODELAB.md). |

## A 30-second demo

A parcel is stuck in customs. Ask for a specialist and confirm the handoff. This runs locally with Python 3.10+ and sample data.

```sh
git clone https://github.com/wzdmn/parcelline-voice-agent.git
cd parcelline-voice-agent
python3 server.py --simulate "PL2002" "escalate" "yes"
```

[Browse all repositories →](https://github.com/wzdmn?tab=repositories)

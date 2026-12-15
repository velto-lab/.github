<h1>
  <img src="https://veltolab-zone.b-cdn.net/icon-arm.svg" alt="" width="28" height="28" />
  Veltolab
</h1>

**An open robotics and research lab.**

We develop full-stack robotics solutions and publish open scientific work — spanning mechanical design, custom electronics, embedded firmware, autonomy software, and reproducible research. Rather than keeping work locked behind closed devkits or polished black-box demos, we release designs, code, datasets, and write-ups in the open, including early prototypes and the lessons learnt along the way.

---

## Focus Areas

- **Robotics & Mechatronics** — End-to-end robotic platforms, mechanical assemblies, actuation, and fabrication-ready CAD designs built for real-world testing.
- **Custom Electronics & Hardware** — Schematics, multi-layer PCBs, sensor interfaces, power distribution, and compute/I/O modules across a wide range of architectures.
- **Embedded Systems & Control** — Deterministic firmware, motion control, kinematics, and low-latency communication stacks.
- **Autonomy & Software** — Perception, state estimation, planning algorithms, custom physics simulation, and host-side robotics stacks.
- **Open Research & Publications** — Scientific papers, preprints, experimental benchmarks, and detailed technical notes.

---

## Selected Projects

| Project | Summary | Status |
| :--- | :--- | :--- |
| **[VeltoSim](https://github.com/velto-lab/veltosim)** | Custom C/C++ physics engine derived from MuJoCo 4.1.1 with a viscoelastic–viscoplastic TPU contact model, Archard wear, and `float64` validation oracle. | `Active release` |
| **[VeltoSim Warp](https://github.com/velto-lab/veltosim_warp)** | GPU-accelerated backend derived from MuJoCo Warp, running full TPU elastomer physics inside NVIDIA Warp CUDA kernels (470k+ 50 Hz RL steps/s at 4,096 worlds). | `Active release` |
| **[M.2 Key E GPIO Dev Module (STM32H7R3)](https://github.com/velto-lab/M2-H7R3-DEV-v1.0)** | Compact M.2 Key E I/O and motion controller board for pairing off-the-shelf compute with a real-time MCU. | `Rev 1.1 — Bring-up` |
| **Terrain Mapping & Traversability Module** | Full terrain mapping and traversability analysis for navigating uneven, unstructured ground. | `In development` |
| **Bipedal Robot Platform** | Open bipedal robot spanning mechanical design, custom electronics, actuation, and locomotion control. | `In development` |

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/velto-lab/veltosim">
        <img width="380" src="https://veltolab-zone.b-cdn.net/tpu_drop_tower.webp" alt="VeltoSim TPU-75A Robot Legs" />
      </a>
      <br><b><a href="https://github.com/velto-lab/veltosim">VeltoSim</a></b> — CPU TNM elastomer contact &amp; impact damping
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/velto-lab/veltosim_warp">
        <img width="380" src="https://veltolab-zone.b-cdn.net/veltosim_warp_dr_4x4.webp" alt="VeltoSim Warp 16-world GPU Shore A DR" />
      </a>
      <br><b><a href="https://github.com/velto-lab/veltosim_warp">VeltoSim Warp</a></b> — 16-world Shore A DR inside one CUDA Graph
    </td>
  </tr>
</table>

---

## How We Work

Good engineering and research shouldn't hide the rough edges. Across our repositories you'll find:

- **Complete build artefacts** — Editable mechanical CAD, KiCad projects, manufacturing notes, and verified Bills of Materials wherever applicable.
- **Honest engineering caveats** — Clear documentation on errata, trade-offs, and prototype limitations before you spend time or money building something yourself.
- **Reproducible research** — Code, logs, models, and experimental setups published alongside our papers so results can actually be tested and built upon.

---

## Get Involved

Spotted an issue in a design, want to contribute to a software stack, or keen to collaborate on a paper? Feel free to open an issue, start a thread in Discussions, or submit a pull request.

- **Contact:** `hello@veltolab.org`

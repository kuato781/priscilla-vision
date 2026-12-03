# Priscilla Vision™ — Custom Voyager Rearview Monitor Mount

![Priscilla Vision GitHub social card](priscilla_vision_github_social_1280x640.jpg)

> **We designed, prototyped, documented, and published an entire engineering project to replace two rubber bands.** 🤣🤣

**#FPD — Fully Prototyped Dumbassery™**

A removable, 3D-printed **double-ball adapter** that positions a **Voyager WiSight 2.0 WVSXM43 rear-observation monitor** below the factory rearview mirror in **Priscilla**, a 2026 Nissan Pathfinder Rock Creek, while towing **Trixie**, a 2027 Grand Design Transcend ONE 151BH.

The original arrangement held the monitor over the mirror with **two rubber bands**. It worked. Technically. The replacement uses a commercial mirror-neck clamp, its adjustable ball-socket arm, and a custom angled adapter with different-sized ball ends. No drilling or vehicle adhesives required.

## Before → After

| Before: two rubber bands | After: Priscilla Vision V5 |
|:--:|:--:|
| ![Voyager monitor retained by two rubber bands](documentation/product-images/ghetto_mount.jpg) | ![Voyager monitor mounted below mirror with custom adapter](documentation/product-images/priscilla_vision_1.jpg) |

## Start Here

- [Installation instructions](documentation/assembly-instructions/assembly-instructions.md)
- [Hardware and purchase list](buy-list/Priscilla-Vision-Buy-List.md)
- [Bambu Studio print notes](bambu-studio-3mf/print-notes.md)
- [V5 OpenSCAD source and STL](stl-scad/)
- [Bambu Studio files](bambu-studio-3mf/) (use the STL/SCAD dimensions below when selecting a print project)
- [Photo contact sheet](documentation/images/CONTACT-SHEET.md) · [Original product photos](documentation/product-images/)
- [Safety disclaimer](DISCLAIMER.md)

## The Adapter

| Parameter | V5 |
|---|---:|
| Commercial-arm ball diameter | **13.5 mm** |
| Voyager-monitor ball diameter | **19.5 mm** |
| Long span, nominal ball-center to elbow | **85 mm** |
| Short span, nominal ball-center to elbow | **30 mm** |
| Elbow included angle | **90°** |
| Main-arm lean | **12°** |
| Kit-end neck kink | **30°** |
| Long / short neck diameter | **8 / 9 mm** |
| Elbow reinforcement diameter | **13 mm** |

The ball diameters were tuned across several fit iterations after the original 16 mm and 21 mm caliper measurements. **V5 specifies 13.5 mm for the commercial mirror arm and 19.5 mm for the Voyager monitor.** The 85 mm long span was established during initial geometry refinement. The supplied SCAD is parametric; edit its values for a different socket or installation. These dimensions are **fit-specific, not universal automotive ball standards**.

![Black 3D-printed adapter](documentation/product-images/adaptor.jpg)

![Installed monitor from the side](documentation/product-images/priscilla_vision_2.jpg)

## Parts

The printed part is a **single solid** with no heat-set inserts or additional adapter screws.

- [16-connector rearview mirror mounting kit (Amazon, ASIN B0DQW4Q5QD)](https://www.amazon.com/dp/B0DQW4Q5QD) — **$9.99** at the time of purchase; price may change
- **Priscilla Vision V5** printed double-ball adapter — **PETG**
- Existing Voyager WiSight monitor, its socket/mount, and original threaded locking collar

See the [buy list](buy-list/Priscilla-Vision-Buy-List.md) for details. Compatibility with other mounts and ball sockets has not been verified.

## Installation Summary

1. Attach the commercial mirror clamp to the **rearview mirror neck/stub**, without interfering with mirror adjustment, vehicle sensors, or the driver's field of view.
2. Attach the **smaller 15.75 mm ball** of the printed adapter to the commercial arm's ball clamp/socket. Secure its adjustment knob.
3. **Slide the Voyager locking collar/nut over the larger ball's neck before connecting the monitor.** Seat the **20.75 mm ball** in the existing Voyager monitor socket and tighten the collar.
4. Adjust the viewing angle, tighten both joints, and check clearance and retention.

For normal driving between towing trips, the intended arrangement is to leave **only the commercial mirror-neck clamp** in place and stow the removable arm, adapter, and monitor together.

## Printing and Iteration

**Measure → model → print → fit → revise → test.**

V1 established the elbow/offset geometry. V2 reduced each ball diameter by 0.25 mm and lengthened the long span by 25 mm. An earlier PETG version held position on an initial trip while towing the trailer to storage, with **minor road vibration observed**. Subsequent versions refined ball fit; **V5 is the current model**, not a certified or load-rated device.

The design is printed in **PETG**. Orientation was selected with strength through the elbow and arm in mind; visible layer lines are acceptable. The current product photos feature the **black adapter**. See [print notes](bambu-studio-3mf/print-notes.md).

**Material:** PETG. Avoid prolonged high-temperature exposure and sustained stress in a parked vehicle; check for creep, sagging, and loss of joint grip, especially in Arizona summers.

## Photos and Contact Sheet

![Contact sheet of actual project photographs](documentation/images/00-contact-sheet.jpg)

The [contact-sheet index](documentation/images/CONTACT-SHEET.md) links to all original photographs in `documentation/product-images/`. The image above is generated from **actual repo photos**, not AI mockups. The published contact sheet is a static documentation image; the original photographs are retained in the repository.

## AI-Assisted Development

This project was designed and documented with AI assistance, translating caliper measurements and a hand-drawn geometry sketch into parametric OpenSCAD, then refining dimensions after real printed fit tests. The final decisions came from **the printed hardware, the actual monitor, and the Pathfinder**—not a CAD preview.

## Repository Organization

| Location | Contents |
|---|---|
| `stl-scad/` | Printable V5 STL and editable parametric OpenSCAD |
| `bambu-studio-3mf/` | Bambu Studio project files and PETG print notes |
| `buy-list/` | Required commercial mounting kit and reused hardware |
| `documentation/assembly-instructions/` | Installation instructions and checks |
| `documentation/product-images/` | Actual before, adapter, installed and side-view photos |
| `documentation/images/` | Contact-sheet index and generated contact sheet |

## Safety and Compatibility

This is a DIY vehicle-mounted accessory, **not an automotive-certified or crash-tested device**. A falling monitor or obstructed mirror can be hazardous. Check both ball-joint clamps, mirror attachment, mirror adjustment, visibility, nearby sensors, and any airbag deployment paths. Do not operate the monitor while driving. Inspect periodically for looseness, creep, cracks, or vibration; remove the installation if it becomes unsafe.

Read [DISCLAIMER.md](DISCLAIMER.md). Voyager, WiSight, Nissan, Pathfinder, Grand Design and other brands are referenced for compatibility only; this is an independent project without their endorsement.

## License

[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](LICENSE).

---

**Questionably Built. Ridiculously Documented. Surprisingly Functional.**

**#FPD — Fully Prototyped Dumbassery™** · [Arroyo Cooperative](https://arroyoc.com)

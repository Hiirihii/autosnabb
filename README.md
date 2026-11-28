# Autosnabb

**Data infrastructure for robotic car interior cleaning (early-stage project).**

> **Status.** The collection platform is deployed as an MVP at https://www.autosnabb.com (see [autosnabb-platform-showcase](https://github.com/Hiirihii/autosnabb-platform-showcase)). Sections below marked *planned* describe intended direction, not delivered functionality. No dataset has been published or sold, and no contributor or customer numbers are claimed.

Autosnabb is developing a platform for collecting high-quality real-world demonstration data for robotic car interior cleaning.

Our mission is to accelerate embodied AI by creating datasets that enable robots to perform one of the most challenging real-world household and automotive cleaning tasks.

---

## Why this matters

Recent advances in Vision-Language-Action (VLA) models have improved robot capabilities.

However, these models require large amounts of high-quality demonstration data collected in real environments.

Unlike internet images or text, physical interaction data is difficult and expensive to obtain.

Car interior cleaning presents a particularly challenging robotics problem because every vehicle is different:

- Different cabin layouts
- Varying materials
- Occlusions
- Tight spaces
- Dynamic lighting
- Human-level dexterity requirements

Large-scale demonstration datasets are likely to matter for training embodied AI systems; this is the project's working hypothesis.

---

## What we are building

Intended scope of the data pipeline (collection and review are implemented in the MVP; the rest is *planned*):

- Real-world demonstration collection
- Standardized recording procedures
- High-quality video capture
- Dataset quality assurance (manual review implemented; automated checks *planned*)
- Annotation workflows (*planned*)
- Contributor network (*planned* beyond the initial group)

---

## Example task

Current focus:

- Car interior vacuuming

Future tasks may include:

- Surface wiping
- Dashboard cleaning
- Seat cleaning
- Complete interior detailing

---

## Recording setup

Current recording configuration:

| Component | Specification |
|------------|---------------|
| Camera | GoPro HERO13 Black |
| Viewpoint | First-person |
| Resolution | 4K |
| Frame Rate | 60 FPS |
| Stabilization | HyperSmooth |
| Environment | Real customer vehicles |

---

## Vision

We believe that future robots will learn many practical skills from large collections of human demonstrations.

Long-term aim (*vision, not a result*): a large, well-documented dataset of human demonstrations for robotic car interior cleaning.

---

## Roadmap

- [x] Project started
- [x] Recording pipeline
- [x] Initial hardware setup
- [ ] First 100 recording sessions
- [ ] First 1,000 recording sessions
- [ ] Annotation pipeline
- [ ] Public dataset samples
- [ ] Research collaborations
- [ ] Baseline robotic policies

---

## Collaboration

We are interested in collaborating with:

- Robotics companies
- Embodied AI researchers
- Universities
- Dataset researchers
- Vision-Language-Action teams

If your organization is interested in using or contributing to this type of data, feel free to reach out.

---

## Status

Early-stage project. The collection platform MVP is deployed (see the status note at the top); the dataset, annotation and quality tooling described above are still being built.

This repository serves as the public overview of the project.

---

## License

All rights reserved.

Code, datasets and documentation remain proprietary unless otherwise specified.

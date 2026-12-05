# AI on Edge: Transforming IoT and Smart Appliances through TinyML and On-Device Intelligence

**ALISS 2026 Seminar Series** · 14 September 2026 · 14 pages · 24 slides

[Paper](pdfs/ai-on-edge-paper.pdf) · [Slides](pdfs/ai-on-edge-slides.pdf)

Student literature review for the ALISS 2026 seminar series. Not a peer-reviewed publication.

## Abstract

The paper looks at what happens when machine learning moves from the cloud to small, low cost devices. It focuses on the ESP32-S3, Arduino Nano 33 BLE Sense and UNO Q, and Raspberry Pi Zero 2 W and Pi 5, and asks which hardware and software combinations make sense for local inference.

## What it covers

- **Hardware:** ESP32-S3, Arduino Nano 33 BLE Sense, Arduino UNO Q, Raspberry Pi Zero 2 W, Raspberry Pi 5.
- **Frameworks:** TensorFlow Lite Micro, Edge Impulse, MicroTVM, LiteRT.
- **Optimization:** quantization, pruning, neural architecture search.
- **Applications:** wildlife monitoring, predictive maintenance, smart agriculture, healthcare.
- **Trade-offs:** power, memory, latency, cost, and development workflow.

## What stood out

- An ESP32-S3 can run a 28.9M parameter language model using Google's Per-Layer Embeddings.
- LiteRT and Gemma reached about 99 tokens per second on a Raspberry Pi 5.
- The Arduino UNO Q pairs a Linux side with a microcontroller side, which makes it useful for local AI agents that also need deterministic I/O.
- The ESP32-S3 idles around 0.3 W, while the Pi Zero 2 W gives you an easier Linux workflow at a higher power cost.
- The right board depends on the job: a microcontroller for power and cost, a single board computer for memory and tooling.

## Why I wrote it

I wanted a clear map of the edge AI stack before choosing hardware for future projects. The paper is a review, so the benchmarks and claims come from the sources cited in it, not from my own measurements.

## References

The paper cites 24 sources. The full list is in the PDF.

---

[Back to profile](https://github.com/mrashieee) · [Other paper](network-security-forensics.md)

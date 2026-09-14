# Small AI & Local Models

## The Big Split

The talk predicts a bifurcation in AI over the next few years.

```text
AI Future
  │
  ├─ Big AI
  │    Hosted frontier models
  │    Large scale
  │    AGI-oriented
  │    High capability
  │
  └─ Small AI
       Open-weight / self-hostable models
       Local or private deployment
       Fine-tuned for specific tasks
       On-device and edge use
```

## Why Small AI Matters

Small, self-hostable models are important when:

| Need | Why Small AI Helps |
|---|---|
| Privacy | Data stays local or inside your infrastructure. |
| IP protection | You do not send sensitive documents to third parties. |
| Cost | You may avoid expensive API usage. |
| Latency | Local inference can be faster than cloud round-trips. |
| Control | You own the model pipeline. |
| Compliance | Medical, legal, finance, and government data may require it. |
| Reliability | Less dependency on external APIs. |

## Hollywood Example

The talk gives an example from Hollywood: studios protect intellectual property extremely carefully. They may be uncomfortable sending synopsies or scripts to third-party large language models.

But analysis can be valuable:

- What makes a movie successful?
- What story structures work?
- What release timing matters?
- Which genres perform in which seasons?
- How do audience reactions vary?

A small, self-hosted model can be fine-tuned for analysis without exposing IP to external providers.

## Model Capability Is Improving

The talk gives a rough way to think about model progress:

```text
A 7B model today may be similar to a larger model from yesterday.
A 7B model next year may be similar to an even larger model from this year.
```

This is a simplification, but the direction is important: smaller models are becoming more capable.

## On-Device AI

AI is not only cloud-based. The talk emphasizes that AI is moving toward devices.

### Compute Is Changing

Traditional AI compute is often associated with:

```text
CPU + GPU
```

But AI is also moving onto:

- CPUs
- Mobile chips
- Neural engines
- Edge accelerators
- Low-power devices

### Scalable Matrix Extensions

The talk mentions Scalable Matrix Extensions, or SME, as a technology that helps run AI workloads on CPUs, especially in mobile and low-power environments.

This matters because:

```text
Small models + efficient CPUs/mobile chips = AI everywhere
```

## Example: On-Device Photo Search

A cloud photo app might require:

```text
Upload photos
  → Send to cloud
  → Run model
  → Return results
```

Problems:

| Problem | Description |
|---|---|
| Privacy | Photos leave the device. |
| Latency | Network round-trips add delay. |
| Cost | Cloud infrastructure costs money. |
| Dependence | Service depends on backend availability. |

An on-device model can search photos locally, reducing privacy risk and latency.

## Skills To Build

If you want to prepare for the small-AI side, learn:

| Skill | Why It Matters |
|---|---|
| Fine-tuning | Adapt models to downstream tasks. |
| Evaluation | Measure quality, bias, and failure modes. |
| Deployment | Run models locally or in production. |
| Optimization | Reduce cost, latency, and memory. |
| Data privacy | Design systems that protect sensitive data. |
| RAG | Connect local models to private knowledge. |
| Quantization | Make models smaller and faster. |
| Hardware awareness | Understand CPU, GPU, NPU, memory, power. |

## Key Takeaway

Big hosted models will keep improving. But small, local, self-hostable models will create a major parallel opportunity, especially for privacy, cost, and on-device AI.

[← Home](https://github.com/alishahbaz/AI-Career-Advice/wiki) | [Next: Bubble Survival](Bubble-Survival)

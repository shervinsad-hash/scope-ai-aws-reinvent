# Right compute, right time, right price: a decision framework for HPC and AI at scale

Monday, November 30 · 12:00–1:00 PM · MGM Grand, Level 1, Boulevard 165
Chalk talk, level 300 · Speakers: Avi Kulkarni, Sudhi Bhat

How to choose EC2 capacity for large HPC and AI workloads: which instances, how to provision them, and how to keep the cost down. The talk worked through three questions in order (compute → time → price), then applied the same method to four example workloads.

## 1. Right compute: five questions per stage

An instance name is really a list of answers. For example, `c8gn.48xlarge` means compute-optimized, 8th generation, Graviton, enhanced networking, largest size.

| # | Question | Answer → part of the name |
|---|---|---|
| 1 | What kind of work is it? | C/M/R general CPU work · P GPU training and big models · G graphics, video, inference · Trn/Inf Trainium and Inferentia |
| 2 | What does your code run on today? | g Graviton (if it builds for Arm) · a AMD x86 · i Intel x86 · CUDA code stays on NVIDIA P/G |
| 3 | What limits one node? | Memory per vCPU: C ~2 GiB · M ~4 GiB · R ~8 GiB · X 16+ GiB · for GPU: does it fit on one GPU (G) or not (P)? |
| 4 | How does it scale? | Independent jobs: any size, widest pool · tightly coupled: `n` (EFA) · full node + placement group: 48xlarge |
| 5 | Where does the data live? | `d` scratch on local NVMe · FSx for Lustre for shared data |

Generation: take the newest you can.

![Five questions](../photos/sessions/right-compute/01-right-compute-five-questions.jpg)

## 2. Right time: three questions

1. **Can the work be interrupted?** Yes → **Spot** (you're flexible on compute).
2. **When does it start?**
   - Now, short or spiky → **On-Demand** (you pay a flexible price)
   - Now, steady, must be there → **On-Demand Capacity Reservation (ODCR)**
3. **Known date: is it a P-type or Trainium cluster for days or weeks?**
   - Yes → **Capacity Blocks** (you're flexible on time)
   - No (CPU or G instances) → **future-dated ODCR**

![Three questions](../photos/sessions/right-compute/02-right-time-three-questions.jpg)

## 3. Right price: what you actually pay

**Effective price = rate × paid hours ÷ useful work**

| Lever | How | Numbers from the slide |
|---|---|---|
| **Rate** (right price) | Lower the rate, commit to the floor | Spot up to 90% off · Capacity Blocks priced up front · Savings Plans up to 66–72% off · break-even: a 40% discount needs 60%+ usage |
| **Paid hours** (right time) | Cut idle paid hours. Used or not, it bills. | Reservations bill at the On-Demand rate (Savings Plans apply) · Capacity Blocks are prepaid (no Savings Plans) · stage data first, set end dates |
| **Useful work** (right compute) | Raise useful work per hour, measure cost per result | Right silicon (price-performance, diversify instances) · checkpoint and auto-resume |

The key line: every lever moves the same number, and the discount is only one third of it.

![Effective price](../photos/sessions/right-compute/03-right-price-effective-cost.jpg)

## 4. One method, four workloads

|  | Loosely coupled | Tightly coupled |
|---|---|---|
| **Tensor math** | **LLM inference** (optimize for price): G6e, or P5 if multi-GPU · reservation + On-Demand or Spot for peaks · Compute Savings Plans on the baseline | **LLM pretraining** (optimize for time): P5en, P6, Trn2 + EFA · Capacity Blocks · prepaid |
| **Scalar code** | **Risk grid** (optimize for compute): C/M, Graviton if it ports · Spot/On-Demand, wide pools · no commitment | **CFD campaign** (optimize for time): Hpc7a, Hpc8a + EFA · capacity reservation · Compute Savings Plans |

Same method, different answers: know your workload, decide what can flex, pay for what fits.

![Four workloads](../photos/sessions/right-compute/04-one-method-four-workloads.jpg)

## My takeaways

- The "effective price" formula is useful for customer conversations at Knowit. Teams usually chase the discount, but idle hours and wasted work often cost more.
- Spot + checkpoint/auto-resume is the cheap default for anything that can be interrupted.
- For GPU training with a known date, Capacity Blocks beat hoping for On-Demand capacity.

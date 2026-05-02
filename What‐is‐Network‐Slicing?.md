# What is Network Slicing?

**Concept #2 | Learned: May 2026**  
*Builds on: [What is a 5G SA Core?](What-is-a-5G-SA-Core)*

---

## What I learned

Network slicing was the concept that made me understand why private 5G 
is so much more powerful than Wi-Fi or even basic 5G. It is not just 
about speed — it is about guaranteed, isolated performance for different 
applications running on the same physical network simultaneously.

---

## The analogy that helped me understand it

Think of a motorway. Different vehicles share the same physical road:

- 🚑 Ambulances get a guaranteed clear lane — always fast, no matter 
  how busy
- 🚛 Lorries get their own lane with defined rules
- 🚗 Normal cars fill the rest

Network slicing does exactly this on a 5G network. One physical 
infrastructure, multiple virtual networks — each with its own guaranteed 
performance, completely isolated from the others.

---

## What network slicing actually is

A single physical private 5G SA network is divided into multiple 
**virtual networks (slices)**. Each slice has:

- Its own guaranteed performance (speed, latency, reliability)
- Complete isolation from other slices
- Its own security boundary
- Its own dedicated resources

Problems in one slice never affect another slice.

---

## A real Norwaves Systems example

On a university campus private 5G network, three slices can run 
simultaneously on the same physical infrastructure:

| Slice | Used for | Guarantee |
|-------|----------|-----------|
| Slice 1 — URLLC | Robot dog + VR glasses | Ultra-low latency <10ms |
| Slice 2 — eMBB | AI video surveillance | High bandwidth for video |
| Slice 3 — mMTC | Student laptops + IoT sensors | Best effort connectivity |

The robot never slows down because students are streaming videos.  
The cameras never drop frames because the robot is moving fast.  
Each application gets exactly what it needs — on one single network.

---

## The three slice types in 5G

| Type | Full name | Best for |
|------|-----------|----------|
| URLLC | Ultra Reliable Low Latency Communication | Robots, VR, emergency services, defence |
| eMBB | Enhanced Mobile Broadband | Video streaming, surveillance, AR/VR content |
| mMTC | Massive Machine Type Communication | Thousands of IoT sensors, smart campus devices |

---

## Why this matters for Norwaves Systems customers

**The business case in one sentence:**  
A Norwegian factory does not need three separate networks for their 
robots, their cameras, and their office staff. One private 5G SA 
network with three slices does the job — at a fraction of the cost 
and complexity.

**Real customer scenarios:**

- **Energy / Oil & Gas** — one slice for safety-critical sensors 
  (URLLC), one for inspection cameras (eMBB), one for worker devices 
  (mMTC)
- **Maritime** — one slice for vessel navigation systems, one for 
  crew communications, one for cargo tracking
- **University CoE (India)** — one slice for robotics lab, one for 
  VR training, one for student connectivity — all on one campus 
  private 5G network

---

## Key terms learned

| Term | Meaning |
|------|---------|
| Network Slice | A virtual network with guaranteed performance on shared physical infrastructure |
| URLLC | Ultra-low latency slice — for mission-critical applications |
| eMBB | High bandwidth slice — for video and data-heavy applications |
| mMTC | Massive connectivity slice — for thousands of IoT devices |
| NSSAI | Network Slice Selection Assistance Information — the label a device uses to identify which slice it belongs to |
| Isolation | Slices are completely separated — problems in one never affect another |

---

## How this connects to what I already know

- **5G SA Core** (Concept #1) is what makes network slicing possible — 
  you cannot slice an NSA network. The standalone core is the brain 
  that manages and enforces each slice's guarantees.
- **Robotics KPIs** (Concept #4 — coming) will make more sense now — 
  the <10ms latency target for robots is delivered through a dedicated 
  URLLC slice, not a shared network.

---

## What I want to learn next

- How does the 5G core actually enforce slice isolation technically?
- What is NSSAI in practice — how does a device know which slice 
  it belongs to?
- Can one device be on two slices simultaneously?

---

*Previous: [What is a 5G SA Core?](What-is-a-5G-SA-Core)*  
*Next: [What is an NPN?](What-is-an-NPN)*
# What is an NPN (Non-Public Network)?

**Concept #3 | Learned: May 2026**  
*Builds on: [What is a 5G SA Core?](What-is-a-5G-SA-Core) · 
[What is Network Slicing?](What-is-Network-Slicing)*

---

## What I learned

NPN is the official 3GPP term for what most people call a 
"private 5G network." Understanding this concept made everything 
click — because every single Norwaves Systems customer conversation 
is about building an NPN. This is what we sell.

---

## The simple distinction

| Type | Who controls it | Who shares it | Your data |
|------|----------------|---------------|-----------|
| Public 5G network | Telenor / Telia | Thousands of users | Travels through operator infrastructure |
| NPN (Non-Public Network) | You | Only your organisation | Stays on your premises |

---

## Two types of NPN

| Type | Full name | How it works |
|------|-----------|--------------|
| SNPN | Standalone Non-Public Network | Completely independent — your own spectrum, your own 5G SA core, your own radio. No public operator involved. |
| PNI-NPN | Public Network Integrated NPN | Uses a public operator's infrastructure but with a dedicated private slice for your organisation. |

**Norwaves Systems builds SNPNs** — fully standalone, fully owned 
by the customer. This is fundamentally different from buying a 
"private slice" from Telenor.

---

## Why SNPN matters for Norwaves customers

With a Norwaves SNPN deployment:

- **Data sovereignty** — data never leaves the customer's premises
- **No operator dependency** — works even if the public network goes down
- **Full access control** — the customer decides who connects, how, 
  and with what priority
- **Guaranteed performance** — no sharing with the public, no 
  congestion from outside
- **Security** — end-to-end encrypted, on-premise, fully controlled

For a Norwegian oil platform, a factory, or an Indian university 
CoE — this level of control and security is exactly what they are 
paying for.

---

## Norway's NPN spectrum

Nkom (Norway's telecom regulator) has allocated the **3.8–4.2 GHz 
band** specifically for private NPNs in Norway:

- Bandwidth up to 80 MHz
- Licences up to 10 years
- Annual licence fee applies, minimal cost, making it one of the most accessible private spectrum regimes in Europe
- Available to any Norwegian enterprise, not just telecom operators

This is the spectrum Norwaves Systems customers use for their SNPN. 
It is licensed, dedicated, and interference-free from public networks.

---

## Real Norwaves customer examples

| Customer type | Why SNPN | Key benefit |
|--------------|----------|-------------|
| Norwegian oil & gas platform | Cannot risk public network outage | Operational continuity |
| Fish farming facility | Remote location, no public coverage | Works where Telenor doesn't reach |
| Manufacturing factory | Sensitive production data | Data never leaves the factory floor |
| Indian university CoE | Research isolation + student projects | Full control over lab environment |
| Norwegian defence | Security-critical communications | No third-party operator access |

---

## How the three concepts connect

This is where my learning started linking together:

- **5G SA Core** (Concept #1) — the brain of the NPN. 
  You cannot build a proper SNPN without a standalone core. 
  NSA would still depend on a public operator's 4G core.
- **Network Slicing** (Concept #2) — once you have your SNPN, 
  you can slice it. One NPN for the whole factory, divided into 
  slices for robots, cameras, and office staff.
- **NPN** (this concept) — the container that holds everything. 
  The SA core runs inside the NPN. The slices run on top of the NPN.

**The mental model:**
> NPN = the private motorway you own  
> Network slices = the dedicated lanes on that motorway  
> 5G SA core = the traffic control centre managing it all

---

## Key terms learned

| Term | Meaning |
|------|---------|
| NPN | Non-Public Network — official 3GPP term for private 5G |
| SNPN | Standalone NPN — fully independent, no public operator |
| PNI-NPN | Public Network Integrated NPN — uses operator infrastructure |
| Nkom | Norwegian telecom regulator — allocates NPN spectrum |
| 3.8–4.2 GHz | Norway's dedicated NPN spectrum band |
| Data sovereignty | Data stays on customer premises, not shared with operator |

---

## What I want to learn next

- How does a device know it is connecting to an NPN vs a public network?
- What is the onboarding process for adding a new device to an SNPN?
- How does Norwaves plan and design an NPN for a specific customer site?

---

*Previous: [What is Network Slicing?](What-is-Network-Slicing)*  
*Next: [Norway NPN Spectrum — Nkom](Norway-NPN-Spectrum-Nkom)*
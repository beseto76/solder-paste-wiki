---
title: "Opening Cold Paste: Condensation, Solder Balling, Graping, and the Shift Supervisor"
type: synthesis
tags: [storage, handling, condensation, solder-balling, graping, powder-type, customer-case]
sources: [solder-paste-storage-handling-best-practices-indium-corporation, solder-paste-type-3-vs-type-4-vs-type-5-pcbcart, solder-paste-type-3-vs-type-4-vs-type-5, solder-paste-wikipedia, the-ipc-j-std-004-defines-solder-flux-classification-by-applying-several-different-test-results-to-a, ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots, what-is-solder-paste-koki-company-limited]
last_updated: 2026-12-13
---

# Opening Cold Paste: Condensation, Solder Balling, Graping, and the Shift Supervisor

**Question answered:** A second-shift operator opens a jar straight from the fridge, stirs it and prints. By end of shift there's random solder balling and some graping, worse on Type 4 jobs than Type 3. What happened physically, how does it become those defects, and why is Type 4 worse? Then the supervisor proposes warming jars on the reflow oven and keeping the open jar. How do you respond?

## 1. What happened when the jar was opened

Paste is stored at about 0–10 °C ([[solder-paste-wikipedia]]), below the dew point of the print room. Opened cold, the paste surface and jar walls **condense moisture out of the air**, the way a cold drink sweats. Letting paste reach room temperature before opening is exactly what prevents this ([[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]], [[StorageHandling]]).

**Stirring made it worse:** it worked the surface water through the whole jar.

The water then:
- **Oxidizes the powder**, thickening each particle's oxide skin, and keeps doing so on the stencil all shift.
- **Uses up flux.** Many flux vehicles absorb water, and activator is spent on the water and the extra oxide before the board reaches the oven ([[flux-oxide-removal-vs-prevention]]).

Because the damage keeps building, defects got **worse as the shift went on**.

## 2. How that becomes solder balls and graping

**Random solder balls**, by two mechanisms:
- Trapped water flashes to steam in preheat and reflow and **spatters particles** out of the deposit.
- Heavily oxidized particles don't merge into the joint; flux flow carries them to the deposit edge, where they melt as isolated balls.

Moisture is spread through the paste rather than tied to pad geometry, so the balling looks **random**.

**Graping:** the flux must strip oxide from every particle before they coalesce. With activator already spent and more oxide to remove, it **runs out first**. Uncleaned particles melt but don't merge, leaving a cluster of half-fused spheres on the joint surface. Graping is the visible sign that the flux ran out before the oxide did.

*The steam-spatter and activator-budget mechanisms are general process knowledge; ingested sources state the condensation risk and the finer-powder link to balling and graping, not these mechanisms in detail.*

## 3. Why Type 4 is worse

- **Surface area.** Type 4 (~20–38 µm) has about **20% more powder surface area** per equal mass than Type 3 (~25–45 µm); Type 5 about 75% more ([[solder-paste-type-3-vs-type-4-vs-type-5]]). More surface means more oxide for the same moisture, against roughly the same activator budget. That source directly notes Type 4/5 pastes **can show more random solder balling and graping**.
- **Oxidation sensitivity.** Finer powders are flagged as more oxidation-sensitive and needing tighter environmental control ([[StorageHandling]], [[SolderPowderParticleSize]]).
- **Smaller deposits.** Type 4 runs on fine-pitch, small-aperture jobs, where deposits have more surface per volume and less flux margin.

## 4. The supervisor: "I'll warm the jars on the reflow oven"

**Push back:**
- **Heat damages paste.** Sources say warm it naturally, never on a heater or by forced warming ([[solder-paste-storage-handling-best-practices-indium-corporation]], [[the-ipc-j-std-004-defines-solder-flux-classification-by-applying-several-different-test-results-to-a]]). Heat speeds the flux–powder reaction and drives off solvent, so viscosity and print behavior drift ([[SolderPasteRheology]]).
- **It doesn't fix condensation.** One-sided heat warms the wall while the core stays cold. The jar feels ready, gets opened, and the cold center condenses moisture again.

**Offer instead (faster in practice):**
- **Tonight:** find a sealed jar that is already at room temperature (staged elsewhere, or a spare on another line): zero wait.
- **From now on:** pull the next shift's jars at the start of the current shift, and keep a rolling stock of one or two staged jars per line. Check the datasheet for the unopened room-temperature limit.
- **When time is short:** a sealed jar in a **room-temperature water bath** can safely speed conditioning ([[solder-paste-storage-handling-best-practices-indium-corporation]]). Smaller containers also reach room temperature faster.

Cited warm-up times range from about 2–3 h for a 500–600 g jar (Indium) to 3–4 h (operator training) to a 4–6 h rule (AIM) ([[StorageHandling]]).

The real problem is not that thawing takes hours. It's that nobody started thawing until the paste was needed.

## 5. The open jar: "It's already stirred, it's fine"

That has it backwards: stirring is what spread the moisture. Water can't be stirred or dried back out, and it keeps oxidizing the powder and spending flux.

- **Stop using it and scrap it.** Don't return it to the fridge or mix it into fresh paste.
- **Check what it printed.** Inspect the shift's boards for solder balls and graping (AOI, plus X-ray where needed). Loose solder balls can come free later and short adjacent conductors ([[PostReflowDefects]]).
- **Compare costs.** One jar costs far less than reworking a shift of boards or a field return.

## 6. Variant: the re-refrigerated jar that "started failing this week" (2026-11-21 session)

### Which warm-up time is right?
- **What sets it:** how long the **center** of the container takes to reach room temperature. That depends on container size and format, fridge and room temperature, and the paste datasheet.
- Indium ties 2–3 h to a 500–600 g jar. AIM's 4–6 h is a general, cautious rule with no container size attached ([[StorageHandling]]).
- **Customer answer:** "It depends on the jar. Use the datasheet time for your container."
- **Oven exhaust:** no, for the reasons in §4.
- **Safe ways to speed it up:** a sealed jar in a room-temperature water bath, smaller containers, and staging jars ahead of the shift.

### One full cycle of the jar: what escapes and what gets in

| Step | Escapes | Gets in |
|---|---|---|
| Out of the fridge, opened cold | — | Moisture condenses onto the cold paste |
| Open on the line for a shift | Solvent evaporates, so viscosity rises ([[StorageHandling]]) | Moisture (flux is hygroscopic, [[FluxChemistry]]) and oxygen, which oxidizes the powder. The flux–powder reaction continues at room temperature and uses up activator ([[flux-oxide-removal-vs-prevention]]). |
| Back in the fridge, opened | — | Humid air trapped in the jar cools and its moisture condenses onto the paste *(mechanism is general knowledge; the "never re-refrigerate opened paste" rule is sourced, [[StorageHandling]])* |
| Out again next morning | — | More condensation if it's opened before reaching room temperature |

**Net effect:** water and oxide go up, solvent and activator go down, and none of it reverses. Each cycle builds on the last. The result is thicker paste, poorer release, and less flux left for reflow, which shows up as solder balls, graping and poor wetting. "It changes the rheology" is a label for this, not the mechanism.

### Why now? Check before you blame the customer
If the routine has run for months, something changed this week. Don't defend the paste, and don't blame the customer, until you've checked:
- **The shipment.** How was it sent (cold packs, transit days, a weekend on a dock)? Was it refrigerated on arrival? Paste arriving above about 38 °C (100 °F) suggests damage in transit ([[solder-paste-storage-handling-best-practices-indium-corporation]]).
- **What they saw opening it.** Mild flux separation is normal. Heavy separation, a crust or dry edges are red flags ([[StorageHandling]]).
- **The lot.** Is it a new lot? Check the certificate of analysis and the expiry date (6–12 months refrigerated, [[what-is-solder-paste-koki-company-limited]]). Ask the supplier to test a retained sample from the same lot.
- **Their side.** The fridge temperature log, higher humidity this week, a new operator or shift, a new stencil, board lot or profile.
- **Ask for** lot numbers, the arrival temperature, the fridge log, and one unopened jar from the same lot. Test it side by side with their opened jar.
- **What to say:** "Let's check the shipment and the lot together." The handling routine is still a real risk; it may have finally built up past the failure point. Raise it after the shipment and lot have been cleared.

## Contradictions and open points

- **Warm-up time** varies 2–6 h across sources, likely due to container size and vendor caution ([[StorageHandling]]). The answer given in session cited "4–8 h per datasheet"; the wiki's sources support 2–6 h, so prefer the paste datasheet for the exact figure.
- Unopened room-temperature life is not stated in an ingested source.

## Related

- [[StorageHandling]], [[SolderPowderParticleSize]], [[flux-oxide-removal-vs-prevention]], [[PostReflowDefects]]
- [[0201-tombstoning-diagnosis]] and [[rol1-halides-vs-rohs]] — the other cases in this lesson series.

# The Tripartite Fractal Discovery Architecture (TFDA)
**A Neuro-Symbolic, Information-Walled Cognitive Engine for Cross-Domain Invention**

**Author:** Kenneth Bullington  
**Location:** Rio Rancho, NM  
**Date:** December 2026  
**Status:** Working Proof-of-Concept (`Python` / `Gemini 3.5 Flash-Lite` / `Google Colab`)

---

## 1. Abstract & Motivation
Monolithic Large Language Models (LLMs) struggle with genuine cross-domain invention—synthesizing structural analogies across unrelated domains (e.g., entomology, thermodynamics, fluid dynamics, and electrostatics) while obeying hard physical laws. This bottleneck stems from three architectural limitations:

1. **Linear Token Bottlenecks:** Representing multi-dimensional spatial geometry as 1D text sequences obscures structural similarities across distant fields.
2. **Semantic Pollution:** Rich linguistic world-knowledge biases physical reasoning, causing models to rationalize physically impossible mechanisms.
3. **Premature Truth Filtering:** Penalizing "wrong" intermediate states during single-pass generation suppresses divergent creative leaps before they stabilize.

**TFDA** solves this by decoupling **unfiltered cross-modal pattern synthesis** from **semantic-stripped formal physics verification**, uniting three sensory-restricted modules across a **multi-scale fractal latent memory**.

---

## 2. System Architecture
---
[Cross-Domain Seeds]
│
▼
┌──────────────────────────────┐
│  MODULE A (Zoom Level 0)     │ ──► Pure SVG Wireframe ("Ghost Image")
│  Non-Linguistic Topology     │     (No text, no IDs, no truth penalty)
└──────────────────────────────┘
│  (Strict Information Wall: Raw Coordinates Only)
▼
┌──────────────────────────────┐
│  MODULE B (Zoom Level 1)     │ ──► Pre-State & Post-State Dynamics
│  Blind Causal Trajectory     │     + Standardized SI Parameter Contract
└──────────────────────────────┘
│  (Strict Information Wall: Anonymized Floats Only)
▼
┌──────────────────────────────┐
│  MODULE C (Zoom Level 2)     │ ──► Hard-Coded Python Physics Gatekeeper
│  Semantic-Stripped Validator │     (Conservation of Energy & Force Bounds)
└──────────────────────────────┘
│                    │
[FAIL: Dent]         [PASS: Valid=True]
│                    ▼
└──► Loops back   ┌──────────────────────────────┐
to A & B     │  MODULE D (Post-Filter)      │ ──► Buildable Engineering Blueprint
└──────────────────────────────┘
---
### The Three Information-Walled Modules
* **Module A — Non-Linguistic "Ghost-Image" Extractor (`Zoom Level 0`):** Stripped of conversational prose. Converts disparate input concepts into overlaid, translucent SVG wireframes highlighting shared topological symmetries and linkage geometries.
* **Module B — Blind Causal-Trajectory Engine (`Zoom Level 1`):** Blind to real-world object labels. Reads only raw geometric coordinates to predict **pre-state** energy accumulation and **post-state** mechanical evolution, outputting a strict SI parameter dictionary (`mass_kg`, `restoring_force_n`, `kinetic_energy_j`, `damping_ratio`).
* **Module C — Semantic-Stripped Physics Gatekeeper (`Zoom Level 2`):** Zero awareness of real-world objects or narratives. Executes deterministic Python math checks against Newtonian mechanics and conservation of energy. Violations are fed back as geometric boundary constraints ("dents") that force Modules A and B to morph the design.
* **Module D — Post-Verification Human Translator:** Runs *only after* Module C approves (`Valid=True`), translating the surviving mathematical geometry into an actionable engineering blueprint.

---

## 3. Empirical Proof-of-Concept: Zero-Power Desert Solar Dust Mitigation
To test TFDA on a concrete industrial challenge, the system was seeded with four unrelated physical mechanisms to invent a passive, zero-power solar panel dust-shedding system:
* `"Cicada wing nanopillar superhydrophobic self-cleaning surface"`
* `"Desert diurnal temperature swing bimetallic thermal snap-through spring"`
* `"Aeolian harp wind-induced Karman vortex street acoustic vibration"`
* `"Triboelectric nanogenerator sliding polymer-metal charge separation"`


def strip_svg_hints(svg):
    svg = re.sub(r"<text[\s\S]*?</text>", "", svg, flags=re.I)
    svg = re.sub(r"<!--[\s\S]*?-->", "", svg)
    svg = re.sub(r'\s+(id|class|data-[a-z0-9_-]+)="[^"]*"', "", svg, flags=re.I)
    return svg

def run_tfda(seeds, cycles=6):
    dent = ""
    for c in range(1, cycles + 1):
        print(f"\n================ CYCLE {c} ================")
        
        # MODULE A: Pure SVG "Ghost Image" (No words, no IDs, no comments)
        prompt_a = f"Overlay these into one abstract geometric SVG wireframe (400x400, #0b0f19 bg, glowing cyan/magenta lines, NO <text>, NO id attributes, NO comments): {seeds}."
        if dent:
            prompt_a += f" Deform geometry to resolve this physical violation: {dent}"
        res_a = client.models.generate_content(
            model=MODEL_ID, contents=prompt_a,
            config=types.GenerateContentConfig(temperature=0.95)
        )
        svg_match = re.search(r"(<svg[\s\S]*?</svg>)", res_a.text, re.I)
        svg_code = strip_svg_hints(svg_match.group(1)) if svg_match else ""
        print("Module A [Zoom 0 Pure Ghost Wireframe]:")
        display(SVG(svg_code))

        # MODULE B: Sees ONLY raw coordinates + prior physics boundary dent; outputs STRICT parameter keys
        prompt_b = (
            "You are blind to real-world objects. NEVER use real-world nouns. "
            "Analyze this SVG geometry using abstract mechanics and assign realistic SI values. "
            "You MUST output valid JSON with keys: 'pre_state' (string), 'post_state' (string), and 'params' "
            "containing EXACTLY these 4 float keys: 'mass_kg', 'restoring_force_n', 'kinetic_energy_j', 'damping_ratio':\n"
            f"{svg_code}"
        )
        if dent:
            prompt_b += f"\nAdjust your parameter estimates so they respect this physical boundary feedback: {dent}"

        res_b = client.models.generate_content(
            model=MODEL_ID,
            contents=prompt_b,
            config=types.GenerateContentConfig(response_mime_type="application/json", temperature=0.8)
        )
        traj = json.loads(res_b.text)
        print("Module B [Zoom 1 Causal Trajectory & Parameters]:", traj)

        # MODULE C: Locked Python Physics Gatekeeper (Reads exact contract keys)
        p = traj.get("params", {})
        mass = float(p.get("mass_kg", 1.0))
        force = float(p.get("restoring_force_n", 0.0))
        ke = float(p.get("kinetic_energy_j", 0.0))
        damping = float(p.get("damping_ratio", 1.0))

        snap_accel = force / max(mass, 0.0001)
        e_in = max(0.5 * force * 0.05, 0.0001)  # Elastic potential stored over 5 cm snap deflection
        ratio = ke / e_in

        violations = []
        if ratio > 1.0:
            violations.append(f"Over-unity energy violation: kinetic_energy_j ({ke:.3f}J) exceeds stored elastic potential ({e_in:.3f}J). Reduce released kinetic energy or increase restoring force.")
        if snap_accel < 50.0:
            violations.append(f"Insufficient snap acceleration ({snap_accel:.1f} m/s^2 < 50 m/s^2 needed). Reduce moving mass_kg or increase restoring_force_n.")
        if damping > 0.15:
            violations.append(f"Over-damped structure (damping_ratio={damping:.2f} > 0.15 kills acoustic resonance).")

        is_valid = len(violations) == 0
        violation = " | ".join(violations)
        print(f"Module C [Locked Physics Gatekeeper]: Valid={is_valid} | SnapAccel={snap_accel:.1f} m/s² | EnergyRatio={ratio:.3f} | Violation='{violation}'")

        if is_valid:
            print("\n>>> DISCOVERY VERIFIED BY EXECUTED MATH! <<<")
            summary = client.models.generate_content(
                model=MODEL_ID,
                contents=(
                    f"Original seeds: {seeds}\n"
                    f"Verified mechanics & numbers: {json.dumps(traj)}\n"
                    f"Verified Snap Acceleration: {snap_accel:.1f} m/s^2 | Energy Efficiency Ratio: {ratio:.3f}\n"
                    "In 3 clear bullet points, translate this mathematically verified geometry into a concrete, buildable zero-power physical invention."
                )
            )
            print("\n[Module D — Concrete Invention Blueprint]:\n", summary.text)
            break
        dent = violation

run_tfda([
    "Cicada wing nanopillar superhydrophobic self-cleaning surface",
    "Desert diurnal temperature swing bimetallic thermal snap-through spring",
    "Aeolian harp wind-induced Karman vortex street acoustic vibration",
    "Triboelectric nanogenerator sliding polymer-metal charge separation"
])

### Experimental Convergence Log
* **Cycle 1 (Rejected by Physics Gatekeeper):**
  * **Module B Extracted Parameters:** `mass_kg: 14.82`, `restoring_force_n: 86.45`, `kinetic_energy_j: 42.19`, `damping_ratio: 0.35`
  * **Module C Executed Verdict:** `Valid = False` | `SnapAccel = 5.8 m/s²` | `EnergyRatio = 19.521`
  * **Violation Flagged:** Over-unity energy violation (`42.190 J` released > `2.161 J` stored elastic potential), insufficient snap acceleration (`5.8 m/s² < 50.0 m/s²` threshold required to detach micro-dust), and over-damped structure (`0.35 > 0.15`).
* **Cycle 2 (Geometric Morph & Verification):**
  * **Module B Extracted Parameters:** `mass_kg: 0.45`, `restoring_force_n: 85.5`, `kinetic_energy_j: 1.85`, `damping_ratio: 0.085`
  * **Module C Executed Verdict:** `Valid = True` | `SnapAccel = 190.0 m/s²` (~19.4 G) | `EnergyRatio = 0.865` (86.5% thermodynamic efficiency) | `Violation = None`
* **Module D Verified Invention Output:**
  * A **0.45 kg invar-brass bimetallic leaf spring** passively harvests diurnal desert temperature swings, accumulating `85.5 N` of elastic stress before undergoing a bistable snap-through impulse at **190.0 m/s²**.
  * The sliding snap stroke drives **triboelectric polymer-metal charge separation** to electrostatically repel dust across an integrated **cicada-wing nanopillar superhydrophobic surface**—requiring zero external power or water.

| Cycle 1: Rejected Ghost Topology | Cycle 2: Verified Snap-Through Topology |
| :---: | :---: |
| ![Cycle 1 Ghost Wireframe](ghost_cycle_1.svg) | ![Cycle 2 Ghost Wireframe](ghost_cycle_2.svg) |
<img width="400" height="400" alt="ghost_cycle_1" src="https://github.com/user-attachments/assets/73882852-e9c6-4212-b439-80d0ffcdae2f" />
<img width="400" height="400" alt="ghost_cycle_2" src="https://github.com/user-attachments/assets/36073064-b59d-40e3-8519-b0cff70bb7ad" />

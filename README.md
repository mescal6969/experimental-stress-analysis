# EMT 5203 — Interactive 2D Stress & Strain Rosette Analyzer

An interactive browser-based web application for **EMT 5203: Experimental Stress Analysis** (BSc Mechatronic Engineering, Dedan Kimathi University of Technology, Academic Year 2026/2027).

No backend or installation is required — open `index.html` in any browser or deploy directly via **GitHub Pages**.

---

## Features

1. **2D Plane Stress Analysis**
   - Inputs: Normal stresses σx, σy (MPa), shear stress τxy (MPa), and arbitrary plane angle θ (degrees).
   - Outputs: Principal stresses (σ₁, σ₂), principal angles (θp₁, θp₂), maximum in-plane shear stress (τmax), average stress (σavg), and transformed stresses (σx', σy', τx'y') on the chosen plane.
   - Interactive visuals: Real-time **Mohr's Circle** and **Rotated Stress Element** with dynamic arrow flipping for tension/compression/shear.
   - Snap buttons for θp₁, θs (τmax), and 0°, plus live step-by-step calculations.

2. **Strain Rosette Analysis**
   - Supports **Rectangular (0°, 45°, 90°)** and **Delta (0°, 60°, 120°)** rosettes.
   - Inputs: Measured strains (εa, εb, εc in microstrain με), Young's modulus E (GPa), and Poisson's ratio ν (plus common material presets).
   - Outputs: Cartesian strain components (εx, εy, γxy), principal strains (ε₁, ε₂), principal angle θp₁, max engineering shear strain (γmax), and principal/Cartesian stresses via Generalized Hooke's Law.
   - Visuals: **Rosette Gauge Orientation Diagram** (showing principal axis θp₁) and **Mohr's Circle of Strain** (ε vs. γ/2).

3. **Validation Suite (5 Benchmark Cases)**
   - Compares independent hand calculations against live computed results with absolute error and PASS/FAIL status.
   - One-click **Load into Calculator** buttons for live verification.

4. **Study Guide & Defense Q&A**
   - Equation summary, sign conventions, `atan2` quadrant rationale, and viva defense Q&A.

---

## Assumptions & Sign Conventions

- **Plane stress condition:** σz = τxz = τyz = 0.
- **Material model (strain rosettes):** Homogeneous, isotropic, linear-elastic material obeying Generalized Hooke's Law.
- **Normal stress (σ):** Positive (+) = tension (outward), Negative (−) = compression (inward).
- **Shear stress (τxy):** Positive (+) on the +x face points upward (+y).
- **Angle (θ):** Positive (+) measured counter-clockwise (CCW) from the +x axis.
- **Mohr's Circle convention:** Positive shear (τ or γ/2) is plotted **downward** so that a CCW rotation of θ on the physical element corresponds directly to a CCW rotation of 2θ on Mohr's Circle.
- **Units:** Stresses in **MPa**, strains in **με** (10⁻⁶), Young's modulus E in **GPa**, angles in **degrees**.

---

## Key Equations

### 1. 2D Plane Stress Transformation
- Center & Radius:
  - σavg = (σx + σy) / 2
  - R = τmax = √[((σx − σy) / 2)² + τxy²]
- Principal Stresses & Angles:
  - σ₁,₂ = σavg ± R
  - θp₁ = 0.5 × atan2(2τxy, σx − σy)  *(uses full-quadrant `atan2` to point strictly to σ₁)*
  - θp₂ = θp₁ ± 90°,  θs = θp₁ − 45°
- Arbitrary Plane θ:
  - σx' = σavg + ((σx − σy) / 2)cos(2θ) + τxy sin(2θ)
  - σy' = σavg − ((σx − σy) / 2)cos(2θ) − τxy sin(2θ)
  - τx'y' = −((σx − σy) / 2)sin(2θ) + τxy cos(2θ)

### 2. Strain Rosettes
- **Rectangular (0°, 45°, 90°):**
  - εx = εa,  εy = εc,  γxy = 2εb − (εa + εc)
- **Delta (0°, 60°, 120°):**
  - εx = εa,  εy = [2(εb + εc) − εa] / 3,  γxy = (2 / √3)(εb − εc)
- **Principal Strains:**
  - ε₁,₂ = (εx + εy)/2 ± √[((εx − εy)/2)² + (γxy/2)²]
  - γmax = ε₁ − ε₂,  θp₁ = 0.5 × atan2(γxy, εx − εy)
- **Generalized Hooke's Law (Plane Stress):**
  - σ₁ = [E / (1 − ν²)](ε₁ + νε₂)
  - σ₂ = [E / (1 − ν²)](ε₂ + νε₁)
  - G = E / [2(1 + ν)],  τxy = Gγxy

---

## Validation Summary

| Case | Type | Inputs | Key Expected (Hand Calc) | Computed (App) | Status |
|---|---|---|---|---|---|
| 1 | 2D Stress (General) | σx=80, σy=−40, τxy=35 MPa, θ=30° | σ₁=89.46, σ₂=−49.46 MPa, θp₁=15.13°, σx'=80.31 MPa | σ₁=89.46, σ₂=−49.46 MPa, θp₁=15.13°, σx'=80.31 MPa | PASS |
| 2 | 2D Stress (Quad III) | σx=−50, σy=30, τxy=−40 MPa, θ=−25° | σ₁=46.57, σ₂=−66.57 MPa, θp₁=−67.50° | σ₁=46.57, σ₂=−66.57 MPa, θp₁=−67.50° | PASS |
| 3 | 2D Stress (Pure Shear) | σx=0, σy=0, τxy=60 MPa, θ=45° | σ₁=60.00, σ₂=−60.00 MPa, τx'y'=0.00 MPa | σ₁=60.00, σ₂=−60.00 MPa, τx'y'=0.00 MPa | PASS |
| 4 | Rectangular Rosette | εa=400, εb=250, εc=−100 με, E=200 GPa, ν=0.30 | γxy=200 με, ε₁=419.26 με, σ₁=84.28 MPa, σ₂=1.43 MPa | γxy=200.00 με, ε₁=419.26 με, σ₁=84.28 MPa, σ₂=1.43 MPa | PASS |
| 5 | Delta Rosette | εa=300, εb=150, εc=−150 με, E=70 GPa, ν=0.33 | εy=−100 με, γxy=346.41 με, σ₁=24.37 MPa | εy=−100.00 με, γxy=346.41 με, σ₁=24.37 MPa | PASS |

---

## Deploying to GitHub Pages

1. Create a new **public** GitHub repository (e.g., `emt5203-stress-analysis`).
2. Upload `index.html` and `README.md` to the root of the `main` branch.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
5. Wait ~1–2 minutes and copy the live URL GitHub provides to submit alongside your repository link.

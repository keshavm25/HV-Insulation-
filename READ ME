# 3D Electrostatic Simulation of a High-Voltage Dielectric Insulator

**High Voltage Engineering Project**  
**Department of Electrical Engineering, IIT Kanpur**  
**Course:** High Voltage Engineering (EE698S)

---

## 📌 Project Overview

This project presents a comprehensive **3D electrostatic simulation of a 132 kV high-voltage disc/string dielectric insulator** using **COMSOL Multiphysics 6.x**.

The insulator geometry is analytically generated in **MATLAB** using a series of `(X, R)` coordinate points. The profile is smoothed using **PCHIP (Piecewise Cubic Hermite Interpolating Polynomial)** interpolation and exported as a CSV file.

The generated profile is then imported into COMSOL as a parametric interpolation curve, converted into a closed 2D profile, and revolved through 360° to create the complete 3D insulator model.

The electrostatic model evaluates the electric potential, electric field distribution, equipotential surfaces, surface electric field, and internal dielectric stress under a rated voltage of **132 kV**.

---

## 🎯 Objectives

- Develop a smooth and parametrically controlled high-voltage insulator profile using MATLAB
- Generate the insulator geometry using `(X, R)` coordinate points and PCHIP interpolation
- Import the MATLAB-generated profile into COMSOL using CSV interpolation
- Construct a complete 3D rotationally symmetric insulator model
- Perform 3D electrostatic analysis at **132 kV**
- Evaluate electric field magnitude and equipotential distribution
- Identify regions of high electric stress and potential corona inception
- Study the influence of shed radius, shed spacing, and number of sheds
- Optimize the insulator geometry for improved corona safety margin

---

## ⚡ Insulator Specifications

| Parameter | Value |
|-----------|-------|
| Application | High-Voltage Outdoor Insulator |
| Rated Voltage | 132 kV |
| Insulator Material | Glazed Porcelain |
| Relative Permittivity | εr = 5.8 |
| Air Relative Permittivity | εr ≈ 1.0 |
| Corona Inception Field | 3 × 10⁶ V/m |
| Baseline Shed Radius | 72.5 mm |
| Baseline Shed Spacing | 37.5 mm |
| Baseline Number of Sheds | 4 |
| Baseline Peak Surface Field | 2.80 MV/m |
| Optimized Shed Radius | 82 mm |
| Optimized Shed Spacing | 39 mm |
| Optimized Number of Sheds | 4 |
| Optimized Peak Surface Field | 2.25 MV/m |
| Optimized Corona Safety Margin | 1.33 |

---

## 🧠 Methodology

### 1. MATLAB Geometry Generation

- Define the insulator profile using `(X, R)` coordinate key-points
- Perform data cleaning and duplicate removal
- Enforce monotonicity of the axial coordinate
- Apply PCHIP interpolation for profile smoothing
- Generate a fine grid of approximately 500 points
- Export the smoothed profile as a CSV file

### 2. COMSOL Geometry Construction

- Import the MATLAB-generated CSV profile
- Convert millimetre coordinates to SI metres
- Create the closed 2D cross-sectional profile
- Revolve the profile through **360°**
- Generate the complete 3D rotationally symmetric insulator

### 3. Air Domain

- Enclose the insulator inside a large spherical air domain
- Use an air-domain radius sufficiently larger than the insulator
- Apply Boolean Difference to create separate air and porcelain domains

### 4. Material Assignment

**Porcelain:**
- Relative permittivity: εr = 5.8
- Electrical conductivity: 10⁻¹² S/m
- Density: 2400 kg/m³
- Dielectric strength: 10–12 kV/mm

**Air:**
- Relative permittivity: εr ≈ 1.0
- Electrical conductivity: 0 S/m
- Corona inception field: 3 × 10⁶ V/m

### 5. Boundary Conditions

- High-voltage pin: **132 kV**
- Grounded cap: **0 V**
- Outer air boundary: zero-charge Neumann condition
- Automatic electromagnetic continuity at the porcelain–air interface

### 6. Meshing

- Physics-controlled **Fine mesh**
- Manual refinement at:
  - Shed edges
  - Shed tips
  - Triple-junction regions
  - Pin and cap fillets
- Approximately **305,000 finite elements**
- Mesh convergence verified with a peak-field variation criterion below 2%

---

## 🛠️ Tools & Software Used

- MATLAB
- COMSOL Multiphysics 6.x
- MATLAB PCHIP Interpolation
- CSV-based Parametric Geometry Import
- Finite Element Method (FEM)
- Electrostatics Physics Interface

---

## 📂 Repository Structure

```text
├── MATLAB/
│   └── Profile_Generation/
│       └── insulator_profile_generation.m
│
├── COMSOL/
│   ├── Geometry/
│   ├── Materials/
│   ├── Boundary_Conditions/
│   ├── Mesh/
│   └── Electrostatics/
│
├── Simulation_Results/
│   ├── Electric_Field/
│   ├── Equipotential/
│   ├── Surface_Field/
│   └── Cut_Plane/
│
├── Parametric_Study/
│   ├── Shed_Radius/
│   ├── Shed_Spacing/
│   └── Number_of_Sheds/
│
├── Data/
│   └── insulator_profile.csv
│
├── Documentation/
│   └── Project_Report.pdf
│
└── README.md

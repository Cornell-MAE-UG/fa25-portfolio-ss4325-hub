---
layout: project
title: MAE 3070 Final Project
description: Final Project
technologies: [Jekyll, Markdown, CAD, Granta]
image: assets/images/ThumbnailODP5.png
---

<div style="border:1px solid #ddd; border-radius:10px; padding:1rem 1.25rem; margin:1rem 0 1.5rem 0; background:#fafafa;">
  <h2 style="margin-top:0;">Project Navigation</h2>
  <p style="margin-bottom:0.5rem;">Use the links below to jump directly to each portfolio milestone.</p>
  <ul style="margin-bottom:0;">
    <li><a href="#Reflection">Reflection</a></li>
    <li><a href="#functional-prototype">Functional Prototype</a></li>
  </ul>
</div>

---
## <a id="Overview"></a>Project Overview

For the final project in MAE 3270: Mechanics of Combined Loading, I designed a non-ratcheting, horizontally indicating torque wrench with a 3/8-inch drive rated for 600 in-lbf. The goal was to increase the sensitivity of the wrench by maximizing the deflection of its handle while maintaining sufficient resistance to yielding, crack growth, and fatigue. I used MATLAB to perform analytical calculations and iterate the design, Granta EduPack to compare materials, CAD to model the wrench, and ANSYS Mechanical to evaluate its stress and deformation.

| Design requirement | Target |
| --- | ---: |
| Rated torque | 600 in-lbf |
| Drive center to load point | 16 in |
| Load point deflection | ≥ 1 in |
| Strength safety factor | ≥ 2 |
| Crack growth safety factor | ≥ 2 |
| Fatigue safety factor | ≥ 1.5 |
| Fatigue life | 100,000 fully reversed cycles (R = −1) |
| Assumed crack depth | 0.04 in |

---

## <a id="BaselineDesign"></a>Baseline Design

The baseline design consisted of a rectangular M42 steel handle with a width of 0.45 in, a thickness of 0.50 in, and a distance of 16 in from the center of the drive to the load point.

![Baseline torque wrench CAD model]({{ '/assets/images/wrench-baseline-cad.png' | relative_url }})

*Figure 1. CAD model of the baseline torque wrench.*

### Hand Calculations

I modeled the handle as a rectangular cantilever beam subjected to a lateral force. The applied torque of 600 in-lbf corresponds to a force of 37.5 lbf at the load point. The equations used in MATLAB were:

| Parameter | Equation |
| --- | --- |
| Applied force | F = T/L |
| Area moment of inertia | I = bh³/12 |
| Maximum normal bending stress | σ = 6T/(bh²) |
| Load point deflection | δ = 4TL²/(Ebh³) |
| Strength safety factor | X₀ = S/σ |
| Crack growth safety factor | Xₖ = Kᵢ꜀/(Yσ√(πa)) |
| Fatigue safety factor | Xₛ = S_f/σ_a |

Here, h is the handle width, b is its thickness, E is Young's modulus, S is the applicable yield or tensile strength, Y = 1.12 is an approximate edge-crack geometry factor, and a = 0.04 in. For fully reversed bending, the alternating stress amplitude is the maximum absolute bending stress.

| Parameter | Baseline hand calculation | Requirement | Result |
| --- | ---: | ---: | --- |
| Maximum normal stress | 35.56 ksi | — | — |
| Load point deflection | 0.4214 in | ≥ 1 in | Fail |
| Strength safety factor | 10.40 | ≥ 2 | Pass |
| Crack growth safety factor | 1.06 | ≥ 2 | Fail |
| Fatigue safety factor | 4.22 | ≥ 1.5 | Pass |

The baseline design satisfied the strength and fatigue requirements but failed the deflection and crack growth requirements.

### Finite Element Analysis

I imported the baseline CAD model into ANSYS Mechanical and performed a static structural analysis. The upper 0.40 in of the drive was constrained, and a lateral force of 37.5 lbf was applied at the load point to produce the rated torque.

![Baseline normal stress contour]({{ '/assets/images/wrench-baseline-normal-stress.png' | relative_url }})

*Figure 2. Normal stress in the x-direction for the baseline design.*

![Baseline deformation contour]({{ '/assets/images/wrench-baseline-deformation.png' | relative_url }})

*Figure 3. Total deformation of the baseline design.*

| Parameter | Hand calculation | FEM result | Difference relative to hand calculation |
| --- | ---: | ---: | ---: |
| Maximum tensile normal stress | 35.56 ksi | 79.835 ksi | +124.5% |
| Load-end deformation | 0.4214 in | 0.46389 in | +10.1% |

### Comparison of Hand and FEM Calculations

**Normal stress:** The maximum normal stress from FEM was considerably higher than the analytical result. The hand calculations assume a uniform cantilever beam, whereas the FEM model includes the geometry of the drive and the stress concentrations near the connection between the drive and the handle. This is where the maximum normal stress occurred in the FEM contour.

**Displacement:** The FEM deformation was about 10.1% higher than the analytical prediction. One likely reason is that the beam model assumes a perfectly fixed handle at the drive center, while the FEM model includes deformation of the drive and the surrounding geometry. Both calculations indicated that the baseline design did not meet the minimum deflection requirement.

---

## <a id="ImprovedDesign"></a>Improved Design

### CAD Model and Design Iterations

I first changed the material from M42 steel to D6AC quenched and tempered steel while keeping the original geometry. This increased the fracture safety factor from 1.06 to 4.00, but the predicted deflection was still below 1 in. I then reduced the handle width from 0.45 in to 0.34 in, keeping the thickness and distance from the drive to the load point constant.

Reducing the width was particularly effective because deflection is inversely proportional to the cube of the width, while bending stress is inversely proportional to its square. Since the reduced handle width was narrower than the drive, I locally increased the width of the head to prevent overhang.

![Improved torque wrench CAD model]({{ '/assets/images/wrench-final-cad.png' | relative_url }})

*Figure 4. Final iterated CAD model with a narrower handle and wider head.*

![Dimensioned CAD model]({{ '/assets/images/wrench-final-dimensions.png' | relative_url }})

*Figure 5. Key dimensions of the improved torque wrench, in inches.*

| Dimension | Baseline | Improved design |
| --- | ---: | ---: |
| Drive center to load point | 16 in | 16 in |
| Handle width | 0.45 in | 0.34 in |
| Handle thickness | 0.50 in | 0.50 in |
| Nominal drive size | 3/8 in | 3/8 in |
| Local head width | — | 0.540 in |
| Local head length | — | 1.375 in |

### Material Selection

I considered aluminum 2618A-T6, ASTM A53 Grade B steel, AISI 1340 oil quenched and tempered steel, 300M high-carbon steel, and D6AC steel in Granta EduPack. I selected D6AC quenched and tempered steel because it had higher fracture toughness than 300M at a comparable material cost. Its fracture resistance addressed one of the main limitations of the baseline design while retaining sufficient strength and fatigue resistance for the preliminary handle calculations.

Granta provided ranges for the material properties. I used the upper bound of Young's modulus, the lower bounds of the strength properties, fracture toughness and fatigue strength, and the midpoint of Poisson's ratio and density. Using the upper bound of Young's modulus produces a conservative estimate of deflection because the wrench has a minimum deflection requirement.

| Material property | D6AC design value |
| --- | ---: |
| Young's modulus | 30.5 × 10⁶ psi |
| Poisson's ratio | 0.3275 |
| Tensile strength input used in MATLAB | 220 ksi |
| Fracture toughness | 56.4 ksi√in |
| Fatigue strength at 100,000 cycles (R = −1) | 122 ksi |
| Density | 0.285 lb/in³ |
| Material price range | $0.662–$0.921/lb |
| Average material price | $0.7915/lb |

### Analytical Design Results

| Parameter | M42 baseline | D6AC, original geometry | D6AC, improved geometry |
| --- | ---: | ---: | ---: |
| Handle width (in) | 0.45 | 0.45 | 0.34 |
| Load point deflection (in) | 0.4214 | 0.4421 | 1.0250 |
| Maximum normal stress (ksi) | 35.56 | 35.56 | 62.28 |
| Strength safety factor (using supplied strength input) | 10.40 | 6.19 | 3.53 |
| Crack growth safety factor | 1.06 | 4.00 | 2.28 |
| Fatigue safety factor | 4.22 | 3.43 | 1.96 |

The final uniform-handle calculation met the deflection, crack growth, and fatigue targets and exceeded the strength safety factor target when using the supplied tensile strength input. For a ductile steel, the yield strength must be confirmed separately to establish the yield safety factor. The hand calculations do not capture the multiaxial stress state in the drive or the local geometry of the wider head.

### FEM Loads and Boundary Conditions

I performed a static structural analysis of the improved design in ANSYS Mechanical using the same loading and boundary conditions as the baseline. I constrained the upper 0.40 in of the drive and applied a lateral force of 37.5 lbf at the load point, 16 in from the drive center. Young's modulus and Poisson's ratio were entered in ANSYS to model the elastic behavior of D6AC steel. The mesh was refined locally around the drive.

![Schematic of FEM loading and boundary conditions]({{ '/assets/images/wrench-boundary-conditions.svg' | relative_url }})

*Figure 6. Schematic of the applied force and constrained drive.*

### FEM Stress and Deformation Results

![Improved design normal stress contour]({{ '/assets/images/wrench-final-normal-stress.png' | relative_url }})

*Figure 7. Normal stress in the x-direction for the improved design, before adaptive stress refinement.*

![Improved design total deformation contour]({{ '/assets/images/wrench-final-deformation.png' | relative_url }})

*Figure 8. Total deformation of the improved design, before adaptive deformation refinement.*

| FEM result | Value |
| --- | ---: |
| Maximum tensile normal stress, displayed contour | 59.933 ksi |
| Minimum compressive normal stress, displayed contour | −65.384 ksi |
| Maximum absolute normal stress, displayed contour | 65.384 ksi |
| Maximum normal stress along the handle path | 58.689 ksi |
| Global maximum tensile normal stress, finest adaptive mesh | 244.41 ksi (not converged) |
| Maximum total deformation, converged mesh | 1.0389 in |

The maximum deformation occurred at the loaded end of the wrench and exceeded the required 1 in. The maximum absolute normal stress from the initial contour was about 5.0% higher than the analytical bending stress. However, the global maximum normal stress increased during adaptive mesh refinement and did not converge, so the initial contour should not be interpreted as a verified global stress limit.

### Mesh Convergence

![Deformation mesh convergence]({{ '/assets/images/wrench-deformation-convergence.png' | relative_url }})

*Figure 9. Mesh convergence of total deformation.*

| Solution | Elements | Maximum total deformation (in) |
| --- | ---: | ---: |
| 1 | 1,688 | 1.0365 |
| 2 | 5,189 | 1.0389 |

The deformation converged after one refinement, with a change of 0.23211%, below the 5% allowable change used in ANSYS. The converged deformation was approximately 1.35% higher than the analytical prediction of 1.0250 in.

![Normal stress convergence history]({{ '/assets/images/wrench-stress-convergence.png' | relative_url }})

*Figure 10. Adaptive mesh refinement of maximum normal stress.*

| Solution | Elements | Maximum normal stress (ksi) |
| --- | ---: | ---: |
| 1 | 5,189 | 96.350 |
| 2 | 34,366 | 124.82 |
| 3 | 118,417 | 183.01 |
| 4 | 309,655 | 244.41 |

Unlike deformation, the maximum normal stress did not converge. The last reported change was 28.729%, above the 5% tolerance. The continued increase suggests a possible stress singularity associated with the local drive geometry or idealized clamping conditions, although this was not confirmed.

To better understand the bending stress in the handle, I evaluated normal stress along a path on the tensile side of the handle, away from the drive region.

![Normal stress along the handle path]({{ '/assets/images/wrench-final-stress-path.png' | relative_url }})

*Figure 11. Normal stress distribution along the handle.*

The maximum stress along this path was 58.689 ksi, approximately 5.8% below the analytical prediction of 62.28 ksi. This provided a useful comparison with the cantilever beam model but did not establish convergence of the global stress.

### Safety Factors and Design Assessment

Using the maximum absolute normal stress of 65.384 ksi from the initial FEM contour, I repeated the simplified uniaxial safety factor calculations used in MATLAB.

| Criterion | Hand calculation | Initial FEM normal-stress estimate | Required |
| --- | ---: | ---: | ---: |
| Deflection (in) | 1.0250 | 1.0389 (converged deformation) | ≥ 1 |
| Strength SF (using supplied tensile strength) | 3.53 | 3.36 | ≥ 2 |
| Crack growth SF | 2.28 | 2.17 | ≥ 2 |
| Fatigue SF | 1.96 | 1.87 | ≥ 1.5 |

These stress-based safety factors are preliminary estimates based on uniaxial bending and the initial contour. They are not verified safety factors for the entire wrench.

![Equivalent stress contour for the improved design]({{ '/assets/images/wrench-final-equivalent-stress.png' | relative_url }})

*Figure 12. Equivalent (von Mises) stress for the improved design.*

The equivalent stress contour also indicated a localized peak of 167.81 ksi near the drive. The peak requires additional investigation because the drive experiences torsional and multiaxial loading. A more detailed analysis of this region and confirmation of the material yield strength would be necessary to verify the required safety factors for the complete design. The improved design nevertheless met the deflection target and demonstrated the intended improvement in handle flexibility and preliminary fracture resistance.

### Environmental and Economic Factors

| Property | Final design |
| --- | ---: |
| Material | D6AC, quenched and tempered |
| CAD volume | 3.099 in³ |
| Weight | 0.8832 lb |
| Estimated raw material cost | $0.70 |
| Recyclability | Yes |
| Fresh water corrosion resistance | Acceptable |
| Machinability | Average |

The final design was approximately 15% lighter than the 1.044 lb analytical baseline. The raw material cost was calculated by multiplying the final mass by the midpoint of the Granta price range, $0.7915/lb. This estimate does not include machining, heat treatment, coating, packaging, or shipping costs.

---

## <a id="Reflection"></a>Reflection

Other environmental factors I would consider include the potential toxicity of corrosion-resistant coatings, recyclability, and the environmental impact of packaging and shipping. Economic factors would include production and machining costs as well as the tool's service life. For safety, a maximum torque marking and a slip-resistant grip would be useful. Making the grip comfortable and giving the wrench a polished appearance could also improve customer satisfaction.

Additional information I would need includes manufacturing and shipping costs, the appropriate sequence of machining and heat treatment, and the required manufacturing tolerances. I would also need to understand the safety guidelines and testing requirements associated with selling this type of product.

To obtain this information, I would consult engineering handbooks and standards related to heat treatment and machining. I would also speak with machinists, engineers working on similar products, and material suppliers. Visiting a machine shop that works with the same material or manufactures similar tools would help me understand the actual production process and its limitations.

I think lifelong learning is essential for engineers because technology, materials, standards, and regulations are constantly changing. New projects also introduce unfamiliar problems that require new knowledge and skills. Engineering failures can have serious consequences for others, so continuing to learn is important to keeping people safe. I envision myself staying informed about new developments, taking time to learn unfamiliar topics, and reflecting on failures so that I can improve my future designs.

---

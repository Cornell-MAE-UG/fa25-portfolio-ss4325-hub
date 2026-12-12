---
layout: project
title: MAE 3070 Final Project
description: Final Project
technologies: [Jekyll, Markdown, CAD, Granta]
image: assets/images/wrench-final-normal-stress.png

---

<div style="border:1px solid #ddd; border-radius:10px; padding:1rem 1.25rem; margin:1rem 0 1.5rem 0; background:#fafafa;">
  <h2 style="margin-top:0;">Project Navigation</h2>
  <p style="margin-bottom:0.5rem;">Use the links below to jump directly to each portfolio milestone.</p>
  <ul style="margin-bottom:0;">
    <li><a href="#BaselineDesign">Baseline Design</a></li>
    <li><a href="#ImprovedDesign">Improved Design</a></li>
    <li><a href="#Reflection">Reflection</a></li>
  </ul>
</div>

---
## <a id="BaselineDesign"></a>5.1 The Baseline Design

### 5.1.1 Results

#### 1. Hand Calculation Results

The baseline design is made from M42 steel with a rectangular handle of width of 0.45 in, thickness of 0.50 in, and distance of 16 in from the center of the drive to the load point. It has a square 3.8" drive thats 0.5" tall.

![Baseline torque wrench CAD model]({{ '/assets/images/wrench-baseline-cad.png' | relative_url }})

*Figure 1. CAD model of the baseline torque wrench.*

I modeled the handle as a 16" long rectangular cantilever beam. The applied torque of 600 in-lbf corresponds to a force of 37.5 lbf perpendicular to the beam at the load point. The equations used in MATLAB were:

| Parameter | Equation |
| --- | --- |
| Applied force | F = T/L |
| Area moment of inertia | I = bh³/12 |
| Maximum normal bending stress | σ = 6T/(bh²) |
| Load point deflection | δ = 4TL²/(Ebh³) |
| Strength safety factor | X₀ = S/σ |
| Crack growth safety factor | Xₖ = Kᵢ꜀/(Yσ√(πa)) |
| Fatigue safety factor | Xₛ = S_f/σ_a |

#### Results

| Parameter | Baseline hand calculation | Requirement | Result |
| --- | ---: | ---: | --- |
| Maximum normal stress | 35.56 ksi | — | — |
| Load point deflection | 0.4214 in | ≥ 1 in | Fail |
| Strength safety factor | 10.40 | ≥ 2 | Pass |
| Crack growth safety factor | 1.06 | ≥ 2 | Fail |
| Fatigue safety factor | 4.22 | ≥ 1.5 | Pass |

The baseline design satisfied the strength and fatigue requirements but failed the deflection and crack growth requirements.

#### 2. FEM Calculation Results

**Maximum Normal Stress: 79.835 ksi**
**Deformation:  0.46389 in**

![Baseline normal stress contour]({{ '/assets/images/wrench-baseline-normal-stress.png' | relative_url }})

*Figure 2. Normal stress in the x-direction for the baseline design.*

![Baseline deformation contour]({{ '/assets/images/wrench-baseline-deformation.png' | relative_url }})

*Figure 3. Total deformation of the baseline design.*


<br>

### 5.1.2 Questions

#### 1. Comparison of FEM and Hand-Calculated Maximum Normal Stresses

The FEM maximum normal stress of 79.835 ksi was 124.5% higher than the hand-calculated stress of 35.56 ksi. The hand calculations assume a uniform cantilever beam, whereas the FEM model includes the geometry of the drive. This means it includes mutiaxial loading and stress concentrations near the connection between the drive and the handle. This is where the maximum normal stress occurred in the FEM contour. Therefore, may account for the increased stress concentration in the FEM model.

#### 2. Comparison of FEM and Hand-Calculated Displacements

The FEM deformation was about 10.1% higher than the hand calculation. One possible reason is that the beam model assumes a cantilevered beam with no drive, while the FEM model includes deformation of the drive base. This may add to the increased deformation at the load tip for the FEM model.

---

## <a id="ImprovedDesign"></a>5.2 Your Design

### 5.2.1 Results

#### 1. CAD Model and Key Dimensions

The final design has an overall length of 17" (16" from the center of the drive to the end), a handle width of 0.34", and a thickness of 0.50". The handle width was reduced from 0.45" to 0.34" to achieve the required deflection of 1", while the head was locally widened to accommodate the 0.375" square drive.

![Improved torque wrench CAD model]({{ '/assets/images/wrench-final-cad.png' | relative_url }})

*Figure 4. Final iterated CAD model with a narrower handle and wider head.*

![Dimensioned CAD model]({{ '/assets/images/wrench-final-dimensions.png' | relative_url }})

*Figure 5. Key dimensions of the improved torque wrench, in inches.*

#### 2. Material and Relevant Mechanical Properties

I selected D6AC quenched and tempered steel because it had higher fracture toughness than 300 (another material I was considering) at a comparable material cost. Its fracture resistance addressed one of the main limitations of the baseline design while retaining sufficient strength and fatigue resistance for the baseline handle calculations.

Granta provided ranges for the material properties. I used the upper bound of Young's modulus, the lower bounds of the strength properties, fracture toughness and fatigue strength, and the midpoint of Poisson's ratio and density to be conservative with the requirements. 

#### Material Properties
| Material property | D6AC design value |
| --- | ---: |
| Young's modulus | 30.5 × 10⁶ psi |
| Poisson's ratio | 0.3275 |
| Tensile strength input used in MATLAB | 220 ksi |
| Fracture toughness | 56.4 ksi√in |
| Fatigue strength (100,000 cycles, R = −1) | 122 ksi |
| Density | 0.285 lb/in³ |
| Average material price | $0.7915/lb |

<br>

**MATLAB Design iterations**

| Parameter | M42 baseline | D6AC, original geometry | D6AC, improved geometry |
| --- | ---: | ---: | ---: |
| Handle width (in) | 0.45 | 0.45 | 0.34 |
| Load point deflection (in) | 0.4214 | 0.4421 | 1.0250 |
| Maximum normal stress (ksi) | 35.56 | 35.56 | 62.28 |
| Strength safety factor (using supplied strength input) | 10.40 | 6.19 | 3.53 |
| Crack growth safety factor | 1.06 | 4.00 | 2.28 |
| Fatigue safety factor | 4.22 | 3.43 | 1.96 |

#### 3. FEM Loads and Boundary Conditions

I set four faces in the upper 0.40 in of the drive to 0 displacement boundary condition and applied a force of 37.5 lbf at the load point, 16 in from the drive center. The same meshing element sizes were used from the previous example.

![FEM loading and boundary conditions]({{ '/assets/images/wrench-boundary-conditions.svg' | relative_url }})

*Figure 6. Schematic of the applied force and constrained drive.*

#### 4. FEM Maximum Normal Stress Contour

![Improved design normal stress contour]({{ '/assets/images/wrench-final-normal-stress.png' | relative_url }})

*Figure 7. Normal stress in the x-direction for the improved design.*

#### 5. Summary of FEM Stress and Deflection Results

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

**Fun Addition: Mesh convergence + Normal Stress Through a Path**

![Deformation mesh convergence]({{ '/assets/images/wrench-deformation-convergence.png' | relative_url }})

*Figure 9. Mesh convergence of total deformation.*

The converged deformation of 1.0389 was approximately 1.35% higher than the MATLAB prediction of 1.0250 in.

![Normal stress convergence history]({{ '/assets/images/wrench-stress-convergence.png' | relative_url }})

*Figure 10. Adaptive mesh refinement of maximum normal stress.*

Unlike deformation, the maximum normal stress did not converge indicating a possible stress singularity.

Therefore, to better understand the bending stress in the handle, I found the normal stress along a path on the tensile side of the handle.

![Normal stress along the handle path]({{ '/assets/images/wrench-final-stress-path.png' | relative_url }})

*Figure 11. Normal stress distribution along the handle.*

The maximum stress along this path was 58.689 ksi, approximately 5.8% below the MATLAB prediction of 62.28 ksi and fairly similar to the global max stress. 

**Safety factors from FEM Results**

Using the maximum absolute normal stress of 65.384 ksi from the initial FEM contour, I repeated safety factor calculations.

| Criterion | Hand calculation | Initial FEM normal-stress estimate | Required |
| --- | ---: | ---: | ---: |
| Deflection (in) | 1.0250 | 1.0389 (converged deformation) | ≥ 1 |
| Strength SF | 3.53 | 3.36 | ≥ 2 |
| Crack growth SF | 2.28 | 2.17 | ≥ 2 |
| Fatigue SF | 1.96 | 1.87 | ≥ 1.5 |

#### 6. Weight, Cost, Recyclability, Machinability, and Corrosion Resistance

| Property | Final design |
| --- | ---: |
| Material | D6AC, quenched and tempered |
| CAD volume | 3.099 in³ |
| Weight | 0.8832 lb |
| Estimated raw material cost | $0.70 |
| Recyclability | Yes |
| Fresh water corrosion resistance | Acceptable |
| Machinability | Average |

The final design was approximately 15% lighter than the 1.044 lb baseline. The raw material cost was calculated by multiplying the final mass by the midpoint of the Granta price range, $0.7915/lb. This estimate does not include machining, heat treatment, coating, packaging, or shipping costs.

---

### <a id="Reflection"></a>5.2.2 Reflection

#### 1. Other Environmental, Economic, Safety, and Aesthetic Factors

Other environmental factors I would consider include the potential toxicity of corrosion-resistant coatings, recyclability, and the environmental impact of packaging and shipping. Economic factors would include production and machining costs as well as the tool's service life. For safety, a maximum torque marking and a slip-resistant grip would be useful. Making the grip comfortable and giving the wrench a polished appearance could also improve customer satisfaction.

#### 2. Additional Information, Knowledge, and Skills Needed

Additional information I would need includes manufacturing and shipping costs, the appropriate sequence of machining and heat treatment, and the required manufacturing tolerances. I would also need to understand the safety guidelines and testing requirements associated with selling this type of product.

#### 3. How I Would Acquire the Required Knowledge and Skills

To obtain this information, I would consult engineering handbooks and standards related to heat treatment and machining. I would also speak with machinists, engineers working on similar products, and material suppliers. Visiting a machine shop that works with the same material or manufactures similar tools would help me understand the actual production process and its limitations.

#### 4. Importance of Lifelong Learning

I think lifelong learning is essential for engineers because technology, materials, standards, and regulations are constantly changing. New projects also introduce unfamiliar problems that require new knowledge and skills. Engineering failures can have serious consequences for others, so continuing to learn is important to keeping people safe. I envision myself staying informed about new developments, taking time to learn unfamiliar topics, and reflecting on failures so that I can improve my future designs.

---

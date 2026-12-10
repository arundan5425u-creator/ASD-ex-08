# ASD-ex-08
# AIM:
Design and develop a detailed 3D surface and solid model of an axisymmetric flanged conical hub component (`212224080007_gsd_3`) in the 3DEXPERIENCE platform using Generative Shape Design (GSD) and Part Design, ensuring smooth rotational symmetry, uniform wall thickness, and dimensional precision.

# DESCRIPTION:
The 3D model was created in the 3DEXPERIENCE platform under `212224080007_gsd_3 A.1` by combining surface modeling features in the Generative Shape Design workbench with solid modeling operations in `PartBody` using the standard reference planes (`xy`, `yz`, and `zx` planes). First, a cross-sectional profile defining the outer cylindrical wall, upper perimeter flange, recessed annular trough, central conical frustum, and inner cylindrical collar was sketched on a vertical reference plane and fully constrained relative to the central axis. Next, the `Revolve` surface tool was applied around the vertical axis to generate the 360-degree axisymmetric surface geometry, with smooth fillets added along the transitional corners. Finally, the revolved surface was converted into a solid component inside `PartBody` using the `Thick Surface` (or `Close Surface`) feature while maintaining a central axial through-bore.

The main aim of this modeling exercise is to demonstrate axisymmetric surface revolution and surface-to-solid thickening workflows in Generative Shape Design within 3DEXPERIENCE. This process helped in understanding how rotational housings and thin-walled conical components are generated efficiently from a single constrained profile and solidified inside `PartBody`.

# CHALLENGES FACED TO DEVELOP:
While developing the revolved conical hub component in Generative Shape Design, defining accurate dimensional and geometric constraints along the multi-segment cross-sectional sketch required careful attention to prevent self-intersecting geometry during the 360-degree `Revolve` operation. Selecting the proper offset direction and uniform wall thickness when converting the surface into a solid in `PartBody` was also challenging, as sharp inner transitions or excessive offset values caused surface thickening errors. Ensuring exact concentricity across the outer flange, inner conical boss, and central bore relative to the reference planes required careful verification. Overall, maintaining profile continuity, controlling surface offset thickness, and managing transitional fillets were the primary challenges during development.

# SOLID MODELS:
<img width="1600" height="712" alt="212224080007_gsd_3" src="https://github.com/user-attachments/assets/86fefab8-57b1-4e61-8798-146b261fbe37" />


# INFERENCE:
The axisymmetric conical hub model developed in 3DEXPERIENCE demonstrates how Generative Shape Design `Revolve` surfaces can be effectively combined with Part Design solid features to create uniform-walled rotational components. It highlights the importance of a well-constrained cross-sectional profile, smooth edge transitions, and proper surface offset control when transitioning from surface geometry to a solid `PartBody`. Overall, this exercise strengthens practical proficiency in rotational surface modeling and hybrid GSD–Part Design workflows within the 3DEXPERIENCE platform.

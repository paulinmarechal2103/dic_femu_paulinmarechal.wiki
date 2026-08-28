
# FEMU Toolbox Wiki & Technical Documentation

---

## 1. General Presentation and Objective

The FEMU Toolbox is a solver-independent Python framework designed to identify mechanical constitutive law parameters from displacement fields obtained via VIC-2D image correlation during mechanical tests.

The identification process works by minimizing a nonlinear least-squares cost function, which measures the discrepancy between full-field kinematic data (the experimental surface displacement fields measured by digital image correlation) and the global mechanical response (the reaction force histories measured by the tensile testing machine).

The entire stable framework is located in the "femu_toolbox" folder. The "OLD" folder contains all the files created during the development of femu_toolbox.The files main_test.py and test_calibration.py are used in this wiki as examples of the complete pipeline.

Three additional example files are available in the femu_toolbox folder: EXAMPLE_ISOTROPIC.py, EXAMPLE_ORTHOTROPIC.py, and EXAMPLE_ISOTROPIC_optimizeBC.py. They provide a nearly complete workflow showing how to use the framework.

The framework is divided into 3 main stages:
- Calibration between the DIC image space and the mesh/finite element simulation space.
- Import of displacement data onto the mesh.
- The FEMU (Finite Element Model Updating) itself.

---
### Step 1: 2D Camera Calibration

Module: /dic_projection/image_calibration.py.

This step computes the 4x4 homogeneous transformation matrix T_cad_to_img, which projects 3D CAD or physical coordinates (X, Y, Z) onto the camera's 2D pixel coordinates (x_pixel, y_pixel). It takes place in three sub-steps.

CAD rasterization (construct_reference_cad_image) centers and scales the 3D CAD mesh within the image canvas to generate a synthetic binary image of the CAD silhouette, using the prior scaling matrix T_cad_ref.

Registration can be performed in automatic mode (register_imgs), which aligns the synthetic CAD image with the real speckled DIC image via similarity registration in the frequency domain (imreg_dft), applying a Gaussian blur (sigma = 3.0) followed by Multi-Otsu thresholding to segment the specimen's physical silhouette; or in manual mode (register_imgs_manual), which uses interactive selection of points of interest in a side-by-side OpenCV window, then estimates a robust affine transformation via RANSAC.

Finally, matrix composition computes T = T_ref_to_img @ T_cad_ref.

***TUTORIAL***
To generate the 4x4 matrix, it is recommended to use the 'test_calibration.py' script or an analogous file.
Fill in the following variables with the paths to the following files:
MESH_MSH := the .msh mesh that will be used for the simulation; a 3D gmsh mesh, preferably with linear tetrahedral/hexahedral elements
REF_IMAGE := the reference image of the undeformed specimen on which the homography will be computed. (.tif, .png)
OUTPUT_NPY := the location where the .npy matrix will be exported.

The USE_MANUAL = True option controls whether or not you choose to perform manual or automatic registration. It is recommended to first try automatic mode, then if registration fails, switch to manual mode.
Manual mode works by point-picking. You must click 4 points of interest that correspond on the two displayed images, then press ENTER.

Once the 4x4 .npy matrix has been exported, you can move on to the next step.

### Step 2: Projection of Kinematic Fields onto the CAD Mesh

Module: dic_projection/dic_importation.py.

This step projects the time series of 2D DIC displacement CSV files onto the 3D volumetric CAD mesh (.msh / .vtu), in five sub-steps.

The observation mesh builds a 2D triangulated surface mesh from the coordinates of the first CSV file via a 2D Delaunay triangulation filtered by an alpha-shape (create_reference_mesh_from_csv).

Proximity masking uses a 2D KDTree to measure the distance between CAD nodes and DIC points, and assigns a binary mask is_imported (0.1 for valid nodes, 0.0 otherwise).

Spatial interpolation projects the CAD nodes into image space using T_inv, then interpolates the displacement vectors via 2D linear interpolation (LinearNDInterpolator) inside the convex hull, and via nearest-neighbor interpolation (NearestNDInterpolator) outside of it.

Vector transformation converts the displacement vectors back into the CAD frame using the inverse Jacobian matrix J_inv = inv(T[:3, :3]).

Export saves each time step in VTU format and generates the PVD XML wrapper manifest file (dic_series_projected.pvd), which will be imported for the FEMU. This file contains the 2D displacement data projected onto the mesh.

***TUTORIAL***
It is recommended to perform this step via the "main_test.py" file or an analogous file.
First, change the variable project_csv = 0 to 1.
Import into the variable T the matrix generated in the previous step:
T = np.load("calibration_matrix.npy")

The function "process_csv_series_to_cad_mesh" performs the projection.

Change the following options:

folder_path := the folder where the CSV files are located
file_prefix := the prefix of the CSV files; note that if the files are named "file000001.csv", "file000002.csv", "file000003.csv", the prefix will be "file00".
mesh_cad_path := the .msh mesh that will be used for the simulation; a 3D gmsh mesh, preferably with linear tetrahedral/hexahedral elements
output_pvd_path := the export path for the pvd-vtu

ech=108
start_idx=9
end_idx=5791
Sampling works with these 3 variables. If you do not want to project every time step of the CSV, they work such that for this set of values, the first value will come from file 9, then 117, 225, 333, etc. The last file will be 5733.

This function thus generates a sequence of .vtu files organized by the .pvd wrapper.

### Step 4: FEMU Parameter Optimization Loop

Module: femu_toolbox.py (function femu_res_toolbox).

This step identifies the free parameters via nonlinear least squares (scipy.optimize.least_squares), in six sub-steps.

Residual vector assembly (compute_u_f_residuals_is_imported) concatenates the kinematic field errors R_u = u_sim - u_ref, restricted to surface nodes where Z equals 0.0 and is_imported equals 0.1, and the force errors R_f = f_sim - f_ref.

Residual normalization divides the residuals by their empirical standard deviation and a scale factor related to the vector size, weighted by the user weights weight_u and weight_f:

Res_u = (u_sim - u_ref) * weight_u / (std(Res_u) * sqrt(len(Res_u)))
Res_f = (f_sim - f_ref) * weight_f / (std(f_ref) * sqrt(len(Res_f)))

Parameter normalization projects the bounded free parameters onto the unit hypercube [0, 1], to ensure uniform sensitivity for the optimizer.

Trust-region optimization solves the nonlinear least-squares problem using the Trust Region Reflective (trf) algorithm.

Failure handling applies a penalty: in the event of solver divergence or an exception, a high-penalty residual vector (1000.0) is returned to steer the optimizer away from non-converging regions.

Finally, a live diagnostic display generates a real-time Matplotlib dashboard, showing the residual norm, the fitted vs. reference force curve, and the trajectory of the optimization parameters as a function of the number of iterations.

***TUTORIAL***

Can be launched in the 'main_test.py' file.
PVD_file: str or Path — Path to the PVD file referencing the time series of experimental VTU mesh files.
FORCE_file: str or Path — Path to the `.npy` file containing the experimental force measurements for each time step.
Optim_params: dict — Dictionary of initial values and candidate parameters `{param_name: value}`.
Bounds: dict or None — Dictionary mapping parameter names to tuples of physical bounds `(min, max)`. Parameters present in `Bounds` are treated as free optimization variables; parameters omitted remain fixed.
solver: callable — Wrapper function for the executable simulation solver, accepting DOLFINx objects and runtime options.
config: dict, optional — Base configuration dictionary allowing the solver's default parameters to be overridden (`num_steps`, `T`, weights).
ftol: float, default=1e-7 — Stopping tolerance based on the relative change in the cost function in `scipy.optimize.least_squares`.
gtol: float, default=1e-8 — Stopping tolerance based on the gradient norm in `scipy.optimize.least_squares`.
max_nfev: int, default=500 — Maximum number of objective function evaluations.
diff_step: float or array-like, default=5e-3 — Relative step size for finite-difference Jacobian approximation.
xtol: float or None, default=None — Stopping tolerance based on the change in independent variables.

/!\ The solver MUST take as input ONLY a dictionary containing all the information it needs (mechanical parameter values, but also configuration data unrelated to the optimization) and must output a 2-tuple containing, first, a list of force values at each time step, and second, a multiblock with the displacement values at the mesh nodes. It must correspond to the PVD created in the previous steps. Here is a solver built from a FEniCSx solver (details in the appendix):

	PVD_FILE   = "MAINTEST/pyvista_exports/csv_projection/dic_series_projected_A305.pvd"
	FORCE_FILE = "MAINTEST/pyvista_exports/csv_projection/forces_sample_A305.npy"

    vtu_files = get_vtu_files_from_pvd(PVD_FILE)
    domain = load_domain_from_vtu(vtu_files[0])
    V, W, WT = build_function_spaces(domain)
    
    def my_solver(run_cfg):
        """
        Build a J2 isotropic-hardening model from the current parameter
        set in `run_cfg` and run the FE simulation.
 
        Must return (f_sim, sim_multiblock), exactly what
        `run_simulation_bc_vtu_fast` already returns.
        """
        model = J2IsotropicHardening(
            elastic=ElasticModel(run_cfg["E"], run_cfg["nu"], tdim=domain.topology.dim),
            sigma_Y=run_cfg["sigma_Y"],
            Q_var=run_cfg["Q_var"],
            k=run_cfg["k_hardening"],
        )
        f_sim, sim_multiblock = run_simulation_bc_vtu_fast(domain, V, W, WT, run_cfg, model=model)

        return 10*np.array(f_sim), sim_multiblock


    # Every parameter the model needs. Values are the initial guess for
    # parameters you want identified, or the fixed value otherwise.
    Optim_params = {
        "E": 210_000.0,          # will be identified (has bounds below)
        "nu": 0.30,               # fixed: no entry in Bounds
        "sigma_Y": 144.0,         # will be identified
        "Q_var": 50.0,            # fixed
        "k_hardening": 1500.0,   # fixed
    }
 
    # Only parameters listed here are optimized. Anything in Optim_params
    # that is NOT listed here is treated as fixed automatically.
    Bounds = {
        "Q_var": (50, 1000.0),
        "sigma_Y": (10.0, 1000.0),
        "k_hardening": (10.0, 1_500.0),
    }
 
    config = {
        "pvd_file_path" : PVD_FILE,
        "num_steps": 53, #len(vtu)-1
        "T": 3.0,
        "weight_u": 0.0,
        "weight_f": 5.0,
    }
 
    result = femu_res_toolbox(
        PVD_file=PVD_FILE,
        FORCE_file=FORCE_FILE,
        Optim_params=Optim_params,
        Bounds=Bounds,
        solver=my_solver,
        config=config,
    )

---

### Appendix: Elastoplastic Finite Element Simulation

Modules: simu_tools.py and plasticity_solver_import_bc/plasticity_simu.py.

This step runs the quasi-static nonlinear mechanical simulation under DOLFINx (FEniCSx), in five sub-steps.

The function spaces include a continuous Lagrange vector space V (CG-1) for the displacement u, a discontinuous scalar space W (DG-0) for the cumulative plastic strain p, and a discontinuous tensor space WT (DG-0) for the plastic strain tensor eps_p.

Boundary conditions can be imposed in several different ways: either (plasticity_solver_import_bc) directly imported from DIC on the top and bottom edges (y+ and y-), with the face at Zmax or Zmin (the face other than Z=0) constrained to Z=0. The other folder (plasticity_solver_wholespecimen) applies homogeneous conditions on the top and bottom edges, such as dt*Vup at the top and dt*Vdown at the bottom, with Vup and Vdown being vectors driven by the FEMU optimization.

Behavior integration handles the elastoplasticity equations via a one-step linearized radial return.

The Newton solver assembles the nonlinear weak form F(u; v) = 0, with automatic computation of the exact tangent matrix J = dF/du via UFL symbolic differentiation.

Post-processing integrates the total scalar reaction force over the top surface ds(1), i.e., F_sim = int_{ds(1)} sigma_yy ds, and stores the displacement fields in PyVista MultiBlock structures under the "displacement" label.

## 3. Complete List of Assumptions Made

The operation of the pipeline relies on the following set of physical, geometric, numerical, and algorithmic assumptions.

### 1. Geometric and Kinematic Assumptions

The specimen surface is assumed to be flat and coincident with the plane Z = 0 in the CAD frame (XY plane). Out-of-plane warping effects or thickness variation in the camera projection are neglected, with the Z row and column of the 4x4 transformation matrix T fixed to identity.

Masking of the observed surface nodes means that experimental DIC measurements are only taken into account for surface nodes satisfying Z approximately equal to 0.0 and is_imported approximately equal to 0.1. The "is_imported" zone represents the domain where displacement values are interpolated. Outside this zone, displacement values are extrapolated, notably to allow full boundary conditions to be imported on the edges. It is therefore inappropriate to compare extrapolated values against simulated displacement values. The difference between the displacement fields is therefore only computed over the "is_imported=0.1" domain.

For vector projection of the kinematics, the 2D displacement vectors from the image are transformed into 3D CAD space via the in-plane 3x3 inverse Jacobian block, u_cad = J_inv @ u_img with J = T[:3, :3]. Out-of-plane shear coupling during the transformation is assumed to be zero.

Regarding spatial interpolation and edge filtering, the displacement field inside the observation envelope is assumed to be continuous and linearly interpolable (LinearNDInterpolator), while outside the convex hull it is assumed constant according to the nearest-neighbor direction (NearestNDInterpolator). The contours of non-convex specimens are assumed to be faithfully outlined by the 2D Delaunay alpha-shape radius filtering.

### 2. Camera Calibration Assumptions

The camera projection model is affine or similarity-based: the camera projection is modeled by a 2D affine or similarity transformation in the plane (translation, 2D rotation, uniform scale). Radial or tangential lens optical distortions are assumed negligible or already corrected.

Silhouette segmentation via binarization assumes that a Gaussian blur (sigma = 3.0) followed by Multi-Otsu thresholding correctly isolates the specimen as the brightest region.

In manual calibration, coplanarity of the reference points is assumed: the points of interest selected by the user are assumed to be coplanar and correctly matched between the CAD silhouette and the real image.

### 4. Boundary Condition and Force Calculation Assumptions

Boundary conditions imposed via DIC assume that the DIC displacement fields projected onto the boundary faces faithfully represent the actual gripping or clamping conditions. On the lateral faces Y_min and Y_max, the in-plane displacement components Ux and Uy are directly imposed. Out-of-plane rigid body motion is eliminated by imposing Uz = 0 on a single external Z face.

For reaction force calculation via surface integration, the simulated reaction force F_sim equals the integral of the Cauchy normal stress sigma_yy over the top surface ds(1): F_sim = int_{ds(1)} sigma_yy ds. Constant scale factors, such as 10 * F_sim in my_solver, represent geometric or specimen-thickness conversion factors.

### 5. Numerical and Optimization Assumptions

Regarding finite element discretization, the displacement field u is discretized using first-order continuous Lagrange elements (CG-1), while the internal plastic variables (p, eps_p) are discretized using zeroth-order discontinuous Galerkin elements (DG-0) per cell.

For parameter normalization, the free parameters are projected onto the unit hypercube [0, 1] during optimization, in order to equalize gradient sensitivities between parameters of very different orders of magnitude (e.g., E on the order of 10^5 versus sigma_Y on the order of 10^2).

Regarding residual weighting and normalization, the objective function combines the kinematic error R_u and the force error R_f, normalized by their standard deviations and the square root of the vector dimension. The user weights weight_u and weight_f define the trade-off between fitting the full displacement field and fitting the global force curve.

Finally, the failure penalty strategy means that solver non-convergence or a non-physical parameter proposal returns a fixed high-value residual vector (1000.0), assuming that the trust-region optimizer will move away from non-converging regions.

---

## 4. File Structure and Component Map

| File / Folder | Module Role | Main Functions / Classes |
|---|---|---|
| main_test.py | Main pipeline execution script | exporter_force_npy, my_solver, execution flags (force_export, project_csv, femu) |
| femu_toolbox.py | Nonlinear least-squares optimization engine | femu_res_toolbox, compute_residuals_toolbox, compute_u_f_residuals_is_imported, normalize_params |
| simu_tools.py | Constitutive models and FEniCSx utilities | ElasticModel, J2IsotropicHardening, PlasticityModel, build_function_spaces, build_solver |
| test_calibration.py | Standalone camera calibration script | Computation and export of the calibration matrix to .npy |
| dic_projection/dic_importation.py | DIC CSV series projection module | process_csv_series_to_cad_mesh, interpolate_displacement_obs_mesh_to_cad_mesh_2D_linear, create_reference_mesh_from_csv |
| dic_projection/image_calibration.py | Camera matrix computation module | calibrate_2d, calibrate_2d_manual, construct_reference_cad_image, register_imgs |
| plasticity_solver_import_bc/plasticity_simu.py | FE solver with DIC-imported boundary conditions | run_simulation_bc_vtu_fast, dirichlet_bcs_from_vtu |
| plasticity_solver_import_bc/hill48_model.py | Hill48 anisotropic plasticity model | Hill48Model, Hill48state |
| plasticity_solver_wholespecimen/plasticity_simu.py | FE solver with uniform BCs on the specimen | run_simulation_bc_vtu_fast, dirichlet_bcs |

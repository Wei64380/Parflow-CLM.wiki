# An example of the Parflow-CLM file for the Washita catchment
1. # SCRIPT TO RUN LITTLE WASHITA DOMAIN WITH TERRAIN-FOLLOWING GRID
1. # DETAILS:
1. # Arugments are 1) runname 2) year

1. # Import the ParFlow TCL package
1. lappend   auto_path $env(PARFLOW_DIR)/bin
1. package   require parflow
1. namespace import Parflow::*

1. pfset     FileVersion    4

1. #-----------------------------------------------------------------------------
1. # Set Processor topology 
1. #-----------------------------------------------------------------------------
1. pfset Process.Topology.P 2
1. pfset Process.Topology.Q 1
1. pfset Process.Topology.R 1

1. #-----------------------------------------------------------------------------
1. # Computational Grid
1. #-----------------------------------------------------------------------------
1. pfset ComputationalGrid.Lower.X           0.0
1. pfset ComputationalGrid.Lower.Y           0.0
1. pfset ComputationalGrid.Lower.Z           0.0 

1. pfset ComputationalGrid.DX                1000.0
1. pfset ComputationalGrid.DY                1000.0
1. pfset ComputationalGrid.DZ                2.0

1. pfset ComputationalGrid.NX                41 
1. pfset ComputationalGrid.NY                41 
1. pfset ComputationalGrid.NZ                50  


1. #-----------------------------------------------------------------------------
1. # Names of the GeomInputs
1. #-----------------------------------------------------------------------------
1. pfset GeomInput.Names                     "box_input indi_input"

1. #-----------------------------------------------------------------------------
1. # Domain Geometry Input
1. #-----------------------------------------------------------------------------
1. pfset GeomInput.box_input.InputType      Box
1. pfset GeomInput.box_input.GeomName      domain

1. #-----------------------------------------------------------------------------
1. # Domain Geometry 
1. #-----------------------------------------------------------------------------
1. pfset Geom.domain.Lower.X                        0.0
1. pfset Geom.domain.Lower.Y                        0.0
1. pfset Geom.domain.Lower.Z                        0.0
1.  
1. pfset Geom.domain.Upper.X                        41000.0
1. pfset Geom.domain.Upper.Y                        41000.0
1. pfset Geom.domain.Upper.Z                          100.0
1. pfset Geom.domain.Patches             "x-lower x-upper y-lower y-upper z-lower z-upper"

1. #-----------------------------------------------------------------------------
1. # Indicator Geometry Input
1. #-----------------------------------------------------------------------------
1. pfset GeomInput.indi_input.InputType      IndicatorField
1. pfset GeomInput.indi_input.GeomNames      "s1 s2 s3 s4 s5 s6 s7 s8 s9 s10 s11 s12 s13 g1 g2 g3 g4 g5 g6 g7 g8"
1. pfset Geom.indi_input.FileName            "IndicatorFile_Gleeson.50z.pfb"

1. pfset GeomInput.s1.Value                1
1. pfset GeomInput.s2.Value                2
1. pfset GeomInput.s3.Value                3
1. pfset GeomInput.s4.Value                4
1. pfset GeomInput.s5.Value                5
1. pfset GeomInput.s6.Value                6
1. pfset GeomInput.s7.Value                7
1. pfset GeomInput.s8.Value                8
1. pfset GeomInput.s9.Value                9
1. pfset GeomInput.s10.Value               10
1. pfset GeomInput.s11.Value               11
1. pfset GeomInput.s12.Value               12
1. pfset GeomInput.s13.Value               13
1. pfset GeomInput.g1.Value                21
1. pfset GeomInput.g2.Value                22
1. pfset GeomInput.g3.Value                23
1. pfset GeomInput.g4.Value                24
1. pfset GeomInput.g5.Value                25
1. pfset GeomInput.g6.Value                26
1. pfset GeomInput.g7.Value                27
1. pfset GeomInput.g8.Value                28

1. #-----------------------------------------------------------------------------
1. # Permeability (values in m/hr)
1. #-----------------------------------------------------------------------------
1. pfset Geom.Perm.Names                     "domain s1 s2 s3 s4 s5 s6 s7 s8 s9 g2 g3 g6 g8"

1. pfset Geom.domain.Perm.Type           Constant
1. pfset Geom.domain.Perm.Value          0.2

1. pfset Geom.s1.Perm.Type               Constant
1. pfset Geom.s1.Perm.Value              0.269022595

1. pfset Geom.s2.Perm.Type               Constant
1. pfset Geom.s2.Perm.Value              0.043630356

1. pfset Geom.s3.Perm.Type               Constant
1. pfset Geom.s3.Perm.Value              0.015841225

1. pfset Geom.s4.Perm.Type               Constant
1. pfset Geom.s4.Perm.Value              0.007582087

1. pfset Geom.s5.Perm.Type               Constant
1. pfset Geom.s5.Perm.Value              0.01818816

1. pfset Geom.s6.Perm.Type               Constant
1. pfset Geom.s6.Perm.Value              0.005009435

1. pfset Geom.s7.Perm.Type               Constant
1. pfset Geom.s7.Perm.Value              0.005492736

1. pfset Geom.s8.Perm.Type               Constant
1. pfset Geom.s8.Perm.Value              0.004675077

1. pfset Geom.s9.Perm.Type               Constant
1. pfset Geom.s9.Perm.Value              0.003386794

1. pfset Geom.g2.Perm.Type               Constant
1. pfset Geom.g2.Perm.Value              0.025

1. pfset Geom.g3.Perm.Type               Constant
1. pfset Geom.g3.Perm.Value              0.059

1. pfset Geom.g6.Perm.Type               Constant
1. pfset Geom.g6.Perm.Value              0.2

1. pfset Geom.g8.Perm.Type              Constant
1. pfset Geom.g8.Perm.Value             0.68

1. pfset Perm.TensorType                     TensorByGeom
1. pfset Geom.Perm.TensorByGeom.Names        "domain"
1. pfset Geom.domain.Perm.TensorValX         1.0d0
1. pfset Geom.domain.Perm.TensorValY         1.0d0
1. pfset Geom.domain.Perm.TensorValZ         1.0d0

1. #-----------------------------------------------------------------------------
1. # Specific Storage
1. #-----------------------------------------------------------------------------
1. pfset SpecificStorage.Type                Constant
1. pfset SpecificStorage.GeomNames           "domain"
1. pfset Geom.domain.SpecificStorage.Value   1.0e-5

1. #-----------------------------------------------------------------------------
1. # Phases
1. #-----------------------------------------------------------------------------
1. pfset Phase.Names                         "water"
1. pfset Phase.water.Density.Type            Constant
1. pfset Phase.water.Density.Value           1.0
1. pfset Phase.water.Viscosity.Type          Constant
1. pfset Phase.water.Viscosity.Value         1.0

1. #-----------------------------------------------------------------------------
1. # Contaminants
1. #-----------------------------------------------------------------------------
1. pfset Contaminants.Names                  ""

1. #-----------------------------------------------------------------------------
1. # Gravity
1. #-----------------------------------------------------------------------------
1. pfset Gravity                             1.0

1. #-----------------------------------------------------------------------------
1. # Timing (time units is set by units of permeability)
1. #-----------------------------------------------------------------------------
1. pfset TimingInfo.BaseUnit                 1.0
1. pfset TimingInfo.StartCount               0.0
1. pfset TimingInfo.StartTime                0.0
1. pfset TimingInfo.StopTime                 8760.0
1. pfset TimingInfo.DumpInterval             24.0
1. pfset TimeStep.Type                       Constant
1. pfset TimeStep.Value                      1.0

1. #-----------------------------------------------------------------------------
1. # Porosity
1. #-----------------------------------------------------------------------------
1. pfset Geom.Porosity.GeomNames             "domain s1 s2 s3 s4 s5 s6 s7 s8 s9"

1. pfset Geom.domain.Porosity.Type          Constant
1. pfset Geom.domain.Porosity.Value         0.4

1. pfset Geom.s1.Porosity.Type    Constant
1. pfset Geom.s1.Porosity.Value   0.375

1. pfset Geom.s2.Porosity.Type    Constant
1. pfset Geom.s2.Porosity.Value   0.39

1. pfset Geom.s3.Porosity.Type    Constant
1. pfset Geom.s3.Porosity.Value   0.387

1. pfset Geom.s4.Porosity.Type    Constant
1. pfset Geom.s4.Porosity.Value   0.439

1. pfset Geom.s5.Porosity.Type    Constant
1. pfset Geom.s5.Porosity.Value   0.489

1. pfset Geom.s6.Porosity.Type    Constant
1. pfset Geom.s6.Porosity.Value   0.399

1. pfset Geom.s7.Porosity.Type    Constant
1. pfset Geom.s7.Porosity.Value   0.384

1. pfset Geom.s8.Porosity.Type            Constant
1. pfset Geom.s8.Porosity.Value           0.482

1. pfset Geom.s9.Porosity.Type            Constant
1. pfset Geom.s9.Porosity.Value           0.442

1. #-----------------------------------------------------------------------------
1. # Domain
1. #-----------------------------------------------------------------------------
1. pfset Domain.GeomName                     "domain"

1. #----------------------------------------------------------------------------
1. # Mobility
1. #----------------------------------------------------------------------------
1. pfset Phase.water.Mobility.Type        Constant
1. pfset Phase.water.Mobility.Value       1.0

1. #-----------------------------------------------------------------------------
1. # Wells
1. #-----------------------------------------------------------------------------
1. pfset Wells.Names                         ""

1. #-----------------------------------------------------------------------------
1. # Time Cycles
1. #-----------------------------------------------------------------------------
1. pfset Cycle.Names                         "constant"
1. pfset Cycle.constant.Names                "alltime"
1. pfset Cycle.constant.alltime.Length        1
1. pfset Cycle.constant.Repeat               -1

1. #-----------------------------------------------------------------------------
1. # Boundary Conditions
1. #-----------------------------------------------------------------------------
1. pfset BCPressure.PatchNames                   [pfget Geom.domain.Patches]

1. pfset Patch.x-lower.BCPressure.Type		      FluxConst
1. pfset Patch.x-lower.BCPressure.Cycle		      "constant"
1. pfset Patch.x-lower.BCPressure.alltime.Value	      0.0

1. pfset Patch.y-lower.BCPressure.Type		      FluxConst
1. pfset Patch.y-lower.BCPressure.Cycle		      "constant"
1. pfset Patch.y-lower.BCPressure.alltime.Value	      0.0

1. pfset Patch.z-lower.BCPressure.Type		      FluxConst
1. pfset Patch.z-lower.BCPressure.Cycle		      "constant"
1. pfset Patch.z-lower.BCPressure.alltime.Value	      0.0

1. pfset Patch.x-upper.BCPressure.Type		      FluxConst
1. pfset Patch.x-upper.BCPressure.Cycle		      "constant"
1. pfset Patch.x-upper.BCPressure.alltime.Value	      0.0

1. pfset Patch.y-upper.BCPressure.Type		      FluxConst
1. pfset Patch.y-upper.BCPressure.Cycle		      "constant"
1. pfset Patch.y-upper.BCPressure.alltime.Value	      0.0

1. pfset Patch.z-upper.BCPressure.Type		      OverlandFlow
1. pfset Patch.z-upper.BCPressure.Cycle		      "constant"
1. pfset Patch.z-upper.BCPressure.alltime.Value	      0.0

1. #-----------------------------------------------------------------------------
1. # Topo slopes in x-direction
1. #-----------------------------------------------------------------------------
1. pfset TopoSlopesX.Type                                "PFBFile"
1. pfset TopoSlopesX.GeomNames                           "domain"
1. pfset TopoSlopesX.FileName                            "LW.slopex.pfb"

1. #-----------------------------------------------------------------------------
1. # Topo slopes in y-direction
1. #-----------------------------------------------------------------------------
1. pfset TopoSlopesY.Type                                "PFBFile"
1. pfset TopoSlopesY.GeomNames                           "domain"
1. pfset TopoSlopesY.FileName                            "LW.slopey.pfb"

1. #-----------------------------------------------------------------------------
1. # Mannings coefficient
1. #-----------------------------------------------------------------------------
1. pfset Mannings.Type                                   "Constant"
1. pfset Mannings.GeomNames                              "domain"
1. pfset Mannings.Geom.domain.Value                      5.52e-6

1. #-----------------------------------------------------------------------------
1. # Relative Permeability
1. #-----------------------------------------------------------------------------
1. pfset Phase.RelPerm.Type                  VanGenuchten
1. pfset Phase.RelPerm.GeomNames             "domain s1 s2 s3 s4 s5 s6 s7 s8 s9 "

1. pfset Geom.domain.RelPerm.Alpha           3.5
1. pfset Geom.domain.RelPerm.N               2.0

1. pfset Geom.s1.RelPerm.Alpha        3.548
1. pfset Geom.s1.RelPerm.N            4.162

1. pfset Geom.s2.RelPerm.Alpha        3.467
1. pfset Geom.s2.RelPerm.N            2.738

1. pfset Geom.s3.RelPerm.Alpha        2.692
1. pfset Geom.s3.RelPerm.N            2.445

1. pfset Geom.s4.RelPerm.Alpha        0.501
1. pfset Geom.s4.RelPerm.N            2.659

1. pfset Geom.s5.RelPerm.Alpha        0.661
1. pfset Geom.s5.RelPerm.N            2.659

1. pfset Geom.s6.RelPerm.Alpha        1.122
1. pfset Geom.s6.RelPerm.N            2.479

1. pfset Geom.s7.RelPerm.Alpha        2.089
1. pfset Geom.s7.RelPerm.N            2.318

1. pfset Geom.s8.RelPerm.Alpha        0.832
1. pfset Geom.s8.RelPerm.N            2.514

1. pfset Geom.s9.RelPerm.Alpha        1.585
1. pfset Geom.s9.RelPerm.N            2.413

1. #-----------------------------------------------------------------------------
1. # Saturation
1. #-----------------------------------------------------------------------------
1. pfset Phase.Saturation.Type               VanGenuchten
1. pfset Phase.Saturation.GeomNames          "domain s1 s2 s3 s4 s5 s6 s7 s8 s9 "

1. pfset Geom.domain.Saturation.Alpha        3.5
1. pfset Geom.domain.Saturation.N            2.
1. pfset Geom.domain.Saturation.SRes         0.2
1. pfset Geom.domain.Saturation.SSat         1.0

1. pfset Geom.s1.Saturation.Alpha        3.548
1. pfset Geom.s1.Saturation.N            4.162
1. pfset Geom.s1.Saturation.SRes         0.000001
1. pfset Geom.s1.Saturation.SSat         1.0

1. pfset Geom.s2.Saturation.Alpha        3.467
1. pfset Geom.s2.Saturation.N            2.738
1. pfset Geom.s2.Saturation.SRes         0.000001
1. pfset Geom.s2.Saturation.SSat         1.0

1. pfset Geom.s3.Saturation.Alpha        2.692
1. pfset Geom.s3.Saturation.N            2.445
1. pfset Geom.s3.Saturation.SRes         0.000001
1. pfset Geom.s3.Saturation.SSat         1.0

1. pfset Geom.s4.Saturation.Alpha        0.501
1. pfset Geom.s4.Saturation.N            2.659
1. pfset Geom.s4.Saturation.SRes         0.000001
1. pfset Geom.s4.Saturation.SSat         1.0

1. pfset Geom.s5.Saturation.Alpha        0.661
1. pfset Geom.s5.Saturation.N            2.659
1. pfset Geom.s5.Saturation.SRes         0.000001
1. pfset Geom.s5.Saturation.SSat         1.0

1. pfset Geom.s6.Saturation.Alpha        1.122
1. pfset Geom.s6.Saturation.N            2.479
1. pfset Geom.s6.Saturation.SRes         0.000001
1. pfset Geom.s6.Saturation.SSat         1.0

1. pfset Geom.s7.Saturation.Alpha        2.089
1. pfset Geom.s7.Saturation.N            2.318
1. pfset Geom.s7.Saturation.SRes         0.000001
1. pfset Geom.s7.Saturation.SSat         1.0

1. pfset Geom.s8.Saturation.Alpha        0.832
1. pfset Geom.s8.Saturation.N            2.514
1. pfset Geom.s8.Saturation.SRes         0.000001
1. pfset Geom.s8.Saturation.SSat         1.0

1. pfset Geom.s9.Saturation.Alpha        1.585
1. pfset Geom.s9.Saturation.N            2.413
1. pfset Geom.s9.Saturation.SRes         0.000001
1. pfset Geom.s9.Saturation.SSat         1.0

1. #-----------------------------------------------------------------------------
1. # Phase sources:
1. #-----------------------------------------------------------------------------
1. pfset PhaseSources.water.Type                         "Constant"
1. pfset PhaseSources.water.GeomNames                    "domain"
1. pfset PhaseSources.water.Geom.domain.Value            0.0

1. #----------------------------------------------------------------
1. # CLM Settings:
1. # ------------------------------------------------------------
1. pfset Solver.LSM                                      CLM
1. pfset Solver.CLM.CLMFileDir                           "clm_output/"
1. pfset Solver.CLM.Print1dOut                           False
1. pfset Solver.BinaryOutDir                             False
1. pfset Solver.CLM.CLMDumpInterval                      24

1. pfset Solver.CLM.MetForcing                           1D
1. pfset Solver.CLM.MetFileName                          metfile.dat
1. pfset Solver.CLM.MetFilePath                          ./
1. #pfset Solver.CLM.MetFileNT                            24
1. pfset Solver.CLM.IstepStart                           1

1. pfset Solver.CLM.EvapBeta                             Linear
1. pfset Solver.CLM.VegWaterStress                       Saturation
1. pfset Solver.CLM.ResSat                               0.1
1. pfset Solver.CLM.WiltingPoint                         0.12
1. pfset Solver.CLM.FieldCapacity                        0.98
1. pfset Solver.CLM.IrrigationType                       none

1. #---------------------------------------------------------
1. # Initial conditions: water pressure
1. #---------------------------------------------------------
1. pfset ICPressure.Type                                 PFBFile
1. pfset ICPressure.GeomNames                            domain
1. pfset Geom.domain.ICPressure.RefPatch                   z-upper
1. pfset Geom.domain.ICPressure.FileName                   press.init.pfb

1. #----------------------------------------------------------------
1. # Outputs
1. # ------------------------------------------------------------
1. #Writing output (all pfb):
1. pfset SILO.Filetype                                    PDB
1. pfset Solver.PrintSubsurfData                         False
1. pfset Solver.PrintPressure                            False
1. pfset Solver.PrintSaturation                          True
1. pfset Solver.PrintMask                                True

1. pfset Solver.WriteCLMBinary                           False
1. pfset Solver.PrintCLM                                 False
1. pfset Solver.WriteSiloSpecificStorage                 False
1. pfset Solver.WriteSiloMannings                        False
1. pfset Solver.WriteSiloMask                            False
1. pfset Solver.WriteSiloSlopes                          False
1. pfset Solver.WriteSiloSubsurfData                     False
1. pfset Solver.WriteSiloPressure                        False
1. pfset Solver.WriteSiloSaturation                      True
1. pfset Solver.WriteSiloEvapTrans                       False
1. pfset Solver.WriteSiloEvapTransSum                    False
1. pfset Solver.WriteSiloOverlandSum                     False
1. pfset Solver.WriteSiloCLM                             False


1. #-----------------------------------------------------------------------------
1. # Exact solution specification for error calculations
1. #-----------------------------------------------------------------------------
1. pfset KnownSolution                                   NoKnownSolution

1. #-----------------------------------------------------------------------------
1. # Set solver parameters
1. #-----------------------------------------------------------------------------
1. # ParFlow Solution
1. pfset Solver                                          Richards
1. pfset Solver.TerrainFollowingGrid                     True
1. pfset Solver.Nonlinear.VariableDz                     False

1. pfset Solver.MaxIter                                  25000
1. pfset Solver.Drop                                     1E-20
1. pfset Solver.AbsTol                                   1E-8
1. pfset Solver.MaxConvergenceFailures                   8
1. pfset Solver.Nonlinear.MaxIter                        80
1. pfset Solver.Nonlinear.ResidualTol                    1e-6

1. ## new solver settings for Terrain Following Grid
1. pfset Solver.Nonlinear.EtaChoice                         EtaConstant
1. pfset Solver.Nonlinear.EtaValue                          0.001
1. pfset Solver.Nonlinear.UseJacobian                       True 
1. pfset Solver.Nonlinear.DerivativeEpsilon                 1e-16
1. pfset Solver.Nonlinear.StepTol	 			1e-30
1. pfset Solver.Nonlinear.Globalization                     LineSearch
1. pfset Solver.Linear.KrylovDimension                      70
1. pfset Solver.Linear.MaxRestarts                           2

1. pfset Solver.Linear.Preconditioner                       PFMG
1. pfset Solver.Linear.Preconditioner.PCMatrixType     FullJacobian


1. #-----------------------------------------------------------------------------
1. # Distribute inputs
1. #-----------------------------------------------------------------------------
1. pfset ComputationalGrid.NX                41 
1. pfset ComputationalGrid.NY                41 
1. pfset ComputationalGrid.NZ                1
1. pfdist LW.slopex.pfb
1. pfdist LW.slopey.pfb

1. pfset ComputationalGrid.NX                41 
1. pfset ComputationalGrid.NY                41 
1. pfset ComputationalGrid.NZ                50 
1. pfdist IndicatorFile_Gleeson.50z.pfb
1. pfdist press.init.pfb

1. #-----------------------------------------------------------------------------
1. # Run Simulation 
1. #-----------------------------------------------------------------------------
1. set runname "LW"
1. puts $runname
1. pfrun    $runname

1. #-----------------------------------------------------------------------------
1. # Undistribute outputs
1. #-----------------------------------------------------------------------------
1. pfundist $runname
1. pfundist press.init.pfb
1. pfundist LW.slopex.pfb
1. pfundist LW.slopey.pfb
1. pfundist IndicatorFile_Gleeson.50z.pfb

1. puts "ParFlow run Complete"
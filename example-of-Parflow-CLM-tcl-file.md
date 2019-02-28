# An example of the Parflow-CLM running file for the Washina catchment
*   1 # SCRIPT TO RUN LITTLE WASHITA DOMAIN WITH TERRAIN-FOLLOWING GRID
*   2 # DETAILS:
*   3 # Arugments are 1) runname 2) year
*   4
*   5 # Import the ParFlow TCL package
*   6 lappend   auto_path $env(PARFLOW_DIR)/bin
*   7 package   require parflow
*   8 namespace import Parflow::*
*   9
*  10 pfset     FileVersion    4
*  11
*  12 #-----------------------------------------------------------------------------
*  13 # Set Processor topology
*  14 #-----------------------------------------------------------------------------
*  15 pfset Process.Topology.P 2
*  16 pfset Process.Topology.Q 1
*  17 pfset Process.Topology.R 1
*  18
*  19 #-----------------------------------------------------------------------------
*  20 # Computational Grid
*  21 #-----------------------------------------------------------------------------
*  22 pfset ComputationalGrid.Lower.X           0.0
*  23 pfset ComputationalGrid.Lower.Y           0.0
*  24 pfset ComputationalGrid.Lower.Z           0.0
*  25
*  26 pfset ComputationalGrid.DX                1000.0
*  27 pfset ComputationalGrid.DY                1000.0
*  28 pfset ComputationalGrid.DZ                2.0
*  29
*  30 pfset ComputationalGrid.NX                41
*  31 pfset ComputationalGrid.NY                41
*  32 pfset ComputationalGrid.NZ                50
*  33
*  34
*  35 #-----------------------------------------------------------------------------
*  36 # Names of the GeomInputs
*  37 #-----------------------------------------------------------------------------
*  38 pfset GeomInput.Names                     "box_input indi_input"
*  39
*  40 #-----------------------------------------------------------------------------
*  41 # Domain Geometry Input
*  42 #-----------------------------------------------------------------------------
*  43 pfset GeomInput.box_input.InputType      Box
*  44 pfset GeomInput.box_input.GeomName      domain
*  45
*  46 #-----------------------------------------------------------------------------
*  47 # Domain Geometry
*  48 #-----------------------------------------------------------------------------
*  49 pfset Geom.domain.Lower.X                        0.0
*  50 pfset Geom.domain.Lower.Y                        0.0
*  51 pfset Geom.domain.Lower.Z                        0.0
*  52
*  53 pfset Geom.domain.Upper.X                        41000.0
*  54 pfset Geom.domain.Upper.Y                        41000.0
*  55 pfset Geom.domain.Upper.Z                          100.0
*  56 pfset Geom.domain.Patches             "x-lower x-upper y-lower y-upper z-lower z-upper"
*  57
*  58 #-----------------------------------------------------------------------------
*  59 # Indicator Geometry Input
*  60 #-----------------------------------------------------------------------------
*  61 pfset GeomInput.indi_input.InputType      IndicatorField
*  62 pfset GeomInput.indi_input.GeomNames      "s1 s2 s3 s4 s5 s6 s7 s8 s9 s10 s11 s12 s13 g1 g2 g3 g4 g5 g6 g7 g8"
*  63 pfset Geom.indi_input.FileName            "IndicatorFile_Gleeson.50z.pfb"
*  64
*  65 pfset GeomInput.s1.Value                1
*  66 pfset GeomInput.s2.Value                2
*  67 pfset GeomInput.s3.Value                3
*  68 pfset GeomInput.s4.Value                4
*  69 pfset GeomInput.s5.Value                5
*  70 pfset GeomInput.s6.Value                6
*  71 pfset GeomInput.s7.Value                7
*  72 pfset GeomInput.s8.Value                8
*  73 pfset GeomInput.s9.Value                9
*  74 pfset GeomInput.s10.Value               10
*  75 pfset GeomInput.s11.Value               11
*  76 pfset GeomInput.s12.Value               12
*  77 pfset GeomInput.s13.Value               13
*  78 pfset GeomInput.g1.Value                21
*  79 pfset GeomInput.g2.Value                22
*  80 pfset GeomInput.g3.Value                23
*  81 pfset GeomInput.g4.Value                24
*  82 pfset GeomInput.g5.Value                25
*  83 pfset GeomInput.g6.Value                26
*  84 pfset GeomInput.g7.Value                27
*  85 pfset GeomInput.g8.Value                28
*  86
*  87 #-----------------------------------------------------------------------------
*  88 # Permeability (values in m/hr)
*  89 #-----------------------------------------------------------------------------
*  90 pfset Geom.Perm.Names                     "domain s1 s2 s3 s4 s5 s6 s7 s8 s9 g2 g3 g6 g8"
*  91
*  92 pfset Geom.domain.Perm.Type           Constant
*  93 pfset Geom.domain.Perm.Value          0.2
*  94
*  95 pfset Geom.s1.Perm.Type               Constant
*  96 pfset Geom.s1.Perm.Value              0.269022595
*  97
*  98 pfset Geom.s2.Perm.Type               Constant
*  99 pfset Geom.s2.Perm.Value              0.043630356
* 100
* 101 pfset Geom.s3.Perm.Type               Constant
* 102 pfset Geom.s3.Perm.Value              0.015841225
* 103
* 104 pfset Geom.s4.Perm.Type               Constant
* 105 pfset Geom.s4.Perm.Value              0.007582087
* 106
* 107 pfset Geom.s5.Perm.Type               Constant
* 108 pfset Geom.s5.Perm.Value              0.01818816
* 109
* 110 pfset Geom.s6.Perm.Type               Constant
* 111 pfset Geom.s6.Perm.Value              0.005009435
* 112
* 113 pfset Geom.s7.Perm.Type               Constant
* 114 pfset Geom.s7.Perm.Value              0.005492736
* 115
* 116 pfset Geom.s8.Perm.Type               Constant
* 117 pfset Geom.s8.Perm.Value              0.004675077
* 118
* 119 pfset Geom.s9.Perm.Type               Constant
* 120 pfset Geom.s9.Perm.Value              0.003386794
* 121
* 122 pfset Geom.g2.Perm.Type               Constant
* 123 pfset Geom.g2.Perm.Value              0.025
* 124
* 125 pfset Geom.g3.Perm.Type               Constant
* 126 pfset Geom.g3.Perm.Value              0.059
* 127
* 128 pfset Geom.g6.Perm.Type               Constant
* 129 pfset Geom.g6.Perm.Value              0.2
* 130
* 131 pfset Geom.g8.Perm.Type              Constant
* 132 pfset Geom.g8.Perm.Value             0.68
* 133
* 134 pfset Perm.TensorType                     TensorByGeom
* 135 pfset Geom.Perm.TensorByGeom.Names        "domain"
* 136 pfset Geom.domain.Perm.TensorValX         1.0d0
* 137 pfset Geom.domain.Perm.TensorValY         1.0d0
* 138 pfset Geom.domain.Perm.TensorValZ         1.0d0
* 139
* 140 #-----------------------------------------------------------------------------
* 141 # Specific Storage
* 142 #-----------------------------------------------------------------------------
* 143 pfset SpecificStorage.Type                Constant
* 144 pfset SpecificStorage.GeomNames           "domain"
* 145 pfset Geom.domain.SpecificStorage.Value   1.0e-5
* 146
* 147 #-----------------------------------------------------------------------------
* 148 # Phases
* 149 #-----------------------------------------------------------------------------
* 150 pfset Phase.Names                         "water"
* 151 pfset Phase.water.Density.Type            Constant
* 152 pfset Phase.water.Density.Value           1.0
* 153 pfset Phase.water.Viscosity.Type          Constant
* 154 pfset Phase.water.Viscosity.Value         1.0
* 155
* 156 #-----------------------------------------------------------------------------
* 157 # Contaminants
* 158 #-----------------------------------------------------------------------------
* 159 pfset Contaminants.Names                  ""
* 160
* 161 #-----------------------------------------------------------------------------
* 162 # Gravity
* 163 #-----------------------------------------------------------------------------
* 164 pfset Gravity                             1.0
* 165
* 166 #-----------------------------------------------------------------------------
* 167 # Timing (time units is set by units of permeability)
* 168 #-----------------------------------------------------------------------------
* 169 pfset TimingInfo.BaseUnit                 1.0
* 170 pfset TimingInfo.StartCount               0.0
* 171 pfset TimingInfo.StartTime                0.0
* 172 pfset TimingInfo.StopTime                 8760.0
* 173 pfset TimingInfo.DumpInterval             24.0
* 174 pfset TimeStep.Type                       Constant
* 175 pfset TimeStep.Value                      1.0
* 176
* 177 #-----------------------------------------------------------------------------
* 178 # Porosity
* 179 #-----------------------------------------------------------------------------
* 180 pfset Geom.Porosity.GeomNames             "domain s1 s2 s3 s4 s5 s6 s7 s8 s9"
* 181
* 182 pfset Geom.domain.Porosity.Type          Constant
* 183 pfset Geom.domain.Porosity.Value         0.4
* 184
* 185 pfset Geom.s1.Porosity.Type    Constant
* 186 pfset Geom.s1.Porosity.Value   0.375
* 187
* 188 pfset Geom.s2.Porosity.Type    Constant
* 189 pfset Geom.s2.Porosity.Value   0.39
* 190
* 191 pfset Geom.s3.Porosity.Type    Constant
* 192 pfset Geom.s3.Porosity.Value   0.387
* 193
* 194 pfset Geom.s4.Porosity.Type    Constant
* 195 pfset Geom.s4.Porosity.Value   0.439
* 196
* 197 pfset Geom.s5.Porosity.Type    Constant
* 198 pfset Geom.s5.Porosity.Value   0.489
* 199
* 200 pfset Geom.s6.Porosity.Type    Constant
* 201 pfset Geom.s6.Porosity.Value   0.399
* 202
* 203 pfset Geom.s7.Porosity.Type    Constant
* 204 pfset Geom.s7.Porosity.Value   0.384
* 205
* 206 pfset Geom.s8.Porosity.Type            Constant
* 207 pfset Geom.s8.Porosity.Value           0.482
* 208
* 209 pfset Geom.s9.Porosity.Type            Constant
* 210 pfset Geom.s9.Porosity.Value           0.442
* 211
* 212 #-----------------------------------------------------------------------------
* 213 # Domain
* 214 #-----------------------------------------------------------------------------
* 215 pfset Domain.GeomName                     "domain"
* 216
* 217 #----------------------------------------------------------------------------
* 218 # Mobility
* 219 #----------------------------------------------------------------------------
* 220 pfset Phase.water.Mobility.Type        Constant
* 221 pfset Phase.water.Mobility.Value       1.0
* 222
* 223 #-----------------------------------------------------------------------------
* 224 # Wells
* 225 #-----------------------------------------------------------------------------
* 226 pfset Wells.Names                         ""
* 227
* 228 #-----------------------------------------------------------------------------
* 229 # Time Cycles
* 230 #-----------------------------------------------------------------------------
* 231 pfset Cycle.Names                         "constant"
* 232 pfset Cycle.constant.Names                "alltime"
* 233 pfset Cycle.constant.alltime.Length        1
* 234 pfset Cycle.constant.Repeat               -1
* 235
* 236 #-----------------------------------------------------------------------------
* 237 # Boundary Conditions
* 238 #-----------------------------------------------------------------------------
* 239 pfset BCPressure.PatchNames                   [pfget Geom.domain.Patches]
* 240
* 241 pfset Patch.x-lower.BCPressure.Type                   FluxConst
* 242 pfset Patch.x-lower.BCPressure.Cycle                  "constant"
* 243 pfset Patch.x-lower.BCPressure.alltime.Value          0.0
* 244
* 245 pfset Patch.y-lower.BCPressure.Type                   FluxConst
* 246 pfset Patch.y-lower.BCPressure.Cycle                  "constant"
* 247 pfset Patch.y-lower.BCPressure.alltime.Value          0.0
* 248
* 249 pfset Patch.z-lower.BCPressure.Type                   FluxConst
* 250 pfset Patch.z-lower.BCPressure.Cycle                  "constant"
* 251 pfset Patch.z-lower.BCPressure.alltime.Value          0.0
* 252
* 253 pfset Patch.x-upper.BCPressure.Type                   FluxConst
* 254 pfset Patch.x-upper.BCPressure.Cycle                  "constant"
* 255 pfset Patch.x-upper.BCPressure.alltime.Value          0.0
* 256
* 257 pfset Patch.y-upper.BCPressure.Type                   FluxConst
* 258 pfset Patch.y-upper.BCPressure.Cycle                  "constant"
* 259 pfset Patch.y-upper.BCPressure.alltime.Value          0.0
* 260
* 261 pfset Patch.z-upper.BCPressure.Type                   OverlandFlow
* 262 pfset Patch.z-upper.BCPressure.Cycle                  "constant"
* 263 pfset Patch.z-upper.BCPressure.alltime.Value          0.0
* 264
* 265 #-----------------------------------------------------------------------------
* 266 # Topo slopes in x-direction
* 267 #-----------------------------------------------------------------------------
* 268 pfset TopoSlopesX.Type                                "PFBFile"
* 269 pfset TopoSlopesX.GeomNames                           "domain"
* 270 pfset TopoSlopesX.FileName                            "LW.slopex.pfb"
* 271
* 272 #-----------------------------------------------------------------------------
* 273 # Topo slopes in y-direction
* 274 #-----------------------------------------------------------------------------
* 275 pfset TopoSlopesY.Type                                "PFBFile"
* 276 pfset TopoSlopesY.GeomNames                           "domain"
* 277 pfset TopoSlopesY.FileName                            "LW.slopey.pfb"
* 278
* 279 #-----------------------------------------------------------------------------
* 280 # Mannings coefficient
* 281 #-----------------------------------------------------------------------------
* 282 pfset Mannings.Type                                   "Constant"
* 283 pfset Mannings.GeomNames                              "domain"
* 284 pfset Mannings.Geom.domain.Value                      5.52e-6
* 285
* 286 #-----------------------------------------------------------------------------
* 287 # Relative Permeability
* 288 #-----------------------------------------------------------------------------
* 289 pfset Phase.RelPerm.Type                  VanGenuchten
* 290 pfset Phase.RelPerm.GeomNames             "domain s1 s2 s3 s4 s5 s6 s7 s8 s9 "
* 291
* 292 pfset Geom.domain.RelPerm.Alpha           3.5
* 293 pfset Geom.domain.RelPerm.N               2.0
* 294
* 295 pfset Geom.s1.RelPerm.Alpha        3.548
* 296 pfset Geom.s1.RelPerm.N            4.162
* 297
* 298 pfset Geom.s2.RelPerm.Alpha        3.467
* 299 pfset Geom.s2.RelPerm.N            2.738
* 300
* 301 pfset Geom.s3.RelPerm.Alpha        2.692
* 302 pfset Geom.s3.RelPerm.N            2.445
* 303
* 304 pfset Geom.s4.RelPerm.Alpha        0.501
* 305 pfset Geom.s4.RelPerm.N            2.659
* 306
* 307 pfset Geom.s5.RelPerm.Alpha        0.661
* 308 pfset Geom.s5.RelPerm.N            2.659
* 309
* 310 pfset Geom.s6.RelPerm.Alpha        1.122
* 311 pfset Geom.s6.RelPerm.N            2.479
* 312
* 313 pfset Geom.s7.RelPerm.Alpha        2.089
* 314 pfset Geom.s7.RelPerm.N            2.318
* 315
* 316 pfset Geom.s8.RelPerm.Alpha        0.832
* 317 pfset Geom.s8.RelPerm.N            2.514
* 318
* 319 pfset Geom.s9.RelPerm.Alpha        1.585
* 320 pfset Geom.s9.RelPerm.N            2.413
* 321
* 322 #-----------------------------------------------------------------------------
* 323 # Saturation
* 324 #-----------------------------------------------------------------------------
* 325 pfset Phase.Saturation.Type               VanGenuchten
* 326 pfset Phase.Saturation.GeomNames          "domain s1 s2 s3 s4 s5 s6 s7 s8 s9 "
* 327
* 328 pfset Geom.domain.Saturation.Alpha        3.5
* 329 pfset Geom.domain.Saturation.N            2.
* 330 pfset Geom.domain.Saturation.SRes         0.2
* 331 pfset Geom.domain.Saturation.SSat         1.0
* 332
* 333 pfset Geom.s1.Saturation.Alpha        3.548
* 334 pfset Geom.s1.Saturation.N            4.162
* 335 pfset Geom.s1.Saturation.SRes         0.000001
* 336 pfset Geom.s1.Saturation.SSat         1.0
* 337
* 338 pfset Geom.s2.Saturation.Alpha        3.467
* 339 pfset Geom.s2.Saturation.N            2.738
* 340 pfset Geom.s2.Saturation.SRes         0.000001
* 341 pfset Geom.s2.Saturation.SSat         1.0
* 342
* 343 pfset Geom.s3.Saturation.Alpha        2.692
* 344 pfset Geom.s3.Saturation.N            2.445
* 345 pfset Geom.s3.Saturation.SRes         0.000001
* 346 pfset Geom.s3.Saturation.SSat         1.0
* 347
* 348 pfset Geom.s4.Saturation.Alpha        0.501
* 349 pfset Geom.s4.Saturation.N            2.659
* 350 pfset Geom.s4.Saturation.SRes         0.000001
* 351 pfset Geom.s4.Saturation.SSat         1.0
* 352
* 353 pfset Geom.s5.Saturation.Alpha        0.661
* 354 pfset Geom.s5.Saturation.N            2.659
* 355 pfset Geom.s5.Saturation.SRes         0.000001
* 356 pfset Geom.s5.Saturation.SSat         1.0
* 357
* 358 pfset Geom.s6.Saturation.Alpha        1.122
* 359 pfset Geom.s6.Saturation.N            2.479
* 360 pfset Geom.s6.Saturation.SRes         0.000001
* 361 pfset Geom.s6.Saturation.SSat         1.0
* 362
* 363 pfset Geom.s7.Saturation.Alpha        2.089
* 364 pfset Geom.s7.Saturation.N            2.318
* 365 pfset Geom.s7.Saturation.SRes         0.000001
* 366 pfset Geom.s7.Saturation.SSat         1.0
* 367
* 368 pfset Geom.s8.Saturation.Alpha        0.832
* 369 pfset Geom.s8.Saturation.N            2.514
* 370 pfset Geom.s8.Saturation.SRes         0.000001
* 371 pfset Geom.s8.Saturation.SSat         1.0
* 372
* 373 pfset Geom.s9.Saturation.Alpha        1.585
* 374 pfset Geom.s9.Saturation.N            2.413
* 375 pfset Geom.s9.Saturation.SRes         0.000001
* 376 pfset Geom.s9.Saturation.SSat         1.0
* 377
* 378 #-----------------------------------------------------------------------------
* 379 # Phase sources:
* 380 #-----------------------------------------------------------------------------
* 381 pfset PhaseSources.water.Type                         "Constant"
* 382 pfset PhaseSources.water.GeomNames                    "domain"
* 383 pfset PhaseSources.water.Geom.domain.Value            0.0
* 384
* 385 #----------------------------------------------------------------
* 386 # CLM Settings:
* 387 # ------------------------------------------------------------
* 388 pfset Solver.LSM                                      CLM
* 389 pfset Solver.CLM.CLMFileDir                           "clm_output/"
* 390 pfset Solver.CLM.Print1dOut                           False
* 391 pfset Solver.BinaryOutDir                             False
* 392 pfset Solver.CLM.CLMDumpInterval                      24
* 393
* 394 pfset Solver.CLM.MetForcing                           1D
* 395 pfset Solver.CLM.MetFileName                          metfile.dat
* 396 pfset Solver.CLM.MetFilePath                          ./
* 397 #pfset Solver.CLM.MetFileNT                            24
* 398 pfset Solver.CLM.IstepStart                           1
* 399
* 400 pfset Solver.CLM.EvapBeta                             Linear
* 401 pfset Solver.CLM.VegWaterStress                       Saturation
* 402 pfset Solver.CLM.ResSat                               0.1
* 403 pfset Solver.CLM.WiltingPoint                         0.12
* 404 pfset Solver.CLM.FieldCapacity                        0.98
* 405 pfset Solver.CLM.IrrigationType                       none
* 406
* 407 #---------------------------------------------------------
* 408 # Initial conditions: water pressure
* 409 #---------------------------------------------------------
* 410 pfset ICPressure.Type                                 PFBFile
* 411 pfset ICPressure.GeomNames                            domain
* 412 pfset Geom.domain.ICPressure.RefPatch                   z-upper
* 413 pfset Geom.domain.ICPressure.FileName                   press.init.pfb
* 414
* 415 #----------------------------------------------------------------
* 416 # Outputs
* 417 # ------------------------------------------------------------
* 418 #Writing output (all pfb):
* 419 pfset SILO.Filetype                                    PDB
* 420 pfset Solver.PrintSubsurfData                         False
* 421 pfset Solver.PrintPressure                            False
* 422 pfset Solver.PrintSaturation                          True
* 423 pfset Solver.PrintMask                                True
* 424
* 425 pfset Solver.WriteCLMBinary                           False
* 426 pfset Solver.PrintCLM                                 False
* 427 pfset Solver.WriteSiloSpecificStorage                 False
* 428 pfset Solver.WriteSiloMannings                        False
* 429 pfset Solver.WriteSiloMask                            False
* 430 pfset Solver.WriteSiloSlopes                          False
* 431 pfset Solver.WriteSiloSubsurfData                     False
* 432 pfset Solver.WriteSiloPressure                        False
* 433 pfset Solver.WriteSiloSaturation                      True
* 434 pfset Solver.WriteSiloEvapTrans                       False
* 435 pfset Solver.WriteSiloEvapTransSum                    False
* 436 pfset Solver.WriteSiloOverlandSum                     False
* 437 pfset Solver.WriteSiloCLM                             False
* 438
* 439
* 440 #-----------------------------------------------------------------------------
* 441 # Exact solution specification for error calculations
* 442 #-----------------------------------------------------------------------------
* 443 pfset KnownSolution                                   NoKnownSolution
* 444
* 445 #-----------------------------------------------------------------------------
* 446 # Set solver parameters
* 447 #-----------------------------------------------------------------------------
* 448 # ParFlow Solution
* 449 pfset Solver                                          Richards
* 450 pfset Solver.TerrainFollowingGrid                     True
* 451 pfset Solver.Nonlinear.VariableDz                     False
* 452
* 453 pfset Solver.MaxIter                                  25000
* 454 pfset Solver.Drop                                     1E-20
* 455 pfset Solver.AbsTol                                   1E-8
* 456 pfset Solver.MaxConvergenceFailures                   8
* 457 pfset Solver.Nonlinear.MaxIter                        80
* 458 pfset Solver.Nonlinear.ResidualTol                    1e-6
* 459
* 460 ## new solver settings for Terrain Following Grid
* 461 pfset Solver.Nonlinear.EtaChoice                         EtaConstant
* 462 pfset Solver.Nonlinear.EtaValue                          0.001
* 463 pfset Solver.Nonlinear.UseJacobian                       True
* 464 pfset Solver.Nonlinear.DerivativeEpsilon                 1e-16
* 465 pfset Solver.Nonlinear.StepTol                          1e-30
* 466 pfset Solver.Nonlinear.Globalization                     LineSearch
* 467 pfset Solver.Linear.KrylovDimension                      70
* 468 pfset Solver.Linear.MaxRestarts                           2
* 469
* 470 pfset Solver.Linear.Preconditioner                       PFMG
* 471 pfset Solver.Linear.Preconditioner.PCMatrixType     FullJacobian
* 472
* 473
* 474 #-----------------------------------------------------------------------------
* 475 # Distribute inputs
* 476 #-----------------------------------------------------------------------------
* 477 pfset ComputationalGrid.NX                41
* 478 pfset ComputationalGrid.NY                41
* 479 pfset ComputationalGrid.NZ                1
* 480 pfdist LW.slopex.pfb
* 481 pfdist LW.slopey.pfb
* 482
* 483 pfset ComputationalGrid.NX                41
* 484 pfset ComputationalGrid.NY                41
* 485 pfset ComputationalGrid.NZ                50
* 486 pfdist IndicatorFile_Gleeson.50z.pfb
* 487 pfdist press.init.pfb
* 488
* 489 #-----------------------------------------------------------------------------
* 490 # Run Simulation
* 491 #-----------------------------------------------------------------------------
* 492 set runname "LW"
* 493 puts $runname
* 494 pfrun    $runname
* 495
* 496 #-----------------------------------------------------------------------------
* 497 # Undistribute outputs
* 498 #-----------------------------------------------------------------------------
* 499 pfundist $runname
* 500 pfundist press.init.pfb
* 501 pfundist LW.slopex.pfb
* 502 pfundist LW.slopey.pfb
* 503 pfundist IndicatorFile_Gleeson.50z.pfb
* 504
* 505 puts "ParFlow run Complete"
*                                                                                                                                                        

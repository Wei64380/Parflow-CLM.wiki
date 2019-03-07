1. #Import the ParFlow TCL package

1. lappend   auto_path $env(PARFLOW_DIR)/bin
1. package   require parflow
1. namespace import Parflow::*

1. set tcl_precision 16

1. #-----------------------------------------------------------------------------
1. #File input version number
1. #-----------------------------------------------------------------------------
1. pfset FileVersion 4

1. set runname LW

1. #-----------------------------------------------------------------------------
1. #Process Topology
1. #-----------------------------------------------------------------------------
1. pfset Process.Topology.P        2
1. pfset Process.Topology.Q        1
1. pfset Process.Topology.R        1
1. #-----------------------------------------------------------------------------
1. #Computational Grid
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
1. #Names of the GeomInputs
1. #-----------------------------------------------------------------------------
1. pfset GeomInput.Names                     "box_input indi_input"

1. #-----------------------------------------------------------------------------
1. #Domain Geometry Input
1. #-----------------------------------------------------------------------------
1. pfset GeomInput.box_input.InputType      Box
1. pfset GeomInput.box_input.GeomName      domain

1. #-----------------------------------------------------------------------------
1. #Domain Geometry
1. #-----------------------------------------------------------------------------

1. pfset Geom.domain.Lower.X                        0.0
1. pfset Geom.domain.Lower.Y                        0.0
1. pfset Geom.domain.Lower.Z                        0.0

1. pfset Geom.domain.Upper.X                        41000.0
1. pfset Geom.domain.Upper.Y                        41000.0
1. pfset Geom.domain.Upper.Z                          100.0
1. pfset Geom.domain.Patches             "x-lower x-upper y-lower y-upper z-lower z-upper"

1. #-----------------------------------------------------------------------------

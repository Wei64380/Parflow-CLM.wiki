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
1. # Domain
1. #-----------------------------------------------------------------------------
1. pfset Domain.GeomName                     "domain"

1. pfundist $runname
1. pfundist $runname.out.manning.pfb
1. set mask                 [pfload $runname.out.mask.pfb]
1. set slope_x              [pfload LW.slopex.pfb]
1. set slope_y              [pfload LW.slopey.pfb]
1. set top                  [Parflow::pfcomputetop $mask]
1. set bottom               [Parflow::pfcomputebottom $mask]
1. set silonamemask         [format "%s.mask.silo" $runname]
1. set silonameslopex       [format "%s.xslope.silo" $runname]
1. set silonameslopey       [format "%s.yslope.silo" $runname]
1. pfsave $mask -silo $silonamemask
1. pfsave $slope_x -silo $silonameslopex
1. pfsave $slope_y -silo $silonameslopey

1. set runnumb 73
1. set verbose 1

1. for {set i 1} {$i <= $runnumb} {incr i*5} {

1. set pfbnamesaturation [format "%s.out.satur.%05d.pfb" $runname $i]
1. set silonamesaturation [format "%s.out.satur.%05d.silo" $runname $i]
1. set topsilonamesaturation [format "%s.out.satur.top.%05d.silo" $runname $i]
1. set bottomsilonamesaturation [format "%s.out.satur.bottom.%05d.silo" $runname $i]
1. set toptextsaturation [format "%s.out.satur.top.%05d.txt" $runname $i]
1. set bottomtextsaturation [format "%s.out.satur.bottom.%05d.txt" $runname $i]

1. set saturation [pfload $pfbnamesaturation]
1. pfsave $saturation -silo $silonamesaturation

1. set top_saturation [Parflow::pfextracttop $top $saturation]
1. set bottom_saturation [Parflow::pfcomputebottom $bottom $saturation]
1. pfsave $top_saturation -silo  $topsilonamesaturation
1. pfsave $bottom_saturation -silo $bottomsilonamesaturation
1. pfsave $top_saturation -sa $toptextsaturation
1. pfsave $bottom_saturation -sa $bottomtextsaturation
1. }

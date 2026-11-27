## Most Recent Documentation/Downloads

* [Documentation](https://pages.nist.gov/fds-smv/manuals.html)
* [Downloads](https://pages.nist.gov/fds-smv/downloads.html)

<!--
## Smokeview 6.11.4 - (build: [SMV-6.11.4-0-gxxxx-release](https://github.com/firemodels/smv/releases/tag/SMV-6.11.4)) November 26, 2026
* [PR #2693: remove smokeview.ini from the installation so that global variables are initialized internally at startup](https://github.com/firemodels/smv/pull/2693)
* [PR #2692: fix windows library build scripts to prevent overwrite of LIB variable needed by the linker…](https://github.com/firemodels/smv/pull/2692)
* [PR #2691: move library directories under Source/LIBS to be consistent with the Build directory](https://github.com/firemodels/smv/pull/2691)
* [PR #2690: remove smokediff and smokezip applications.  Add part2iso, an application for creating an isosurface from particles](https://github.com/firemodels/smv/pull/2690)
* [PR #2689: add links to fds/smokeview downloads and fds issues o main smokeview README file](https://github.com/firemodels/smv/pull/2689)
* [PR #2688: fix to SETSLICEAVERAGE script keyword](https://github.com/firemodels/smv/pull/2688)
-->

## Smokeview 6.11.3 - (build: [SMV-6.11.3-0-g07cf98518-release](https://github.com/firemodels/smv/releases/tag/SMV-6.11.3)) November 17, 2026

#### Updates

* [PR #2679: remove option to translate some menu and dialog entries](https://github.com/firemodels/smv/pull/2679)
* [PR #2675: consolidate structured and unstructured boundary file menu entries](https://github.com/firemodels/smv/pull/2675)
* [PR #2665: add averaging data option to geometry boundary files](https://github.com/firemodels/smv/pull/2665)

#### Fixes

* [PR #2672: when drawing 3d smoke and fire use half-depth opacity when soot density is 0](https://github.com/firemodels/smv/pull/2672)
* [PR #2670: prevent errant widgets from appearing in dialogs](https://github.com/firemodels/smv/pull/2670)
* [PR #2663: offset vents relative to scene size using the depth buffer rather than grid cell size](https://github.com/firemodels/smv/pull/2663)
* [PR #2660: hide terrain by default](https://github.com/firemodels/smv/pull/2657)
* [PR #2642: make resolution multiplier menu consistent with dialog (10 multipliers, dialog multiplier display)](https://github.com/firemodels/smv/pull/2642)

## Smokeview 6.11.2 - (build: [SMV-6.11.2-0-g27cbe5960-release](https://github.com/firemodels/smv/releases/tag/SMV-6.11.2)) July 9, 2026

#### Fixes

* fix to particle object scaling
* fix to zone fire modeling visualization when there are no vents
* add command line option, -render_overwrite, to allow rendered images to be overwritten
* fix so that all frames are rendered when scene is animating and only one frame is rendered when scene is stopped at a time step

## Smokeview 6.11.1 - (build: [SMV-6.11.1-0-g7a68560e1-release](https://github.com/firemodels/smv/releases/tag/SMV-6.11.1)) May 27, 2026

#### Fixes

* fix a memory overwrite
* add back gpu checkbox to the 3D smoke dialog box
* if a .s3dd smoke file exists, check the number of columns in the size file to determine whether to read the .s3dd or .s3d file

## Smokeview 6.11.0 - (build: [SMV-6.11.0-0-ga0be6bdb9-release](https://github.com/firemodels/smv/releases/tag/SMV-6.11.0)) May 19, 2026

#### Fixes

* check if boundary file has data before computing bounds
* make smokeview display consistent (snap to grid) for all case sizes

## Smokeview 6.10.7 - (build: [SMV-6.10.7-0-gd6486bcfb-release](https://github.com/firemodels/smv/releases/tag/SMV-6.10.7)) May 1, 2026

#### Usability

* display horizontal mesh faces as one of the 'o' outline options
* generate blanking data structures in the background
* add a widget for setting the time frame
* add f/ALT f short cuts for increasing/decreasing fire opacity (F also decreases fire opacity) and l/ALT l short cuts for increasing/decreasing smoke opacity (L also decreases smoke opacity).

#### Fixes

* improve fire half depth parameter for smaller cases, make soot multiplier opacity parameter the default when both 3D smoke and fire are loaded
* set compression type to RLE (run length encoding) when reading s3d files rather than using parameter in the file
* fix problem with zone firemodeling vent shading, make it consisent with layer shading
* eliminate duplicate rendering of frame 0
* fix sign error when drawing vector slices
* fix problem when unloading vector slice files
* improve hvac node buffer memory allocation
* correction to circular vent offset
* correct l/L shortcut for changing 3D smoke opacity
* fix to user tick display when tickmin component is less than the corresponding tick origin component
* correct hrrpuv opacity computation - ([Smokeview issue 2537](https://github.com/firemodels/smv/issues/2537))
* fix problem with mesh bound initialization that was causing smokeview to crash

## Smokeview 6.10.6 - (build: [SMV-6.10.6-0-g0568ef01a-release](https://github.com/firemodels/smv/releases/tag/SMV-6.10.6)) December 23, 2025

#### Enhancements

* add option to average boundary file data
* Jake O'Shannessy added an option when rendering images to create gifs - ([Smokeview issue 2437](https://github.com/firemodels/smv/issues/2437))
* update GD library used by smokeview to version 2.3.3

#### Usability

* add LoadSMV smokeview script keyword - ([Smokeview issue 2473](https://github.com/firemodels/smv/issues/2473))

#### Fixes

* fix jpeg file rendering
* fix duplicate image rendering when using a smokeview script
* to fix a crash, assign network name 'Unassigned' if network name has zero length - ([Smokeview issue 2472](https://github.com/firemodels/smv/issues/2472))

## Smokeview 6.10.5 - (build: [SMV-6.10.5-0-g1afd5ac83-release](https://github.com/firemodels/smv/releases/tag/SMV-6.10.5)) September 15, 2025

#### Fixes

* fix 3D smoke/fire reloading when using the 'u' shortcut key - ([Smokeview issue 2408](https://github.com/firemodels/smv/issues/2408))
* only use 'glActiveTexture' when GPU is active, clamp slice texture values to 0.001 to 0.999 - addresses smokeview issue 2397 ([Smokeview issue 2397](https://github.com/firemodels/smv/issues/2397))

## Smokeview 6.10.4 - (build: [SMV-6.10.4-0-g2359226-release](https://github.com/firemodels/smv/releases/tag/SMV-6.10.4)) August 27, 2025

#### Usability

* add an option to Linux and Mac builds to display the percentage memory load
* add a SMOKEPROP script command for specifying the mass extinction coefficient for visualizing 3D smoke
* add a SETDEMOMODE script keyword for setting the 3D smoke demo mode
* add an option to show values when displaying slice vectors
* clamp clipping values to the domain boundary
* add an option to set the rotation about a specified mesh center

#### Fixes

* force boundary file bounds to be updated when a script is run
* fix to horizontal colorbar selection
* fix some formatting issues in the .ini file
* make selected and fixed colorbar labels consistent
* fix problem with boundary file overlapping a blockage surface when the blockage abutts the top of a mesh
* fix boundary file display on mesh boundaries - ([Smokeview issue 2361](https://github.com/firemodels/smv/issues/2361))
* clamp isosurface transparency to 0 and 255
* fix typo in UpdateMeshInFrustum routine
* skip over meshes not in view frustum when drawing smoke
* correction to bounds and truncate dialog box and computations
* fix warnings identified by clang
* save zoom setting in VIEWPOINT keywords in ini file - ([Smokeview issue 1432](https://github.com/firemodels/smv/issues/1432))
* fix display of vector slices within a solid - ([Smokeview issue 1454](https://github.com/firemodels/smv/issues/1454))
* fix several dialog box menu entries
* fix 'A' shortcut for toggling device and hrr 2D plots (hrr plot wasn't being shown)

## Smokeview 6.10.3 - (build: [SMV-6.10.3-0-g8baefaf8d-release](https://github.com/firemodels/smv/releases/tag/SMV-6.10.3)) June 24, 2025

#### Fixes

* only attempt to read cfast generated csv files if the case was run by cfast

## Smokeview 6.10.2 - (build: [SMV-6.10.2-0-g89bf55538-release](https://github.com/firemodels/smv/releases/tag/SMV-6.10.2)) June 18, 2025

#### Usability

* scale slice vectors for 3D cases using min(dx,dy,dz) and for 2D cases using min(dx,dy) where dx, dy and dz are the scene side lengths.
* add LOADHVAC script keyword for loading hvac values
* output an error message and abort smokeview if vent coordinates are out of bounds
* look for .csv files in the directory defined by the the FDS input file RESULTS_DIR keyword
* allow sub-directories when handling RESULTS_DIR
* output .gbnd files to the results directory (as created by FDS)
* make the 'q' state and drawing cfaces state consistent
* hide the geometry and draw an outline when moving the scene if there are more than 250,000 cface triangles

#### Fixes

* fix HVAC duct val display - ([Smokeview issue 2309](https://github.com/firemodels/smv/issues/2309))
* fix the boundary file offset for terrain cases
* fix to orthographic OBST drawing - ([Smokeview issue 2305](https://github.com/firemodels/smv/issues/2305))
* fix crash when smokeview is run without an input file on a Linux or Mac computer
* fix unit conversions when the horizontal colorbar is displayed
* fix to boundary file display when the case has removable blockages on mesh boundaries
* fix the reload option ('u' keyboard shortcut) (particles were disappearing when the 'u' key was pressed)
* correction to 3D temperature fire display
* remove duplicate colorbar entires in menu and dialogs

## Smokeview 6.10.1 - (build: [SMV-6.10.1-0-gfe486ab05-release](https://github.com/firemodels/smv/releases/tag/SMV-6.10.1)) April 4, 2025

#### Usability

* improve how fire colors are specified
* add a menu shortcut, 'E', for constraining scene movement 1. left/right and front/back 2. only front/back 3. only left/right

#### Fixes

* fix problem obtaining path name for objects.svo file
* fix crash occuring on a Mac when unloading slices for cases without 3D smoke
* correct color of scene outline display
* offset boundary file diplay for terrain cases to prevent artifacts

## Smokeview 6.10.0 - (build: [SMV-6.10.0-0-gf9992c8c8-release](https://github.com/firemodels/smv/releases/tag/SMV-6.10.0)) March 11, 2025

#### Usability

* for cases with more than 200 meshes, hide the scene and draw a bounding box when the mouse is down
* add an option to visualize 3D smoke (soot) using files containing soot densities rather than opacities
* add dialog boxes for showing data and obstacles by mesh (View options panel in Files/Data/Coloring dialog box)

#### Fixes

* fix problem with boundary file unloading causing crash on a Mac
* do not display a bounding box around blockages
* correct slice and boundary file bounds dialog box to eliminate bound resets - ([Smokeview issue 2198](https://github.com/firemodels/smv/issues/2198))
* when advancing a data file, pick the time frame closest to given time
* do not attempt to load a particle file if it doesn't exist
* fix smoke opacity correction factor when skipping planes
* fix blockage color display when they are removeable

## Smokeview 6.9.6 - (build: [SMV-6.9.6-0-g1883499-release](https://github.com/firemodels/smv/releases/tag/SMV-6.9.6)) January 21, 2025

#### Enhancements

* add command line options for loading soot(-load_soot), hrrpuv(-load_hrrpuv), temperature(-load_temp) and/or co2(-load_co2) 3D smoke types when smokeivew starts up.
* add an option to specify keyframe time allowing non-constant motion along a tour path

#### Fixes

* correction to saving _Other Vent_ stage to ini file
* fix problem when loading a boundary file that has data for some but not all blockages - ([FDS issue 14012](https://github.com/firemodels/fds/issues/14012))
* fix occuring when visualizing cases using geometry/.ge1 files
* output non-zero colorbar labels even when values are very small
* fix to blockage visiblity state when saved to the ini file - ([Smokeview issue 2132](https://github.com/firemodels/smv/issues/2132))
* fixes to the file autoloading option
* fix to data chopping and use of the line colorbar when viewing structured boundary files
* set _eps_ for blockage face position comparison relative to grid size - ([FDS issue 13516](https://github.com/firemodels/fds/issues/13516))
* define GL_SILENCE_DEPRECATION for OSX builds to eliminate compiler warnings

## Smokeview 6.9.5 - (build: [SMV-6.9.5-0-g51f1c92-release](https://github.com/firemodels/smv/releases/tag/SMV-6.9.5)) December 7, 2024

#### Usability

* only show examine geometry dialog if there is geometry to examine (blockages, terrain, hvac networks)

#### Fixes

* fix error when there is only one 'face' in a mesh - ([Smokeview issue 2096](https://github.com/firemodels/smv/issues/2096))
* fix error in smoke opacity maping (caused smoke to be transparent if it was completely opaque) - ([FDS issue 13840](https://github.com/firemodels/fds/issues/13840))

## Smokeview 6.9.4 - (build: [SMV-6.9.4-0-g000da4533-release](https://github.com/firemodels/smv/releases/tag/SMV-6.9.4)) November 14, 2024

#### Enhancements

* add the program fds2fed for building fractional effective dose (FED) slices from CO, CO2 and O2 slices
* add an option to display tag IDs and values for selected particles

#### Usability

* speed up blockage drawing for cases that have many hidden blockage faces
* add a keyboard shortcut for toggling between original and fast blockage drawing
* add an option to pad colorbar labels with zeros to make the number of digits to the right of the decimal the same
* remove the decimal from colorbar labels when all digits to the right of the decimal are zero
* use final simulation time to determine render image label length (when using time)
* speed up boundary file loading and unloading
* speed up 3D smoke file loading for cases with smoke/fire below cutoffs
* when truncating slice values, add an option to drop triangles whose vertex values exceed truncation values
* improve the dialog box for specifying meshes used for loading data

#### Fixes

* fix to boundary file to csv output routine
* fix cell centered boundary file display on external surfaces
* corrections to boundary file display for patches on mesh boundaries
* fix show/hide boundary file menu items
* fix boundary file visualization for cases with removable blockages
* correction boundary, particle and slice file loading for files larger than 4GB (ie requiring 64 bit integers to store file indices)
* correct non-direction slice coordintates for 1D cell centered slices - ([Smokeview issue 1928](https://github.com/firemodels/smv/issues/1928))
* fix file leak (file opened but not closed)
* remove some memory leaks
* correction to the 'u' keyboard shortcut for reloading files
* fix screen freeze when the open file dialog box is used to open smv files at startup
* fix to the '$' keyboard shortcut used for forcing smoke to be opaque

## Smokeview 6.9.3 - (build: [SMV-6.9.3-0-gc9109b6c2-release](https://github.com/firemodels/smv/releases/tag/SMV-6.9.3)) Apr 30, 2024

#### Fixes

* fix to menu display - ([FDS issue 12848](https://github.com/firemodels/fds/issues/12848))

## Smokeview 6.9.2 - (build: [SMV-6.9.2-0-g796b08e-release](https://github.com/firemodels/smv/releases/tag/SMV-6.9.2)) Apr 25, 2024

#### Usability

* add -trirates command line argument for outputting 3D smoke triangle rates

#### Fixes

* fix to 3D slice, vector slice menu entries
* fix to 3D vector slice display - ([FDS issue 12839](https://github.com/firemodels/fds/issues/12839))
* fix geometry coloring when color is specified on the &GEOM input line - ([Smokeview issue 1869](https://github.com/firemodels/smv/issues/1869))

## Smokeview 6.9.1 - (build: [SMV-6.9.1-0-gd0b04d001-release](https://github.com/firemodels/smv/releases/tag/SMV-6.9.1)) Apr 9, 2024

#### Usability

* add script keywords SETSLICEAVERAGE and OUTPUTSLICEDATA for averaging slice files and for outputting slice data to a spreadsheet.
* add more digits to load size, time and rate output

#### Fixes

* fix to time frame display when two files types are displayed with different output time steps
* fix to cell centered boundary file bounds computation
* display boundary files on blockages that are on mesh boundaries - ([Smokeview issue 1845](https://github.com/firemodels/smv/issues/1845))

## Smokeview 6.9.0 - (build: [SMV-6.9.0-0-g1225e3d-release](https://github.com/firemodels/smv/releases/tag/SMV-6.9.0)) Mar 20, 2024

#### Enhancements

* add smokeview script keyword, LOADSMOKERENDER, to render smoke files given a start frame and skip frame amount

#### Usability

* remove menus for loading all x, y, z slice files - add dialog for loading all x, y, z slice files
* overhaul bound computation routines to allow .bnd files to be consolidated into one .gbnd file
* add GPUOFF script keyword for turning off GPU
* streamline bounds dialog box
* add ZLIB labels to boundary, slice and 3d smoke files when these files are compressed
* use level set colorbar when loading a level set slice
* draw geometry outline with color cyan if grid lines are also drawn
* flip 'fire line (level set)' colorbar
* change default geometry outline offset distance to 0.1*dz where dz is the vertical dimension of a grid cell
* add -large option for large geometry cases - skips some steps when processing geometry
* search for a valid bin directory if smokeview being used is not part of an installation
* add option to output colorbar data in csv format
* add script commands for setting clipping planes, SETCLIPX, SETCLIPY, SETCLIPZ, SETCLIPMODE

#### Fixes

* fix to isosurface coloring ([Smokeview issue 1819](https://github.com/firemodels/smv/issues/1819))
* fix to geometry boundary file display if a boundary file does not exist ([Smokeview issue 1804](https://github.com/firemodels/smv/issues/1804))
* fix plot3d isosurface colorbar labels
* fix typo in cell centered slice vector drawing routine - ([FDS issue 12396](https://github.com/firemodels/fds/issues/12396))
* fix to loading boundary files when min/max's are set in the .ini file
* fix to various output file display for cases with restart files
* correct blockage visibilty when displaying a boundary file and hiding mesh data
* swap $ and ALT $ shortcuts
* fix various problems identified by Intel sanitize option
* change vent offset to improve display
* fix to LOADPARTICLES script command
* fix to particle loading from a script
* don't draw regular outlines and cface outlines at the same time
* speed up slice file loading for last slice
* fix to terrain display for cases with T_END=0.0
* fix smoke color when temperature is less than the critical temperature
* don't draw cfaces and terrain at the same time - ([Smokeview issue 1601](https://github.com/firemodels/smv/issues/1601))
* fix clip plane when used with viewpoints - ([Smokeview issue 1600](https://github.com/firemodels/smv/issues/1600))
* fix to boundary file dialog box when geom boundary files are loaded - ([Smokeview issue 1559](https://github.com/firemodels/smv/issues/1559))
* fix 'u' when boundary files are loaded - addresses smokeview issue 1558 ([Smokeview issue 1558](https://github.com/firemodels/smv/issues/1558))

## Smokeview 6.8.0 - (build: [SMV-6.8.0-0-gd02fd6867-release](https://github.com/firemodels/smv/releases/tag/SMV-6.8.0)) Apr 17, 2023

#### Usability

* add option to pause tour at a keyframe
* add option to generate 2D plots using slice file data averaged over a time interval and/or a region
* speed up startup by reading csv data in the background
* add option to generate 2D plots of CFAST csv data
* add option to output 2D slice data to a csv file
* add script commands for showing/hiding devices
* add next/previous buttons to a colorbar dialog box
* speed up slice, boundary, PLOT3D and particle color changes when bounds change by keeping caching data
* remove slice file drawing artifacts when slices intersect
* show blockage outlines at fds input file locations if 'q' key was toggled to fds location
* add keyboard shortcuts for manipulating clipping planes
* add \<CTRL> \<HOME> keyboard shortcut for selecting a dialog box field
* add option to override 3D smoke file cutoffs
* output max 3D smoke/fire values found

#### Fixes

* fix menu version of 'q' keyboard shortcut
* draw slice outlines and vertices using foreground color if solid shading is also drawn to improve visibility
* fix problem with outlines showing up in slicefiles
* fix when loading multiple slices (set colors on each call)
* fix option to make vector spacing uniform
* fix vector skipping when adjacent meshes have different resolutions
* fix file name assigned by RENDERDOUBLEONCE script keyword - ([FDS issue 11436](https://github.com/firemodels/fds/issues/11436))
* use more exact 3D smoke correction
* fix line width for mesh outlines when drawing grids - ([FDS issue 11374](https://github.com/firemodels/fds/issues/11374))
* fix problem with show/hide slice menus
* fix to particle object drawing when using floating point color indices
* fix to cfast vent display
* use clipping planes stored with view points unless clipping planes are currently defined

## Smokeview 6.7.21 - (build: [SMV6.7.21-0-gccbc51da-release](https://github.com/firemodels/smv/releases/tag/SMV6.7.21)) June 21, 2022

#### Fixes

* preserve clipping plane state when changing viewpoints - ([Smokeview issue 1366](https://github.com/firemodels/smv/issues/1366))
* fix isosuface display when drawing cface geometry

## Smokeview 6.7.20 - (build: [SMV6.7.20-0-g0172953fd-release](https://github.com/firemodels/smv/releases/tag/SMV6.7.20)) June 21, 2022

#### Fixes

* fix crash occuring when there are no particles in particle files
* fix crash occuring when loading particles while a case is running

## Smokeview 6.7.19 - (build: [SMV6.7.19-0-g6d3363037-release](https://github.com/firemodels/smv/releases/tag/SMV6.7.19)) May 25, 2022

#### Enhancements

* add option to display 2D plots of slice file data

#### Usability

* when soot and fire are loaded use soot to set fire opacity
* read hoc and fuel name from the .smv file instead of the .out file
* parallelize 3D smoke input
* don't show terrain and OBSTs at the same time
* add script commands SETSLICEBOUNDS and SETBOUNDBOUNDS for setting slice and boundry file bounds
* allow quantity labels to be blank for V2_ part and PLOT3D ini keywords
* allow the scene to be viewed at arbitrary times
* improve colorbar label display
* make terrain vector slice terrain slice drawing consistent
* allow arbitrary names for 3D soot files (files with extinction coef > 0.0)
* use mass extinction coefficient for setting smoke opacity
* select and drag the time bar proportional to time not the time frame

#### Fixes

* fix crash when there are no particles in particle files
* hide faces shared by OBSTs at mesh boundaries
* fix crash when loading particles while a case is running
* correct length of the file buffer passed to GetOpenFilename
* fix colorbar selection when run from a script - ([Smokeview issue 1315](https://github.com/firemodels/smv/issues/1315))
* fix colorbar display when segmented display is used
* fix to -help and -help_all command line options
* improve the strategy for which part of an agl terrain slice and terrain vector slice to show
* make vector slice file unloading more efficient
* draw blockages if boundary files are not drawn due to time bounds parameters
* fix to terrain 3D surface drawing when there are multiple horizontal rows of meshes
* fix to PLOT3D display when using non-default variables _i.e._ not using U-VEL, V-VEL W-VEL _etc._ ([Smokeview issue 1231](https://github.com/firemodels/smv/issues/1231))
* fix problem with restoring split colorbar state from ini file settings - ([Smokeview issue 1229](https://github.com/firemodels/smv/issues/1229))
* fix to clipping plane when toggling between viewpoints - ([FDS issue 10070](https://github.com/firemodels/fds/issues/10070))
* fix to the CYCLE button in the viewpoint dialog box - ([FDS issue 10069](https://github.com/firemodels/fds/issues/10069))
* remove extraneous widget for setting slice colorbar digits and associated variables - ([FDS issue 10344](https://github.com/firemodels/fds/issues/10344))
* fix check (use >= instead of > ) for determinging whether terrain elevation is within a mesh
* improve near and far depth plane computation
* fix to PLOT3D colorbar label display - ([FDS issue 10176](https://github.com/firemodels/fds/issues/10176))

## Smokeview 6.7.18 - (build: [SMV6.7.18-0-gdce043cd7-release](https://github.com/firemodels/smv/releases/tag/SMV6.7.18)) November 17, 2021

#### Enhancements

* add option to output values when drawing slice files

#### Usability

* remove clipping limits - allow any value to be set for min and max clipping planes - ([FDS issue 10037](https://github.com/firemodels/fds/issues/10037))
* add option to view scene from any tour position, a generalization of a previous option that only allowed you to view the scene from keyframes
* turn on outline view when showing cfaces
* improve slice and vector slice menus
* add widget for setting number of slice file value digits
* implement option to draw or not draw geometry inside and outside of the FDS domain for terrain geometries

#### Fixes

* always keep hrrrpuv and temperature smoke cutoff widgets enabled
* make tour point distribution uniform
* fix to 360 rendering when rendered in a script
* fix to load slice render script command when generating 360 images
* save render resolution type to ini file
* fix crash caused by TICKS ini keyword - ([Smokeview issue 1210](https://github.com/firemodels/smv/issues/1210))
* fixes to geometry dialog box
* fixes to geometry terrain image display
* elevation coloring for terrain geometries
* fix crash when viewing an OBST terrain case
* fix problem when cases have embedded meshes
* corrections to geometry vector slice files
* fix geometry boundary file display
* fix problem with vector slice coloring
* fix when reloading slice files from the bound dialog box
* fix parsing of SHOWEXTREMEDATA .ini parameter - ([Smokeview issue 1173](https://github.com/firemodels/smv/issues/1173))
* fix crash when unloading geometry vector slice files

## Smokeview 6.7.17 - (build: [SMV6.7.17-0-g45b228fe9-release](https://github.com/firemodels/smv/releases/tag/SMV6.7.17)) June 2, 2021

#### Fixes

* correction to scene scaling on the Mac

## Smokeview 6.7.16 - (build: [SMV6.7.16-0-g485e0cd19-release](https://github.com/firemodels/smv/releases/tag/SMV6.7.16)) June 1, 2021

#### Enhancements

* add an option to display a bounding box around a device - ([Smokeview issue 1095](https://github.com/firemodels/smv/issues/1095))
* add a command line option, -make_movie, to open a movie generating dialog box
* add an option to draw geometry bounding boxes in place of geometry
* add option to time average device and hrrpuv data
* add 'p'shortcut for switching between device quantities (if PLOT3D or particles are not loaded)
* add default viewpoints for each side of the scene. Make the view from the top the default for terrain cases
* add 2D plots for for hrrpuv and device values. These plots may be shown by toggling the 'A' key
* add 2D histogram plots of particle, slice, boundary and PLOT3D values
* add degree symbol to Mac version of smokeview

#### Usability

* add 'n' keyboard shortcut for showing cface normal vectors
* add 'O' keyboard shortcut for toggling outline/shaded geometry view
* add option to specify number of grid location digits displayed
* show blockages when portions of boundary files disappear due to data chopping
* change fire 50% opacity depth to 3.0 m, fire temperature cutoff to 600 C
* don't show timebar when drawing bounding boxes when moving the scene
* draw scene outline and obst bounding box outline wwhen moving scene
* add option ('B' keyboard shortcut, -big command line option) to hide scene and data when moving scene - for big cases
* read and classify geometry files in parallel
* connect geometry colors to cface drawing
* add an option to open a case contained with a directory
* use cfaces geometry file when drawing geometry boundary files
* add option to force fixed point colorbar labels
* preserve time state when reloading all file types (if simulation is paused, it will remain pasued after a reload)
* refresh dialog boxes periocally on linux and osx versions to avoid visual artifacts
* improve and simplify data bounds dialog boxes
* improve computation of near and far clipping planes
* reduce time required to input terrain textures. display first terrain texture by default
* add a command line option to ignore slice files
* improve timebar layout
* add zoom widget to circular tour dialog box
* add -1x command line for the Mac smokeview to use the original scaling
* add widgest for controlling frame skipping when drawing 3D smoke
* allow one to create custom profiles by saving smokeview.ini to the .smokeview direcory in the user's home directtory
* add option to set the number of digits displayed in the colorbar

#### Fixes

* fix crash when invoking smokeview without arguments
* fix problem when using script command to load cell centered slice files
* fix to cell centered fed slice generation
* fix problem when using a script command to load cell centered slice files
* fix vector slice display when slices are on a mesh boundary - ([Smokeview issue 1141](https://github.com/firemodels/smv/issues/1141))
* fix to LOADFILES script command when loading particles
* correct truncation view for particle, boundary, slice and PLOT3D files
* fix memory allocation for fed isosurfaces
* fix memory leak when loading/unloading particle, slice, boundary, isosurface and PLOT3D files
* fix ALT d and ALT w shortcuts
* fix to I shortcut for toggling slice file visibility in blockages
* fix to 'H' keyboard shortcut for toggling slice and vecteor slice visibility
* fix to 'b' shortcut for toggline boundary file visibility
* correct geometry triangle location classification (interior, extieror to fds domain)
* fix to bounding box display when drawing cfaces
* compute domain bounds using mesh bounds AND geometry bounds in order to fix near/far clipping plane problem
* fix problem with setting geometry slice bounds
* fix cell centered slice bound computation
* fix near clipping plane computation to improve visualization when objects are close to the observer
* fix transparency for cface geometry display
* fix problem with SETVIEWPOINT script command
* fix bug in texture display on retangular geometric surfaces
* correction to min/max depth computation for geometry cases
* fixes to LOADSLICERENDER script command for geometry slices
* fix a problem with the LOADSLCF CELL_CENTERED script option

## Smokeview 6.7.15 - (build: [SMV6.7.15-0-g4fa68dd](https://github.com/firemodels/smv/releases/tag/SMV6.7.15)) August 10, 2020

The Mac/OSX version of Smokeview requires the XQuartz library which can be downloaded and installed at [www.xquartz.org](https://www.xquartz.org/).

#### Enhancements

* add LOADSLICERENDER keyword to load a slice file and render one time step at a time, for very large cases

#### Usability

* use p for switching particle view types, P for switching PLOT3D file types
* move colorbar dialog box from display to file/data
* add 'T' short cut for toggling time bar label besteen s and h:m:s
* improve display of colorbar labels, add dialog control for specifying the number of digits displayed
* add dialog widgets for controlling terrain visibility, line width, vetex size and offset
* smokeview source: remove 'T' shortcut for toggling texture coloring - now always use texture coloring for displaying slice and boundary files
* improve terrain surface visualization
* add a show/hide menu for terrain textures and geometry, check whether terrain texture images have any transparent pixels
* implement overlaying of partially transparent textures
* add option to specify color on the &GEOM line
* add support for averaging geomettry slice data - ([FDS issue 8117](https://github.com/firemodels/fds/issues/8117))

#### Fixes

* fix problem with duplicate slice menus - ([Smokeview issue 1004](https://github.com/firemodels/smv/issues/1004))
* fix problem with geometry boundary file loading
* fix problem with colorbar placement (was abutting againste the righ side of window)
* fix crash occurring when casename.smv file does not exist
* fix problem with terrain vector slice display
* fix problem with vector slice menu display - ([FDS issue 8362](https://github.com/firemodels/fds/issues/8362))
* fix problem with terrain slice menu generation
* fix probem with transparency in geometry case
* correct error computing geometry bounding box

## Smokeview 6.7.14 - (build: [SMV6.7.14-0-g568693b6a](https://github.com/firemodels/smv/releases/tag/SMV6.7.14)) March 5, 2020

#### Usability

* allow any mass exinction coefficient greater than 1 when viewing volume rendered smoke

#### Fixes

* fix test for 'soot density' slice files when viewing volume rendered smoke
* remove some test menu items only used for testing

## Smokeview 6.7.13 - (build: [SMV6.7.13-0-g2f2625934](https://github.com/firemodels/smv/releases/tag/SMV6.7.13)) February 28, 2020

#### Enhancements

* read in terrain elevations from files generated by FDS rather than computing them in smokeview. This results in faster start times
* add option to map slice data to colors using a power law - ((val-valmin)/(valmax-valmin))^b

#### Usability

* add dialog widgets for displaying terrain normals and grid
* add widget for specifying slice offset (no longer using parameter passed from fds)
* add keyboard shortcut, 'l' (lower case L) for reloading files
* add option to display fds input file title
* output slice file data in json format

#### Fixes

* fix spacing when using horizontal colorbars
* fix to zoom dialog box - ([FDS issue 8069](https://github.com/firemodels/fds/issues/8069))
* hide terrain slice when displaying terrain vectors
* fix multiple loading of slice files
* fix crash when reloading particles and slices
* use a %g formmat code to output more digits of precision and exponent range when outputting global particle bounds
* fix problem with slice colorbar labels when data is compressed

## Smokeview 6.7.12 - (build: [SMV6.7.12-0-g99500c7](https://github.com/firemodels/smv/releases/tag/SMV6.7.12)) December 19, 2019

#### Usability

* add short cuts '{' and '}' for loading the previous PLOT3D time and next PLOT3D time respectively - ([Smokeview issue 905](https://github.com/firemodels/smv/issues/905))
* add add option to output more boundary file, slice file, PLOT3D colorbar label decimals
* add ini parameter for tour avatar visibility

#### Fixes

* allow user to change slice bounds when in research mode
* add menu item to select whether boundary files are displayed on interior mesh interfaces (default do not display) - ([FDS issue 7836](https://github.com/firemodels/fds/issues/7836))
* fix problem with -skipframe command line argument
* fix problem with VIEW[X|Y|Z][MIN|MAX] smokeview script keywords
* fix problem with horizontal and vertical colorbar visibility ini keyword - ([Smokeview issue 895](https://github.com/firemodels/smv/issues/895))

## Smokeview 6.7.11 - (build: [SMV6.7.11-0-gf5596d9](https://github.com/firemodels/smv/releases/tag/SMV6.7.11)) November 15, 2019

#### Usability

* add option to set number of boundary and slice file colorbar decimal digits - ([Smokeview issue 795](https://github.com/firemodels/smv/issues/795))
* add option to set number of user tick label decimal digits - ([Smokeview issue 879](https://github.com/firemodels/smv/issues/879))
* add a warning message when the fed colorbar is used and the min/max bounds are different than 0/3 - ([FDS issue 7773](https://github.com/firemodels/fds/issues/7773))

#### Fixes

* corrections so that research mode occurs by default - ([Smokeview issue 888](https://github.com/firemodels/smv/issues/888))
* draw an 'X' through a circular vent when it is closed - to be consistent with other vent types - ([Smokeview issue 883](https://github.com/firemodels/smv/issues/883))
* normalize g vector before computing equivalent spherical coordinate - ([Smokeview issue 885](https://github.com/firemodels/smv/issues/885))

## Smokeview 6.7.10 - (build: [SMV6.7.10-0-g8f828ebe2](https://github.com/firemodels/smv/releases/tag/SMV6.7.10)) October 21, 2019

#### Usability

* implement script commands (VIEWXMIN, VIEWXMAX, VIEWYMIN, VIEWYMAX, VIEWZMIN, VIEWZMAX) for setting views towards 6 sides of a scene
* hide immersed geometry when hide all menu item is selected
* add dialog box entries for specifying geometry surf and geometry selection colors
* draw cut cell slices along with other slices.

#### Fixes

* correct script keyword for setting position and view direction, changed its name from POSVIEW to XYZVIEW
* fix save clip state to ini file correctly
* fix cfast target coloring - ([Smokeview issue 865](https://github.com/firemodels/smv/issues/865))
* cleanup: remove endian conversion option - we have no big endian computers and had no way to test this option

## Smokeview 6.7.9 - (build: [SMV6.7.9-0-gff5aa47a1](https://github.com/firemodels/smv/releases/tag/SMV6.7.9)) September 6, 2019

#### Enhancements

* add option to visualize zone fire target temperatures generated by cfast
* add option to visualize wall temperatures generated by cfast (a zone fire boundary file)

#### Usability

* make slice and zone temperature bounds consistent
* show grid menu even for cases without blockages

#### Fixes

* correct wind vector display
* when computing cfast vent velocity bounds skip over times when the vent is closed (has zero area) - ([CFAST issue 1172](https://github.com/firemodels/cfast/issues/1172))

## Smokeview 6.7.8 - (build: [SMV6.7.8-0-g606e86703](https://github.com/firemodels/smv/releases/tag/SMV6.7.8)) August 7, 2019

#### Usability

* improve unload particle menu layout
* display both zone temperature layers by default ([cfast issue 1288](https://github.com/firemodels/cfast/issues/1288))
* load particle files in parallel by default for cases with 64 for more meshes

#### Fixes

* fixes to evac _particle_ loading - ([FDS issue 7513](https://github.com/firemodels/fds/issues/7513))

## Smokeview 6.7.7 - (build: [SMV6.7.7-0-gd24929f5c](https://github.com/firemodels/smv/releases/tag/SMV6.7.7)) July 22, 2019

#### Usability

* add option to load particle files in parallel
* speed up particle loading by using bound data precomputed by fds and reducing the number of memory allocations used for particles
* improve display of fire/soot/co2, combine soot and co2 using respective opacities
* add option to increase fire opacity (as a multiple of soot opacity) when drawing smoke and fire
* add ALT X short cut for shrinking all dialogs
* add smokeview script keywords for rendering to html
* corrections and improvements to smoke/fire/co2 visualization
* add option to specify the initial position and speed for a circular tour - ([FDS issue 7306](https://github.com/firemodels/fds/issues/7306))
* add option to offset geometry

#### Fixes

* skip over malformed PL3D lines to prevent startup crashes - ([FDS issue 7454](https://github.com/firemodels/fds/issues/7454))
* fix problem with undefined variable when opening a boundary file - addresses smokeview issue 827 ([Smokeview issue 827](https://github.com/firemodels/smv/issues/827))
* keep the view of a clipped scene from being reset when the scene is moved - ([FDS issue 7315](https://github.com/firemodels/fds/issues/7315))
* correction to boundary file bound computation when structure and non-structured boundary files exist
* corrections to windrose computations
* corrections to windrose computations
* enbable tour controls when adding a new tour
* correction to array indices used to display cell centered slice files - ([FDS issue 7266](https://github.com/firemodels/fds/issues/7266))
* correct boundary file display when thin blockages occur on interior mesh boundaries - ([FDS issue 5680](https://github.com/firemodels/fds/issues/5680))
* speed up boundary geometry file drawing (don't compute normals)
* improve/simplify global_times array initialization (fixes problem with duplicate render frames)
* speed up blockage to terrain computation

## Smokeview 6.7.6 - (build: [SMV6.7.6-0-g0e04aaf](https://github.com/firemodels/smv/releases/tag/SMV6.7.6)) Mar 8, 2019

#### Usability

* only load soot if opacity is non-zero
* use spherical cooridinates to represent light direction (azimuth, elevation), correction to update light routine

#### Fixes

* fix evacuation file loading - ([FDS issue 7233](https://github.com/firemodels/fds/issues/7233))
* fix problem reloading particles
* fix problem with colorbar label scaling when the minimum value is close to but not equal to zero
* fix problem reading in RAMP keeyword - don't allocate memory when there arn't any ramps
* fix problem with particle coloring when smokeview objects are used - ([FDS issue 7169](https://github.com/firemodels/fds/issues/7169))

## Smokeview 6.7.5 - (build: [SMV6.7.5-0-g92555b8](https://github.com/firemodels/smv/releases/tag/SMV6.7.5)) Feb 12, 2019

#### Fixes

* corrections to osx entry of smokeview Makefile for osx builds so smokeview will run on mojave systems

## Smokeview 6.7.4 - (build: [SMV6.7.4-0-gedc2e76](https://github.com/firemodels/smv/releases/tag/SMV6.7.4)) Feb 4, 2019

#### Fixes

* decrease double click time so that the scene doesn't disappear unexpectedly

## Smokeview 6.7.3 - (build: [SMV6.7.3-0-gd96b4c6](https://github.com/firemodels/smv/releases/tag/SMV6.7.3)) Jan 31, 2019

#### Usability

* usability: remove some warning messages when files referenced in the .smv file do not exist

#### Fixes

* fix problem causing max smoke blending option to crash
* correct scene orientation problem when window header is double-clicked ([FDS issue 7100](https://github.com/firemodels/fds/issues/7100))
* correct geometry colors (texture mapping was being applied incorrectly)

## Smokeview 6.7.2 - (build: [SMV6.7.2-0-g27edf21](https://github.com/firemodels/smv/releases/tag/SMV6.7.2)) Dec 20, 2018

#### Enhancements

* color isosurface using a QUANTITY2 on the &ISOF line
* improve isosurface display by adjusting opacity according to surface orientation with respect to the observer (make surface more opaque when the surface is along the line of sight)
* add script command, POSVIEW, for specifying the position and azimuth and elevation view angles
* add dialog box entries for specifying the min and max time when displaying wind data as a windrose
* add script command to test rgb color values at a specified location

#### Usability

* load slice files with C (load times are quicker)
* speed up geometry boundary file loading by using C instead of Fortran for I/O
* change geometry/isosurface outline offset from 5 to 1
* add a widget for specifying the isosurface outline offset
* add widgets for controlling boundary file lighting/colors/normals
* speed up isosurface file loading
* add < and > keyboard shortcuts for increasing/descreaing vector point size
* move 'max blending' checkbox to top level of 3D smoke dialog box
* scale light colors in dialog box from 0 to 255 rather than 0.0 to 1.0
* show geometry triangles outside of the domain by default
* add dialog box for specitying lighting
* speed up vector slice file loading by only updating arrays when last vector slice is loaded
* remove 3D smokeview menus that load more than one 3D smoke type
* add button to make movie dialog box for outputting ffmpeg command used
* simplify output when loading slice files
* change default geometry view option to solid only
* speed up the loading of 3D smoke files
* improve the show/hide boundary menus for exterior walls
* output file size when loading particle files
* speed up particle file loading - ([Smokeview issue 655](https://github.com/firemodels/smv/issues/655))
* improve layout of boundary, isosurface and slice file display settings dialog boxes
* simplify 3D smoke dialog box

#### Fixes

* fix problem loading particles files when minimum load time > 0.0
* fix script recording so that file load when recording a script - ([Smokeview issue 765](https://github.com/firemodels/smv/issues/765))
* correct location of call of routine that outputs slice data
* correct implementation of PLOT3DPROPS script command
* turn off isosurface multi-threading when running a script
* corrections to isosurface norm computation
* scale vectors when computing cross product to prevent underflow
* fix problem with 'u' key (file reloading) when there are geometry slices
* add more precision to 360 renderig when mapping images to final image
* fix 3D smoke size file generation - ([FDS issue 6899](https://github.com/firemodels/fds/issues/6899))
* correct colorbar display when using research mode
* change outline view behavior so that outines are always visible - ([Smokeview issue 711](https://github.com/firemodels/smv/issues/711))
* change outline view behvior so that outines are always visible - ([Smokeview issue 711](https://github.com/firemodels/smv/issues/711))
* correct problem with boundary file display on exterior surfaces - ([Smokeview issue 708](https://github.com/firemodels/smv/issues/708))
* correct 360 rendering so colors are consistent
* fix visualization when only only fire is displayed
* use vent data provided by cfast (no longer use vent profile computed by smokeview)
* fix load all x/y/z slice option (was loading 3D slices)
* correction to 3D smoke loading for one mesh cases when scripts are used
* fix particle reloading when using research mode
* correction to geometry slice unloading
* fixes to geometry slice and geometry boundary bound computations for coloring data
* don't draw circular vents when drawing a boundary file - ([FDS issue 6632](https://github.com/firemodels/fds/issues/6621))
* correct show/hide dialog box for geometry slice and geometry boundary files - ([FDS issue 6596](https://github.com/firemodels/fds/issues/6621))
* fix geometry boundary surface drawing - ([FDS issue 6596](https://github.com/firemodels/fds/issues/6596))
* fix : draw slices consistently when loading slices individually vs loading all at once - ([FDS issue 6593](https://github.com/firemodels/fds/issues/6593))
* fix subscript error in specifying y coordinates - ([FDS issue 6589](https://github.com/firemodels/fds/issues/6589))
* fix problem with skipping frames when rendering with the render dialog box - ([FDS issue 6435](https://github.com/firemodels/fds/issues/6435))
* fix problem with rendering current frame using the render dialog box - ([FDS issue 6578](https://github.com/firemodels/fds/issues/6578))

## Smokeview 6.7.1 - (build: [SMV6.7.1-0-gde22a3a](https://github.com/firemodels/smv/releases/tag/SMV6.7.1)) June 22, 2018

#### Usability

* add horizontal and vertical colorbar entries to colobar type menu
* add mesh label to output when reading in 3D smoke files

## Smokeview 6.7.0 - (build: [SMV6.7.0-0-g4d6d68c](https://github.com/firemodels/smv/releases/tag/SMV6.7.0)) June 21, 2018

#### Usability

* add ':' shortcut for toggling timebar overlap region

#### Fixes

* corrections to geometry slice menus
* make input of terrain cases more efficient
* turn on option to display horizontal colorbar

## Smokeview 6.6.5 - (build: [SMV6.6.5-0-g008cf1d](https://github.com/firemodels/smv/releases/tag/SMV6.6.5)) June 19, 2018

#### Enhancements

* add option to overlap the timebar with the smokeview scene. This option is activated using the display dialog box.
* add option to display a horizontal colorbar. This option is activated by pressing the ',' key.
* add option to display user ticks inside the domain
* add an option to change the scene aperature by pressing the SHIFT key while moving the mouse up and down. The '.' key is used to lock left/right motion when moving the mouse so that only the aperture changes.

#### Usability

* shorten startup time required to for terrain cases
* improve layout of the render dialog box

#### Fixes

* fix problem reading particle files when a case is running (was not reading the entire file)
* fixes to the 360 rendering option
* output boundary data to a sparead sheet file when bounds are set - ([FDS issue 6446](https://github.com/firemodels/fds/issues/6446))
* fix problem with multi-slice show/hide menu
* fix 3D smokeview menu when selecting '-' in the 3D smoke menu - ([Smokeview issue 597](https://github.com/firemodels/smv/issues/597))

## Smokeview 6.6.4 - (build: [SMV6.6.4-0-g7331116](https://github.com/firemodels/smv/releases/tag/SMV6.6.4)) May 15, 2018

#### Usability

* improve 3D smoke dialog layout
* only show immersed geometry dialog box if there is immersed geometry
* obtain header info from .sf files (used to generate slice file menus) if not found in the .smv file (generated by an older version of fds)
* add option to draw a windrose using adjacent device data, add windrose start/skip parameters to the ini file
* switch order of slice and vector slice load menu items - ([Smokeview issue 568](https://github.com/firemodels/smv/issues/568))
* add options to show/hide geometry that is completely outside the domain and show/hide geometry that is partially or completely inside the domain
* add widget for specifying co2 opacity for use with 3D smoke
* usabilityi: add smoke3D menu item load all soot/hrrpuv/co2 or soot/temp/co2 3D smoke files
* add a dialog box for specifying boundary geometry file parameters
* improve geometry boundary menus
* output script errors (if any) at end, update script error image
* output error image file if viewpoint does not exist when running a script - ([Smokeview issue 536](https://github.com/firemodels/smv/issues/536))

#### Fixes

* fix problem with missing slice and vector slice file menu entries - ([Smokeview issue 572](https://github.com/firemodels/smv/issues/572))
* add missing fclose statements that were causing multiple files to be open
* tighten tolerance used to determine whether two time steps are the same
* fixes to geometry display when there are not any time frames (made a change to fds to not output a geometry time frame if the frame doesn't have any vertices or triangles)
* correction to cutcell geometry data loading
* add error checking to prevent subscript out of bound errors when outputting geometry slices
* update the scene and dialog box correctly when the ZAXISANGLES .ini parameter is read in ([Smokeview issue 552](https://github.com/firemodels/smv/issues/552))
* fix problem with RENDERALL script command - ([FDS issue 6172](https://github.com/firemodels/fds/issues/6172))
* fix thouse5 smokeview script to use new soot labels in .smv file
* corrections to dialog box for specifying scene orientation - ([Smokeview issue 552](https://github.com/firemodels/smv/issues/552))
* fix typo in direction vector labels a4c45c1 smv vv: test smokebot
* fix problem with slice menus for U-VEL, V-VEL and W-VEL quantities - ([Smokeview issue 544](https://github.com/firemodels/smv/issues/544))
* bug fixes and code cleanup for immersed boundary/slice dialog box
* corrections to clipping portion of merge/rendering routine
* correct logic in routine that checks for file existence

## Smokeview 6.6.3 - (build: [SMV6.6.3-0-gc63bf29](https://github.com/firemodels/smv/releases/tag/SMV6.6.3)) February 23, 2018

#### Usability

* no longer use file modification times to determine if the boundary and slice info files (now named chid.binfo and chic.sinfo respectively) are out of date. FDS will now overwrite these cache files when it runs a case so that Smokeview will automatically recreate them when it first runs a case. ([FDS issue 5969](https://github.com/firemodels/fds/issues/5969))

#### Fixes

* fix problem with showing and hiding of blockages - ([Smokeview issue 528](https://github.com/firemodels/smv/issues/528))
* corrections to render image option when generating images that are a multiple of the scene image. Improve the layout of the render image dialog box.

## Smokeview 6.6.2 - (build: [SMV6.6.2-1-g97e0403](https://github.com/firemodels/smv/releases/tag/SMV6.6.2)) February 7, 2018

#### Usability

* add the gravity vector visibility to state .ini file
* add option to automatically flip colorbar (or not) for slice visibility files - ([Smokeview issue 520](https://github.com/firemodels/smv/issues/520))
* add Load All menu entries to Slice and Vector slice menus - ([Smokeview issue 502](https://github.com/firemodels/smv/issues/502))
* add dialog widgets for specifying vent and slice file display offsets
* add a dialog widget for specifying the time offset - ([FDS issue 5841](https://github.com/firemodels/fds/issues/5841))
* add option to remove duplicate boundary slices - ([Smokeview issue 486](https://github.com/firemodels/smv/issues/486))
* show slices in solid and gas by default when 3D heat transfer is active - ([FDS issue 5782](https://github.com/firemodels/fds/issues/5782))
* swap shortcut keys u and U for doing a full or incremental load (u now does a full reload)

#### Fixes

* corrections to logic coloring data when reloading boundary files - ([FDS issue 5932](https://github.com/firemodels/fds/issues/5932))
* fix menu initialization logic for when there are missing slice files - ([Smokeview issue 519](https://github.com/firemodels/smv/issues/519))
* fix problem that occurs when the smokeview window is shrunk to a zero width or height
* fix cell centered slice and vector slice display for 3D slice files - ([Smokeview issue 513](https://github.com/firemodels/smv/issues/513))
* fix ALT d short cut for opening the display dialog box - ([FDS issue 5945](https://github.com/firemodels/fds/issues/5945))
* improve display of multiple slice files (remove visual artifacts by improve slice file sorting) - ([Smokeview issue 511](https://github.com/firemodels/smv/issues/513))
* prevent a division by zero when computing the scene's aspect ratio
* update slice file bounds when changing whether the slice file is visible within a solid or not - ([Smokeview issue 488](https://github.com/firemodels/smv/issues/488))
* turn off smoke culling on the mac, was causing crashes

## Smokeview 6.6.1 - (build: [SMV6.6.1-2-gcee0e5d](https://github.com/firemodels/smv/releases/tag/SMV6.6.1)) November 29, 2017

#### Enhancemments

* add an option for loading slice, boundary and 3D smoke files incrementally (only those time steps that are new since the last time a load has occurred)
* add option to edit colorbar by selecting and moving nodes in colorbar path
* add MOV (quicktime) to possible movie file types

#### Usability

* add option to reverse tour path
* add option for specifying immersed geometry line width
* improve layout of touring dialog box, add Button for copying an existing tour, eliminate relative view direction widgets
* implement DEL key when editing text a dialog box
* add quicktime compatibility option to all platforms (not just on the Mac), if quicktime compatibility is set then only allow creation of mp4 files (only ones supported by quicktime)

#### Fixes

* fix problem with defining scratch directory - ([FDS issue 5736](https://github.com/firemodels/fds/issues/5736))
* fix problem causing memory overrun
* fix problem with toggling CAD mode with 'q' key - ([Smokeview issue 472](https://github.com/firemodels/smv/issues/472))
* fix scene rotation when using scaling - addresses FDS issue 5681 ([FDS issue 5681](https://github.com/firemodels/fds/issues/5681))
* correct offset distances used to display of boundary file - ([FDS issue 5679](https://github.com/firemodels/fds/issues/5679))
* fix problem when number of isosurfaces is less than the number of meshes
* prevent divsion by 0 when leveling scene with '~' key

## Smokeview 6.6.0 - (build: [SMV6.6.0-7-g28a3D96](https://github.com/firemodels/smv/releases/tag/SMV6.6.0)) October 31, 2017

#### Enhancemments

* add a colorbar named 'fire 3' for representing more realistic fire colors
* add option to distribute colorbar nodes uniformly
* enhancment: add a utility named env2mod for creating environment modules from Linux or OSX bash scripts

#### Usability

* add option to display all 3D slice files for visualizing fire and smoke
* hide hrrpuv cutoff label by default
* add Settings menu items that point to various dialog boxes
* hide hrrpuv cutoff label by default
* add option to lock volume rendering smoke visuliazation when moving scene
* place Mesh Load/Unload and Show/Hide menu items into separate sub-menus to make visualization of large cases easier
* add a dialog box for specifying time and frame number for loading volume rendered smoke/fire
* prevent frame location from resetting when making frame location visible
* make fire transparency widget available for all fire types - ([Smokeview issue 424](https://github.com/firemodels/smv/issues/424))
* add a colorbar named cool for visualizing fire

#### Fixes

* fix timebar drag when a title safe area is added to the screen - ([FDS issue 5613](https://github.com/firemodels/fds/issues/5613))
* fix help display for antialias shortcut - ([FDS issue 5585](https://github.com/firemodels/fds/issues/5585))
* corrections to 3D smoke file compression in smokezip and display in smokeview
* correction to timebar drag region when a title safe area is selected ([FDS issue 5613](https://github.com/firemodels/fds/issues/5613))
* add error checking when drawing boundary files - ([FDS issue 5497](https://github.com/firemodels/fds/issues/5497))
* corrections to vol render initialization
* correct rounding computation for tick label display when numbers are negative - ([FDS issue 5532](https://github.com/firemodels/fds/issues/5532))
* corrections to rendering code
* correct RENDERDOUBLEONCE script keyword so that it outputs to the directory specified by the RENDERDIR script keyword - ([FDS issue 4441](https://github.com/firemodels/fds/issues/4441))

## Smokeview 6.5.5 - (build: [SMV6.5.5-2-gf88f65e](https://github.com/firemodels/smv/releases/tag/SMV6.5.5)) September 15, 2017

* enhancement: add option to display device id - ([SMV issue 384](https://github.com/firemodels/smv/issues/384))
* usability: add compiler version to About menu item and -v output
* usability: increase volume rendered fire setting to 50
* fix: fix smoke color - ([FDS issue 5430](https://github.com/firemodels/fds/issues/5430))
* fix: corrections to render file generation - ([FDS issue 5371](https://github.com/firemodels/fds/issues/5371))
* fix: check for NULL pointers when creating a blockage blanking array texture map
* fix: fix problem defining load menus for volume rendered smoke files

## Smokeview 6.5.4 - (build: [SMV6.5.4-4-g4e1f876](https://github.com/firemodels/smv/releases/tag/SMV6.5.4) ) August 10, 2017

* enhancement: add option to visualize both zone temperature layers
* enhancement: add option to rotate scene about the center of active clipping planes - ([FDS issue 5256](https://github.com/firemodels/fds/issues/5256))
* enhancement: draw ceiling/floor vent as circle or square according to how it was defined in CEdit
* usability: create a directory named .smokeview in user's home directory for containing temporary files
* usability: color cell centered slice file vectors black (foreground color) - ([FDS issue 5248](https://github.com/firemodels/fds/issues/5248))
* fix: fix '90 deg' rotate button in motion dialog box
* fix: fix to slice averaging option, ignore 'Stop Rendering' button if rendering is not occurring - ([FDS issue 5283](https://github.com/firemodels/fds/issues/5283))

## Smokeview 6.5.3 - (build: [SMV6.5.3-3-g4322120](https://github.com/firemodels/smv/releases/tag/SMV6.5.3) ) July 5, 2017

* enhancement: implement option to draw slice and vector slices only in blockages - ([Smokeview issue 309](https://github.com/firemodels/smv/issues/309))
* usability: add script command to output smokesensor values
* fix: correct colorbar display when toggling between fed and non-fed slices - ([FDS issue 5160](https://github.com/firemodels/fds/issues/5160))
* fix: do not hide immersed objects when displaying immersed geometry slices
* fix: fix option to display polygon edges for immersed objects

## Smokeview 6.5.2 - (build: [SMV6.5.2-2-g74a51a6](https://github.com/firemodels/smv/releases/tag/SMV6.5.2) ) June 20, 2017

* fix: correction to smokeview startup when no .smv file is specified on the command line - ([Smokeview issue 306](https://github.com/firemodels/smv/issues/306))

## Smokeview 6.5.1 - (build: [SMV6.5.1-1-gd2ffb69](https://github.com/firemodels/smv/releases/tag/SMV6.5.1) ) June 8, 2017

* usability: add option generate md5/sha1/sha256 hashes
* fix: remove albedo from 3D smoke display
* fix: add test to prevent underflow when computing a histogram
* fix: fix multi-mesh boundary file display - ([FDS issue 5066](https://github.com/firemodels/fds/issues/5066))
* fix: fix visibility of slices in blockages (default not visible), add 'I' shortcut for toggling this visibility - ([FDS issue 5091](https://github.com/firemodels/fds/issues/5066))

## Smokeview 6.5.0 - (build: [SMV6.5.0-2-ge1a3217](https://github.com/firemodels/smv/releases/tag/SMV6.5.0) ) May 4, 2017

* enhancement: speed up smokeview startup time (especially for large cases) by reading file names found in the .smv file into a list and searching this list (via a binary search) to determine if case files are present. The startup time for some cases has shortened from 3 minutes to 3 seconds.
* enhancement: speed up smokeview startup time by using slice file parameters found in the .smv file rather than .sf files
* enhancement: add option to generate quicktime compatible movies on the mac
* enhancement: add option to show cutcell polygons (do not draw interior triangle lines)
* enhancement: add option to set foreground and background colors
* enhancement: add option to visualize velocities as a wind rose at device locations
* enhancement: preliminary option to add lighting to smoke visualization
* enhancement: add option to draw a beam detector as a line between two points
* enhancement: add command line options to read .smv file using file I/O or memory buffers (to speed up start times for large cases)
* usability: add GLSL (GL shading language) version info to .ini file
* usability: use d and f key for ALT and CTRL for systems (Mac running Sierra) that do not support the ALT and CTRL key when using the mouse to control scene motion
* usability: output timings for reading and processing .smv file
* usability: add dialog box controlling windrose view properties
* fix: fix problems with _Load All_ slice menu item - ([FDS issue 5039](https://github.com/firemodels/fds/issues/5039))
* fix: fix problems with slice averaging when multiple slice files are loaded - ([FDS issue 5039](https://github.com/firemodels/fds/issues/5039))
* fix: make sure immersed boundary/slice file has data before trying to read it
* fix: identify beam detector devices in .smv file correctlycorrect detection of beam detector in .smv file
* fix: fix problem with opening/closing vents that reside on mesh boundaries - ([Smokeview issue 250](https://github.com/firemodels/smv/issues/250))
* fix: fix problem with slice and multi-slice menus when duplicate &SLCF entries are present in the fds niput file - ([Smokeview issue 231](https://github.com/firemodels/smv/issues/231))
* fix: correct placement of 3D cpu volume rendered smoke (was off by a grid cell)
* fix: fix display of obscuration values and activation state for beam detectors - ([FDS issue 4732](https://github.com/firemodels/fds/issues/4732))
* fix: change the way colorbar memory is allocated - ([Smokeview issue 211](https://github.com/firemodels/smv/issues/207))
* fix: fix problem with boundary file display when blockages are flush with internal mesh boundaries - ([Issue 4668](https://github.com/firemodels/fds/issues/4668))
* fix: improve display of cfast hvac vents - ([Smokeview issue 207](https://github.com/firemodels/smv/issues/207))
* fix: offset boundary file surface to prevent interference with blockage drawing
* fix: correct web urls in help menu

## Smokeview 6.4.4 - (build: [SMV6.4.4-46-g1a60197](https://github.com/firemodels/smv/releases/tag/SMV6.4.4) ) January 18, 2017

* usability: when loading slice files output time along with position of max and min data values - ([Smokeview issue 187](https://github.com/firemodels/smv/issues/187))
* usability: add -setup command line option to only show case geometry
* usability: correct help web urls
* fix: add some division by zero checks to tour path computations
* fix: fix problem computing bounds/histogram when loading particles
* fix: fix display of PLOT3D planes when viewed using a smokeview script - ([Smokeview issue 196](https://github.com/firemodels/smv/issues/196))
* fix: fix evacuation bound computation and display - ([Smokeview issue 165](https://github.com/firemodels/smv/issues/165))

## Smokeview 6.4.3 - (build: [SMV6.4.3-4-g509e389](https://github.com/firemodels/smv/releases/tag/SMV6.4.3) ) December 23, 2016

* enhancement: add option to display histogram of slice file data (press h key)
* usability: improve efficiency when loading particles
* usability: sort viewpoints in viewpoint menu and viewpoint dialog box
* usability: make title display more flexible
* fix: fix crash occuring when adding GCOLORBAR entry to smokeview.ini file - ([Smokeview issue 169](https://github.com/firemodels/smv/issues/169))
* internal: add some debug checking to UpdateTimes routine

## Smokeview 6.4.2 - (build: [SMV6.4.2-1-gf85fd7a](https://github.com/firemodels/smv/releases/tag/SMV6.4.2) ) November 4, 2016

* usability: apply smoke albedo to colormap when determining smoke color
* fix: correct 3D smoke color and transparency when using cpu

## Smokeview 6.4.1 - (build: [SMV6.4.1-0-g94bf4b5](https://github.com/firemodels/smv/releases/tag/SMV6.4.1)) October 14, 2016

* usability: allow timebar and time label to be shown independently
* usability: draw a sphere on the corner of a zone fire modeling HVAC vents
* usability: draw an x through closed zone fire modeling vents - ([Cfast issue 600](https://github.com/firemodels/cfast/issues/600))
* usability: when reloading data files, reload 3D smoke/fire files that where attempted previously
* fix: correct filename when using the script keyword RENDERDOUBLEONCE

## Smokeview 6.4.0 - (build: [SMV6.4.0-3-gd464c96](https://github.com/firemodels/smv/releases/tag/SMV6.4.0)) October 7, 2016

* usability: add option to set transparency level of an immersed geometry object
* usability: add option to display velocity vectors as black
* usability: add option to not load 3D smoke/hrrpuv files when values are below a specified value
* usability: extend domain beyond min and max terrain elevation values in dem2fds
* usability: remove close box from main window on windows and linux platforms
* usability: add a methanol color bar
* usability: display fire color on hrrpuv cutoff label for all fire types
* usability: add option to render scene in all directions (360 deg mode)
* usability: add option to show/hide rooms (for cfast)
* fix: fix display of fire/smoke color dialog box
* fix: fix problem with setting time in a smokeview script when the time is the final time in a simulation - ([Issue 4385](https://github.com/firemodels/fds/issues/4385))

## Smokeview 6.3.12 - (build: Git-r20-1-gbcd83cd) August 23, 2016

* fix: fix problem drawing 3D slice files (caused by subscript out of bounds error)

## Smokeview 6.3.11 - (build: Git-r18-0-gfcbaa9f) August 22, 2016

* usability: render left/right stereo images to one file
* fix: fix problem when loading boundary files
* fix: fix problem with viewpoints when loading multiple .ini files
* fix: check if various file types are loaded when toggling research mode - ([Issue 4082](https://github.com/firemodels/fds/issues/4082))

## Smokeview 6.3.10 - (build: Git-r17-0-ge9161a8) July 13, 2016

* usability: improve resolution of generated movies, add parameter to movie generation dialog box for specifying bitrate used to display a movie
* usability: add research mode for boundary, particle and PLOT3D files - ([Issue 4082](https://github.com/firemodels/fds/issues/4082))
* fix: fix problem with window closing when exiting smokeview ([Issue 4084](https://github.com/firemodels/fds/issues/4084))

## Smokeview 6.3.9 - (build: Git-r15-g9ea0a92) July 5, 2016

* fix: fix problem classifying geometry

## Smokeview 6.3.8 - (build: Git-r13-gec73537) June 22, 2016

* fix: correct display of slices and other file types. The first frame was displayed twice and subsequent frames were displayed one time step off - ([Issue 3958](https://github.com/firemodels/fds/issues/3958))

## Smokeview 6.3.7 - (build: Git-r11-0-g8be864b) June 13, 2016

* usability: add option to compute slice bounds using data within blockages
* usability: add configuration parameter, SHOWHRRLABEL, for the hrr label
* usability: add dialog checking geometry
* usability: add dialog box widgets for controlling terrain visibliity
* usablity: compute particle histogram files in order to improve the computation of particle bounds
* fix: change smoke colormap size to 256 (all that will fit in smoke vis variable) to correct smoke->color mapping - ([Issue 3882](https://github.com/firemodels/fds/issues/3882))
* fix: changes to remove compiler warnings
* fix: add missing call to disable lighting in geometry drawing routines
* fix: corrections to isosurface surface normal vector computation
* fix: corrections to particle bound and color mapping code for multiple mesh cases (_i.e._ more than one particle file) - ([Issue 3767](https://github.com/firemodels/fds/issues/3767))
* internal: code cleanup - fix some lint warnings
* internal: code cleanup - use undprecated version of unlink routine
* internal: changes to smokeview and smokezip build scripts and makefiles to allow builds with Visual Studio 2015
* internal: update makefiles and scripts to use PNG 1.6.21, JPEG 9b and ZLIB 1.2.8
* internal: add 1d texture for visualizing terrain elevations
* internal: code cleanup - remove partpointstep/partpointskip variables, not used with particle file format
* internal: code cleanup - simplify particle routines by removing code used to implement pre FDS 5 particle file format
* internal: add option to readpart routine to set or defer setting colors/bounds (for use with multi-mesh cases)

## Smokeview 6.3.6 - (build: Git-r9-1-ga93247d) April 5, 2016

* usability: improve geometry display
* fix: fix bug regarding duplicate slices introduced in hashtag: 93920aa9fb

## Smokeview 6.3.5 - (build: Git-r8-4-gc5fd9ae) March 1, 2016

* enhancement: show obstruction back sides when clipping the scene - ([Issue 3580](https://github.com/firemodels/fds/issues/3580))
* fix: fix vector slice reload problem
* fix: fix problem with setting/saving PLOT3D view planes
* fix: fix PLOT3D load problem (check for NULL pointers when displaying PLOT3D files)
* fix: fix parsing of the .ini parameter P3VIEW (used to control PLOT3D visibility characteristics)

## Smokeview 6.3.4 - (build: Git-r7-0-g5c664c0) Feb 17, 2016

* enhancement: add velocity profile visualization for FDS generated device data
* enhancement: add option to show/hide cutcell faces when displaying geometry slice files
* usability: speed up multiple slice file loading by deferring bound computation and color setting until all slices are loaded
* usability: improve visualization of large cases by speeding up data structure initialization
* usability: add dialog box widgets for selecting which slices to display when they coincide
* fix: check for NULL pointers when -noblank option is invoked - ([Issue 3444](https://github.com/firemodels/fds/issues/3444))
* fixes: implement fixes identified in pull request 3439
* code cleanup: improve menu routine readability

## Smokeview 6.3.3 - (build: Git-r6-0-g9379bf1) January 5, 2016

* enhancement to display geometric slices using solid, outline and/or points. Also, add option to view boundary geometry slices inside and/or outside of solids (using tags added in FDS)
* enhancement: visualize hvac and vertical cfast vent flow
* usability: add menu options for showing/hiding zone firemodel vent flow
* fix: remove path length restriction when determining smokeview directory location
* fix: fixes to geometry slice/isosurface surface code
* fix: fix problem with trimzeros routine
* fix: fix problem with isosurface display
* fix: fix display of geometric slice files when geometry is also present
* fix: fix mapping of hrrpuv to color for 3D smoke/fire
* fix: fix: correct definition of STRUCTSTAT
* fix: fix logic for determining which wall a zone fire modeling vent is on and fix flow direction for a vent on the bottom wall

## Smokeview 6.3.2 - (build: Git-r3-1-g22e7f5a) November 8, 2015

usability: output FDS version and githash used to run the case that is visualized

## Smokeview 6.3.1 - (build: Git-r2-2-gc6a4a6d) November 1, 2015

* usability: add back smooth normal option - ([Issue 2994](https://github.com/firemodels/fds/issues/2994))
* usability: add option to hide object type and unit when displaying object values
* usability: add LOADSLICEM and LOADBOUNDARYM script keywords for loading a slice and boundary file respectively for a specified mesh
* usability: add option to LOADSLICE script keyword to load 3D slice files (by specifying direction 0)
* usability: for LOADSLICE script command interpret x, y, z (in addition to 1, 2, 3) as slice directions
* fix: fix problems with scene rotation when case has a gravity vector - ([Issue 3001](https://github.com/firemodels/fds/issues/3001))
* fix: fix problem with LOADSLICEM script command ( force 3D slices loaded to be for entire mesh)
* fix: corrections to FED bound computation
* fix: make correction to file copy routine
* fix: correction to code that implements the LOADVSLICE and LOADSLICE script keywords
* fix: fix problem with parsing LOADISO script keyword

## Smokeview 6.3.0 - (build: Git-r1-12-gf7f4148) October 1, 2015

* usability: improve 3D smoke dialog box - make it easier to specify fire and smoke color
* usability: add keyboard shortcut, ';', to flip colorbar
* fix: fix problem with loading compressed boundary files
* fix: fix problem with device/object dialog box displays - ([Issue 2777](https://github.com/firemodels/fds/issues/2777))
* fix: update web page urls to use github instead of google code

## Smokeview 6.2.5 - (build: Git-423-g1c6bd04) August 10, 2015

* enhancement: improve zone fire modeling vent flow display
* enhancement: add option to display a tick line with a label
* usability: add button for generating images in the movie dialog box
* fix: fix bug in device initialization
* fix: fix problems with label ticks

## Smokeview 6.2.4 - (build: gee24231) July 2, 2015

* enhancement: implement the script keyword ISORENDERALL for rendering all frames of an isosurface file one frame at a time
* enhancement: improve isosurface visualization by averaging isosurface normal vectors at mesh boundaries
* enhancement: allow geometry to be colored using shades of gray and data can be colored with a regular (non b/w) colorbar, cleanup up the coloring menu and dialog box - ([Issue 2386](https://github.com/firemodels/fds/issues/2386))
* usability: add texture lighting, multiple lights, add ini parameters (Richard O'Konski)
* usability: improve the isosurface color setting dialog box
* usability: add widget for setting isosurface colors using names instead of color coordinates
* usability: allocate memory used for isosurfaces more efficiently (allocate triangles for all points in a time step with one allocation rather than one allocation per point)
* usability: add widgets to set isosurface transparency for each isosurface level independently (just like colors)
* usability: improve isosurface file loading efficiency for large cases
* usabliity: increase permitted frame skip to 1000
* fix: fix problem with windows build of wind2fds
* fix: fix problems with skipping frames when rendering in a script - ([Issue 2416](https://github.com/firemodels/fds/issues/2416))
* fix: correct logic for offsetting slice files above terrain - ([Issue 2377](https://github.com/firemodels/fds/issues/2377))
* fix: trap a division by zero that occurs when there are no meshes such as in a cfast case - ([Issue 2413](https://github.com/firemodels/fds/issues/2413))
* fix: fix problem when loading volume rendered smoke at arbitrary time steps (ie in single frame mode)
* fix: fix memory overwrite bug in isosurface color setting code
* fix: fix isosurface colors so that they turn to shades of gray when the black/white data option is selected
* fix: fix 'o' keyboard shortcut so that it toggles outline mode properly - ([Issue 2381](https://github.com/firemodels/fds/issues/2381))

## Smokeview 6.2.3 (build 22541) - April 28, 2015

* usability: display show grid menu item for all case types (cases without blockages also)
* fix: fix problems with terrain slice display for cases where terrain (and/or zbar0) does not start at 0.0 - (Issue 2419)
* fix: fix FDS crashes that can occur when Smokeview reads files being written to at the same time by FDS. Fixed by using the /fpscomp:general command line option to build Smokeview (rather than using the non-standard SHARED parameter on the OPEN statement) - (Issue 2415)
* fix: fix debug display of memory block and block size info
* fix: fix memory leaks in isosurface loading/unloading routines which were causing problems with isosurface display
* fix: fix problem with shortcut Q used to toggle slice visibility
* fix: fix display scaling portion of object dialog box - (Issue 2384)
* fix: fix problem with slice menu entries for slices at boundaries - (Issue 2406)

## Smokeview 6.2.2 (build 22325) - April 10, 2015

* enhancement: add option to visualize cfast generated vent flow
* usability: improve menu layout for zone fire modeling display
* fix: fix problems with zone fire modeling data display

## Smokeview 6.2.1 (build 22209) - April 3, 2015

* enhancement: add an option to generate a movie from rendered images if the program [ffmpeg](https://www.ffmpeg.org) is present in the users path
* enhancement: add an option to to play a Smokeview generated movie if the program [ffplay](https://www.ffmpeg.org) is present in the users path.
* usability: allow increased resolution rendering for stopped time dependent scenes
* usability: improve the layout of dialogs and menus
* usability: when opening a dialog box panel, close other related panels to keep the dialog box height as small as possible
* usability: add a script keyword for making a movie
* usability: add keyboard shortcuts, j/ALT j for increasing/decreasing the size of a smokeview object - (Issue 2384)
* usability: improve tetrahedron/box visualization (smooth lines with anti-aliasing, correct tetrahedron surface normals, add options to tetrahedron/box dialog box for changing line/point size and removing labels)
* usability: add option to visualize the grid used for cfast cases - (Issue 2376)
* fix: fix problem when rendering high resolution images
* fix: fix problem with setting defined viewpoints at startup
* fix: in smokediff, fix problem with variable initialization when cases compared do not have PLOT3D, slice and/or boundary files - (Issue 2370)

## Smokeview 6.1.14 (build 21718) - Februrary 11, 2015

* enhancement: add option to reset rotation angles to gravity vector, GVEC - (Issue 2343)
* usability: speed up loading up 3D smoke and hrrpuv files - (Issue 2352)
* usability: add size info when outputting memory allocation failure messages
* usability: clip fires (from cfast) that extend outside of a compartment - (Issue 2340)
* usability: show or hide cad surfaces based upon time specified in .ge1 file - (Issue 2335)
* usability: add option to view cad surfaces as opaque - (Issue 2332)
* usability: add option to background utility to prevent jobs from running if memory usage is above a specified level
* usability: add error message when attempting to render volume smoke data (from a script) when there is no data to render - (Issue 2323)
* fix: fix crash that occurs when 3D slice files are scrolled to the end of the time bar
* fix: turn off extreme data display option and contract colorbar indices (range from 2 to 253 instead of 0 to 255) if smokeview is using OpenGL 1.x - (Issue 2336)
* fix: fix problem with the display of "thick" blockages - (Issue 2342)

## Smokeview 6.1.13 (build 21323) - January 8, 2015

* usability: open structured geometry dialog panel by default - (Issue 2321)
* usability: add option to display both sides of boundary files occuring on external surfaces - (Issue 2305)
* usability: add option to output orientation vector (as defined in an FDS input file) for a smokeview object
* fix: fix problem setting or un-setting transparency when slice files are not present, fix problem with setting slice bounds when a slice file is not present - (Issue 2304)
* fix problem with particle bound computation - (Issue 2278)
* fix: check for when SETTIME parameters are out of bounds

## Smokeview 6.1.12 (build 20604) - October 1, 2014

* enhancement: add option to clip data but not geometry - (Issue 2222)
* enhancement: add option to draw arrows representing flow velocity at device locations, add dialog widgets for controlling these flow arrow dimensions - (Issue 2221)
* enhancement: add dialog widget for setting vector skip ('a' keyboard shortcut) - (Issue 2220)
* usability: add scale factor to bounds when drawing arbitrarily oriented slice and vector slices - (Issue 2235)
* usability: allow user to change units when displaying device values - (Issue 2221)
* usability: round instead of truncate time when setting time with settimeval script command - (Issue 2232)
* usability: add warning for duplicate device labels
* usability: add -w option to smokediff to ignore missing files
* usability: allow device vectors to clamp to a plane
* fix: fix problem with scale factors used to color general oriented slices and vector slices - (Issue 2262)

## Smokeview 6.1.11 (build 19905) - July 13, 2014

* fix: fix problem with time display sychronization

## Smokeview 6.1.10 (build 19418) - May 28, 2014

* fix: fix problem with smoke opacity computation at thin face blockages

## Smokeview 6.1.9 (build 19353) - May 22, 2014

* enhancement - add option to display slice vectors and contours simultaneously - (Issue 2148)
* enhancement: add option to render volume rendered smoke one frame at a time
* enhancement: add an option to rotate the scene about a user specified point - (Issue 2114)
* enhancement: add a dialog for specifying zone fire temperature bounds - (Issue 2106)
* usability - reset idle timer (on windows) when rendering images to prevent screen saver from activating
* usability - improve volume render code for generating images one frame at a time
* fix: fix problem with vent display - (Issue 2162)
* fix: fix the option for setting the initial viewpoint when Smokeview starts up - (Issue 2140)

## Smokeview 6.1.8 (build 18560) - March 5, 2014

* enhancement: add command line options -convert_ini and -update_ini to update the specified .ini files to the format of the current smokeview release
* usability: add option to update boundary colors without reloading data - (Issue 2101)
* fix: fix problem parsing COLORBARFLIP .ini keyword
* fix: fix a problem that arises when blockages are different in two cases being differenced by smokediff

## Smokeview 6.1.7 (build 18507) - February 27, 2014

* usability: improve rendering of left/right stereo images when run from a script
* fix: fix problem with vertical offsets when displaying terrain slice files - (Issue 2095)
* fix: fix cell centered slice drawing through blockages - (Issue 2090)
* fix: fix problem with object coloring - (Issue 2081)
* fix: fix problem with color scaling

## Smokeview 6.1.6 (build 17981) - January 13, 2014

* usability: add -time command line option to display smokeview build time in title
* fix: fix problem with isosurface display for isosurfaces colored by a variable

## Smokeview 6.1.5 (build 17492) - November 22, 2013

* enhancement: draw vectors on general oriented slices
* usability: save fire colormap state in .ini file - (Issue 2020)
* fix: correct call to qsort when drawing volume rendered smoke/fire (Issue 2029)
* fix: fix problem with rendering a general slice from a script
* fix: fix label visibility - (Issue 2019)

## Smokeview 6.1.4 (build 17174) - October 24, 2013

* fix: allow general oriented 3D slice files to be displayed in regions smaller than a mesh - (Issue 2007)

## Smokeview 6.1.3 (build 17029) - September 27, 2013

* usability: make 3D smoke names (SOOT MASS FRACTION) consistent in Load/Unload menus - (Issue 1984)
* usability: add keyboard short cuts, ALT o and O. The keyboard short cut ALT o toggles between various blockage view states (as defined in input file, in input file + outline, solid, outline, hidden). The keyboard shortcut, 'O', toggles between outline and normal blockage views. - (Issue 1978)
* fix: fix problem rendering images when in stereo left/right mode
* fix: remove "close" button from Smokeview dialog boxes for Windows and Linux builds. The close button if pressed resulted in Smokeview shutting down. (Issue 1997)

## Smokeview 6.1.2 (build 16567) - August 13, 2013

* enhancement - add the command line option, -fed, to pre-compute FED slice files
* fix - fix display of circular vents - (Issue 1977)
* fix - fix parsing of the script keyword LOADISO
* fix - fix problems (in smokezip) with generating isosurfaces from particles (using the -part2iso command line option) - (Issue 1972)

## Smokeview 6.1.1 (build 16414) - July 29, 2013

* fix: fix crash occuring when changing vector length with the 'a' key (crash occurred when case did not have a PLOT3D or vector slice file) - (Issue 1967)
* fix: always show "Distance" in Units menu so that tick label units may be changed - (Issue 1962)

## Smokeview 6.1.0 (build 16348) - July 25, 2013

* enhancement: add capability to move tour keyframes using the mouse
* enhancement: add script commands for specifying various touring parameters allowing one to display a tour using a script
* enhancement: add chopping to the particle dialog box so that one may hide particles below and/or above specified values - (Issue 1905)
* usability: make tour lknot selection region larger to allow for easier editing
* usability: add script commands for specifying general slice orientations
* usability: add keyboard shortcuts, 'a' and 'd', for adding and deleting key frames
* usability: make keyboard shortcut, 'a', and dialog box method for adjusting vector length consistent - (Issue 1925)
* usability: hide colorbar when displaying the wall index boundary file
* usability: add option to draw circular vents as implemented within FDS - (Issue 1884)
* usability: offset slice to make visible when drawing slice with terrain
* fix: fix problems with Tour, PLOT3D and Slice dialog display - (Issue 1965)
* fix: fix keyboard shortcut, 'a', for changing PLOT3D vector length - (Issue 1963)
* fix: use Units menu setting (m or ft) when outputting user defined ruler - (Issue 1962)
* fix: fix problem with vent (_other_ vents) visiblity - (Issue 1949)
* fix: fix indexing problem when examinnig vents - (Issue 1958)
* fix: fix display of textures on CAD geometry - (Issue 1929)
* fix: fix problem with vent show/hide menus
* fix: update boundary/particle file bounds if boundary/particle file has changed - (Issue 1902)

## Smokeview 6.0.14 (build 15697) - April 30, 2013

* enhancement: add an option to visualize circular vents
* enhancement: add an option to toggle between vent/blockage and boundary file visibility using the 'B' key
* enhancement: add an option to toggle boundary file visibility using the 'b' key
* enhancement: add an option to visualize wall cell indices stored in a boundary file
* usability: increase segments used to represent circles
* usability: add unit labels to various dialog box bound and truncate entries - (Issue 1879)
* usability: output scaled font parameters to the .ini file - (Issue 1876)
* fix: allow non-terrain blockages to appear with terrain
* fix: fix problem with slice file placement when drawing terrain
* fix: preserve projection type (perspective or size preserving) when changing screen size - (Issue 1880)
* fix: fix logic that distinguished terrain from regular blockages
* fix: fix parsing of SCALEDFONT keyword - (Issue 1876)
* fix: fix problem displaying images and terrain in multiple meshes - (Issue 1872)

## Smokeview 6.0.13 (build 15227) - March 23, 2013

* enhancement: add `orienx`, `orieny` and `orienc` object definition keywords for setting the orientation of smokeview objects
* enhancement: add `randxy`, `randxz` and `randyz` object definition keywords for generating random particle orientations (when drawn as the tube smokeview object)
* enhancement: add JPEG support back to OSX versions of Smokeview
* usability: increase particle streak duration to be the entire simulation time - (Issue 1868)
* usability: add menu item to output messages to a log file
* usability: write out FED slice and the particle size files to a temporary (_i.e._ writeable) directory if ouput to the local directory fails - (Issue 1847)
* fix: fix typo introduced in revision 14082 that was causing problems with vent visibility - (Issue 1699)
* fix: fix problem with file name formation when rendering smokeview images
* fix: fix problem with file formation which was showing up with FED area calculations - (Issue 1847)

## Smokeview 6.0.12 (build 14788) - February 20, 2013

* enhancement: add option to toggle blockage outline color between foreground color and blockage color - (Issue 1833)
* enhancment: add option to highlight min and max extreme data independently - (Issue 1796)
* usability: add parameter to PLOT3DPROPS script keyword to specify vector length
* usability: make corrections to colorbar shading type menu items
* usability: save PLOT3D vector length in the .ini file
* usability: save outline color flag state in .ini file
* usability - internal code cleanup - remove benchmark option
* fix: fix the user control for setting the PLOT3D vector length
* fix: fix problem with frame rate that is throttled on Windows - (Issue 1838)
* fix: fix problem with font display when rendering images using the 'R' option - (Issue 1832)
* fix: fix problem with terrain slice display where slices were not following the slope of a terrain - (Issue 1829)
* fix: fix coloring of isosurface points
* fix: fix problem with saving colorbar selection state

## Smokeview 6.0.11 (build 14300) - December 20, 2012

* enhancement: add an option on Linux and Mac versions of Smokeview to stop Smokeview if a stop file is detectected while running a script
* enhancement: add the -volrender command line option used to generate images of volume rendered smoke/fire
* enhancement: add command line options for specifying the starting frame ( -startframe n ) and the number of frames to skip ( -skipframe n ) when rendering images
* enhancement: add an option to difference FED slice files with smokediff (version 1.0.6) by creating an auxillary smv file that contains FED entries - (Issue 1794)
* fix: fix a bug occurring when reading the VOLSMOKE .ini keyword and data

## Smokeview 6.0.10 (build 14179) - December 13, 2012

* usability: add an option to control the step size when computing line integrals for GPU volume rendered smoke.
* usability: make smoke/flame position and opacity factors consistent between GPU and non-GPU when performing volume rendering
* fix: update texture maps used for coloring smoke when use changes smoke colormap
* fix: fix problem with vent orientation that shows up with single grid cell channels - (Issue 1699)

## Smokeview 6.0.9 (build 14058) - December 4, 2012

* enhancement: add option to draw non-GPU volume rendered smoke at arbitrary resolution
* enhancement: add option to merge meshes when drawing volume rendered smoke
* enhancement: modify script commands to allow one to specify a starting frame index as well as a number of frames to skip. This allows multiple smokeview's to run in parallel when making movies, each generating a subset of the required images (parallel process at the frame level)
* enhancement: add script commands, CBARFLIP and CBARNORMAL, for setting colorbar orientation
* usability: add several phrases to list of phrases being translated to other languages
* usability: remove unused, unneeded colorbars
* usability: improve controls in 3D smoke dialog box to specify the colorbar used to represent volume rendered smoke
* usability: use colorbar names rather than indices when saving to a configuration (.ini) file
* fix: fix interpolation error that caused graphical artifacts when drawing volume rendered smoke
* fix: fix timebar mouse selection
* fix: fix problem with colorbar deselection. Change behavior so that the colorbar stays selected when clicking in and moving the scene - (Issue 1775)

## Smokeview 6.0.8 (build 13678) - November 6, 2012

fix: fix extreme data option when set from the menus - (Issue 1767) fix : fix parsing of AMBIENT keyword found in CFAST generated .smv files

## Smokeview 6.0.7 (build 13606) - November 1, 2012

* enhancement: add an option to display scaled fonts. One can control the height, width and thickness of these fonts from the Display dialog box.
* enhancement: add a dialog box for creating new and modifying existing user labels. A user label may be placed within the scene at arbitrary positions and time intervals.
* enhancement: add an option to render images with a resolution up to 10x the original window size. This option is set within the render dialog box. Using scaled fonts with this option allows one to view text at the correct size in the rendered image.
* usability: improve the layout of various regions such as the title, timebar, colorbar _etc_ so that they do not overlap
* usability: set the default minimum and maximum values for FED slices to 0.0 and 3.0 if these bounds are not already defined in an .ini file - (Issue 1760)
* fix: fix vent flow display in a CFAST case when a compartment is connected to the outside.
* fix: fix a problem with view resets when a window is resized
* fix: allow one to add viewpoints (was disabled) when the current viewpoint is external or internal - (Issue 1757)

## Smokeview 6.0.6 (build 13281) - October 11, 2012

* enhancement: add option to display transparent blockages with outlines (to make them more conspicuous) - (Issue 1753)
* enhancement: add keyboard short cut (~ key) to level scene
* usability: incorporate 3-axis rotation option into interface for other rotation types
* fix: make the viewpoint consistent when resizing window
* fix: fix bug in no graphics (-ng_ini ) startup option

## Smokeview 6.0.5 (build 13129) - October 4, 2012

* enhancement: add option to rotate scene about three axes instead of two
* enhancement: add option to display FED area percents in color bar
* usability: improve user interface for editing viewpoints
* usability: add error checking to smokeview scripting
* usability: customize colorbar labels for FED data
* usability: add command line option (-redirect) to redirect smokeview output (stdout) to a log file
* usability: consolidate per mesh hrrpuv_cutoff variables into one
* fix: fix window resizing bug occuring on Mac smokeview source: consolidate screen size intialization to one routine
* fix: adust FED contour levels to be consistent with quantized values available on the colorbar
* fix: correct problem with getmesh routine that was causing firebot to crash
* fix: fix area computation (for one mesh, full slice) and use of blanking arrays when computing FEDs - (Issue 1728)

## Smokeview 6.0.4 (build 12556) - September 10, 2012

* usability: improve the colorbar display by eliminating the overlap of numerical labels and the colorbar - (Issue 1726)
* usability: display cell centered vector slices and cell centered slices in the same location - (Issue 1722)
* usability: change the shortcut for opening the Colorbar editor from 'c' to 'C' - (Issue 1721)
* usability: sort 3D smoke files so that they are always drawn from back to front in order to improve the visualization - (Issue 1719)
* fix: fix display of THCP targets - (Issue 1727)
* fix: fix display of large (> 2^32) slice or volume rendered smoke files - (Issue 1723)
* fix: fix memory allocation errors occuring when there are no 3D smoke files

## Smokeview 6.0.3 (build 12094) - August 18, 2012

* enhancement: implement temperature->color mapping for non-gpu volume rendering
* usability: scale the sensor to be 1/4th the smallest grid dimension - (Issue 1658)
* usability: output texture directory path at startup
* usability: calculate FED's for cell centered slices, corrections to FED calculation, save FED regenerate flag to .ini file
* usability: output cell indices for min and max slice valies - (Issue 1688)
* fix: fix option to display slice files and vector slices within blockages - (Issue 1708)
* fix: fix problems when loading people positions before particles - (Issue 1703)
* fix: correct vent orientation algorithm - (Issue 1699)
* fix: add missing preprocessing directive to eliminate compile error in debug mode on mac

## Smokeview 6.0.2 (build 11547) - July 23, 2012

* usability: remove menu entries that do not belong when viewing a cases differenced by smokediff
* usability: add the -bindir command line option to specify the directory containing startup files (_ie_ objects.svo, smokeview.ini _etc_) - (Issue 1676)
* usability: warn user if the directory specified by the RENDERDIR script command cannot be written to. Define a "temp" directory (/tmp on Linux and OSX, c:\temp on the PC) (Issue 1673)
* fix: fix problem with the viewpoint menu when the colorbar is edited
* fix: fix parsing of the command line when more than one option is present

## Smokeview 6.0.1 (build 11112) - June 20, 2012

* usability: add options to cancel a running script or continue a "stepped" script
* usability: add the device object command, " arg SCALEAUTO", in order to allow scaling of objects that follow relative to the maximum domain size - (Issue 1658)
* usability: display "W" unit for HRR < 1000 - (Issue 1655)
* fix: fix some problems with 3D smoke display when using the GPU and add back a widget for controlling fire transparency
* fix: fix logic to determine visibility of the general slice

## Smokeview 6.0.0 (build 10947) - June 6, 2012

* add volumetric method for visualizing smoke using soot density and hrrpuv 3D slice files (integrate along entire line of sight not just from one grid plane to the next)
* add option to orient 3D slice files along abitrary planes (not just parallel one of the 3 coordinate axese)
* improve zone fire modeling visualization of smoke and fire (use same 3D method for visualizing smoke as used for FDS)
* allow numerical cell centered slice data to be displayed numerically (by presssing the '@' key)
* allow vector plots to be drawn using staggered U,V,W velocity data
* add option to read and visualize spreadsheet data
* compute fractional effective dose (FED) data using CO, CO2 and O2 concentration slice files.
* improve scripting output display and capability (add single stepping mode)
* add option to display menu and dialog text in alternate lanuguages (French, German)
* numerous bug fixes and code cleanup

## Smokeview 5.6.3 (build 7457) - December 27, 2010

* change default method for drawing blockages to not draw blockages fast (to ensure blockages are drawn correctly)

## Smokeview 5.6.2 (build 7438) - December 22, 2010

#### Smokeview change log

* enhancement - improve geometry drawing for large cases by culling (not drawing)
  * hidden one cell-sized faces generated when using the FDS BURN_AWAY option,
  * faces occuring outside the view frustum and
  * faces that face away from the user - (Issue 1287)
* enhancement - improve display of semi-transparent isosurfaces by sorting underlying triangles and displaying them back to front
* enhancement - improve smokeview objects
  * add an _include_ command for drawing smokeview objects allowing one to build complicated objects using simpler ones. (Issue 1267)
  * add a command to draw a hemisphere object,
  * add an option to draw smokeview objects using outlines
* enhancement - add the command line option -update_bounds to compute boundary file bounds
* enhancement - provide options to color evac vector data with constant or non-constant (data based) colors - (Issue 1251)
* usability - change and simplify the method used to parse the command line so that smokeview may be run from a web page
* usability - add an option to turn off transparent face sorting in order to speed up geometry drawing - (Issue 1287)
* usability - change default display of cell centered slice files to be cell centered rather than interpolated
* usability - improve menu display for EVAC cases - (Issue 1251)
* usability - display "load x", "load y" and/or "load z" menus only if there are more than one x, y, z slice files present (Issue 1252)
* usability - output mesh names (ID tag on &MESH line) rather than a mesh index in various menus. If ID tag is missing then output a mesh index as usual - (Issue 1250)
* usability = clean up command line options and usage message
* usability - remove OpenGL and GLUT initialization when using the -update_bounds option (so that smokeview can update bounds on terminals that do not have OpenGL).
* fix - fix problem with BLOCKLOCATION .ini keyword
* fix - fix problem with colorbar dialog box when creating a new colorbar - (Issue 1290)
* fix - fix multi-slice menu display - (Issue 1282)
* fix - scale colors by 255 when reading dxf2fds generated cad files - (Issue 1280)

#### Smokezip change log

* code cleanup - remove isosurface compression capability
* fix - eliminate memory allocations for zero size buffers - (Issue 1268)

## Smokeview 5.6 (build 7032) - October 29, 2010

#### Smokeview change log

* enhancement: add option to re-read .smv file after FDS updates it - (Issue 1227)
* enhancement: add option to chop or truncate boundary file data (same capability as exists now with slice files) - (Issue 1233)
* enhancement: add cell center display for 3D slice files - (Issue 1231)
* enhancement: add GPU support, multi-threading and memory status display to the 64 bit windows version of Smokeview
* enhancement: add Load All, Load x, Load y and Load z options to the slice file load menu - (Issue 1218)
* enhancement: Add option to unload slice files in the reverse order in which they were loaded . This option may be invoked from the menus or using the "L" key - (Issue 1218)
* enhancement: add choice of 1440x1080 screen resolution to Motion/View/Render dialog box (for making high resolution animations)
* usability: improve determination of boundary file min/max bounds
* usability: show hrrpuv cutoff label when timebar is hidden - (Issue 1213)
* usability: make isosurface generation more efficient by rejecting trivial cases earlier in the generation process
* usability: modify readsmv to read in two files (2nd file created by smokezip which contains entries for additional isosurface surfaces) - addresses issue 1208 (Issue 1208)
* fix: eliminate a memory leak occuring when re-reading the .smv file.
* fix: fix problem in graphics library causing Smokeview menus to hang - (Issue 1218)
* fix: fix problem with Fortran unit numbers when reading boundary files
* fix - fix display of y-planes for 3D slice files - (Issue 1217)
* fix - fix memory leak in CompressIsosurface routine
* fix: fix typo which caused blockages to not disppear - addresses issue 1208 (Issue 1208)
* fix: make rendering from menu consistent with rendering from keyboard ('r', 'R') and fix problems with 2x rendering from the menu - (Issue 1204)
* internal: change file name endian.c and endian.h to smv_endian.c and smv_endian.h to avoid name collisions on Linux and OSX systems
* internal: update data loading routines (which use Fortran) to use get_fortran_unit routine . A necessary step step in making smokeview data loading thread safe.
* internal: reorganize code files moving those that are used in more than one program (smokeview, smokezip or smokediff) to a shared directory for use by all
* internal: use pp_MEMDEBUG processing dirctive for memory debugging (so it can be turned off for really big cases and still have some debugging with _DEBUG)

#### Smokezip change log

* enhancement: Add parallel processing to smokezip by compressing 2 or more files simultaneously. This option is invoked with -t nfiles on the command line where nfiles is the number of files to be compressed at once.
* enhancement: add an option generate isosurface files using data contained in particle files. This option is invoked with -part2iso on the command line.
* fix: fix error in PLOT3D file name parsing.
* fix: fix error occuring when an FDS case has no PLOT3D files
* internal: reorganize code files moving those that are used in more than one program (smokeview, smokezip or smokediff) to a shared directory for use by all

## Smokeview 5.5.8 (build 6710) - September 3, 2010

#### Smokeview change log

* enhancement: add thermocouple object definition to objects.svo file. Display this object so that it is always facing the viewer.
* usability: remove redundant Help Menu descriptions of data color interpolation methods
* usability: reorganize and simplify vent visibility menus - (Issue 1101)
* usability: toggle colorbar labels bewteen smooth and non-smooth using 'A' key
* usability: add option to draw blockage outlines and shaded surfaces at the same time - (Issue 1166)
* usability: toggle colorbar labels bewteen smooth and non-smooth using 'A' key
* fix: fix render all option when user stops animation by clicking in the time bar
* fix: fix duplicate loop index error, caused particle file display to crash under some circumstances - (Issue 1169)
* fix: fix problem with clipping while forming a script file - (Issue 1164)
* fix: fix problems with scripting/config file dialog box - (Issue 1164)
* fix: increase buffer size used to read in hrr_csv file larger (10240) - (Issue 1150)
* fix: fix display of partially transparent vents when displayed on the boundary - (Issue 1101)

#### Smokezip change log

* enhancement: add option to compress particle files (using -yP option). Note, decompression is not yet implemented in smokeview.
* enhancement: add option to convert partile files to isosurface files (using -part2iso option)

## Smokeview 5.5.7 (build 6489) - July 15, 2010

* enhancement: add dialog box to specify minimum, maximum time and frame skip when loading data.
* enhancement: add dialog box to control data coloring
* enhancement: implement new procedure for drawing line contours (by modifying colorbar rather than using marching squares) - (Issue 1145)
* usability: prevent a smokeview window from being expanded greater than the current screen resolution - (Issue 1134)

## Smokeview 5.5.6 (build 6366) - June 22, 2010

* enhancement: document the Windows background utility used to run multiple FDS jobs simulataneously.
* usability: add menu item to show/hide zone fire modeling fires - (Issue 911)

## Smokeview 5.5.5 (build 6317) - June 9, 2010

* enhancement: Use the middle mouse button to zoom the scene in and out and the right mouse button (after M key is pressed to detach menus) to move the scene up and down. The M key is pressed again to reattach menus to the right mouse button.
* enhancement: Create a Smokeview object command named rotateeye. This command causes objects to always rotates so that it faces the viewer
* enhancement: add a widget to the slice dialog box that sets the transparency level
* enhancement: modify terrain maps using slice file data
* enhancement: add a widget to set the simulation time - (Issue 1086)
* usability: Reduce memory requirements for visualizing large cases. Eliminate unnecessary memory allocations, add runtime options (-blank, -noblank) to use or not use blanking arrays (to save memory)
* usability: turn off slice file hiding - (Issue 1099)
* usability: to reduce confusion, set the default hrrpuv isosurface color to orange
* usability: when using wui slice files (levelset or wall thickness) automatically load wui customized colorbars
* usability: add a colorbar designed to hilight wui levelsets
* usability: improve the algorithms for drawing terrain - (Issue 1096)
* usablity: implement changes to speed up 3D HRRPUV display
* fix: add missing test for NULL iblank arrays
* fix: fix terrain overlap with dummy vents and terrain menu labeling - (Issue 1085)

## Smokeview 5.5.4 (build 6130) - April 26, 2010

* enhancement: add utility named background to bundle. This utility is used to run programs in the background. In particular, programs contained in a Windows batch file.
* usability: generalize format of the 3D HRRPUV file to use max hrrpuv val passed from FDS to represent hrrpuvs in Smokeview.
* usability: add spinner in 3D smoke dialog box to set all HRRPUV_CUTOFF values at once
* usability: improve colorbar display
* usability: improve algorithm for computing min/max data bounds
* usability: add option to control whether colorbar labels are smoothed
* fix: set up a default PROP for use with evacuation drawing - (Issue 1057)
* fix: fix problem reading CAD file name - (Issue 1067)

## Smokeview 5.5.3 (build 5998) - April 5, 2010

* usability: hide overlapping slices. If two slices overlap, the slice located in the mesh with higher index (defined further down in the FDS input file) will not be drawn.
* fix: fix problem with dynamic particle display
* fix: fix particle display when specifying min and max time bounds in .ini file - (Issue 1047)
* fix: add Fortran subroutine to create an endian (.end) file - (Issue 1044)

## Smokeview 5.5.2 (build 5958) - March 29, 2010

* enhancement: implement the rotateaxis command - used to rotate an object an angle alpha (in degrees) about an axis (ax,ay,az)
* enhancement: implement the gtranslate command - used to move objects relative to the global (FDS) coordinate system
* enhancement: implement slice file line contour drawing
* usability: reduce the width of the portion of the colorbar used to highlight data
* fix: fix problem with terrain texture map display - (Issue 1041),
* fix: fix bug in smokeview property setup - (Issue 1040),

## Smokeview 5.5 (build 5868) - March 18, 2010

* enhancement: add option to customize colorbars for visualizing data
* enhancement: add option to convert between molar concentration and ppm in Units menu (Issue 1035),
* enhancement: implement procedures for modifying smokeview objects using data specified on a &PROP line in an FDS input file and data found in a particle file. More details may be found in both the FDS and Smokeview User's guides.
* enhancement: implement new version of PROP line (allowing multiple Smokeview objects) for particle files, clarify/simplify menus
* enhancemnt: allow objects to input character strings. This allows the _setcolor_ to input a symbolic color name just as with FDS and texture file names may be input directly in the objects.svo file .
* enhancement: Add _VOLUME FLOW RATE_ and _DISTANCE_ as quantities that can have their units changed.
* enhancemet: add EQ, ABS, drawsquare, drawvent and noop object commands
* usability: ignore leading blanks when parsing file names (keywords affected: PART, SLCF, BNDF, ISOF, SMOKE3D, PL3D, ZONE, INPF, CHID, ENDF) (Issue 1013),
* usability: save avatar type in .ini file and output evac file when recording a script - (Issue 1030),
* usability: implement a C version of the which command, a routine used to determine which directory in the PATH variable Smokeview is located in - (Issue 1023), (Issue 1030),
* usability: make PLOT3D continuous and blocked colobar consistent - (Issue 1026),
* usability: add capability to show or hide blockages that are associated with a Smokeview object. This association is made in an FDS input file by adding a PROP_ID keyword to an &OBST line.
* usability: add drawcubec object command that sets origin at the front left corner rather than center of the cube.
* usability: add rotatexyz object command. This command rotates rotates an object about an arbitrary (x,y,z) vector
* usability: use the .smv _UNIT_ character strings rather than _SHORT LABEL_ character strings to generate the Smokeview Units menus.
* usability: add the unit classes state to the .ini file so that unit choices are saved across Smokeview calls
* usability: add sub-menus for particle properties, fix a bug in parsing object textures on PROP line
* usability: fix hide menu item in particle show/hide menu
* usability: add PROPINDEX to .ini file, stores which smokeview objects are displayed
* usability: added setrgb routine to input r,g,b color coordinates. The r, g, b values range from 0 to 255 rather than 0.0 to 1.0 to be consistent with FDS input.
* usability: adapted a FDS routine for use in Smokeview to return the r,g,b colors (ranging from 0 to 255) given a symbolic color name.
* fix: fix drawing of cad view of geometry (Issue 1006),
* fix: Convert the "Blockage Edit" dialog box to a dialog box for examining blockages. The original Blockage Edit dialog box was buggy and there are now better alternatives for editing blockages.
* fix: corrections to object rotation routines
* fix: fix some bugs in the object command, drawarcdisk
* fix: fix bug in use of fmod function
* fix: fix problem specifying textures on &PROP line
* internal: change internal notation of Smokeview objects from devices to objects. This is to avoid confusion with FDS devices. Change the file name where Smokeview objects are stored to objects.svo
* internal: implement a simpler more robust procedure for parsing the smokeview object file
* internal: add missing scaling call when drawing particle objects
* internal: fix problem with null pointer in object menus

## Smokeview 5.4.8 (build 5220) - December 3, 2009

* usability: add logical and conditional operators to device file format
* usability: clarify error message about inconsistent .smv keywords - (Issue 954),

## Smokeview 5.4.7 (build 5188) - November 30, 2009

* enhancement: implement a new format for representing devices, use variable names (rather than numerical offsets)
* enhancement: continue particle streaks across mesh boundaries - (Issue 935),
* enhancement: add a device to generae the intersection of a plane and the FDS geometry.
* enhancement: Draw zone fire modeling vents with a user specified color (specified using the VENTGEOM and VFLOWGEOM .smv keywords)
* usability: add option to free PLOT3D memory after coloring data (for use with visualizing VERY large cases)
* usability: add menu item to set device sphere segments
* usability: create device widget for displaying a textured sphere, rename device commands to make their use clearer
* usability: add a device (multiaddt) that alters other devices dynamically as a function of time
* internal: clean up and simplify how textures are refereneced in smokeview devices
* internal: fix initial setup of various paths that smokeview needs, requires that the environment variable SMVBINDIR be set
* fix: when outputting slice file data to spreadsheet, add header for all entries - addresses issue 938 (Issue 938),
* fix: fix subscript error in device drawing routine
* fix: change devices.svo parsing to be case insensitive

## Smokeview 5.4.6 (build 4951) - October 18, 2009

* enhancement: allow one to specify a zoom factor when defining a tour
* enhancement: add support for drawing an isosurface with one variable and coloring it with a 2nd.
* usability: speed up 3D smoke/fire drawing by skipping over meshes that do not contain any smoke or fire - (Issue 894),
* usability: improve the default circular tour so that the entire scene is visible when viewed from the tour path.
* usability: force tours to be viewed from tour path when demonstrator/trainer option is active
* usability: re-order some calcuations to speed up 3D smoke and fire drawing
* usability: reduce and simplify some print out when the demonstrator mode of smokeview is used
* usability: add viewpoint toggle button to trainer dialog box
* usability: flip oxygen colorbar when displaying trainer cases
* usability: improve slice file load menu ordering
* fix: fix typo in smoke culling routine causing variable to be used before it was defined
* fix: make GPU and non-GPU drawing of fire (HRRPUV) ( transition from fire to non-fire region using (fire_color,fire_alpha) -> (fire_color,0) rather than (fire_color,fire_alpha) -> (black,0) )
* fix: fix blockage clipping when drawing 3D slices in y plane
* fix: fix mesh label output - (Issue 890),

## Smokeview 5.4.5 (build 4828) - September 27, 2009

* usability: add versioning info to smokeview output
* usability: add device visibility state to .ini file - (Issue 873),
* internal: move top level render routine from smokeview.c to renderfile.c,
* internal: Change internal test for determining whether a directory is writable,
* fix: add oxygen volume fraction as a criteria for whether a slice contains oxygen data,
* fix: correct problem with forming boundary file menus in an Evac case (nloadsubmenu was initialized to 0 in the wrong location)
* fix: correct option to Unload Evac files - (Issue 874),

## Smokeview 5.4.4 (build 4727) - September 14, 2009

* fix: fix wording of check box that toggles between color and shades of grey display - (Issue 862),
* fix: remove maximum bound for smokeview device scaling - addresses issue 853 (Issue 853),
* fix: change grid location display so that it does not overlap with scene (Issue 849),
* fix: fixed error in routine that checks whether the user has permission to write in a given directory - this error caused problems with rendering

## Smokeview 5.4.3 (build 4599) - August 20, 2009

* fix: fix PLOT3D isosurface scripting, add PLOT3DPROPS script keyword to input general PLOT3D plot properties, implement smokeview scripting keyword, SHOWPLOT3DDATA, to allow the user to specify the location and visibility of PLOT3D planes (Issue 842),
* internal: reorganize RENDERFILE routine to better handle file names for all cases (Issue 841),
* fix: fix problem with starting smokeview using a specified view (Issue 839),

## Smokeview 5.4.2 (build 4446) - July 23, 2009

* usability: add functionality to the to the Motion/View (now Motion/View/Render) dialog box to render smokeview scenes (Issue 808),
* usability: identify Smokeview as either 32 or 64 bit in help menu and in the -version command line output.
* fix: fix problem with the RENDERALL script command (Issue 814),
* fix: fix memory leak in the internal Smokeview routine, updatetimes().
* fix: fix problem with render file naming that occurs when using the RENDERALL script command (Issue 814),
* fix: correct problem with double size rendering (Issue 808),
* fix: fix various issues occuring with 64 bit versions of smokeview
  * disable memory status check on win64 systems
  * make the system calls GlobalSystemStatus(...) and status(...) 64 bit friendly
  * make the system call status(...) 64 bit friendly (Issue 803),
  * declare file_size using variable type that converts to unsigned long long (64 bits) on 64 bit systems

## Smokeview 5.4 (build 4315) - July 2, 2009

* enhancement: implement error reporting dialog boxes. This makes errors occurring when Smokeview starts up more conspicuous.
* enhancement: add an option to draw a user specified smokeview device at particle locations. Activated using the smokeview_id keyword on the FDS &PART line.
* usability: rearrange file loading menus to make it easier to access menu items on systems (Linux) that do not allow menu scrolling. (Issue 750),
* usability: use the ShellExecute system call to open web pages on Windows versions of Smokeview enabling the default brower to be used and web pages to be opened in _panels_ (Issue 780),
* usability: added menu items for connecting to various FDS/Smokeview web sites.
* usability: add a smokeview device command to translate by -dz/2 (used for changing the origin from the base to the center of an object)
* usability: implement a device drawing command, drawcdisk, for drawing a disk with origin at the disk center rather than at the base
* fix: fix issue with saving slice file min/max bounds in the .ini file (Issue 704),
* fix: fix definition of an internal variable, `loaded_isomesh` which should have been been defined to NULL when there are no iso-surfaces (Issue 789),
* fix: correct issue with drawing smokeview devices - (Issue 775), (Issue 776)

## Smokeview 5.3.14 (build 3993) - May 18, 2009

* enhancement: add an option to select a device and display information about it.
* enhancement: implement offsetx, offsety and offsetz device keywords to simplify device definitions if only one translation direction is required.
* enhancement: implement the device script command, putuservals2stack, which is a general form of the existing command, getuservals . putuservals2stack allows one to put user arguments anywhere on the stack rather than just at the top. (needed for defining "tree" devices)
* enhancement: add an option to select an avatar (evacuation visualization) in order to easily track its motion during the simluation - add preliminary code to change viewpoint to selected avatar. (Issue 724).
* enhancement: change format of the DEVICE keyword in the .smv file keyword to allow an arbitrary number of user specified parameters
* enhancement: implement a method for dynamically changing a device by adding parameters to the DEVICE entry in the .smv file
* fix: fix the x coordinate location when drawing interpolated cell-centered slices (Issue 743).
* fix: fix render option menu display when render doubling option is active (Issue 741).
* fix: place interpolated cell centered slices at cell centers, label slice menus using cell center locations (Issue 727).
* fix: fix subscript error in slice file spreadsheet output routine

## Smokeview 5.3.13 (build 3798) - April 16, 2009

* enhancement: add options to specify point sizes for PLOT3D isosurfaces and animated isosurfaces. The option is specified in the File/Bounds dialog box. Also add an option to specify the line width when displaying isosurfaces with a _mesh_ or outline view.
* enhancement: add option to show isosurface normal vectors
* change: change default animated isosurface view to _All levels solid_
* fix: fix LOADPLOT3D script keyword by adding a mesh number and time parameters.
* fix: prevent smokeview from advancing a frame while running a script - ensures that a frame is rendered at the right time step.

## Smokeview 5.3.12 (build 3530) - March 18, 2009

* enhancement: add support for viewing cell centered boundary file data.
* enhancement: In smokezip, if slice data is truncated or chopped then collapse truncated data to a single color index so that greater compression levels can occur. A -no_chop command line option is added to compress as before
* enhancement: add support for "Fire lines" to Smokeview
* enhancement: add an option to display terrain using 2D or line contours in addition to shaded contours and a texture map
* enhancement: add an option to hide blockages/vents on a mesh by mesh basis. This is set using the Motion/View dialog box
* enhancement: Output statistics when loading data files (bytes loaded, time required and bit rate). This is used to compare various network configurations for using smokeview (samba, nfs, local disk etc.)
* fix: force iso-metric view for 2D cases (Issue 645).
* maintenance: Changes to both smokezip and smokeview to eliminate compiler warnings

## Smokeview 5.3.11 (build 3279) - February 12, 2009

* enhancement: add widgets to the motion/view dialog box for setting x,y,z scaling and near/far depth planes (Issue 619).
* fix: fix clipping when used from a script (via the LOADINI keyword)
* fix: fix display of user ticks by using fabs (floating point) instead of abs (int) for computing absolute value of tick step sizes. Lowered minimum tic spacing from 0.1 to 0.0 to allow for tic display for small geometries. (Issue 637).
* fix: fix how slices are grouped together into multi-slices when some of the slices are 3D. All 3D slices of the same type are grouped into one multi-slice, non 3D slices are grouped as before. (Issue 631).
* fix: improve colorbar label spacing when large fonts are used to display labels. (Issue 626).
* fix: add missing device initializations for deprecated device keywords: THCP, SMOD and HEAT.
* fix: add error checking when blockage memory allocation fails to allow for a more graceful program exit.

## Smokeview 5.3.10 (build 3188) - January 30, 2009

* fix: fix display of cell-centered slice files when displayed on a mesh boundary (Issue 620).
* change: change sensor scaling minimum bound to 0.0 to allow smaller devices to be displayed

## Smokeview 5.3.9 (build 3167) - January 28, 2009

* fix: fix command line parsing when the -script parameter is present. (Issue 618).

## Smokeview 5.3.8 (build 3138) - January 27, 2009

* fix: add command line option, -ng_ini, to allow one to create an .ini file when using a _shell_ that does not have graphics. (for testing)

## Smokeview 5.3.7 (build 3104) - January 22, 2009

* fix: update an internal color table whenever a smokeview script loads an ini file (in case the colorbar is altered) (Issue 610).

## Smokeview 5.3.6 (build 3091) - January 21, 2009

* enhancement: add an option for viewing scenes using red/cyan stereo pairs (requires red/cyan glasses)
* fix: change where zoom is reset within Smokeview source to only reset zoom for external and internal pre-defined viewpoints so that user viewpoints may be displayed properly when smokeview starts up. (Issue 608).
* fix: fix startup crash when projection is set to size preserving (Issue 607).
* maintenance: internal coding reorganization to isolate calls to external imaging, compression and threading libraries

## Smokeview 5.3.5 (build 3000) - January 11, 2009

* enhancement: add an option for viewing scenes using red/blue stereo pairs (requires red/blue glasses)
* fix: correct view directions to be parallel (rather than _toeing in_) when displaying stereo pairs
* fix: draw devices and iso-surfaces using shades of grey when coloring is turned off

## Smokeview 5.3.4 (build 2973) - January 4, 2009

* enhancement: add clipping plane information to saved viewpoints (left out of 5.3.3) (Issue 562).

## Smokeview 5.3.3 (build 2931) - December 22, 2008

* enhancement: add clipping plane information to saved viewpoints (note: this change was not added until 5.3.4) (Issue 562).

## Smokeview 5.3.2 (build 2880) - December 17, 2008

* enhancement: add an option to draw sensors activating (and deactivating) multiple times, (Issue 581).
* enhancement: add 2 states to the sensor device to allow testing of code to draw sensors more generally,
* enhancement: improve user tick/label drawing using antialiasing (smooth line drawing)
* fix: correct the default orientation vector for devices,
* fix: compute the elevation and azmuthal orientation angles for devices (Issue 584).
* turn off clipping for user ticks/labels (Issue 561).
* fix: expand the time interval for drawing text labels to allow for numerical FDS time step differences (Issue 557).
* usability: change the wording of the _Show/Hide All PLOT3D_ plane menu item to indicate that this only effects planes in the active or current mesh (Issue 556).
* fix: code change to fix default cad color drawing (Issue 547).
* usability: add key code definitions to the help menu and Appendix C of the User's guide.

## Smokeview 5.3 (build 2720) - November 23, 2008

* enhancement: Add option to draw cell centered slice data. Cell centered data is created by adding the string, `CELL_CENTERED=.TRUE.` on a `&SLCF` line in an FDS input file (requires FDS built with svn revision 2690 or later).
* enhancement: Optionally hide slice data residing on the coarse mesh portion of a region refined by an imbedded mesh - so that data from both meshes are not displayed simultaneously. (Issue 531).
* enhancement - Add option to control placement of scaling ticks (through the Display dialog box) used to document cases.
* enhancement - Add menu item and command key equivalent (%) for toggling the projection type. Pressing '%' toggles between perspective and size preserving projection methods for displaying the scene.
* enhancement: Add a dialog box for setting up and running smokeview scripts. The dialog box includes several items such as specifying a custom configuration/.ini file name for later loading by the script, specifying custom render images file names, specifying the render directory. As a result, the edits required to finalize the auto-generated script are minimal.
* enhancement: Improve the layout and functionality of the motion dialog box. (Issue 534).
* enhancement: Add window size option (1920x1080) to Motion dialog box
* fix: hrrpuvcutoff values now clamped down to 1199.99 since hrrpuv 3D file data can ONLY contain hrrpuv's between 0 and 1200. A hrrpuvcutoff value greater than 1200.0 would result in hiding of ALL hrrpuv data. (Issue 524).
* fix: fix clipping when displaying cad textures (and devices) - (Issue 536).
* fix - fixed the cad texture display and texture file flipping issue by adding the texture origin to the .ge1 file (Issue 522).

## Smokeview 5.2.7 (build 2602) - November 4, 2008

* change - smokezip now requires the user to specifiy the minimum and maximum data bounds when compressing boundary files. This now makes the treatment of boundary and slice files consistent (and more correct).
* fix - correct skip frame option in both Smokeview and Smokezip allowing users to load bigger cases by skipping data frames. (Issue 513).
* fix - correct option to smooth blockages from menu when blockages are already cached (Issue 510).

## Smokeview 5.2.6 (build 2554) - October 24, 2008

* enhancement - add option to display tracer particles (no value assigned) and particles with values simultaneously. Option is activated using the Show/Hide>Particles menu or the File/Bounds dialog box.
* enhancement - add support for transparency and shininess to the CAD file format
* fix - save particle color state in .ini file so that the same view is presented if particles are reloaded. (Issue 489).
* fix - fix color display of CAD output when smoke is also displayed (Issue 491).

## Smokeview 5.2.5 (build 2466) - October 8, 2008

* enhancement - add value labels to isosurface menus to make clear which surfaces are being displayed (Issue 473).
* change - change terminology from "Show ignited" to "Show temperature threshold" in the boundary value File/Bounds dialog box to make clear that hilighted regions are not necessarily burning but have simply exceeded a specified temperature threshold value.
* fix - Update the smooth blockage cache file if a case has been re-run in order to avoid reading that is out of date.
* fix - make particles and smoke conform to terrain if terrain is vertically exaggerated .

## Smokeview 5.2.4 (build 2236) - August 27, 2008

* enhancement - add smoke sensor device used by Smokeview to detect opacity level or optical depth of intervening smoke.
* enhancement - record colorbar state in the .ini file (use of texture color map, colorbar selection index)
* enhancement - add PLOT3D state to .ini file and add scripting support for PLOT3D files.
* fix - make requirements for GPU and smoke culling consistent. Both options now require OpenGL 2.0 or greater.
* fix - fix cad display option when displaying devices. (Issue 449).
* fix - fix clipping for transparent blockages. (Issue 446).

## Smokeview 5.2.3 (build 2136) - August 8, 2008

* enhancement - save isosurface state (hidden=0, solid=1, outline=2, points=3) in .ini file
* enhancement - allow screen size to be updated when an .ini file is loaded from a script
* enhancement - save isosurface transparency state in .ini file
* enhancement - save vector length in .ini file
* enhancement - add LOADINIFILE script keyword to let one change Smokeview view settings during a script run.

## Smokeview 5.2.2 (build 2050) - July 18, 2008

* fix - Circular Tour was missing from Tour menu. Fix by adding _Show Tours_ menu when there is only one Tour. (Issue 412).

## Smokeview 5.2 (build 2039) - July 17, 2008

* enhancement - Add an option to speed up smoke visualization by using the graphics programming unit (GPU) to perform some of the needed computations. This option is not supported on Linux or Mac OSX releases of Smokeview. The option is turned off by default and may be toggled on and off by pressing the 'G' key.
* enhancement - add the ability to run Smokeview in a _batch_ or unattended mode. This mode may be used to automatically load a data file, view it from a prescribed direction and render the resulting image. This may be repeated for other views and/or other data files. A script named _casename.ssf_ may be executed by typing `smokeview -runscript casename` at a command line or from the `Load/Unload>Script Options` menu. Scripts are created by adding desired commands to a text file named casename.ssf or by turning on the _script recorder_ found in the Load/Unload>Script Options menu.
* enhancment - internal change in smokeview resulting in reduced memory requirements when loading large cases.
* enhancement - When performing WUI computations, allow slice and vector slice files to conform to a specified distance above the ground or terrain.
* fix - fix bug that occurs when reading the hrr csv file while it is being written to.
* fix - fix bug that occurs when drawing smoke on a computer without a GPU enabled video card.
* fix - force terrain normals to be smooth across mesh boundaries so that seams are not visible
* fix - fix time advance when adjusting 3D slice/vector files.

## Smokeview 5.1.6 (build 1736) - May 31, 2008

* enhancement - allow slice and vector slice files to conform to terrain (for WUI applications)
* fix - print out the keyword &TAIL at the end of the file when editing blockages (Issue 366).
* fix - fix display of PLOT3D contours (Issue 361).
* fix - fix lighting bug when displaying terrain

## Smokeview 5.1.5 (build 1666) - May 10, 2008

* fix - fix display of hrrpuv cutoff value (Issue 355).

## Smokeview 5.1.4 (build 1635) - May 5, 2008

* enhancement - save smooth blockages to a file so that their definition may be read in rather than re-calculated.
* enhancement - add an option to simplify file compression by compressing only files that were selected for auto-loading.
* enhancement - save the size preserving or perspective projection state in the .ini file (Issue 331).
* enhancement - implement the "AUTOTERRAIN" keyword for WUI applications of FDS. If all blockages are used to implement terrain (ie no blockages are used to represent buildings on the terrain), then AUTOTERRAIN is used to signal Smokeview to draw a smooth surface representing the terrain.
* enhancement - add option to toggle slice file offset - (Issue 348).
* enhancement - add support for skipping particle frames created by FDS 5 or later. (Issue 350).
* fix - For particle files created by FDS 5, remove the particle skip option as it is no longer supported. (Issue 350).
* fix - change a conversion factor from 256*128 to 256*128-1 to avoid a "short int" overflow. Otherwise, some particles may be drawn outside the solution domain. (Issue 323).
* fix - fix the 't' toggle when the grid is turned on. (Issue 334).
* fix - force smooth blockages to be drawn opaquely to prevent drawing artifact errors when drawn with smoke. (Issue 329).
* fix - Fix drawing when smoke, iso and slice routines have non-increasing time steps. This could occur when FDS is restarted to an earlier time than was saved in these data files. (Issue 317).
* fix - fix drawing of text on the colorbar (Issue 325).

## Smokeview 5.1.3 (build 1501) - March 26, 2008

* enhancement - redo grid show menu to make clearer which grid planes will be visible once grid drawing is turned on. (Issue 308)
* fix - fix data chopping (Issue 303).

## Smokeview 5.1.2 (build 1426) - March 11, 2008

* enhancement - add option to select frame skip for isosurface and slice files (in addition to boundary and 3D smoke files) when compressing data with smokezip.
* enhancement - add demo mode, activated by copying casename.smv to casename.svd . This mode is used to demonstrate an FDS/Smokeview case by presenting a simplified dialog box with pre-defined tours
* enhancement - add the command line option -skip val to the companion program **smokezip** to allow frame skipping specifiation when running this tool from a command shell.

## Smokeview 5.1 (build 1345) - February 20, 2008

* enhancement - add demo mode, activated by copying casename.smv to casename.svd . This mode is used to demonstrate an FDS/Smokeview case by presenting a simplified dialog box with pre-defined tours and viewpoints (defined in an .ini file). Further details are found in the Smokeview user's guide.
* enhancement - add avatars to FDS-EVAC visualizations and Smokeview tours. Avatars are defined in the device.svo file.
* enhancement - add option to clip ONLY scene geometry allowing FDS data to remain visible.
* enhancement - smooth blockages are now handled better.
  * An option has been added to smooth blockages (or not) at startup.
  * Smooth blockages are now saved to a file the first time a case is loaded for quicker subsequent startups.
* fix - fix problem with running smokezip (caused by imbedded blanks in the path name) from Smokeview (issue 283)
* fix - fix problem with menu disconnects (issues 263).
* fix - add missing scaling info to PART5 colorbar label (issue 269).

## Smokeview 5.0.7 (build 1136) - December 30, 2007

* fix - Hide blockages when using the `Hide All` Geometry menu item so that all geometry is hidden.

## Smokeview 5.0.6 (build 1042) - November 30, 2007

* fix - fix error in colorbar when displaying CFAST zone data (issue 234).

## Smokeview 5.0.5 (build 940) - November 6, 2007

* enhancement - add hrr cutoff parameter to .ini file.
* fix - fix errors in device file input that occur when smokeview is run from a command line (smokeview bin directory was defined improperly) (issue 217).

## Smokeview 5.0.4 (build 875) - October 25, 2007

* enhancement - Add option to toggle vent transparency. (Show/Hide>Geometry>Vents)
* enhancement - Add option to highlight data with values outside of colorbar range (Options>Shades>Colorbars)
* fix - colorbar selection (issue 126).
* fix - vent transparency .

## Smokeview 5.0.3 (build 863) - October 18, 2007

* fix - missing slice file menu entries (Issue 209).
* fix - crash when particle file reloading (Issue 203).
* maintenance - internal source clean up to remove more un-needed compiler directives.

## Smokeview 5.0.2 (build 826) - October 10, 2007

* enhancement - changed default color of first iso-surface to purple to address fire colorization detailed in Issue 196.
* maintenance - internal source clean up to remove un-needed compiler directives.

## Smokeview 5.0.1 (build 730) - October 1, 2007

enhancement - Display versioning information (svn build number, compile date, _etc._) in the help menu and when Smokeview is run at a command line.

## Smokeview 5.0.0 (build 661) - September 19, 2007

Official public release

---

[Engineering Laboratory](http://www.nist.gov/el)  
[National Institute of Standards and Technology](http://www.nist.gov)  
Gaithersburg, MD 20899

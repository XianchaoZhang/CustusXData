# Airway masks and centerline references (CustusX#54)

Test data for the CustusX centerline (thinning) filter regression tests in
`source/resource/filter/testing/cxtestAirwayCenterlines.cpp`.

## Source and license

Derived from the Dryad dataset "Data from: Airway segmentation and centerline extraction from
thoracic CT – comparison of a new method to state of the art commercialized methods"
(Reynisson et al.), https://doi.org/10.5061/dryad.mj76c, belonging to
https://doi.org/10.1371/journal.pone.0144282. The dataset is released under CC0 1.0
(https://spdx.org/licenses/CC0-1.0.html). Only airway masks and results derived from them are
stored here, no CT images.

| Folder | Dryad patient | Spacing (mm) | Why it is included |
|---|---|---|---|
| Patient_016 | Patient_016 | 0.76 × 0.76 × 0.5 | typical case |
| Patient_011 | Patient_011 | 0.70 × 0.70 × 1.25 | thick slices |
| Patient_013 | Patient_013 | 0.68 × 0.68 × 0.5 | fragmented mask: the largest piece is 84.5 % of the airways |

## Files

- `patNNN_airways.mhd/.zraw`: binary airway mask (unsigned char, 0/1). Segmented from the Dryad CT
  with the airway segmentation used in the Fraxinus workflow (Raidionics, `raidionics_LungAll.ini`,
  raidionicsrads 1.2.0, raidionicsseg 1.5.3) in FraxinusExcelsior v26.09-rc31. Cropped to the
  bounding box of all mask voxels plus 5 voxels of margin, keeping spacing and origin. The small
  separate pieces of the mask are kept, since Fraxinus passes the whole mask to the centerline
  filter.
- `patNNN_centerline.mhd/.zraw`: skeleton from the current centerline filter
  (BinaryThinningImageFilter3DFilter, ITK based Lee94 thinning), stored as unsigned char, 0/1.
- `patNNN_centerline.vtk`: centerline mesh made from that skeleton
  (`SeansVesselReg::extractPolyData`, as in Fraxinus).

The reference results were created with CustusX commit 95fcd2828 (branch cx54-remove-itk-dependency)
by the hidden Catch test case "Airway centerline references: write". To regenerate them, for example
after changing the masks, run it with the environment variable set:

    CX_WRITE_CENTERLINE_REFERENCES=1 bin/Catch "Airway centerline references: write"

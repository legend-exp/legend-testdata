# Mock _hades-metadata_

Small, public stand-in for the private
[hades-metadata](https://github.com/legend-exp/hades-metadata) repository, with
the same folder layout, holding the hardware of the HADES test stand. It
describes one test detector, the ICPC `V99001A`, in its vacuum cryostat on a
static table, with three source measurements.
[_legend-pygeom-hades_](https://github.com/legend-exp/legend-pygeom-hades)
builds the geometry from it, and _legend-simflow_ simulates it.

The germanium record of `V99001A` is in the mock _legend-metadata_
(`../legend-metadata/hardware/detectors/germanium/diodes`), where
_legend-pygeom-hades_ reads it.

All files come from the public dummy geometry of _legend-pygeom-hades_
(v1.0.0):

- `hardware/cryostat/V99001A`: dimensions of the cryostat, the detector holder
  and the wrap, and the positions of holder, wrap and detector in the cryostat.
  The dummy values of `src/pygeomhades/configs/dummy/cryostat/V99000A`, with
  the detector name changed.
- `hardware/setup`, `hardware/sources`, `hardware/source_holders`: bottom plate,
  lead castles and their validity, table exceptions, radioactive sources and
  source holders. Unchanged copies of `src/pygeomhades/configs/dummy`.
- `hardware/configuration/V99001A/c1`: one run each of `ba_HS4_top_dlt`,
  `am_HS6_top_dlt` and `th_HS2_top_psa`, all on table 2 (`efb2`). The run
  fields come from `tests/dummy_prod/c1` of _legend-pygeom-hades_, with the
  detector name changed. The run information that the geometry does not use
  (DAQ settings, elog, high voltage, live time, start time, shifter) has
  made-up values in the format of the real files. A run is selected with
  `run_key: V99001A-c1-<measurement>-run0001`.

The germanium record is the dummy ICPC of _legend-pygeom-hades_
(`src/pygeomhades/configs/dummy/diodes/V99000A`), which fits the dummy
cryostat, with the name changed and a production order and slice added. The
other detectors of the mock _legend-metadata_ are too large for this cryostat.

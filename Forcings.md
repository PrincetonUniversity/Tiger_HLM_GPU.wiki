Meteorological forcing data (e.g., precipitation, temperature) are supplied via NetCDF files and mapped to stream network locations using a lookup table. The forcing inputs are specified in the configuration file (config.yaml) under the forcings section. These inputs drive the model’s processes such as snow accumulation/melt, evapotranspiration, and runoff generation.

The model expects forcing data to be organized as 3D variables in the form [time, lat, lon]. A separate CSV file maps each stream to the corresponding grid cell (latitude, longitude indices).

---

### Forcing Inputs

The model expects the following forcing variables:

* **`pr`** (Precipitation)

  * **Source File:** `pr_hourly_AORC_{year}.nc`
  * **Variable Name in NetCDF:** `pr`
  * **Resolution:** Hourly (`1h`)
  * **Role:** Provides rainfall or snowfall depending on air temperature. Internally scaled from `mm/hr` to `m/min`.

* **`t2m`** (Air Temperature)

  * **Source File:** `t2m_daily_avg_AORC_{year}.nc`
  * **Variable Name in NetCDF:** `t2m`
  * **Resolution:** Daily (`24h`)
  * **Role:** Controls snow accumulation and melt (compared against `t_thres` and `0°C`).

---

### Lookup Tables

Each forcing variable uses its own lookup file to map **stream IDs** to **grid cells** in the NetCDF datasets. These CSVs ensure that each stream link receives data from the correct AORC grid point.

* **Precipitation Mapping:**
  `Stony_Brook_pr_AORC_lookup.csv`

* **Temperature Mapping:**
  `Stony_Brook_t2m_AORC_lookup.csv`

**CSV Columns:**

* `stream` — Stream ID
* `lat_index` — Latitude grid index
* `lon_index` — Longitude grid index

Example:

```csv
stream,lat_index,lon_index
420558772,110,215
420557886,112,216
```

---

### Configuration in `config.yaml`

The configuration provided supports **automatic detection of time chunks** and uses the AORC data as follows:

```yaml
forcings:
  type: "netcdf"                     
  path: "../data/Stony_Brook/"       
  time_chunking: true                # Automatic chunk size calculation

  variables:
    - name: "pr"
      file: "pr_hourly_AORC_{year}.nc"
      var_name: "pr"
      time_resolution: "1h"
      required: true

    - name: "t2m"
      file: "t2m_daily_avg_AORC_{year}.nc"
      var_name: "t2m"
      time_resolution: "24h"
      required: true
```

The lookup mappings are configured under:

```yaml
forcing_mappings:
  path: "."
  variables:
    - name: "pr"
      file: "Stony_Brook_pr_AORC_lookup.csv"
    - name: "t2m"
      file: "Stony_Brook_t2m_AORC_lookup.csv"
```

---

### Example Workflow

1. For each stream, the model uses lookup files to identify the correct grid cell from the forcing datasets.
2. Forcing data is loaded **chunk by chunk** from the NetCDF files to minimize memory usage.
3. Variables are transferred to the GPU and used by the solver kernels (`d_forc_data`, `c_forc_dt`, `c_forc_nT`) for time-stepped simulation.

# Testing WRF compilation
All files needed for a test simulation are stored in scylla

`/work/shared/wrf/data`

The steps include

* Preprocess ECMWF or GFS met data
* Process land terrain and land use for UK domain
* Launch simulation

The steps in running WRF are summarised as (as the triggers in the WRF ROSE suite part of WCOOF)

write_wps_namelist => run_ungrib => run_metgrid => write_run_namelist => adjust_soil_levels => run_real => run_wrf


## Preprocess GFS model output
The first step after downloading the GFS output is to write the WPS namelist
```bash
default = 	sed -i "s/start_date.*/start_date = '${YESTERDAY_WPS}','${YESTERDAY_WPS}','${YESTERDAY_WPS}',/g" namelist.wps;
			sed -i "s/end_date.* /end_date   = '${TOMORROW_WPS}','${TOMORROW_WPS}','${TOMORROW_WPS}',/g" namelist.wps;
			sed -i "s/interval_seconds.*/interval_seconds = 10800/g" namelist.wps;
			sed -i "s/opt_metgrid_tbl_path.*/opt_metgrid_tbl_path         = '${ROSE_DATA}'/g" namelist.wps;
			cp namelist.wps ${ROSE_DATAC};
```
The land use and topography data are in 

`/users/modellers/pica/Data/WRF/WPS/geog`
These are from 2013 so could be updated at some point if necessary.

Common WRF templates and scripts can be found in 

```bash
/data/sthenno1/backup/pica/models/fvcom-projects/mycoast/run/wrf/
/data/sthenno1/backup/pica/models/WRF/pml-uk-wrf/grids/
and in Ceto
~/Models/WRF_common/
```


|Model            |sia_direct|sia_areacell|sia_cdo|Halo  |ERROR                                 |Model Center       |
|-----------------|----------|------------|-------|------|--------------------------------------|-------------------|
|ACCESS-CM2       |  ✓       |✓           |✓      |      |                                      |CSIRO-ARCCSS       |
|ACCESS-ESM1-5    |  ✓       |✓           |✓      |      |                                      |CSIRO              |
|AWI-CM-1-1-MR    |  ✓       |❌           |❌      |      |no siconc                             |AWI                |
|AWI-ESM-1-1-LR   |  ✓       |❌           |✓      |      |                                      |AWI                |
|BCC-CSM2-MR      |❌         |✓           |❌      |      |cdo: Cell corner coordinates missing  |BCC                |
|BCC-ESM1         |❌         |✓           |❌      |      |cdo: Cell corner coordinates missing  |BCC                |
|CAMS-CSM1-0      |❌         |✓           |✓      |Shadow|                                      |CAMS               |
|CanESM5          |❌         |✓           |✓      |      |                                      |CCCma              |
|CanESM5-CanOE    |❌         |🟠          |🟠     |      |areacellos don’t match siconc gridsize|CCCma              |
|CAS-ESM2-0       |❌         |❌           |✓      |      |                                      |CAS                |
|CESM2            |  ✓       |✓           |✓      |      |                                      |NCAR               |
|CESM2-FV2        |  ✓       |✓           |✓      |      |                                      |NCAR               |
|CESM2-WACCM      |  ✓       |✓           |✓      |      |                                      |NCAR               |
|CESM2-WACCM-FV2  |  ✓       |✓           |✓      |      |                                      |NCAR               |
|CIESM            |❌         |✓           |🟠     |      |Numeric conversion not representable  |THU                |
|CMCC-CM2-HR4     |❌         |🟠          |✓      |      |areacellos don’t match siconc gridsize|CMCC               |
|CMCC-CM2-SR5     |❌         |🟠          |✓      |      |areacellos don’t match siconc gridsize|CMCC               |
|CMCC-ESM2        |❌         |🟠          |✓      |      |areacellos don’t match siconc gridsize|CMCC               |
|CNRM-CM6-1       |  ✓       |✓           |✓      |Shadow|                                      |CNRM-CERFACS       |
|CNRM-CM6-1-HR    |  ✓       |✓           |✓      |      |                                      |CNRM-CERFACS       |
|CNRM-ESM2-1      |  ✓       |✓           |✓      |Shadow|                                      |CNRM-CERFACS       |
|E3SM-1-0         |❌         |✓           |✓      |Shadow|                                      |E3SM-Project       |
|E3SM-1-1         |❌         |❌           |✓      |      |                                      |E3SM-Project       |
|E3SM-1-1-ECA     |❌         |❌           |✓      |      |                                      |E3SM-Project       |
|EC-Earth3        |❌         |✓           |✓      |double|                                      |EC-Earth-Consortium|
|EC-Earth3-AerChem|❌         |✓           |✓      |      |                                      |EC-Earth-Consortium|
|EC-Earth3-CC     |❌         |✓           |✓      |      |                                      |EC-Earth-Consortium|
|EC-Earth3-LR     |❌         |✓           |✓      |      |                                      |EC-Earth-Consortium|
|EC-Earth3-Veg    |❌         |✓           |✓      |double|                                      |EC-Earth-Consortium|
|EC-Earth3-Veg-LR |❌         |✓           |✓      |      |                                      |EC-Earth-Consortium|
|FGOALS-f3-L      |❌         |✓           |🟠     |      |cdo: Cell corner coordinates missing  |CAS                |
|FGOALS-g3        |❌         |✓           |🟠     |      |cdo: Cell corner coordinates missing  |CAS                |
|FIO-ESM-2-0      |❌         |✓           |✓      |      |                                      |FIO-QLNM           |
|GFDL-CM4         |❌         |✓           |✓      |yes   |                                      |NOAA-GFDL          |
|GFDL-ESM4        |❌         |✓           |✓      |yes   |                                      |NOAA-GFDL          |
|GISS-E2-1-G      |❌         |✓           |✓      |      |                                      |NASA-GISS          |
|GISS-E2-1-G-CC   |❌         |❌           |✓      |      |                                      |NASA-GISS          |
|GISS-E2-1-H      |❌         |✓           |✓      |      |                                      |NASA-GISS          |
|GISS-E2-2-G      |❌         |❌           |✓      |      |                                      |NASA-GISS          |
|HadGEM3-GC31-LL  |❌         |✓           |✓      |      |                                      |MOHC               |
|HadGEM3-GC31-MM  |❌         |✓           |✓      |      |                                      |MOHC               |
|ICON-ESM-LR      |  ✓       |✓           |✓      |      |                                      |MPI-M              |
|INM-CM4-8        |  ✓       |✓           |✓      |      |                                      |INM                |
|INM-CM5-0        |  ✓       |✓           |✓      |Shadow|                                      |INM                |
|IPSL-CM5A2-INCA  |❌         |✓           |✓      |      |                                      |IPSL               |
|IPSL-CM6A-LR     |  ✓       |✓           |✓      |      |                                      |IPSL               |
|IPSL-CM6A-LR-INCA|❌         |❌           |✓      |yes   |                                      |IPSL               |
|KIOST-ESM        |❌         |✓           |✓      |yes   |                                      |KIOST              |
|MCM-UA-1-0       |❌         |❌           |❌      |      |no siconc                             |UA                 |
|MIROC-ES2L       |❌         |🟠          |✓      |      |area & SIC on different grid types    |MIROC              |
|MIROC6           |❌         |✓           |✓      |      |                                      |MIROC              |
|MPI-ESM-1-2-HAM  |  ✓       |✓           |✓      |Shadow|                                      |DKRZ               |
|MPI-ESM1-2-HR    |  ✓       |✓           |✓      |Shadow|                                      |MPI-M              |
|MPI-ESM1-2-LR    |  ✓       |✓           |✓      |Shadow|                                      |MPI-M              |
|MRI-ESM2-0       |  ✓       |✓           |✓      |Shadow|                                      |MRI                |
|NESM3            |❌         |❌           |✓      |      |                                      |NUIST              |
|NorCPM1          |❌         |✓           |✓      |      |                                      |NCC                |
|NorESM1-F        |❌         |🟠          |✓      |      |areacellos don’t match siconc gridsize|NCC                |
|NorESM2-LM       |  ✓       |🟠          |✓      |yes   |areacellos don’t match siconc gridsize|NCC                |
|NorESM2-MM       |  ✓       |🟠          |✓      |double|areacellos don’t match siconc gridsize|NCC                |
|SAM0-UNICON      |❌         |✓           |✓      |      |                                      |SNU                |
|TaiESM1          |❌         |✓           |✓      |      |                                      |AS-RCEC            |
|UKESM1-0-LL      |❌         |✓           |✓      |      |                                      |MOHC and NIMS-KMA  |

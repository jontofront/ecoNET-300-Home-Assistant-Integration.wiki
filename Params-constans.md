# Info
In econet `ECOMAX_850P_TYPE = 0` `ECOMAX_850i_TYPE = 1`

## 
> `var PARAMETERS_CONN = {`
>     `"tempCO": ["CO_TEMP_SET", "CO_TEMP_SET"],`
>     `"tempCWU": ["CWU_SET_TEMP", "CWU_SET_TEMP"],`
>     `"mixerTemp1": ["MIX_SET_TEMP_1", "SET_TEMP_H_1"],`
>     `"mixerTemp2": ["MIX_SET_TEMP_2", "SET_TEMP_H_2"],`
>     `"mixerTemp3": ["MIX_SET_TEMP_3", "SET_TEMP_H_3"],`
>     `"mixerTemp4": ["MIX_SET_TEMP_4", "SET_TEMP_H_4"],`
>     `"mixerTemp5": ["MIX_SET_TEMP_5", "SET_TEMP_H_5"],`
>     `"mixerTemp6": ["MIX_SET_TEMP_6", "SET_TEMP_H_6"],`
>     `"mixerTemp7": ["MIX_SET_TEMP_7", "SET_TEMP_H_7"],`
>     `"mixerTemp8": ["MIX_SET_TEMP_8", "SET_TEMP_H_8"],`
>     `"T2": ["TzCWU"]` },
.....

RM_PARAMETERS_CONN = {
    
    "tempCO": "1280",

    "tempCWU": "1281",

    "mixerTemp1": "1287",

    "mixerTemp2": "1288",

    "mixerTemp3": "1289",

    "mixerTemp4": "1290",

    "mixerTemp5": "1291",

    "mixerTemp6": "1292"

};



# Edit prams
## Heating curve. mixer 1
http://IP/econet/rmNewParam?&newParamIndex=83&newParamValue=0.6

`paramIndex:"83"`
`paramValue: "0.7"`
`result: "OK"`
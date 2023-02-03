Hearingconcludedontime? = IF(
        ISNUMBER(Raw_Data2[Panel Member Cancelled Date]), 
        IF(Raw_Data2[Panel Member Cancelled Date] > 0, 
            "Cancelled", 
            IF(Raw_Data2[Hearing To] = Raw_Data2[Actual Hearing End Date], 
                "On time", 
                IF(Raw_Data2[Hearing To] > Raw_Data2[Actual Hearing End Date], 
                    "Early", 
                    "Later"
                )
            )
        ), 
        "Unknown"
    )



=IF($D2>0,"Cancelled",IF($L2=$N2,"On time",IF($L2>$N2,"Early","Later")))
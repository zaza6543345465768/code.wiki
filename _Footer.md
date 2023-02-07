DJoined = dff_regrandcon.crossJoin(df2_postalcode)
matched_data=DJoined.withColumn("score",MatchUDF(F.col("Primary_Address_City2"),F.col("place20nm2")))
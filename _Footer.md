matched_data=dff_regrandcon.alias('xrt').join(df2_postalcode.alias('xrtx'),col('xrt.Primary_Address_City')==col('xrtx.place20nm'))\
.select("xrt.*","xrtx.*")
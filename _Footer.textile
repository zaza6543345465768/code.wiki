#Import Lib
from fuzzywuzzy import fuzz
from pyspark.sql.functions import col
from pyspark.sql.functions import udf
from pyspark.sql.types import StringType
from pyspark.sql.functions import current_date

# #Read Files
# df1 = read("FUZZY.Roster")
# df2 = read("FUZZY.Customer")

# # Get Column Names in Data Frame
# df1.columns
# df2.columns

# Create Temp Views
df1_temp = df1_regrandcon.createOrReplaceTempView("df1_regrandcon")
df2_temp = df2_postalcode.createOrReplaceTempView("df2_postalcode")

# Join
# df = spark.sql("select df1.Gpoid as Matched_id, df1.Address1, df2.* from df2 CROSS JOIN df1 ON df1.State_Province = df2.Region_State_Province_County AND df1.Postal_Code = df2.Postal_Code")
# incorta.show(df)


dvf = spark.sql("select df1_regrandcon.registrant_id,df1_regrandcon.Work_PostalCode2, df1_regrandcon.Work_PostalCode,  df2_postalcode.pcd,  df2_postalcode.pcd2   from df2_postalcode CROSS JOIN df1_regrandcon  ON df1_regrandcon.Work_PostalCode2 = df2_postalcode.pcd2")


# Apply Fuzzy Function
def matchstring(s1,s2):
    return fuzz.token_sort_ratio(s1,s2)
MatchUDF = udf(matchstring,StringType())

# Add columns and filter score more than 80
dvf = dvf.withColumn("similarity_score", MatchUDF(col("Work_PostalCode2"),col("pcd2"))).withColumn("run_date", current_date())
dvf = dvf.filter(dvf.similarity_score >90)
# dvf = df.drop(col("Address1"))
dvf.show()

# # Save Data Frame
# save(df)
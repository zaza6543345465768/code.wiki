import pyspark.sql.functions as F
import pyspark.sql.types as T
from fuzzywuzzy import fuzz
from pyspark.sql.types import ArrayType, StructField, StructType, StringType, IntegerType, LongType
from pyspark.sql.functions import udf, col

def matchstring(s1,s2):
    return fuzz.ratio(s1,s2)
MatchUDF = udf(matchstring,IntegerType())


similarity_threshold = 90
df_joined = dff_regrandcon.alias("df1").join(df2_postalcode.alias("df2"), (MatchUDF(col("df1.Primary_Address_City2"),\
col("df2.place20nm2")) > similarity_threshold))
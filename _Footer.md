from diff_match_patch import diff_match_patch
from pyspark.sql.functions import udf, col
from pyspark.sql.types import DoubleType

def levenshtein_distance(text1,text2):
    if text1 is None or text2 is None:
        return 0
    else:
        print("start")
        print(text1)
        print(text2)
        dmp = diff_match_patch()
        dmp.Diff_Timeout = 0.0    
        diff = dmp.diff_main(text1, text2, False)
        print("start")
        print(text1)
        print(text2)
        common_text = sum([len(txt) for op, txt in diff if op == 0])
        text_length = max(len(text1), len(text2))
        sim = common_text / text_length    
    
        return sim
    

levenshtein_udf = udf(levenshtein_distance, DoubleType())


from pyspark.sql.functions import coalesce

#dff_regrandcon = dff_regrandcon.withColumn("Primary_Address_City2",coalesce(col("Primary_Address_City2"),F.lit("")))
#df2_postalcode = df2_postalcode.withColumn("place20nm2",coalesce(col("place20nm2"),F.lit("")))

# Join the two dataframes on the fuzzy match
similarity_threshold = 0.9
df_joined = dff_regrandcon.alias("df1").join(df2_postalcode.alias("df2"), (levenshtein_udf(col("df1.Primary_Address_City2"),\
 col("df2.place20nm2")) > similarity_threshold))

# Select columns from both dataframes

matched_data=df_joined.select("df1.registrant_id","df1.Primary_Address_City2","df1.Primary_Address_City","df1.Primary_Address_City2"\
,"df1.Work_PostalCode","df1.Work_PostalCode2","df1.pcd","df1.pcd2","df2.place20nm","df2.eer20nm","df2.place20nm2"\
,"df2.eer20nm","df2.ctry20nm",levenshtein_udf(col("df1.Primary_Address_City2"), col("df2.place20nm2")).alias("levenshtein_distance"))\









TypeError: Invalid argument, not a string or column: [1] of type <class 'list'>. For column literals, use 'lit', 'array', 'struct' or 'create_map' function.

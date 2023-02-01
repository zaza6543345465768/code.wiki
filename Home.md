from pyspark.sql.functions import expr, split, hash
from pyspark.ml.feature import NGram

# Tokenize the columns
df1 = df1.withColumn("col_a_tokens", split(df1["col a"], " "))
df2 = df2.withColumn("col_d_tokens", split(df2["col d"], " "))

# Apply n-grams
ngram = NGram(n=3, inputCol="col_a_tokens", outputCol="col_a_ngrams")
df1 = ngram.transform(df1)

ngram = NGram(n=3, inputCol="col_d_tokens", outputCol="col_d_ngrams")
df2 = ngram.transform(df2)

# Compute the Jaccard similarity
df1 = df1.withColumn("col_a_hashes", hash(expr("concat_ws(' ', col_a_ngrams)")))
df2 = df2.withColumn("col_d_hashes", hash(expr("concat_ws(' ', col_d_ngrams)")))

df_joined = df1.crossJoin(df2).where(expr("jaccard(col_a_hashes, col_d_hashes) >= 0.8"))

# Select relevant columns and rename columns
result = df_joined.select(
  df1["col a"].alias("col a"),
  df2["col d"].alias("col d"),
  expr("jaccard(col_a_hashes, col_d_hashes)").alias("similarity")
)

# Join the result with both dataframes to get all columns
result = result.join(df1, on="col a").join(df2, on="col d")






























from pyspark.sql.functions import udf, split, array_intersect, size, array

# Define a user-defined function to calculate the Jaccard similarity
jaccard = udf(lambda x, y: float(size(array_intersect(x, y))) / float(size(array(x + y))))

# Tokenize the columns
df1 = df1.withColumn("col_a_tokens", split(df1["col a"], " "))
df2 = df2.withColumn("col_d_tokens", split(df2["col d"], " "))

# Compute the Jaccard similarity
df_joined = df1.crossJoin(df2).where(jaccard(df1["col_a_tokens"], df2["col_d_tokens"]) >= 0.8)

# Select relevant columns and rename columns
result = df_joined.select(
  df1["col a"].alias("col a"),
  df2["col d"].alias("col d"),
  jaccard(df1["col_a_tokens"], df2["col_d_tokens"]).alias("similarity")
)

# Join the result with both dataframes to get all columns
result = result.join(df1, on="col a").join(df2, on="col d")

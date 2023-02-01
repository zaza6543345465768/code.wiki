from pyspark.sql.functions import expr
from pyspark.ml.feature import Tokenizer, NGram

# Tokenize the columns
df1 = df1.withColumn("col_a_tokens", expr("split(col a, ' ')"))
df2 = df2.withColumn("col_d_tokens", expr("split(col d, ' ')"))

# Apply n-grams
df1 = df1.withColumn("col_a_ngrams", expr("ngrams(col_a_tokens, 3)"))
df2 = df2.withColumn("col_d_ngrams", expr("ngrams(col_d_tokens, 3)"))

# Compute the Jaccard similarity
df1 = df1.withColumn("col_a_hashes", expr("hash(concat_ws(' ', col_a_ngrams))"))
df2 = df2.withColumn("col_d_hashes", expr("hash(concat_ws(' ', col_d_ngrams))"))

df_joined = df1.crossJoin(df2).where(expr("jaccard(col_a_hashes, col_d_hashes) >= 0.8"))

# Select relevant columns and rename columns
result = df_joined.select(
  df1["col a"].alias("col a"),
  df2["col d"].alias("col d"),
  expr("jaccard(col_a_hashes, col_d_hashes)").alias("similarity")
)

# Join the result with both dataframes to get all columns
result = result.join(df1, on="col a").join(df2, on="col d")

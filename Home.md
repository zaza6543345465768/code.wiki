from pyspark.ml import Pipeline
from pyspark.ml.feature import StopWordsRemover, Tokenizer, NGram, HashingTF, MinHashLSH, RegexTokenizer, SQLTransformer





from pyspark.ml.feature import Tokenizer, NGram, HashingTF, MinHashLSH

# Tokenize the columns
tokenizer = Tokenizer(inputCol="col a", outputCol="col_a_tokens")
df1_tokenized = tokenizer.transform(df1)
tokenizer = Tokenizer(inputCol="col d", outputCol="col_d_tokens")
df2_tokenized = tokenizer.transform(df2)

# Apply n-grams
ngram = NGram(n=3, inputCol="col_a_tokens", outputCol="col_a_ngrams")
df1_ngrammed = ngram.transform(df1_tokenized)
ngram = NGram(n=3, inputCol="col_d_tokens", outputCol="col_d_ngrams")
df2_ngrammed = ngram.transform(df2_tokenized)

# HashingTF and MinHashLSH
hashingTF = HashingTF(inputCol="col_a_ngrams", outputCol="col_a_hashes")
df1_hashed = hashingTF.transform(df1_ngrammed)
hashingTF = HashingTF(inputCol="col_d_ngrams", outputCol="col_d_hashes")
df2_hashed = hashingTF.transform(df2_ngrammed)

lsh = MinHashLSH(inputCol="col_a_hashes", outputCol="hashes", numHashTables=5)
model = lsh.fit(df1_hashed)

# Perform the fuzzy match
similarities = model.approxSimilarityJoin(df2_hashed, df1_hashed, threshold=0.8, distCol="JaccardDistance")

# Extract the relevant columns
result = similarities.select(
  similarities.col("datasetA.col a").alias("col a"),
  similarities.col("datasetB.col d").alias("col d"),
  similarities.col("JaccardDistance").alias("similarity")
)

# Join the result with both dataframes to get all columns
result = result.join(df1, on="col a").join(df2, on="col d")

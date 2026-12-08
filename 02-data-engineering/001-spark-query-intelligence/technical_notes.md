# Technical learning notes

## Questions to answer
1. How does Spark resolve attributes and types during analysis?
2. Which rules change the optimized logical plan?
3. What determines physical join selection?
4. How do shuffle, skew and partition sizes affect performance?
5. How can AQE use runtime statistics to revise a plan?
6. How does Photon differ from an optimizer?

## Evidence
Record actual plan excerpts, observed runtime operators and query profile metrics. Distinguish observations from hypotheses. Do not infer an AQE speedup from hint comparisons.

## Sources
- https://docs.databricks.com/aws/en/optimizations/aqe
- https://spark.apache.org/docs/latest/sql-performance-tuning.html
- https://docs.databricks.com/aws/en/compute/serverless/limitations

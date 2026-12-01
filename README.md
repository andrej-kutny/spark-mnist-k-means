# Parallel K-Means on MNIST with Apache Spark

Serial and Spark RDD-parallel implementations of K-Means clustering on an augmented MNIST dataset
(500,000 handwritten digits, 784 pixels each), with a scalability and NumPy-vectorization study.

Practical Assessment Task 2 of **Massively Parallel Machine Learning**, taught by Prof. Alberto Mozo
(Computer Systems Department, Universidad Politécnica de Madrid), part of the EIT Digital Master School
Master's Programme in Digital Innovation: Data Science.

## Contents

| File | What |
|---|---|
| [1-serial-kmeans.ipynb](1-serial-kmeans.ipynb) | Serial K-Means (pandas/NumPy, loop over centroids) |
| [2-parallel-kmeans.ipynb](2-parallel-kmeans.ipynb) | Parallel K-Means using only `map`, `filter`, `reduceByKey`, `mapValues`, `first`, `collect`, `count`, `cache`, broadcast |
| [3-experiments.ipynb](3-experiments.ipynb) | Performance/speedup vs. workers, vectorized vs. loop assignment for K = 5..25 |
| [docs/](docs/) | Assignment statement |
| `data/` | Dataset (not committed, see below) |

## Running

Requires Python 3 and Java (for Spark):

```bash
pip install -r requirements.txt
```

Put `mnist_0.5M.csv` (from the course Moodle, ~900 MB) in `data/` and run the notebooks from the repository root.

## License

Code: [MIT](LICENSE). The assignment statement in `docs/` belongs to its authors at UPM.

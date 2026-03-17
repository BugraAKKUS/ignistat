# ignistat
Fast statistical inference for Python, powered by Rust. Bootstrap resampling, permutation testing, and Monte Carlo methods with significant speedups over scipy.stats.
# ignistat

**Fast statistical inference for Python, powered by Rust.**

*ignistat* (from Latin *ignis*, fire) is a Rust-backed Python library for computationally intensive statistical methods — bootstrap resampling, permutation testing, and Monte Carlo inference. It is designed as a high-performance alternative to the resampling and hypothesis testing functions found in `scipy.stats`, with a familiar and minimal API.

> **Status:** ignistat is in early development. The API is not yet stable. Contributions and feedback are welcome.

---

## Motivation

Statistical resampling methods like bootstrapping and permutation testing are powerful, assumption-free tools for inference. However, they are inherently computation-heavy — a single analysis may require tens of thousands of iterations over a full dataset.

Existing Python implementations rely on interpreted loops or general-purpose NumPy operations, which become bottlenecks at scale. ignistat addresses this by implementing the core computational routines in Rust, compiled as a native Python extension via PyO3. The result is significant speedups on large datasets while maintaining a clean, Pythonic interface.

## Planned Features

- **Bootstrap confidence intervals** — BCa, percentile, and basic methods
- **Permutation tests** — independent, paired, and correlation-based
- **Monte Carlo hypothesis testing** — flexible user-defined test statistics
- **Parallel execution** — multi-threaded resampling via Rayon
- **Familiar API** — designed to feel natural alongside scipy and NumPy

## Target API

```python
import ignistat

# Bootstrap confidence interval
result = ignistat.bootstrap(data, statistic="mean", n_resamples=10_000, method="bca")
print(result.confidence_interval)
print(result.standard_error)

# Two-sample permutation test
p = ignistat.permutation_test(
    sample_a, sample_b,
    statistic="mean_diff",
    n_resamples=50_000,
    alternative="two-sided"
)
print(p.pvalue)
```

## Technical Stack

| Layer | Technology |
|-------|------------|
| Core engine | Rust |
| Python bindings | PyO3 + maturin |
| Parallelism | Rayon |
| Python interface | NumPy-compatible arrays |
| Distribution | PyPI (wheels for Linux, macOS, Windows) |

## Roadmap

- [x] Project setup and naming
- [ ] Rust core: bootstrap mean with BCa correction
- [ ] PyO3 bindings and maturin build pipeline
- [ ] Benchmark against `scipy.stats.bootstrap`
- [ ] Permutation test (independent two-sample)
- [ ] CI/CD with cross-platform wheel builds
- [ ] PyPI release (`pip install ignistat`)
- [ ] Documentation site
- [ ] Extended statistics: median, variance, correlation
- [ ] User-defined statistic functions

## Why the Name

*Ignis* is Latin for fire — the element that transforms raw iron into steel. Just as fire forges strong metal through repeated heating, ignistat forges reliable statistical inference through thousands of computational resamplings. The name also nods to Rust, the language powering the library.

## License

MIT

## Author

Bugra Akkus — [@BugraAKKUS](https://github.com/BugraAKKUS)

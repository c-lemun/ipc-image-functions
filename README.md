# Computing proximal points of image functions

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TU_USUARIO/ipc-image-functions/blob/main/IPC_experiments.ipynb)

Code for the numerical experiments of

> C. Lemun and C. Sagastizábal, *Computing Proximal Points of Image Functions*.

The notebook implements Algorithm 1 (**IPC**), a minimal two-cut bundle method that computes the
proximal point of an infimal postcomposition (image function) $h = L \triangleright f$ using only a
preimage oracle for $f$, and compares it with direct solvers (Cholesky, damped Newton) and
iterative solvers (conjugate gradient, truncated Newton).

## Contents

| File | Description |
|---|---|
| `IPC_experiments.ipynb` | Algorithm 1, test instances, competing methods and the experiments of Section 5 |
| `results/` | CSV files with the raw timings (one row per instance, method and tolerance) |
| `figures/` | Figures of the paper (`times_all.pdf`) and supplementary figures |

## Running

Click the *Open in Colab* badge above, or run it locally:

```bash
pip install -r requirements.txt
jupyter notebook IPC_experiments.ipynb
```

The notebook produces:

- **Table 1:** median time for $\mu \in \{0.01, 0.1, 1, 10, 100\}$, $n = 2000$;
- **Table 2:** median time for $n \in \{250, 500, 1000, 2000, 4000, 8000\}$, $\mu = 100$;
- **Figure 1:** the four panels (QF and NQ, versus $\mu$ and versus $n$) with a common legend;
- the LaTeX code of both tables, in the format used in the paper.

If the CSV files in `results/` exist, set `RERUN_A = False` and `RERUN_B = False` to reload them
instead of rerunning the experiments. A full run takes about 1–1.5 hours on Google Colab.

## Measurement protocol

- 20 instances per configuration, generated from fixed seeds (`numpy.random.default_rng(seed)`,
  seeds `0, ..., 19`), so the problem data are identical on every machine.
- CG, NCG and IPC are timed until the true relative error $\|x-p\|/\|\hat x-p\|$ falls below
  $10^{-3}$ and $10^{-6}$; each one is run 5 times per instance and the minimum time is kept.
  The computation of the error is not included in the measured time.
- The direct solvers (CHOL, DN) are run once per instance, after the iterative methods, so that
  the dense matrix never runs right before an iterative method. For $n \ge 4000$ they are run on
  the first 5 instances only.
- The case $(\mu, n) = (100, 2000)$ is computed once and shared by both tables.
- Timings depend on the hardware. The results in the paper were obtained on Google Colab
  (Intel Xeon CPU @ 2.00 GHz, one physical core, 12 GB RAM) with Python 3, NumPy and SciPy.

## Citation

If you use this code, please cite the paper:

```bibtex
@article{LemunSagastizabal,
  author = {Lemun, Catherine and Sagastiz{\'a}bal, Claudia},
  title  = {Computing Proximal Points of Image Functions},
  note   = {Preprint}
}
```

## License

MIT, see `LICENSE`.

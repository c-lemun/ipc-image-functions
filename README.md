# Computing proximal points of image functions

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/c-lemun/ipc-image-functions/blob/main/IPC_experiments.ipynb)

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

The CSV files in `results/` contain the timings reported in the paper. By default (`RERUN_A = False`,
`RERUN_B = False`) the notebook reloads them and reproduces the tables and figure; set both flags to
`True` to rerun the experiments. A full run takes about 30–40 minutes on Google Colab.

## Measurement protocol

- 20 instances per configuration, generated from fixed seeds (`numpy.random.default_rng(seed)`,
  seeds `0, ..., 19`), so the problem data are identical on every machine.
- For each instance, the direct solver (CHOL / DN) is run first, then the iterative solver
  (CG / NCG) and IPC; each method is run once. For $n \ge 4000$ the direct solvers are run on the
  first 5 instances only.
- CG, NCG and IPC are timed until the true relative error $\|x-p\|/\|\hat x-p\|$ falls below
  $10^{-3}$ and $10^{-6}$; CHOL and DN are run to machine precision.
- The case $(\mu, n) = (100, 2000)$ is computed once, in the first experiment, and reused in the
  second one, so the row $n = 2000$ of Table 2 equals the row $\mu = 100$ of Table 1.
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

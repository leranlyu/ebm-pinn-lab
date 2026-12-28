# EBM PINN Lab — 5D PINN Surrogate

Interactive demo of a 5D physics-informed neural network surrogate for energy-balance semiconductor device simulation: **[https://leranlyu.github.io/ebm-pinn-lab/](https://leranlyu.github.io/ebm-pinn-lab/)**

- Worst field error: 0.46%
- Mean error: 0.48% over 12 held-out ATLAS cases
- ~390x faster per case than ATLAS (145 s vs 0.37 s for 1,000 points, Node 24 shared cloud CPU)

The demo is a single self-contained `index.html` with the model weights embedded — it runs directly in the browser, no server or installation needed.

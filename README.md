# Advanced statistical estimation: Monte Carlo, MCMC and variational inference

Four labs of the Advanced Statistical Estimation course at Centrale Lille, worked through as self-study, going from sampling random variables to Bayesian inference: Monte Carlo methods, a Metropolis-Hastings sampler, a Gibbs sampler for the Bayesian LASSO, and variational inference in Latent Dirichlet Allocation.

**Report (in French, 3 pages): [report/report_bayesian_statistics.pdf](report/report_bayesian_statistics.pdf)**

![Metropolis-Hastings chain and posterior distribution of a Bayesian logistic regression](docs/mcmc-posterior.png)

## Highlights

- **Random variable generation**: inverse transform, Box-Muller, Cholesky, acceptance-rejection, with the curse of dimensionality made explicit (acceptance probability 0.82 in 1D, 2 × 10⁻⁹ in 100D).
- **Monte Carlo and importance sampling**: π estimated with the CLT spread checked (0.01657 observed vs 0.01642 predicted), and a **139-fold variance reduction** on a Gaussian tail probability.
- **Metropolis-Hastings** for a Bayesian logistic regression: effect of the proposal width and of the starting point, posterior mean −2.309 with a 95% credible interval.
- **Gibbs sampler for the Bayesian LASSO** on the diabetes dataset, with posterior predictive distribution and the shrinkage effect of λ.
- **LDA with online variational inference** on 11,314 20 Newsgroups posts: topic interpretation and document-topic mixtures.

## Contents

| Lab | Topic | Main concepts |
|---|---|---|
| [Lab 1](lab1/lab1.ipynb) | Random variable generation | inverse transform, Box-Muller, Cholesky, acceptance-rejection, Monte Carlo, importance sampling |
| [Lab 2](lab2/lab2.ipynb) | MCMC (part 1), Metropolis-Hastings | random-walk proposal, burn-in, trace plots, MMSE, credible interval |
| [Lab 3](lab3/lab3.ipynb) | MCMC (part 2), Gibbs sampling | Bayesian LASSO, conditional distributions, posterior predictive, shrinkage |
| [Lab 4](lab4/lab4.ipynb) | Variational inference | Latent Dirichlet Allocation, bag of words, topics, document-topic proportions |

## Repository layout

```text
.
├── lab1/lab1.ipynb
├── lab2/lab2.ipynb
├── lab3/lab3.ipynb
├── lab4/lab4.ipynb             # 20 Newsgroups is downloaded by scikit-learn on first run
├── docs/                       # Figures used in this README
└── requirements.txt
```

## Run it

```bash
pip install -r requirements.txt
jupyter notebook lab1/lab1.ipynb
```

Open each notebook from its own folder and run the cells in order. All outputs and figures are saved; fitting LDA on the full corpus in Lab 4 takes a few minutes.

## Context

Self-study based on the Advanced Statistical Estimation course material, Centrale Lille. The lab statements come from the course; the answers, code and analysis are my own. The two reference papers are included for convenience and remain the property of their authors. More on my [portfolio](https://ugo-roccamatisi.github.io).

## Gallery

| | |
|---|---|
| ![Monte Carlo estimation of pi](docs/monte-carlo-pi.png) | ![Standard Monte Carlo vs importance sampling](docs/importance-sampling.png) |
| ![Effect of lambda on the Bayesian LASSO](docs/bayesian-lasso-lambda.png) | ![Topic mixtures of the documents](docs/lda-topics.png) |

# Dragon-Head

Dragon-Head is a Python research project that reconstructs historical market events and evaluates whether patterns persist across groups of companies.

I built a staged pipeline for data ingestion, feature preparation, and evaluation. Every historical run uses a cutoff so the pipeline only uses information available at the time.

I used walk-forward testing and a separate holdout to evaluate how the approach behaved on later observations. GitHub Actions runs linting, type checks, and offline tests with synthetic fixtures.

This repository is a project overview.

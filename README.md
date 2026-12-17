# Recorded error-box reconciliation grid

This reader checks the reported minimum integer radii for the 24 sparse Gaussian settings in *Does the Error Box Survive Reconciliation?* It starts with saved bounds, not a noise model or a sampled table. No dependency beyond the Python standard library is needed.

## Run

On Linux with CPython 3.12, use a clean extraction with regular `0644` files and `0755` workflow directories. Set `READER_PIN` to the SHA-256 of `TREE.json` from a trusted review receipt.

```sh
python3.12 -I -B replay.py verify --manifest-sha256 "$READER_PIN"
python3.12 -I -B replay.py replay --manifest-sha256 "$READER_PIN"
PYTHONNOUSERSITE=1 python3.12 -B -m unittest -v test_replay
python3.12 -I -B replay.py verify --manifest-sha256 "$READER_PIN"
```

Each `observations.json` row records the table dimension, count total, raw radius, candidate reconciled radius, integer lower bound scaled by 2³²⁰, witness upper bound at one count below the candidate, and the single-cell and extrema lower bounds at the candidate. The last three bounds are decimal strings from the saved records. A 95% certificate needs a lower bound of at least 0.95. The witness must be strictly below 0.95; by monotonicity in radius, that also rules out smaller radii. `reference.json` is the comparison only: it contains the frozen table rows and six claims counters or extrema.

The price is the candidate radius minus the raw radius, in counts. The two baseline tallies use the same 24 settings and only test the baselines at the recorded candidate radius. The reader exits nonzero on integrity or comparison failure. Its checkout workflow verifies its own manifest; it does not replace an independent pin.

This is decision-level replay, not a proof checker or a fresh computation of the bounds. It excludes the other sparse settings, dense and Laplace results, simulations, and the original numerical implementations. The code license does not establish release or anonymous reviewer access.

## License

The reader code uses the MIT license in [LICENSE](LICENSE).

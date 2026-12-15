# Contributing

Thanks for helping improve np-lab. Changes that make the solvers, explanations, tests, or benchmarks clearer and more reliable are welcome.

## Run the checks

Use Python 3.10 or newer. Install the project's development and CI tools, then run the same checks used by GitHub Actions:

```bash
pip install pytest hypothesis pytest-cov numpy ruff mypy build twine
pip install -e .
ruff check nplab tests benchmarks examples
mypy nplab
pytest -q --cov=nplab --cov-report=term-missing --cov-report=xml
python benchmarks/verify.py --instances 100
python benchmarks/ai_benchmark.py --quick
python benchmarks/families_benchmark.py --quick
python -m build
python -m twine check dist/*
```

GitHub Actions runs these checks on pushes and pull requests, using Python 3.10, 3.11, 3.12, and 3.13. The CI workflow is in `.github/workflows/ci.yml`.

## Propose a change

For a substantial change, open an issue first to discuss the problem or approach. Then open a pull request against `main`, describe what changed and why, and include relevant tests or benchmark results. Keep changes focused and avoid claiming an algorithm is exact or polynomial unless the implementation and evidence support it.

## Report a bug

A useful issue includes a clear problem statement, steps or input to reproduce it, what you expected and what happened, and your Python version and environment. For solver or benchmark issues, include the instance or command and any relevant output.

## Code style

Follow the existing Python style: use type annotations, concise docstrings, and four-space indentation. Keep code compatible with Python 3.10 and later. Run Ruff and mypy as shown above; the repository's pre-commit hooks also check formatting-related hygiene, Ruff, and mypy.

## License

By contributing, you agree that your contributions are licensed under the MIT License that covers this project. See [LICENSE](LICENSE).

# Contributing

One production platform, creative skill, model or toolkit per pull request. State whether it generates or edits media, whether models can run locally, and licensing or usage risks. Link the canonical public repository. Edit `data/catalog.json`, then run:

```bash
python scripts/build.py
python scripts/build.py --check
python -m unittest discover -s tests -v
```

`README.md` and `README.zh-CN.md` are generated; do not edit them by hand. Reposts of proprietary models without open code or weights are out of scope.

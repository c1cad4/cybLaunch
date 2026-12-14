[**◈ C1CAD4**](https://github.com/c1cad4)　/　`TOOLS`　/　`PYTHON`

# cybLaunch

**List and check the projects in a local cybOS workspace.**

Place [cybOS](https://github.com/c1cad4/cybOS) beside this checkout. The launcher reads commands from its `ecosystem.json`. Review the catalog before running checks.

```sh
python3 launcher.py list
python3 launcher.py --help
python3 -m unittest discover -s tests -v
```

`MISSING` means a checkout is absent. `UNRUN` means there is no automated check configured.

---

[Launcher](launcher.py) · [Tests](tests/) · [License](LICENSE)

# Coding Style

- Judge a change by how the function reads afterwards, not by the size of the diff.
- If the request says "minimal diff", "hotfix" or "backport", change only the lines needed and list what you left.
- One fact, one place: work out a shared condition, lookup or value once and name it. Inside one function use a named local, not a nested helper.
- Restructure only the function you are changing. Report what you notice elsewhere.
- Prefer functions over classes. Use a class only when shared state is needed.

[pre-commit](https://pre-commit.com/) is a tool we use to check and fix formatting.

Install it on your system like this:

```
pip3 install pre-commit
```

Then in the repo itself run this to install the git hooks:

```
pre-commit install
```

Then it'll run the checks each time you do a `git commit`.  It is very fast because it is just checking changed files.  To run it over the full repo (to fix existing errors) run this:

```
pre-commit run -a
```

Lastly, if you get errors about `clang-format-10` this should fix it:

```
sudo apt install clang-format-10
```
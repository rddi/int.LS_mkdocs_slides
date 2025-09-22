# Step 1: Set Up Your Environment for Building Documentation

## With UV

We first check if we have uv installed and running on our machine, just open a terminal and type:
```bash
  uv --version
```

this will should return the version of uv installed, if is the case. in case you don't have uv installed you can continue with pip or install uv like a grown up.

```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
```

Now we can create a new [virtual enviroment](https://docs.python.org/3/library/venv.html) using uv, you can use the command:

```bash
  uv venv ls_venv
```

and activating it:

```bash
  source ls_venv/bin/activate
```

### Installing necessary packages

Now we can install the necessary packages for using mkdocs and the materials theme, first the mkdocs:


```bash
  uv pip install mkdocs 
```

them mkdocstrings to create the docpages from the docstrings in your code


```bash
  uv pip install "mkdocstrings[python]" 
```

and finaly the material theme for nice beautiful themes and other nice stuff:

```bash
  uv pip install mkdocs-material
```




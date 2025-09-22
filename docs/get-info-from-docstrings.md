# Insert Information From Docstrings
Keeping documentation up to date can be challenging, so auto-generating at least parts of your project documentation can save you time and effort.

MkDocs is a static-site generator geared toward writing documentation. However, we can’t fetch docstring information from our code using MkDocs alone. We can make it work with an additional package called mkdocstrings.

We already installed mkdocstrings into our virtual environment at the beginning of this L&S, so we only need to add it as a plugin to the MkDocs configuration file:
```YAML
# mkdocs.yml
site_name: Calculation Docs

theme:
  name: "material"

plugins:
  - mkdocstrings

nav:
  - Calculation Docs: index.md
  - tutorials.md
  - How-To Guides: how-to-guides.md
  - reference.md
  - explanation.md
```

By recording mkdocstrings as a list item to the plugins element, we activated the plugin for this project.

Mkdocstrings allows you to insert docstring information right into your Markdown pages using a special syntax of three colons `(:::)` followed by the code identifier that you want to document:
```Markdown
::: identifier
```

Because we’ve already written in our code documentation in our docstrings, we now only need to add these identifiers to your Markdown documents.

The central part of our code reference goes into reference.md, and we’ll let mkdocstrings add it for you automatically based on your docstrings:

```Markdown
This part of the project documentation focuses on
an **information-oriented** approach. Use it as a
reference for the technical implementation of the
`calculator` project code.

::: calculator.calculations
```

We’ve only added a single line to the Markdown file, but if we view the reference page on our localhost, we can see that mkdocstrings gathered all the information from our docstrings in calculator/calculations.py and rendered them:

![](https://files.realpython.com/media/mkdocs-material-reference-filled.600851930c5f.png)

note that mkdocstrings pulled information from our type hints and the function and module-level docstrings and now presents them in a user-friendly manner.

It also created clickable links in the navigation panel on the right to jump to any function definition with a single click. It also generated a collapsible section that contains the source code of the relevant function.

The work we did when writing our docstrings is paying off! The best part is that we’ll only need to keep the documentation right inside our codebase up to date. We can continually update the user-facing documentation that we built with MkDocs from docstrings.

Instead of rendering all our module information on the reference page, we can also render just the package docstring that we recorded in `__init__.py` by noting the name of our package as the identifier:


<details><summary>index.md</summary>
```Markdown
This site contains the project documentation for the
`calculator` project that is a toy module used in the
Real Python tutorial
[Build Your Python Project Documentation With MkDocs](
    https://realpython.com/python-project-documentation-with-mkdocs/).
Its aim is to give you a framework to build your
project documentation using Python, MkDocs,
mkdocstrings, and the Material for MkDocs theme.

## Table Of Contents

The documentation follows the best practice for
project documentation as described by Daniele Procida
in the [Diátaxis documentation framework](https://diataxis.fr/)
and consists of four separate parts:

1. [Tutorials](tutorials.md)
2. [How-To Guides](how-to-guides.md)
3. [Reference](reference.md)
4. [Explanation](explanation.md)

Quickly find what you're looking for depending on
your use case by looking at the different pages.

## Project Overview

::: calculator

## Acknowledgements

I want to thank my house plants for providing me with
a negligible amount of oxygen each day. Also, I want
to thank the sun for providing more than half of their
nourishment free of charge.
```

</details>



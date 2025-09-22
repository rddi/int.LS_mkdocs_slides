# Preparing our Documentation With MkDocs

At this point, we should have an activated virtual environment with all the necessary packages installed. We also should have set up your toy calculator package and added docstrings to its code.

In this step, we willl set up your mkdocs.yml file, which holds the instructions for building the documentation with MkDocs. We will write additional documentation pages in Markdown, including the syntax that defines where mkdocstrings will insert the auto-generated part of our documentation.

## Create  MkDocs Project Structure

MkDocs is a Python package that allows you to build static pages using Markdown. The basic structure of an MkDocs project consists of three main components:

1. project code
2. All Markdown documentation pages inside a `docs/` folder
3. A configuration file named mkdocs.yml

We already have our project code ready to go. Create the other two pieces next using the handy new command provided by MkDocs:

```bash
mkdocs new .
```

This command creates a default project structure for your MkDocs project in the current directory, which the dot (.) at the end of the command references

now our project has the following structure:

```
.
├── calculator
│   ├── __init__.py
│   └── calculations.py
├── docs
│   └── index.md
├── mkdocs.yml
├── pyproject.toml
└── README.md

```
note: we remove the `main.py` created by `uv init` command.

## Adapting our Project Settings File

Mkdocs uses a YAML file for configuration. When we create a new project using `new`, MkDocs creates a bare-bones mkdocs.yml file for us:

```YAML
# mkdocs.yml
site_name: My Docs
```

The default settings file only contains one element, `site_name`, which defines the default name `My Docs` for our documentation.

Of course, we don’t want your project to keep this name, so we change it to `Calculation Docs` instead. As a connoisseurs of Google’s Material Design, we also want our documentation to look great right away.

By adding a second element to our YAML settings file, we can replace the default theme with the popular Material for MkDocs theme, which we installed at the beginning of our L&S:

```YAML
# mkdocs.yml
site_name: Calculation Docs

theme:
  name: "material"
```

Once we’ve adapted the settings file like this, we can take a look at the current state of our boilerplate documentation by building the site:

```bash
mkdocs serve
```
this will run our docpage at the localhost address `http://127.0.0.1:8000/`

![](https://realpython.com/cdn-cgi/image/width=1440,format=auto/https://files.realpython.com/media/mkdocs-material-default-welcome.2cd2f6fdb845.png)

If you want to know where all the text you see is stored, you can open up index.md. You can edit this page and see the changes automatically reflected in your browser.

We’ve made two adaptations in mkdocs.yml to change the look and feel of our documentation. However, the content of our docs is still just pre-built boilerplate text that isn’t related to our Python project. It’s time to fix that.

## Create Static Pages From Markdown

Setting up a new MkDocs project creates a default `index.md` page in `docs/.` The index page is the default entry point for our project documentation, and we can edit the text in this file to fit our project landing page. We can also add more Markdown files to the docs/ folder, and each of them will render into a new page of our documentation.

We will follow the structure proposed in the [Diátaxis](https://diataxis.fr/start-here/) documentation framework, which suggests splitting your documentation into four distinct parts:

1. Tutorials
2. How-To Guides
3. Reference
4. Explanation

To set up a structure for our project documentation, we create four additional Markdown files representing the different parts:

1. `docs/tutorials.md`
```bash
touch docs/tutorials.md
```


1. `docs/how-to-guides.md`
```bash
touch docs/how-to-guides.md
```


1. `docs/reference.md`
```bash
touch docs/reference.md
```


1. `docs/explanation.md`
```bash
touch docs/explanation.md
```


MkDocs builds every Markdown file that it finds in `docs/` as a separate page. The first page that shows up is always index.md. All remaining pages show up in the order listed in docs/.

Files are listed alphabetically by default, but you’d like to preserve the order proposed by the Diátaxis documentation framework.

To determine a custom order for your documentation pages, you need to add the nav element to your settings file and list all files in the order in which you want to show them:

```YAML
# mkdocs.yml
site_name: Calculation Docs

theme:
  name: "material"

nav:
  - index.md
  - tutorials.md
  - how-to-guides.md
  - reference.md
  - explanation.md
```

We’ve added the filenames for all our documentation pages under the `nav` element with appropriate indentation. We can now click through our documentation in the intended order on the documentation localhost page.

We might have noticed that each page already has a title, which MkDocs inferred from the filenames. If we don’t like a page’s title, it is possible to add another element in front of the filename whose title you want to change:

```YAML
# mkdocs.yml
site_name: Calculation Docs

theme:
  name: "material"

nav:
  - Calculation Docs: index.md
  - tutorials.md
  - How-To Guides: how-to-guides.md
  - reference.md
  - explanation.md
```


With the order and the titles updated in the settings file, we can now fill our documentation with information about our package.

Feel free to practice writing our own documentation pages, or copy the content of the files below to see an example of how MkDocs does a great job at rendering your Markdown text to a styled web page:


<details><summary>index.md</summary>
```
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

## Acknowledgements

I want to thank my house plants for providing me with
a negligible amount of oxygen each day. Also, I want
to thank the sun for providing more than half of their
nourishment free of charge.
```

</details>


<details><summary>tutorials.md</summary>

```
This part of the project documentation focuses on a
**learning-oriented** approach. You'll learn how to
get started with the code in this project.

> **Note:** Expand this section by considering the
> following points:

- Help newcomers with getting started
- Teach readers about your library by making them
    write code
- Inspire confidence through examples that work for
    everyone, repeatably
- Give readers an immediate sense of achievement
- Show concrete examples, no abstractions
- Provide the minimum necessary explanation
- Avoid any distractions
```

</details>


<details><summary>how-to-guide.md</summary>

```
This part of the project documentation focuses on a
**problem-oriented** approach. You'll tackle common
tasks that you might have, with the help of the code
provided in this project.

## How To Add Two Numbers?

You have two numbers and you need to add them together.
You're in luck! The `calculator` package can help you
get this done.

Download the code from this GitHub repository and place
the `calculator/` folder in the same directory as your
Python script:

    your_project/
    │
    ├── calculator/
    │   ├── __init__.py
    │   └── calculations.py
    │
    └── your_script.py

Inside of `your_script.py` you can now import the
`add()` function from the `calculator.calculations`
module:

    # your_script.py
    from calculator.calculations import add

After you've imported the function, you can use it
to add any two numbers that you need to add:

    # your_script.py
    from calculator.calculations import add

    print(add(20, 22))  # OUTPUT: 42.0

You're now able to add any two numbers, and you'll
always get a `float` as a result.

```
</details>

<details><summary>reference.md</summary>

```
This part of the project documentation focuses on
an **information-oriented** approach. Use it as a
reference for the technical implementation of the
`calculator` project code.
```


</details>


<details><summary>explanation.md</summary>

```
This part of the project documentation focuses on an
**understanding-oriented** approach. You'll get a
chance to read about the background of the project,
as well as reasoning about how it was implemented.

> **Note:** Expand this section by considering the
> following points:

- Give context and background on your library
- Explain why you created it
- Provide multiple examples and approaches of how
    to work with it
- Help the reader make connections
- Avoid writing instructions or technical descriptions
    here
```

</details>

We built an excellent start for our Python project documentation! By using MkDocs, we can write our text in Markdown and render it nicely for the Internet.

But so far, we haven’t connected the information in our docstrings with the documentation rendered by MkDocs. we will integrate our docstrings into te front-end documentation as our next task.





## Build Documentation With MkDocs

At this point, we should’ve written all our documentation pages and the project structure file. At the end of this step, we’ll have built our documentation and be ready to deploy it online.

We already built our documentation using the serve command. This command builds a development version of our documentation and makes it available locally in the browser at http://127.0.0.1:8000. Serving documentation like that is helpful during development because any changes you apply will update automatically.

However, once we’ve finished developing our documentation, we’ll want to build it without starting a server on localhost. After all, MkDocs is a static-site generator that allows we to create documentation that you can host without running a server!

To just build our documentation and create the site/ directory that’ll contain all the necessary assets and static files that’ll allow you to host your documentation online, you can use the build command:

```bash
mkdocs build
```

When we build our documentation with this command, MkDocs creates a `site/` directory that contains our documentation converted to HTML pages, as well as all the static assets that are necessary to build the Material for MkDocs theme:

```bash
site/
│
├── assets/
│   │
│   ├── ...
│   │
│   └── _mkdocstrings.css
│
├── explanation/
│   └── index.html
│
├── how-to-guides/
│   └── index.html
│
├── reference/
│   └── index.html
│
├── search/
│   └── search_index.json
│
├── tutorials/
│   └── index.html
│
├── 404.html
├── index.html
├── objects.inv
├── sitemap.xml
└── sitemap.xml.gz
```

This folder structure is a self-contained static representation of our documentation that’ll look just like what we previously saw on our localhost during development. We can now host it on any static-site hosting service to get your documentation in front of your users.

## Hosting Documentation on GitHub

At this point, we’ve completed our toy calculator project’s documentation, which was partly auto-generated from the docstrings in our code.

In this step, we’ll deploy our documentation to GitHub and add additional files that should be part of a complete Python project documentation.

While we could host the documentation that you built using MkDocs on any static file hosting service, you’ll learn to do it using GitHub Pages. As a (chads) `developer`, we probably already have a GitHub account, and the platform also offers some excellent features for adding additional parts to your project documentation from boilerplate.

## Create a GitHub Repository

in case we don’t have a GitHub repository for your project yet, then create a new repository through the GitHub web interface:

![](figs/creating_repo.png)

Create a public repo. Initialize it without a README.md file so that it starts empty, then copy the URL of the repository:

![](figs/creating_rep2.png)

Initialize it without a README.md file so that it starts empty, then copy the URL of the repository:

![](figs/creating_repo3.png)

With that we can come back to our terminal, where our project folder is located and run the commands:

```bash
git init
```

After successfully initializing an empty Git repository at your project root, you can next add the URL to your GitHub repository as a remote:

```bash
git remote add origin ssh_address_from_remote_repo
```

we can now add the code and documentation of our project

```bash
git add .
```

```bash
git commit -m "my super usefull, clear and structure commit message, darling."
```

by default your local default branch for Git might be called master instead of main. If that’s the case, then you can rename your local branch:
```bash
git branch -m master 
```

and push the local repo to the remote one by:

```bash
git push -u origin  master
```

## Deploy Your Documentation to GitHub

GitHub repositories automatically serve static content when committed to a branch named gh-pages. MkDocs integrates with that and allows you to build and deploy your project documentation in a single step:

```bash
mkdocs gh-deploy
```

Running this command rebuilds the documentation from your Markdown files and source code and pushes it to the gh-pages branch on your remote GitHub repository.

Because of GitHub’s default configuration, that’ll make your documentation available at the URL that MkDocs shows you at the end of the terminal output:

```bash
 mkdocs gh-deploy
INFO    -  Cleaning site directory
INFO    -  Building documentation to directory: /Users/felipeferreiradefreitas/LS_mkdocs/test_doc_host/site
INFO    -  Documentation built in 0.74 seconds
WARNING -  Version check skipped: No version specified in previous deployment.
INFO    -  Copying '/Users/felipeferreiradefreitas/LS_mkdocs/test_doc_host/site' to 'gh-pages' branch and pushing to GitHub.
Enumerating objects: 67, done.
Counting objects: 100% (67/67), done.
Delta compression using up to 10 threads
Compressing objects: 100% (60/60), done.
Writing objects: 100% (67/67), 584.45 KiB | 5.67 MiB/s, done.
Total 67 (delta 7), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (7/7), done.
remote:
remote: Create a pull request for 'gh-pages' on GitHub by visiting:
remote:      https://github.com/rddi/int.test_doc_host/pull/new/gh-pages
remote:
To github.com:rddi/int.test_doc_host.git
 * [new branch]      gh-pages -> gh-pages
INFO    -  Your documentation should shortly be available at: https://rddi.github.io/int.test_doc_host/

```

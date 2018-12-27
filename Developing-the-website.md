Now that you have installed Git, got Docker containers for the website up and running with a local database. It's time to get yourself familiar with our development environment before you contribute to it. This guide covers the issues that we are dealing with. It's meant to be an introduction to developing this specific website and thus not a comprehensive documentation about a framework, database, etc. However, please feel free to ask us questions. We are friendly and will try to clarify anything that confuses you.

Have fun coding!


## Table of contents
- [Project structure](#project-structure)
- [Current progress](#work-on-the-website)
- [Git and Github](#git-github)
- [Useful resources](#useful-resources)


## Project structure

The main framework we are using in this project is called Django web framework. Since it has a Model-View-Template (MVT) design pattern, the front-end and back-end portions may have some overlap. However, I try to separate the two in our repository structure, to make it easier for people who are new to Django. For the most part, remember that Html files are placed inside `templates/`, and other assets, such as Css, Javascript or images, are in `static/` directory.

At the moment this Wiki is being written, the structure for our back-end is not final and is subject to change, but it should follow Django's principle. `RubikVNdotOrg/` stores the website settings, and some utility functions, whereas the "Model-View" in MVT is inside `apps/`. The directory `scripts/` lying right under root keeps shell scripts for automating some tasks on our server.


## Work on the website

We're always looking for some help! :wink: With that said, here are some of our concerns at the moment, you can always take a look at the Issues tab on Github to find smaller tasks:
- Support event scheduling: This means design models, write back-end views, adding templates.
- Testing: We need tests! TravisCI is already used for this website, but the tests are yet to be exhaustive.
- Writing contents: In addition to writing Wikis for this repository, it would be amazing if someone could help out with managing the contents that appear on our website, like general information, speedsolving tutorials, or maybe something even more interesting?
- Front-end designing: apparently.


## Git and Github


## Useful resources
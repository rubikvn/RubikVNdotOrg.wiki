This Wiki contains some useful facts about our repository, general guidelines, as well as links to other resources for learning other technologies. In case you have any question that this page cannot answer, feel free to ask us. We won't bite.


- [Useful commands](#useful-commands)
- [Git and Github](#git-and-github)
- [Workflow](#workflow)
- [Resources](#resources) 


## Useful commands
Everything in `<>` is to be replaced.

### Bash shell
Note that commands may be different in other shell, like Powershell for example.
```bash
cd <path-name>                 # Change directory
mkdir <dir-name>               # Create a new directory called "dir-name"
ls                             # List files and folders inside the current directory
pwd                            # Print your current directory
touch <filename>               # Create empty file called filename
rm <filename>                  # Remove file, for folder you can do "rm -r <folder-name>"

# For most commands, you can also type "<command-name> --help" to see how they can be used.
```

### Docker commands
Make sure you have navigated inside RubikVNdotOrg on your computer for some commands to work:
```bash
docker-compose up -d db        # Run the MySQL container
docker-compose up -d web       # Run the Django container

# In order to attach to the container, i.e see its output and be able
# to interact with the process, remove "-d" flag.
# Usually I only use -d flag for running the database so that I can
# enter Django's debugger console for the web container.

docker-compose exec <container-name> <command> <arguments>     # Execute commands inside a container
docker-compose stop            # Stop containers
                               
# Similar to bash shell, you can type "docker help" or "docker-compose help" to the its usage.
```


## Git and Github
> https://stackoverflow.com/questions/13321556/difference-between-git-and-github<br>
> Git is a Version Control System (VCS), a tool to manage your source code history.<br>
Github is a hosting service for Git repositories.

To put it simple. The source code for our website is being hosted on Github. Everytime a developer wants to change something, be it a new feature or a bug fix, they have to clone this repository from Github to their local computer, or synchronize if they have already cloned before. After they have made the necessary modification, they need to save their work using Git commands, and finally push their change to Github in order for it to take effect. When the change has been pushed, other developers can also update the repo on their personal computer, and continue building the website.

While Git helps keep track of our the code, Github provides features that make teamwork easier and more productive, namely Issues, Pull Requests or Project Board, etc.


## Workflow

### Clone the repository
If this is your first time developing this website. You need to clone it to your computer:
```code
git clone https://github.com/RubikVN/RubikVNdotOrg.git
```

### Choosing a task to work on
Whether or not you know which feature you are going to work on next. Go to [`Issues`](https://github.com/RubikVN/RubikVNdotOrg/issues) tab and check if what you have in mind is already there. If you don't see an open issue for it, open one an assign yourself to indicate that you will be responsible for it. Add labels accordingly (see if the issue is front-end/back-end related, is it an enhancement, new feature or a bug).

Next, go back to your computer and create a new branch, or checkout to the branch of the issue. Give a descriptive name for the branch (Example: `issue-xx`, `homepage-design`, etc). The command for this is

```bash
git checkout -b <branch-name>
git pull
```

Branching allows you to work on multiple issues at the same time.

### Add commits

Simply edit the source code on your local computer. You can see, add and save your changes to the repo using:
```bash
git status
git add <file-name>
git commit
```

When adding files to commit, we encourage that you group together all the files with related update. A single commit with each file changed on different purpose will make it harder in the long run if we need to trace back commit history.

Commit messages are used to describe what you have added or modified in the original source code. You can be creative with commit messages, but don't leave out the important details explaining why you made that change or addition!

An example of good commits is:
- Commit 1: Message: "Add effect for submit button". Files changed: a.html, b.html, style.css (Html files that contain the button, and Css file that contains button styling).
- Commit 2: Message: "Add scrolling effect". Files changed: a.html, c.html, index.js (Html file where the scrolling effect is applied, Js file which has the script for scrolling effect).

When you are done committing, push your changes to Github using
```bash
git push
```

If the branch does not exist on Github repo yet, use `git push -u origin <branch-name>`.

### Create a Pull Request on Github

This is to start the code review process. Any discussion regarding your update will take place there. Other people will be able to see how the source code will be changed. You can have your code commented on, ask questions if you're stuck. You just need to assign the pull request to specific people and request someone else to review it. Once approved, your change will be merged to the main branch. Otherwise you can go back to the second step. When you push your to Github again, your changes will be reflected in the pull request.

To create a Pull Request, go to [`Pull request`](https://github.com/RubikVN/RubikVNdotOrg/pulls) tab, click "Open pull request" button and choose your branch + the branch you want to merge your work to.


## Resources

### Cheat sheets
- [Bash cheat sheet](https://learncodethehardway.org/unix/bash_cheat_sheet.pdf)
- [Docker compose cheat sheet](https://devhints.io/docker-compose)
- [Git cheat sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf)

### Documentations and tutorials
- [Django doc](https://docs.djangoproject.com/en/2.1/)
- [MySQL tutorial](https://www.w3schools.com/sql/)
- [An online course in Web programming with Python and Js](https://www.edx.org/course/cs50s-web-programming-with-python-and-javascript)
- [A Youtube video on Git fundamentals](https://www.youtube.com/watch?v=HVsySz-h9r4)
- [Github workflow guide by Github](https://guides.github.com/introduction/flow/)
- [Feature branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
- [WCA's Github](https://github.com/thewca/worldcubeassociation.org/wiki)
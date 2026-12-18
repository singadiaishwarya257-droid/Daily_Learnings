# Git, GitHub & Git Bash - Complete Notes Series

Source: [ChatGPT shared conversation](https://chatgpt.com/share/6b24c1e2-3f84-83ee-a793-0f96d7f5907c)

## Learning Roadmap

1. **Introduction to Git and GitHub**
   - Git, GitHub, purpose, features, differences and advantages.
2. **Git Bash and Installation**
   - Git installation, configuration, terminal, Git Bash and setup.
3. **Working Directory, Staging Area and Repository**
   - Git workflow, local repository, remote repository, `.git`, HEAD and commits.
4. **Git Configuration and Basic Commands**
   - Username, email, version checking, help and repository initialization.
5. **Important Git Commands**
   - `status`, `add`, `commit`, `log`, `diff`, `restore`, `rm`, `mv`, `show`, and more.
6. **Branching and Merging**
   - Creating branches, switching, merging and resolving conflicts.
7. **GitHub and Remote Operations**
   - Clone, push, pull, fetch, origin, remote repositories and collaboration.
8. **Advanced Git Interview Questions**
   - HEAD, reset, revert, rebase, cherry-pick, stash and more.
9. **Real-Time Practical Scenarios**
   - Developer workflows, team collaboration and troubleshooting.
10. **Top Company Interview Questions**
    - Frequently asked conceptual, practical and scenario-based questions.

---

# Series 1 - Introduction to Git and GitHub

## Page 1 - Basic Concepts

### 1. What is Git?

**Answer:** Git is a distributed version control system. It is used to track changes in source code and helps multiple developers work together on the same project. Git stores the history of changes in a repository.

### 2. Why is Git used?

**Answer:** Git is used because it helps to:

- Track changes in code.
- Enable collaboration among developers.
- Maintain different versions of a project.
- Provide a history of the code.
- Make it easy to revert to previous versions.

### 3. What are the key features of Git?

**Answer:**

- Distributed version control system.
- Fast and efficient.
- Supports branching and merging.
- Tracks changes with commits.
- Provides local history of the project.
- Works offline.

### 4. What is GitHub?

**Answer:** GitHub is a web-based platform that uses Git for version control and collaboration. It allows developers to host repositories, share code, review changes and work together on projects.

### 5. What is the difference between Git and GitHub?

**Git:**

- It is a version control system.
- It works locally on your computer.
- It tracks changes in files.

**GitHub:**

- It is a cloud-based platform.
- It hosts Git repositories.
- It provides collaboration features such as pull requests, issues and code reviews.

### 6. What is a Repository?

**Answer:** A repository is a storage space where project files and their history are kept. It contains different versions of a project and helps with version control.

### 7. What are the types of repositories?

**Answer:** There are two types of repositories:

- **Local Repository:** Stored on your own computer.
- **Remote Repository:** Stored on a remote server or platform such as GitHub or GitLab.

### 8. What is Git installation and setup?

**Answer:** To use Git, install it on your system and configure it with your name and email address.

**Commands:**

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 9. What is the `.git` folder?

**Answer:** When you initialize a repository using `git init`, a hidden `.git` folder is created. It stores repository information, branches, commits and settings.

### 10. What is a Commit?

**Answer:** A commit is a saved snapshot of changes in a Git repository.

### 11. What is a Branch?

**Answer:** A branch is a separate line of development used to work on features without directly changing the main branch.

### 12. What is the difference between a Local and Remote Repository?

**Answer:**

- **Local Repository:** Stored on your computer.
- **Remote Repository:** Hosted on a server such as GitHub.

### 13. What are the main advantages of GitHub?

**Answer:**

- Easy collaboration.
- Code sharing.
- Project management.
- Access from anywhere.
- Code review.

---

## Page 2 - Working Directory, Staging Area and Repository

### 1. What is a Working Directory?

**Answer:** It is the folder where you work on your project and edit files.

### 2. What is a Staging Area?

**Answer:** It is a temporary area where you select changes that will go into the next commit.

### 3. What is a Local Repository?

**Answer:** It is the `.git` folder on your computer that stores the project history.

### 4. What is a Remote Repository?

**Answer:** It is a repository hosted on a remote server or platform such as GitHub.

### 5. How do you create a project folder?

**Commands:**

```bash
mkdir myproject
cd myproject
```

### 6. How do you initialize Git?

**Command:**

```bash
git init
```

**Answer:** It creates a new local Git repository.

### 7. What is `README.md`?

**Answer:** It is a Markdown file that usually explains the project and how to use it.

### 8. What is `.gitignore`?

**Answer:** It tells Git which files or folders to ignore.

### 9. What is a Commit?

**Answer:** A commit is a saved snapshot of changes in a Git repository.

### 10. What is a Branch?

**Answer:** A branch is a separate line of development used to work on features without directly changing the main branch.

### 11. What is HEAD?

**Answer:** HEAD is a pointer that points to the current branch or the commit you are currently working on. It helps Git know your current position in the repository.

### 12. What is the Staging Area?

**Answer:** It is a temporary area where you select changes to be included in the next commit.

### Git Workflow

```text
Working Directory -> Staging Area -> Local Repository -> Remote Repository
```

**Commands:**

- `git add` - Moves selected changes to the staging area.
- `git commit` - Saves staged changes in the local repository.
- `git push` - Uploads local commits to the remote repository.

---

## Page 3 - Git Configuration and Git Bash

### 1. How do you set your username?

```bash
git config --global user.name "Your Name"
```

### 2. How do you set your email?

```bash
git config --global user.email "you@example.com"
```

### 3. How do you check the configuration?

```bash
git config --list
```

### 4. What is Git Bash?

**Answer:** Git Bash is a terminal for running Git commands on Windows. It provides a Bash command-line environment.

### 5. What is a Terminal?

**Answer:** A terminal is a text-based interface used to run commands and interact with the operating system.

### 6. How do you check the Git version?

```bash
git --version
```

### 7. How do you check help for a command?

```bash
git help <command>
```

**Example:**

```bash
git help commit
```

### 8. What is the `.git` folder?

**Answer:** It stores repository history, configuration and other Git metadata.

### 9. What is the purpose of `git config --global`?

**Answer:** It applies configuration settings to all repositories for your user account.

### Important Git Bash Commands

| Command | Purpose |
|---|---|
| `pwd` | Shows the current directory. |
| `ls` | Lists files and folders. |
| `cd` | Changes directory. |
| `mkdir` | Creates a folder. |
| `touch` | Creates an empty file. |
| `clear` | Clears the terminal screen. |

---

## Page 4 - Important Git Commands

### 1. What does `git status` do?

**Answer:** It shows the current state of files in the repository.

```bash
git status
```

### 2. What does `git add` do?

**Answer:** It stages changes for the next commit.

```bash
git add <file>
git add .
```

- `git add <file>` - Adds a specific file.
- `git add .` - Stages all changes in the current directory.

### 3. What does `git commit` do?

**Answer:** It saves a snapshot of staged changes.

```bash
git commit -m "message"
```

### 4. What does `git log` do?

**Answer:** It shows the commit history.

```bash
git log --oneline
```

### 5. What does `git diff` do?

**Answer:** It shows differences between file versions or changes.

```bash
git diff
```

### 6. What does `git restore` do?

**Answer:** It can discard unstaged changes in a tracked file.

```bash
git restore <file>
```

### 7. What does `git rm` do?

**Answer:** It removes a tracked file from the working tree and stages the removal.

```bash
git rm <file>
```

### 8. What does `git mv` do?

**Answer:** It renames or moves a file and stages the change.

```bash
git mv oldname newname
```

### 9. What does `git show` do?

**Answer:** It displays details about a commit or object.

```bash
git show <commit-id>
```

### 10. What does `git help` do?

**Answer:** It shows help for Git commands.

```bash
git help <command>
```

### Useful Commands

```bash
git status
git add
git commit
git log
git diff
git push
git pull
git clone
```

### Simple Git Workflow

```text
Working Directory
      |
      v
git add
      |
      v
Staging Area
      |
      v
git commit
      |
      v
Local Repository
```

---

# Study Method

For every topic, follow this method:

1. **Question:** Interview question.
2. **Answer:** Simple English definition.
3. **Example:** Real-world example.
4. **Command:** Practical Git Bash command.
5. **Working:** What happens internally.
6. **Interview Practice:** Frequently asked follow-up questions.

## Suggested Next Series

The shared chat also lists these future topics:

- **Series 2:** Git Bash, Git installation, terminal, CMD vs PowerShell vs Git Bash.
- **Series 3:** Working Directory, Staging Area and Repository.
- **Series 4:** Git configuration and basic commands.
- **Series 5:** Important Git commands.
- **Series 6:** Branching and merging.
- **Series 7:** GitHub and remote operations.
- **Series 8:** Advanced Git interview questions.
- **Series 9:** Real-time practical scenarios.
- **Series 10:** Top company interview questions.
